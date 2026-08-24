# Chapter 59: Saga Pattern

## 59.1 Problem Statement

The tracking platform's international booking flow spans eight steps across six services and takes between four seconds and nine days.

```
1. Reserve capacity with the carrier         (2 s, reversible)
2. Charge the customer                       (3 s, reversible by refund)
3. Reserve warehouse space                   (1 s, reversible)
4. Generate customs documentation            (40 s, reversible)
5. Submit to the customs authority           (up to 5 DAYS, NOT reversible)
6. Print and apply the shipping label        (instant, physically irreversible)
7. Hand to the carrier                       (irreversible)
8. Notify the customer                       (irreversible)
```

Chapter 52 established that this needs a saga. They built one, and it is failing in ways the pattern's description does not prepare you for.

**A saga that failed at step 5 compensated steps 4, 3, 2, and 1, and the refund failed.** The compensation had no retry, so the customer was charged for a booking that does not exist. It has happened 340 times.

**Steps 6 and 7 come after step 5,** which takes five days, so an orchestrator crash during that window loses the saga entirely. Eleven bookings were stuck in limbo for three weeks before anyone noticed.

**A compensation ran twice** because the orchestrator retried after a timeout, and the customer received two refunds.

**Step 5's response arrives days later as an inbound webhook,** and correlating it to a saga instance was implemented with an in-memory map, which does not survive a deploy.

**And nobody can tell how many sagas are currently in flight,** which state each is in, or which ones are stuck. The dashboard shows service health.

The pattern was correct. **The implementation treated a saga as a sequence of calls rather than as a durable, long-running state machine**, and every failure follows from that.

## 59.2 Why This Problem Exists

**A saga is a state machine, not a function.** A function's state lives on a stack that vanishes when the process dies. A saga must survive process death, deploys, and days of waiting.

**Compensations are themselves distributed operations** that can fail, time out, and be retried, so every property required of the forward steps is required of them too, and this is consistently forgotten.

**Irreversible steps break the model,** because the pattern's guarantee is "undo what was done", and some things cannot be undone.

**Long-running steps make in-memory anything untenable.** Five days spans many deploys.

**And a saga's state is business state,** which means it needs the same visibility, alerting, and operational tooling as any other important data, and it usually gets none.

## 59.3 Real World Analogy

Booking a wedding, versus buying a coffee.

**Buying a coffee is a transaction.** Money and coffee change hands simultaneously, and if either fails nothing happened.

**A wedding is a saga.** Venue deposit, caterer, photographer, registrar, invitations. Each is committed separately, over months, and each commitment is real the moment it is made.

**If the photographer cancels, you do not un-book the venue automatically.** You take a series of corrective actions, in an order you choose, and each may itself fail. The venue may refuse the refund. The caterer may keep a percentage.

**Some steps cannot be undone.** Once the invitations are posted, they are with the guests. The correct handling is not to attempt an undo, it is to order things so the invitations go out after everything else is confirmed.

**The registrar takes six weeks to respond,** and you must remember what you are waiting for across that period. Nobody holds it in their head; it is written down, with a reminder.

**And you need to know the state of the whole thing at any moment.** Which steps are done, which are pending, which failed. A list on the fridge, not a memory.

**That fridge list is the saga's persisted state**, and Section 59.1's implementation did not have one.

## 59.4 Simple Explanation

**A saga is a sequence of local transactions, each with a compensating action, coordinated so that a failure at any step leaves the system in a defined state.**

```
TRANSACTION                         SAGA
BEGIN                               T1 commit  (visible immediately)
  op1                               T2 commit  (visible immediately)
  op2                               T3 FAILS
  op3                                  |
COMMIT                              C2 compensate T2
                                    C1 compensate T1
All or nothing, invisible
intermediate states.                Each step is visible. Failure is
                                    corrected, not erased.
```

**The three properties every step needs, forward and compensating:**

| Property | Why |
|---|---|
| **Idempotent** | It will be retried, because outcomes are unknown |
| **Durable state** | The saga must survive process death |
| **Bounded** | A step with no timeout hangs forever |

**And the three properties compensations specifically need:**

| Property | Why | Failure if absent |
|---|---|---|
| **Must eventually succeed** | There is no compensation for a failed compensation | Section 59.1's 340 uncompensated charges |
| **Idempotent** | Retried on timeout | Double refunds |
| **Commutative where possible** | Ordering under partial failure varies | Corrupted state |

**The rule that solves more problems than any other:**

```
ORDER THE SAGA SO IRREVERSIBLE STEPS COME LAST.

Every reversible step first. By the time an irreversible step runs,
everything before it has already succeeded, so the probability of
needing to undo it is minimised, and it fails cleanly.

Section 59.1 gets this right by accident: printing and dispatch
are steps 6 and 7. It gets it WRONG for step 5, the five-day
customs submission, which is irreversible and sits in the middle.
```

**Two coordination styles**, from Chapter 52, restated because the choice matters most here:

```
CHOREOGRAPHY: each service reacts to the previous step's event
  + no central component
  - the flow exists nowhere; compensation ordering is emergent
  - debugging requires reconstructing the sequence from logs

ORCHESTRATION: one component drives the sequence
  + the flow is readable in one file
  + compensation order is explicit
  + the state is in one place, queryable
  - the orchestrator knows every participant

For anything with branches, compensations, or long waits:
ORCHESTRATE. Choreography is for two-step reactions.
```

## 59.5 Technical Deep Dive

### 59.5.1 The saga as a durable state machine

Section 59.1's root cause. **The saga's state must be in a database, updated after every step.**

```sql
CREATE TABLE saga_instances (
    saga_id        uuid PRIMARY KEY,
    saga_type      text        NOT NULL,
    correlation_id text        NOT NULL,
    current_step   int         NOT NULL,
    state          saga_state  NOT NULL,
    context        jsonb       NOT NULL,   -- everything later steps need
    started_at     timestamptz NOT NULL,
    updated_at     timestamptz NOT NULL,
    -- The deadline for the CURRENT step. A sweeper finds anything past it.
    step_deadline  timestamptz NOT NULL,
    attempts       int         NOT NULL DEFAULT 0,
    last_error     text
);

CREATE INDEX ON saga_instances (state, step_deadline);   -- for the sweeper
CREATE INDEX ON saga_instances (correlation_id);          -- for webhooks
```

```sql
-- Every step's outcome is recorded, so recovery knows exactly what
-- has been done and what must be compensated.
CREATE TABLE saga_steps (
    saga_id     uuid    NOT NULL REFERENCES saga_instances,
    step_number int     NOT NULL,
    step_name   text    NOT NULL,
    status      step_status NOT NULL,  -- PENDING, SUCCEEDED, FAILED, COMPENSATED
    idempotency_key text NOT NULL,     -- stable across retries
    result      jsonb,
    PRIMARY KEY (saga_id, step_number)
);
```

```java
// The step executor. Note that state is persisted BEFORE and AFTER
// the call, so a crash at any point leaves a recoverable record.
@Transactional
public void executeStep(UUID sagaId) {
    SagaInstance saga = repository.lockForUpdate(sagaId);
    Step step = definition.stepAt(saga.currentStep());

    // Persisted BEFORE the call: a crash now leaves a PENDING step
    // whose outcome the sweeper must resolve by querying.
    repository.recordStepStarted(sagaId, step.number(), step.idempotencyKey(sagaId));
    repository.setDeadline(sagaId, Instant.now().plus(step.timeout()));

    StepResult result = step.execute(saga.context());   // outside the tx in practice

    if (result.succeeded()) {
        repository.recordStepSucceeded(sagaId, step.number(), result.data());
        repository.advance(sagaId, result.data());
    } else {
        repository.recordStepFailed(sagaId, step.number(), result.error());
        repository.beginCompensation(sagaId);
    }
}
```

**The idempotency key must be derived from the saga and step, not generated per attempt:**

```java
// Stable across every retry of this step of this saga. A key generated
// at call time is a new key each attempt and defeats the purpose entirely.
String idempotencyKey(UUID sagaId, int stepNumber) {
    return "saga-" + sagaId + "-step-" + stepNumber;
}
```

### 59.5.2 Compensation that actually works

Section 59.1's 340 uncompensated charges.

```java
// Compensation is not a best-effort cleanup. It is a step with the
// same durability requirements as a forward step, plus one more:
// it must NEVER be abandoned.
@Transactional
public void compensate(UUID sagaId) {
    SagaInstance saga = repository.lockForUpdate(sagaId);

    // Reverse order, only steps that actually SUCCEEDED.
    List<SagaStep> toCompensate = repository.succeededStepsDescending(sagaId);

    for (SagaStep s : toCompensate) {
        if (s.status() == COMPENSATED) continue;      // idempotent resume

        try {
            definition.compensationFor(s.stepNumber())
                      .execute(saga.context(), s.compensationIdempotencyKey());
            repository.markCompensated(sagaId, s.stepNumber());
        } catch (Exception e) {
            // DO NOT give up. Retry with backoff, indefinitely, and alert.
            // A failed compensation is inconsistency with no further recourse.
            repository.recordCompensationFailure(sagaId, s.stepNumber(), e);
            repository.scheduleRetry(sagaId, backoff(s.attempts()));
            alerting.raise("Compensation failing: saga " + sagaId
                         + " step " + s.stepNumber(), Severity.HIGH);
            return;      // the sweeper will retry
        }
    }
    repository.markState(sagaId, FAILED_COMPENSATED);
}
```

**Four things in that code that Section 59.1 lacked:**

**Only successful steps are compensated.** Compensating a step that never ran is a bug that creates phantom refunds.

**Already-compensated steps are skipped,** so a resumed compensation does not repeat work.

**Failure schedules a retry rather than aborting,** because giving up leaves permanent inconsistency.

**It alerts,** because a compensation failing repeatedly needs a human, and it will not resolve itself.

**And the terminal state must exist:**

```
FAILED_COMPENSATED       clean: everything undone
NEEDS_RECONCILIATION     a compensation failed permanently. A HUMAN
                         must resolve this. It is a work queue with
                         an owner, not a log line.
```

### 59.5.3 Irreversible steps

Section 59.1's step 5, and the case the pattern does not cover.

**Three strategies, in order of preference:**

**1. Reorder so it comes last.** Always try this first.

```
Original:  ... 4. docs -> 5. customs (5 days, IRREVERSIBLE) -> 6. label -> 7. dispatch

Better:    1. reserve capacity    (reversible)
           2. charge              (reversible)
           3. reserve warehouse   (reversible)
           4. generate docs       (reversible)
           5. VERIFY everything succeeded
           6. submit to customs   (irreversible, and now nothing
                                   after it can fail and require undo)
           7. label, dispatch, notify

The customs submission still takes five days. It is now the point
of no return rather than a step in the middle.
```

**2. Make it provisional.** Split the irreversible action into a reversible reservation and an irreversible commit.

```
Instead of:  submit to customs        (irreversible)
Do:          pre-lodge with customs   (reversible: can be withdrawn)
             ... other steps ...
             confirm the lodgement    (irreversible, and last)
```

**3. Introduce a semantic compensation.** Not an undo, but a correction with business meaning: a cancellation notice, a recall request, an apology plus refund. **Accept that the world changed and correct it rather than pretending it did not happen.**

```java
// Not a rollback. A new business action acknowledging the previous one.
public void compensateDispatchedParcel(SagaContext ctx) {
    carrierApi.requestRecall(ctx.trackingCode());     // may or may not succeed
    customerNotifier.sendCancellationApology(ctx.customerId());
    refundService.refundWithGoodwill(ctx.paymentId(), ctx.amount());
    caseManagement.open("Parcel dispatched for cancelled booking", ctx);
}
```

**The last line matters.** When compensation cannot fully undo, it should create a work item so a human closes the loop.

### 59.5.4 Long-running steps and asynchronous responses

Section 59.1's five-day customs step and the in-memory correlation map.

```
A step that takes days cannot hold a thread, a connection, or
in-process state. The saga must:

  1. persist that it is WAITING at step 5
  2. record what it is waiting for, and how to recognise it
  3. record a deadline
  4. be resumable by an inbound event arriving days later,
     into a different process, after several deploys
```

```java
// The webhook handler resumes the saga by correlation, from the database.
@PostMapping("/webhooks/customs")
@Transactional
public ResponseEntity<Void> onCustomsResponse(@RequestBody CustomsResponse r) {
    // Correlation is a DATABASE lookup, never an in-memory map.
    UUID sagaId = sagaRepository.findByExternalReference(r.declarationId())
        .orElseThrow(() -> new UnknownCorrelationException(r.declarationId()));

    // Idempotent: the same webhook may be delivered several times.
    if (sagaRepository.hasProcessedExternalEvent(sagaId, r.eventId())) {
        return ResponseEntity.ok().build();
    }
    sagaRepository.recordExternalEvent(sagaId, r.eventId());

    if (r.approved()) {
        orchestrator.completeStepAndAdvance(sagaId, r.toStepResult());
    } else {
        orchestrator.failStepAndCompensate(sagaId, r.rejectionReason());
    }
    return ResponseEntity.ok().build();
}
```

**And a deadline on every waiting step,** or a saga waits forever for a response that will never come:

```java
// The sweeper. This is what would have found Section 59.1's eleven
// bookings stuck for three weeks, within minutes.
@Scheduled(fixedDelay = 30_000)
public void sweep() {
    for (SagaInstance s : repository.findPastDeadline()) {
        switch (s.state()) {
            case RUNNING       -> resolveUnknownStepOutcome(s);  // query, do not retry
            case WAITING       -> timeoutAndCompensate(s);
            case COMPENSATING  -> retryCompensation(s);
        }
    }
    metrics.gauge("saga.past_deadline").set(repository.countPastDeadline());
}
```

**`resolveUnknownStepOutcome` queries rather than retries**, which is Chapter 52's rule: a step that timed out has an unknown outcome, and retrying blindly may duplicate it.

### 59.5.5 Observability

Section 59.1's fifth failure. **A saga's state is business state and needs a business-level view.**

```java
// The metrics that make sagas operable. Service health tells you nothing.
@Scheduled(fixedDelay = 30_000)
public void publishSagaMetrics() {
    for (SagaType type : SagaType.values()) {
        for (SagaState state : SagaState.values()) {
            metrics.gauge("saga.count", "type", type.name(), "state", state.name())
                   .set(repository.count(type, state));
        }
        // THE alert: sagas past their expected duration.
        metrics.gauge("saga.stalled", "type", type.name())
               .set(repository.countStalled(type, type.expectedMax()));

        metrics.gauge("saga.needs_reconciliation", "type", type.name())
               .set(repository.count(type, NEEDS_RECONCILIATION));
    }
}
```

| Metric | Alert when | Catches |
|---|---|---|
| Sagas past deadline | Above zero for minutes | Stuck steps, lost responses, crashed orchestrator |
| `NEEDS_RECONCILIATION` count | Above zero | Failed compensations needing a human |
| Compensation rate | Rising | An upstream dependency degrading |
| Step duration p99 | Above expectation | A slow participant |
| Sagas started vs completed | Diverging | Anything at all |

**And an operator view listing every in-flight saga with its current step, age, and last error** turns "what is happening" from an investigation into a page.

### 59.5.6 Choosing a framework

Hand-rolling durable orchestration is a substantial project, and Section 59.1's failures are all things frameworks solve.

| | Hand-rolled | Temporal / Cadence | Spring State Machine | Camunda / Zeebe |
|---|---|---|---|---|
| Durable state | You build it | **Built in** | Persistence needed | Built in |
| Automatic retries | You build it | **Built in** | Manual | Built in |
| Long waits (days) | You build it | **Native** | Awkward | Native |
| Visibility | You build it | **Built in UI** | Minimal | **Built in UI** |
| Compensation | You build it | Code | Manual | BPMN |
| Learning curve | Low, then high | Moderate | Low | Moderate |

```java
// Temporal: the saga is ordinary code, and the runtime makes it durable.
// A five-day wait is a line. A worker crash resumes exactly here.
@WorkflowInterface
public interface BookingWorkflow {
    @WorkflowMethod BookingResult book(BookingRequest req);
}

public class BookingWorkflowImpl implements BookingWorkflow {

    private final Saga saga = new Saga(new Saga.Options.Builder().build());

    @Override
    public BookingResult book(BookingRequest req) {
        try {
            var capacity = activities.reserveCapacity(req);
            saga.addCompensation(activities::releaseCapacity, capacity);

            var payment = activities.charge(req);
            saga.addCompensation(activities::refund, payment);

            var space = activities.reserveWarehouse(req);
            saga.addCompensation(activities::releaseWarehouse, space);

            activities.generateDocs(req);

            // Irreversible, and deliberately last among the risky steps.
            // This blocks for up to five days. The workflow is persisted;
            // the worker can be redeployed a dozen times meanwhile.
            activities.submitToCustoms(req);

            activities.printLabelAndDispatch(req);
            return BookingResult.success();
        } catch (ActivityFailure e) {
            saga.compensate();      // reverse order, retried by the runtime
            throw e;
        }
    }
}
```

**That code has durable state, automatic retries, day-long waits, and compensation ordering, and none of it is written.** For anything with the shape of Section 59.1, a framework is the correct choice.

## 59.6 Architecture Diagram

```mermaid
graph TB
    S[Start] --> O[Orchestrator<br/>owns the sequence]
    O --> DB[(saga_instances + saga_steps<br/>DURABLE STATE<br/>survives crashes, deploys, days)]

    O --> T1[T1 reserve capacity]
    T1 --> T2[T2 charge]
    T2 --> T3[T3 reserve warehouse]
    T3 --> T4[T4 generate docs]
    T4 --> V{all reversible<br/>steps succeeded?}
    V -->|no| C[COMPENSATE<br/>reverse order<br/>retry forever<br/>alert on failure]
    V -->|yes| T5[T5 submit to customs<br/>5 DAYS, IRREVERSIBLE<br/>-> deliberately AFTER<br/>everything reversible]
    T5 --> T6[T6 label + dispatch]

    W[Webhook, days later<br/>correlated via DATABASE,<br/>never an in-memory map] -.-> O
    SW[Sweeper: finds sagas past<br/>their deadline. This is what<br/>catches everything.] -.-> DB
    NR[NEEDS_RECONCILIATION<br/>a work queue with an OWNER] -.-> C
```

```
  orchestrator  <---> saga_instances table  (DURABLE: survives crash,
       |                                      deploy, and 5-day waits)
       v
  T1 reserve capacity   (reversible)  \
  T2 charge             (reversible)   |  ALL REVERSIBLE STEPS FIRST
  T3 reserve warehouse  (reversible)   |
  T4 generate docs      (reversible)  /
       |
   all succeeded?  --no--> COMPENSATE in reverse order
       |                     retry FOREVER with backoff
       |                     alert on repeated failure
       |                     terminal: FAILED_COMPENSATED
       |                          or  NEEDS_RECONCILIATION (a human)
      yes
       v
  T5 submit to customs  (5 DAYS, IRREVERSIBLE) <- the point of no return,
       |                                          placed LAST among risky steps
  T6 label + dispatch   (irreversible)

  webhook arriving days later -> correlate via DATABASE -> resume
  SWEEPER on step_deadline -> finds stuck sagas in minutes, not weeks
```

## 59.7 Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Orchestrator
    participant DB as Saga store
    participant P as Payment
    participant W as Warehouse
    participant CU as Customs

    C->>O: book international shipment
    O->>DB: INSERT saga, state=RUNNING, step=1, deadline=+2m
    O->>P: charge (key=saga-X-step-2)
    P-->>O: charged
    O->>DB: step 2 SUCCEEDED, advance

    O->>W: reserve warehouse (key=saga-X-step-3)
    W--xO: TIMEOUT, outcome unknown
    O->>DB: step 3 PENDING, past deadline
    Note over O,DB: sweeper: QUERY the outcome, do not retry blindly
    O->>W: get status of key saga-X-step-3
    W-->>O: not found -> genuinely failed
    O->>DB: step 3 FAILED, state=COMPENSATING

    O->>P: refund (key=saga-X-step-2-comp)
    P--xO: refund service down
    O->>DB: compensation failed, schedule retry, ALERT
    Note over O,DB: does NOT abandon. Section 59.1's 340 charges<br/>happened because this gave up.
    O->>P: refund (retry, same key)
    P-->>O: refunded (idempotent: one refund, not two)
    O->>DB: state=FAILED_COMPENSATED
    O-->>C: booking failed, nothing charged
```

1. **Saga state is written before and after every step,** so a crash anywhere is recoverable.
2. **Idempotency keys are derived from the saga and step,** stable across retries.
3. **A timeout means unknown, so the sweeper queries rather than retrying.**
4. **A failed compensation is retried indefinitely with alerting,** never abandoned.
5. **The compensation's idempotency key prevents a double refund** on retry.

## 59.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Saga state store | Durable progress | In-memory, so crashes lose sagas | A table, written every step |
| Step record | What has actually been done | Absent, so recovery cannot know what to compensate | Per-step status rows |
| Idempotency key | Safe retries | Generated per attempt | Derived from saga plus step |
| Step deadline | Bounds every step | Absent, so a saga waits forever | Deadline per step, plus a sweeper |
| Sweeper | Finds stuck sagas | Absent, so limbo goes unnoticed for weeks | Scheduled, alerting on the count |
| Unknown-outcome resolution | Handles timeouts | Blind retry, so duplicates | Query the participant's status |
| Compensation | Undoes completed steps | Abandoned on failure | Retry forever with backoff and alerting |
| Compensation ordering | Reverse of execution | Forward order, corrupting state | Only successful steps, in reverse |
| Irreversible step placement | Limits what must be undone | In the middle, so undo is impossible | Order them last; or make them provisional |
| External correlation | Resumes on late responses | In-memory map, lost on deploy | Database lookup by external reference |
| `NEEDS_RECONCILIATION` | Permanent failures | Absent, so bad state is silent | A queue with an owner and an alert |
| Saga metrics | Operability | Only service health | Per-state counts, stalled count |

## 59.9 Production Example

**Uber's Cadence and its successor Temporal** exist because Uber had Section 59.1's problem at scale: business processes spanning days and many services, needing durable state and automatic recovery. The design insight is that a workflow should be written as ordinary sequential code while the runtime makes every step durable, so a five-day wait is a line rather than a subsystem.

**Airbnb's booking flow** is a saga of this shape, with reversible steps and a point of no return, and their published material emphasises the same conclusion: the intermediate states must be modelled explicitly, because they are visible to guests and hosts and to support staff.

**Amazon's order pipeline** is the canonical large-scale example, with authorisation, inventory allocation, fulfilment, and shipment as separate steps, compensations for the reversible ones, and dispatch deliberately placed last.

**Camunda and Zeebe** approach the same problem from BPMN, and their value is Section 59.5.5's visibility: a graphical view of every in-flight process instance and where each one is stuck, which is exactly what Section 59.1 lacked.

**And the recurring lesson across all of them** is that the hard part is never the happy path. It is compensation reliability, unknown outcomes, long waits, and the operational view, and all four are things a framework provides and a hand-rolled sequence of calls does not.

## 59.10 Advantages

- **Availability is preserved,** since no participant blocks waiting on another (Chapter 52).
- **Long-running processes are expressible,** spanning days or weeks.
- **Each step commits locally,** with full ACID inside its own service.
- **Failure handling is explicit** rather than emergent, so behaviour is designed.
- **Orchestration puts the flow in one readable place,** changeable in one deployment.
- **The saga's state is queryable,** giving genuine operational visibility.
- **Frameworks solve the hard parts,** including durability, retries, and waits.

## 59.11 Limitations

- **No isolation.** Intermediate states are visible to other operations and to users.
- **Compensation is not rollback,** and some steps cannot be compensated at all.
- **A failed compensation has no further recourse** and needs a human.
- **Every step and compensation must be idempotent,** which is real work.
- **Unknown outcomes are permanent,** requiring query-and-resolve rather than retry.
- **Complexity grows with step count,** since each needs a compensation and a deadline.
- **Operational tooling is required,** not optional.
- **Debugging spans services and time,** sometimes days.

## 59.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Saga over 2PC | Availability, no distributed locks | Visible intermediate states; compensations | Blocking and coupled availability |
| Orchestration | Readable flow; explicit compensation order | The orchestrator knows every participant | Emergent flows, untraceable |
| Durable saga state | Survives crashes, deploys, long waits | A table and its maintenance | Sagas lost on restart |
| Retry compensation forever | No permanent inconsistency | Some sagas stay open a long time | Section 59.1's 340 uncompensated charges |
| Irreversible steps last | Undo is almost never needed | Sometimes constrains the natural order | Situations with no valid recovery |
| Provisional then confirm | Irreversible steps become reversible | Two calls; the participant must support it | An irreversible step mid-flow |
| A framework | Durability, retries, waits, UI, free | A dependency and a learning curve | Rebuilding all of it, worse |
| Explicit reconciliation state | Failures get an owner | A queue someone must work | Silent permanent inconsistency |

The trade at the centre: **you accept visible intermediate states and the obligation to write compensations, in exchange for a process that keeps working when its participants do not.** For a multi-day, multi-service business process there is no realistic alternative.

## 59.13 Common Mistakes

- **Treating a saga as a sequence of calls** rather than a durable state machine.
- **In-memory saga state,** lost on crash or deploy.
- **Abandoning a failed compensation,** which leaves permanent inconsistency.
- **Non-idempotent compensations,** producing double refunds.
- **Compensating steps that never succeeded,** creating phantom effects.
- **Irreversible steps in the middle,** leaving nothing to compensate with.
- **In-memory correlation for asynchronous responses.**
- **No deadline per step,** so a saga waits indefinitely.
- **Retrying blindly on timeout** instead of querying the outcome.
- **Idempotency keys generated per attempt.**
- **No sweeper,** so stuck sagas are found by customers.
- **No operational view,** so the state of in-flight work is unknown.
- **Choreography for a complex flow,** spreading the logic everywhere.
- **Hand-rolling durable orchestration** when a framework exists.

## 59.14 Interview Questions

1. What is a saga and why is it not a transaction?
2. Why is a saga a state machine rather than a function?
3. What must be true of a compensation, and what happens if one fails?
4. Why must irreversible steps come last, and what if they cannot?
5. How do you handle a step that takes five days?
6. A step times out. What do you do and why not retry?
7. Why must idempotency keys be derived rather than generated?
8. How do you find a saga that has been stuck for three weeks?
9. Compare orchestration and choreography for a saga specifically.
10. What is `NEEDS_RECONCILIATION` and why does it need an owner?
11. When would you use Temporal rather than writing this yourself?

## 59.15 Production Best Practices

- **Persist saga state in a database, updated before and after every step.**
- **Record each step's outcome individually,** so recovery knows exactly what to compensate.
- **Derive idempotency keys from saga and step,** never generate per attempt.
- **Set a deadline on every step** and run a sweeper that finds anything past it.
- **On timeout, query the participant for the outcome.** Never retry blindly.
- **Retry compensations indefinitely with backoff, and alert** after a few failures.
- **Compensate only steps that succeeded, in reverse order.**
- **Order irreversible steps last;** where impossible, make them provisional and confirm at the end.
- **Correlate asynchronous responses via the database,** never in memory.
- **Model `NEEDS_RECONCILIATION` explicitly** with an owner and a work queue.
- **Publish per-state saga counts and a stalled gauge,** and alert on both.
- **Build an operator view** of in-flight sagas with step, age, and last error.
- **Use Temporal or an equivalent** for anything long-running or complex.
- **Test compensation paths explicitly,** including compensation failure and resumption.

## 59.16 Summary

A saga is a sequence of local transactions, each with a compensating action, coordinated so a failure at any point leaves the system in a defined state. It is the answer to Chapter 52's problem when two-phase commit is unacceptable, which across services it almost always is.

**The mistake that produces every failure in Section 59.1 is treating a saga as a sequence of calls.** A sequence of calls lives on a stack that disappears when the process dies, holds correlation in memory that a deploy destroys, and treats compensation as cleanup rather than as a first-class operation. **A saga is a durable state machine**, and its state belongs in a database, updated before and after every step, with each step's outcome recorded individually so recovery knows exactly what has been done and what must be undone.

**Compensations need every property the forward steps need, plus one more: they must never be abandoned.** A forward step that fails triggers compensation. A compensation that fails has no further recourse, so the only correct behaviour is to retry indefinitely with backoff while alerting a human, and to have an explicit terminal state, a reconciliation queue with an owner, for the cases that cannot be resolved automatically. Section 59.1's 340 customers charged for bookings that do not exist is what happens when a compensation is allowed to give up.

**Irreversible steps are the case the pattern does not cover, and ordering solves most of it.** Put every reversible step first, so by the time the point of no return is reached, everything that could have failed already has not. Where that is impossible, split the action into a reversible reservation and an irreversible confirmation placed at the end, and where even that is impossible, accept that compensation becomes a semantic correction, a recall request plus a refund plus a case for someone to work, rather than an undo.

Two operational pieces make the difference between a saga you can run and one you discover is broken three weeks later. **A deadline on every step plus a sweeper** finds stuck sagas in minutes, and it is the only mechanism that catches lost responses, crashed orchestrators, and participants that never reply. And **per-state saga counts with a stalled gauge** turn "what is happening" into a dashboard, because service health tells you nothing about whether business processes are completing.

Finally: **use a framework.** Temporal, Cadence, or Camunda solve durable state, automatic retries, multi-day waits, compensation ordering, and the operator UI, which are precisely the five things Section 59.1 got wrong. Writing a saga as ordinary sequential code while a runtime makes every step durable is a genuinely better model than orchestrating it by hand, and for any process spanning days and several services it is the right default rather than an optimisation.

## 59.17 Quick Revision Notes

- **Saga = local transactions + compensations.** Not a transaction: intermediate states are visible.
- **A saga is a DURABLE STATE MACHINE, not a sequence of calls.** State in a database, written every step.
- **Record each step's outcome individually,** so recovery knows what to compensate.
- **Idempotency keys DERIVED from saga+step,** never generated per attempt.
- **Compensations must be idempotent, must only apply to SUCCEEDED steps, run in REVERSE order, and must NEVER be abandoned.** Retry forever, alert, and have a `NEEDS_RECONCILIATION` terminal state with an owner.
- **ORDER IRREVERSIBLE STEPS LAST.** Or make them provisional then confirm.
- **Deadline on every step + a SWEEPER.** This is what catches everything.
- **Timeout means UNKNOWN. Query the outcome; do not retry blindly.**
- **Long waits and async responses: correlate via the DATABASE,** never in memory.
- **Orchestrate anything with branches, compensations, or waits.** Choreography for two-step reactions only.
- **Metrics: per-state counts, stalled gauge, reconciliation queue depth, compensation rate.**
- **Use Temporal or equivalent.** It solves durability, retries, day-long waits, and the UI.

## 59.18 Mini Quiz

1. Why is a saga a state machine rather than a function call sequence?
2. What happens if a compensation fails, and what must the system do?
3. Why must irreversible steps come last?
4. A step times out. Why is retrying wrong?
5. How does a saga survive a five-day wait across several deploys?
6. Why must idempotency keys be derived from the saga and step?
7. What finds a saga that has been stuck for three weeks?

**Answers**

1. Because a function call sequence keeps its progress on a stack that vanishes the moment the process dies, and a saga must survive process death, deployments, and waits measured in days. Everything the saga knows, which step it is on, what has already succeeded, what would need compensating, what external reference it is waiting for, must be in durable storage, written before and after each step. Modelling it as a state machine also makes the failure paths explicit rather than emergent: each state has defined transitions, a deadline, and a recovery action, so a crash at any point leaves a record that a sweeper can resolve rather than an orphaned in-flight operation nobody can see.

2. There is no compensation for a failed compensation, so the system is left inconsistent with no automatic path back. The only correct behaviour is to never treat it as terminal: record the failure, schedule a retry with backoff, and keep retrying indefinitely, because the underlying cause is usually a temporarily unavailable dependency that will recover. After a few failures it must alert, because a compensation failing repeatedly needs human attention and will not resolve itself. For the cases that genuinely cannot be resolved automatically there must be an explicit terminal state representing "a human must fix this", surfaced as a work queue with an owner rather than logged and forgotten, which is exactly what Section 59.1's implementation lacked.

3. Because a saga's only recovery mechanism is compensating the steps that already succeeded, and an irreversible step cannot be compensated. If it sits in the middle, a failure at any later step leaves the system permanently inconsistent, since the irreversible action has taken effect in the world and there is nothing to run in reverse. Placing every reversible step first means that by the time the irreversible one executes, everything that could fail and require undoing has already succeeded, so the probability of needing to compensate it is minimised and it becomes a clean point of no return. Where ordering cannot be changed, the usual technique is to split it into a reversible reservation performed early and an irreversible confirmation performed last.

4. Because a timeout means the outcome is unknown rather than failed. The request may have arrived, been processed successfully, and had its response lost, in which case retrying performs the action a second time, which for a payment means charging twice. The correct response is to query the participant for the status of that specific idempotency key and act on the answer: if it succeeded, record success and advance; if it genuinely did not happen, retry or fail. This requires that the step was recorded as pending before the call was made, so that after a crash the system knows an attempt may exist and has the key to ask about, which is why state is persisted before as well as after each step.

5. By persisting that it is waiting, what it is waiting for, and how to recognise the answer, then resuming from that record when the response eventually arrives. The step is recorded as waiting with an external reference such as a customs declaration identifier and a deadline. When the webhook arrives days later, quite possibly into a different process after many deploys, the handler looks up the saga by that external reference in the database, checks whether it has already processed that particular external event identifier for idempotency, and then advances or compensates. Nothing is held in memory, no thread or connection is retained, and the deadline ensures that a response which never arrives is eventually caught by the sweeper rather than waiting forever.

6. Because the entire purpose of an idempotency key is that repeated attempts at the same logical operation carry the same key, so the participant can recognise a duplicate and return the original result instead of performing the action again. A key generated at the moment of the call produces a different value on every retry, so the participant sees each attempt as a distinct operation and performs it, which is exactly the duplicate the mechanism was supposed to prevent. Deriving it deterministically from the saga identifier and the step number gives a value that is stable across every retry of that step, including retries occurring after a crash in a completely different process, which is the property that makes recovery safe.

7. A deadline stored on each step combined with a scheduled sweeper that queries for sagas whose deadline has passed. Every step is given a maximum expected duration when it starts, and the sweeper runs frequently, finds anything overdue, and takes the appropriate action for its state: resolve an unknown outcome by querying, time out and compensate a wait that will never complete, or retry a stalled compensation. Publishing the count of overdue sagas as a gauge and alerting on it means a stuck saga is visible within minutes. Without both the deadline and the sweeper, nothing in the system is actively looking for work that has silently stopped progressing, which is how eleven bookings sat in limbo for three weeks.

## 59.19 Hands-on Exercise

**Part 1: lose a saga.** Implement a four-step saga with in-memory state. Kill the process mid-flow and confirm it is unrecoverable. Move state to a database and confirm resumption.

**Part 2: fail a compensation.** Make the refund step fail permanently. Confirm the naive implementation abandons it. Add indefinite retry with backoff and alerting, and confirm it recovers when the dependency returns.

**Part 3: double-refund.** Retry a compensation with a per-attempt idempotency key and count the refunds. Switch to a derived key and confirm exactly one.

**Part 4: compensate a step that never ran.** Trigger compensation before a step succeeds and observe the phantom effect. Restrict compensation to succeeded steps and confirm it stops.

**Part 5: wait five days.** Implement a step that completes via webhook. Deploy the service several times during the wait and confirm the saga still resumes correctly.

**Part 6: get stuck.** Disable the webhook so a saga waits forever. Confirm nothing notices. Add per-step deadlines and a sweeper, and measure detection time.

**Part 7: resolve an unknown.** Make a step time out after actually succeeding. Retry blindly and count duplicates. Then implement query-the-outcome and confirm correctness.

**Part 8: use a framework.** Reimplement the same saga in Temporal. Compare the code volume, and count how many of the previous seven problems you had to solve yourself.

## 59.20 Further Reading

- *Sagas*, Garcia-Molina and Salem, 1987. The original paper, and short.
- Caitie McCaffrey's *Applied Distributed Research in Apache Cassandra* talk and her writing on distributed sagas, particularly on compensation guarantees.
- Chris Richardson's microservices.io pages on saga orchestration and choreography.
- Temporal's documentation and its saga sample, for durable execution as a model.
- Camunda's material on BPMN compensation, for the visual approach to the same problem.
- Chapter 52 of this book for the distributed transaction context, Chapter 20 for idempotency, Chapter 56 for flow observability, Chapter 61 for retry and backoff, and Chapter 121 for payment flows where compensation reliability is not optional.

---

**Next chapter: Chapter 60, Circuit Breaker.** Moving from coordinating success to containing failure: why retrying a dependency that is already failing makes things worse, how a breaker converts a slow failure into a fast one, and the specific settings that decide whether it helps or causes the outage it was meant to prevent.
