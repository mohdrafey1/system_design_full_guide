# Chapter 85: Repository and Dependency Injection

## 85.1 Problem Statement

The tracking platform's shipment service stores the current status of each shipment in a `status` column on the `shipments` table. Compliance asks for a full history: every status change, when, and from which source. The plan is a `shipment_status_events` table, with the current status derived from the latest event.

**The estimate is three days. It takes four sprints, and it ends with 18,000 apology emails.**

**SQL touching `status` lived in 37 places across 12 classes.** Controllers, services, three Kafka consumers, a scheduled job, and an admin export each queried the table directly through `JdbcTemplate` or `EntityManager`, with the SQL written inline. Finding them took a week of grep. Two were missed. One was the nightly "overdue shipments" job, which kept reading the old column after it stopped being updated, **flagged 18,000 delivered shipments as overdue, and emailed every one of their customers an apology.**

**Nobody caught it because the tests were not being run.** Every service class talked to PostgreSQL directly, so every test needed a database. The suite took 41 minutes and failed intermittently on container start-up, so engineers stopped running it locally and merged on a green-enough CI.

**The service constructed its own collaborators.** `TrackingCodeService` called `new RedisClient(System.getenv("REDIS_URL"))` in its constructor, and `ShipmentEventPublisher` fetched its Kafka producer from a static `ServiceLocator`. Replacing either in a test meant mutating global state, and tests that forgot to restore it leaked into each other, which was half the flakiness.

**And a new report endpoint called `findAll()`.** The Spring Data interface extended `JpaRepository`, which offers `findAll()` to anyone who asks. The endpoint loaded every shipment for a large customer, **1.8 million rows**, and filtered them in Java. Three pods ran out of heap and crash-looped for 25 minutes.

**Four failures, two missing ideas.** Nothing owned the question "how are shipments stored", so storage details were everywhere and could not be changed in one place. And nothing owned the question "who builds this object and what does it get", so every class decided for itself and none could be tested alone. The first idea is the **Repository**. The second is **Dependency Injection**.

## 85.2 Why This Problem Exists

**Data access is the easiest thing to write inline.** A query is one line, the `JdbcTemplate` is right there, and putting the SQL next to the logic that uses it feels direct. Every individual case is reasonable. The sum is a schema that cannot change.

**The schema is the most change-resistant thing in the system,** so anything coupled to it inherits that resistance. Code that knows column names cannot outlive a column rename without being found and edited.

**Construction is invisible coupling.** `new RedisClient(...)` inside a class does not appear in its constructor signature, so callers and tests cannot see or replace it. The dependency exists, but only the class knows.

**Frameworks offer more than you should expose.** Spring Data's `JpaRepository` comes with `findAll`, `deleteAll`, and a dozen other methods, so the convenient choice gives every caller power over the whole table.

**And slow tests degrade silently.** Nobody decides to stop running tests; the suite gets slower until people stop, and from then on the design is unverified.

## 85.3 Real World Analogy

**A library's circulation desk** is a repository. You ask for a book by title or author, and you get the book. You do not walk into the stacks, you do not know the shelving scheme, and when the library moves its reserve collection to an off-site warehouse, your request at the desk does not change. **The desk speaks your language (titles, authors) and hides the library's (shelf marks, warehouse locations).** And the desk will not hand you every book in the building at once, however politely you ask.

**A film set** is dependency injection. The actor does not bring their own costume, props, or co-stars. The production provides them, and the same actor can play the same scene against a stand-in during rehearsal and the lead during the take. **The actor declares what the scene needs; someone else decides who fills each part.** An actor who insisted on bringing their own co-star could never rehearse without them.

## 85.4 Simple Explanation

**A repository is an interface that makes stored objects look like an in-memory collection of domain objects**, with methods named in the language of the domain:

```
NOT                                          BUT
jdbc.query("SELECT ... WHERE status=...")    shipments.findOverdue(asOf, limit)
entityManager.find(ShipmentEntity, id)       shipments.findByTrackingCode(code)
repository.findAll()                         (does not exist)
```

The business logic says what it wants. One class, the implementation, knows how it is stored. When storage changes, one class changes.

**Dependency injection means an object receives its collaborators instead of creating or finding them:**

```
NOT                                          BUT
this.redis = new RedisClient(url)            ShipmentService(TrackingCodes codes,
this.kafka = ServiceLocator.get(Kafka)                       ShipmentRepository shipments,
                                                             ShipmentEvents events)
```

Someone else, a container like Spring or a plain `main` method, builds the object graph. Production gets PostgreSQL, Redis, and Kafka. A unit test gets an in-memory repository and a recording event publisher, in microseconds.

**The two ideas fit together.** The repository creates a seam between the domain and the database; dependency injection is how something is plugged into that seam. Without DI, a repository interface is still hard-wired to one implementation. Without the repository, DI has nothing worth swapping.

## 85.5 Technical Deep Dive

### 85.5.1 What a repository is, and what it is not

Martin Fowler's *Patterns of Enterprise Application Architecture* defines a repository as mediating between the domain and data mapping layers **using a collection-like interface for accessing domain objects**. Eric Evans's *Domain-Driven Design* adds the rule that matters most in practice: **one repository per aggregate root**, the object that guards a cluster of related objects and their invariants.

For the tracking platform, `Shipment` is an aggregate root. Its parcels and status events belong to it and are never loaded or saved on their own, so there is a `ShipmentRepository` but no `ParcelRepository`.

**Repository versus DAO**, because the terms are often confused:

| | Data Access Object | Repository |
|---|---|---|
| Shaped like | The table | The domain |
| Unit | A row, often one DAO per table | An aggregate, one per root |
| Method names | `selectByStatusAndUpdatedBefore` | `findOverdue` |
| Returns | Rows or table-shaped objects | Domain objects |
| Where the interface lives | Persistence layer | **Domain layer** |
| Change when the schema changes | Interface and callers | **Implementation only** |

**The last row is the whole point.** Section 85.1's migration was four sprints because 37 call sites were shaped like the table. Had they been calling a repository shaped like the domain, the change would have touched one implementation class.

### 85.5.2 Designing the interface

The interface lives in the domain package, uses only domain types, and offers only what the domain needs:

```java
package com.tracking.shipment.domain;

/** Shipments as the domain sees them. How they are stored is not this interface's business. */
public interface ShipmentRepository {

    Optional<Shipment> findById(ShipmentId id);

    Optional<Shipment> findByTrackingCode(TrackingCode code);

    /** Newest first, bounded, resumable. There is no unbounded variant. */
    CursorPage<ShipmentSummary> findForCustomer(CustomerId customer, PageCursor cursor, int limit);

    /** Shipments past their promised delivery date and not yet delivered. */
    List<ShipmentId> findOverdue(Instant asOf, int limit);

    void save(Shipment shipment);
}

public record PageCursor(Instant createdBefore, UUID idBefore) {
    // Not Instant.MAX: it is outside PostgreSQL's timestamp range and fails at bind time.
    private static final Instant FAR_FUTURE = Instant.parse("9999-12-31T23:59:59Z");
    public static PageCursor first() { return new PageCursor(FAR_FUTURE, null); }
}

public record CursorPage<T>(List<T> items, Optional<PageCursor> next) { }
```

**Five rules shaped this interface,** and each one maps to a failure in Section 85.1:

1. **Names come from the domain.** `findOverdue` says what the business wants. Whether "overdue" means comparing a column, joining an events table, or calling a search index is the implementation's concern. This is what made the migration a one-class change.
2. **No unbounded reads.** There is no `findAll` and every list method takes a limit. The 1.8 million row report is not prevented by code review; it cannot be written.
3. **Domain types only.** `ShipmentId` and `TrackingCode` rather than `UUID` and `String`, and no `Specification`, `EntityManager`, `ResultSet`, or `Pageable` in any signature. A caller cannot become coupled to JPA through this interface.
4. **Return what the caller needs.** `findForCustomer` returns `ShipmentSummary`, a small read record, rather than full aggregates with parcels and history. Loading aggregates to render a list is the N+1 trap from Chapters 57 and 84.
5. **`Optional` for single lookups.** Absence is an expected outcome, not an exception, which is Chapter 3's typed-results rule.

**One repository is not one query per screen.** If the interface grows a method for every report, it becomes a DAO with domain names. Reporting queries that span aggregates or need flat projections belong in a separate read side, which is Chapter 57's CQRS at its cheapest level.

### 85.5.3 Implementing it with Spring Data, without leaking Spring Data

Spring Data is an excellent implementation tool and a poor public interface. The pattern is to use it **behind** the domain repository, which is Chapter 84's Adapter applied to persistence:

```java
package com.tracking.shipment.persistence;

/** Spring Data interface: package-private, exposes only the methods we choose. */
interface ShipmentJpaRepository extends Repository<ShipmentEntity, UUID> {

    Optional<ShipmentEntity> findById(UUID id);

    Optional<ShipmentEntity> findByTrackingCode(String trackingCode);

    ShipmentEntity save(ShipmentEntity entity);

    @Query("""
        select new com.tracking.shipment.persistence.ShipmentSummaryRow(
                   s.id, s.trackingCode, s.currentStatus, s.createdAt)
        from ShipmentEntity s
        where s.customerId = :customerId
          and (s.createdAt < :createdBefore
               or (s.createdAt = :createdBefore and s.id < :idBefore))
        order by s.createdAt desc, s.id desc
        """)
    List<ShipmentSummaryRow> findPageForCustomer(@Param("customerId") UUID customerId,
                                                 @Param("createdBefore") Instant createdBefore,
                                                 @Param("idBefore") UUID idBefore,
                                                 Pageable pageable);

    @Query(value = """
        select s.id
        from shipments s
        join lateral (
            select e.status
            from shipment_status_events e
            where e.shipment_id = s.id
            order by e.occurred_at desc
            limit 1
        ) latest on true
        where s.promised_by < :asOf
          and latest.status <> 'DELIVERED'
        order by s.promised_by
        limit :limit
        """, nativeQuery = true)
    List<UUID> findOverdueIds(@Param("asOf") Instant asOf, @Param("limit") int limit);
}
```

**Extending `Repository` rather than `JpaRepository` is the decision that removes `findAll`.** Spring Data generates implementations only for the methods you declare, so the table's full power never reaches the rest of the codebase.

The domain repository implementation adapts between the two:

```java
@Component
class JpaShipmentRepository implements ShipmentRepository {

    private final ShipmentJpaRepository jpa;
    private final ShipmentMapper mapper;

    JpaShipmentRepository(ShipmentJpaRepository jpa, ShipmentMapper mapper) {
        this.jpa = jpa;
        this.mapper = mapper;
    }

    @Override
    public Optional<Shipment> findById(ShipmentId id) {
        return jpa.findById(id.value()).map(mapper::toDomain);
    }

    @Override
    public Optional<Shipment> findByTrackingCode(TrackingCode code) {
        return jpa.findByTrackingCode(code.value()).map(mapper::toDomain);
    }

    @Override
    public CursorPage<ShipmentSummary> findForCustomer(CustomerId customer,
                                                       PageCursor cursor, int limit) {
        int bounded = Math.min(limit, 200);                    // hard ceiling, whatever callers ask
        UUID idBefore = cursor.idBefore() != null ? cursor.idBefore() : MAX_UUID;
        List<ShipmentSummaryRow> rows = jpa.findPageForCustomer(
            customer.value(), cursor.createdBefore(), idBefore, PageRequest.of(0, bounded + 1));

        boolean hasMore = rows.size() > bounded;
        List<ShipmentSummaryRow> page = hasMore ? rows.subList(0, bounded) : rows;
        Optional<PageCursor> next = hasMore
            ? Optional.of(new PageCursor(page.get(page.size() - 1).createdAt(),
                                         page.get(page.size() - 1).id()))
            : Optional.empty();
        return new CursorPage<>(page.stream().map(mapper::toSummary).toList(), next);
    }

    @Override
    public List<ShipmentId> findOverdue(Instant asOf, int limit) {
        return jpa.findOverdueIds(asOf, Math.min(limit, 5_000)).stream()
            .map(ShipmentId::new)
            .toList();
    }

    @Override
    public void save(Shipment shipment) {
        jpa.save(mapper.toEntity(shipment));
    }

    private static final UUID MAX_UUID = new UUID(-1L, -1L);
}
```

**Keyset pagination is the default for lists,** because offset pagination reads and discards every skipped row, so page 500 costs five hundred pages of work. Chapter 40 covers why the `(created_at, id)` index makes each page a cheap range scan regardless of depth. Fetching `limit + 1` rows is the cheap way to know whether a next page exists without a `count(*)`.

**The status migration, revisited.** With this structure the change from a `status` column to `shipment_status_events` touches `JpaShipmentRepository`, its queries, `ShipmentEntity`, and the mapper. Business logic, controllers, consumers, and the overdue job call `findOverdue` and do not change, so nothing can be missed by grep. **Section 85.1's four sprints become a few days, and the 18,000 emails do not happen.**

**Separate persistence model or annotated domain model?** The code above keeps `ShipmentEntity` (JPA annotations, table-shaped) apart from `Shipment` (domain behaviour, invariants), joined by a mapper. Many teams instead annotate the domain class directly. Both are defensible:

| | Separate entity and mapper | Annotated domain class |
|---|---|---|
| Code | More: two classes and mapping | Less |
| Domain purity | Full: no JPA rules on domain design | JPA needs a no-arg constructor, mutable fields, proxyable classes |
| Lazy loading surprises | Contained in the adapter | Can leak into domain logic |
| When it wins | Rich domain, complex mapping, a storage change likely | CRUD-heavy, simple aggregates |

Start with the annotated class for simple aggregates and split when JPA's constraints start bending the domain design. The repository interface does not change either way, which is why it is the part to get right first.

### 85.5.4 Transactions belong to the use case, not the repository

A repository saves and loads. **It does not decide where a transaction begins and ends**, because one business operation often touches several aggregates or writes an outbox row alongside an aggregate:

```java
@Service
public class RecordScanService {

    private final ShipmentRepository shipments;
    private final OutboxRepository outbox;
    private final Clock clock;

    public RecordScanService(ShipmentRepository shipments, OutboxRepository outbox, Clock clock) {
        this.shipments = shipments;
        this.outbox = outbox;
        this.clock = clock;
    }

    @Transactional
    public void recordScan(TrackingCode code, ScanEvent scan) {
        Shipment shipment = shipments.findByTrackingCode(code)
            .orElseThrow(() -> new UnknownShipmentException(code));

        shipment.applyScan(scan, clock.instant());   // domain rule: valid transitions only
        shipments.save(shipment);
        outbox.append(ShipmentStatusChanged.from(shipment));   // same transaction (Chapter 56)
    }
}
```

The shipment and the outbox row commit together or not at all, which is Chapter 16's atomicity and Chapter 56's transactional outbox. Had each repository opened its own transaction, a crash between the two calls would produce a status change that no downstream service ever hears about.

**JPA's persistence context is itself a unit of work,** Fowler's name for an object that tracks changes and writes them at commit. A managed entity modified inside a transaction is flushed even if nobody calls `save`. That is convenient and surprising: code that changes an entity "just to compute something" writes the change. Mapping to a separate domain object, as in Section 85.5.3, removes the surprise because domain objects are not managed.

### 85.5.5 Dependency injection: who builds the object graph

**Inversion of control** is the general idea: an object does not control the creation of the things it depends on. **Dependency injection** is the specific form where those things are passed in. Compare:

```java
// BEFORE: the class builds and finds its own collaborators.
public class TrackingCodeService {
    private final RedisClient redis = new RedisClient(System.getenv("REDIS_URL"));
    private final KafkaProducer<String, byte[]> kafka = ServiceLocator.get(KafkaProducer.class);

    public TrackingCode issue(ShipmentId id) { /* ... */ }
}

// AFTER: the class declares what it needs, and receives it.
public class TrackingCodeService {
    private final TrackingCodeSequence sequence;    // an interface; Redis behind it in production
    private final ShipmentEvents events;            // an interface; Kafka behind it in production

    public TrackingCodeService(TrackingCodeSequence sequence, ShipmentEvents events) {
        this.sequence = Objects.requireNonNull(sequence);
        this.events = Objects.requireNonNull(events);
    }

    public TrackingCode issue(ShipmentId id) { /* ... */ }
}
```

**The "after" version has three properties the "before" lacks.** Its dependencies are visible in its signature. It cannot exist in a half-built state, because the constructor demands everything. And it can be built in a test with fakes, with no environment variables and no global state.

**The composition root.** Somebody must still call `new`. DI moves every construction into one place at the edge of the application, the composition root, where the whole graph is assembled. Without a framework it is plain Java:

```java
public final class ShipmentServiceApplication {
    public static void main(String[] args) {
        Config config = Config.fromEnvironment();

        DataSource dataSource = Pools.postgres(config.databaseUrl());
        RedisClient redis = RedisClient.create(config.redisUrl());
        KafkaProducer<String, byte[]> producer = Kafka.producer(config.kafka());

        ShipmentRepository shipments = new JdbcShipmentRepository(dataSource);
        TrackingCodeSequence sequence = new RedisTrackingCodeSequence(redis);
        ShipmentEvents events = new KafkaShipmentEvents(producer);

        TrackingCodeService codes = new TrackingCodeService(sequence, events);
        // ... remaining services, then start the HTTP server with them
    }
}
```

**This is all a DI container does,** at larger scale and with lifecycle management. Seeing it written by hand is the best way to understand what Spring is doing for you, and for a small service or a library it is often the clearer choice.

**Three forms of injection, and one default:**

| Form | How | Use |
|---|---|---|
| **Constructor** | Parameters, assigned to `final` fields | **Always, for required dependencies** |
| Setter | `setX(...)` after construction | Genuinely optional dependencies with a sensible default |
| Field | `@Autowired` on a private field | Avoid: hidden dependencies, no `final`, needs reflection to test |

Spring's own documentation recommends constructor injection for mandatory dependencies, and since Spring 4.3 a class with a single constructor needs no `@Autowired` at all. **A constructor with ten parameters is not a DI problem;** it is the class telling you it has ten reasons to change, which is Chapter 81's single responsibility principle surfacing through the signature.

### 85.5.6 The Spring container, the parts that matter

**Beans are discovered or declared.** Component scanning registers classes annotated `@Component`, `@Service`, or `@Repository`. `@Bean` methods in `@Configuration` classes declare beans you cannot annotate, such as third-party clients, or that need construction logic, such as Chapter 84's decorator stack.

**Choosing between implementations:**

```java
// Two implementations of one interface. Which one does a consumer get?
@Component @Primary
class JpaShipmentRepository implements ShipmentRepository { ... }   // the default

@Component @Qualifier("readReplica")
class ReplicaShipmentRepository implements ShipmentRepository { ... }

@Service
class ShipmentQueryService {
    ShipmentQueryService(@Qualifier("readReplica") ShipmentRepository shipments) { ... }
}

// Or decided by configuration rather than code:
@Bean
@ConditionalOnProperty(name = "tracking.codes.backend", havingValue = "postgres")
TrackingCodeSequence postgresSequence(DataSource ds) { return new PostgresTrackingCodeSequence(ds); }

@Bean
@ConditionalOnProperty(name = "tracking.codes.backend", havingValue = "redis", matchIfMissing = true)
TrackingCodeSequence redisSequence(RedisClient redis) { return new RedisTrackingCodeSequence(redis); }
```

**Scopes decide how many instances exist:**

| Scope | Instances | Use | Trap |
|---|---|---|---|
| `singleton` (default) | One per container | Stateless services, repositories, clients | Mutable fields are shared across all threads (Chapter 3) |
| `prototype` | New on every injection | Stateful helpers | Injected into a singleton, it is created **once** |
| `request` | One per HTTP request | Request-scoped context | Injecting into a singleton needs a scoped **proxy** |

**The prototype trap and its fix are Chapter 84's proxy pattern.** A singleton built once receives one instance of whatever it is injected with, so a prototype or request-scoped bean injected into it is frozen. Spring's solution is to inject a proxy (`@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)`) or an `ObjectProvider<T>` that resolves the right instance on each call.

**Circular dependencies are a design error, and Spring Boot says so.** Since Spring Boot 2.6, circular references between beans are prohibited by default and fail at start-up. That is the right behaviour: `A` needing `B` needing `A` means the responsibilities are tangled, exactly like Chapter 3's `SmsSender` needing `EmailSender`. The fix is to extract the shared part into a third bean or to replace a call with an event, not to set `spring.main.allow-circular-references=true`.

**Fail at start-up, not at request time.** Constructor injection means a missing bean stops the application from booting, in CI, rather than throwing `NullPointerException` on the first request that touches a field-injected dependency.

### 85.5.7 Anti-patterns that look like DI

**Service locator.** `ServiceLocator.get(KafkaProducer.class)` or `applicationContext.getBean(...)` in business code. The dependency is real but invisible in the signature, so tests must configure a global registry and callers cannot see what the class needs. Mark Seemann's *Dependency Injection Principles, Practices, and Patterns* treats it as the canonical anti-pattern for exactly this reason.

**`new` for anything with a side effect.** Constructing value objects and records with `new` is fine. Constructing anything that talks to a network, disk, clock, or random number generator is a hidden dependency. **`Instant.now()` and `UUID.randomUUID()` count**: inject a `Clock` and an id generator, or your tests cannot control time and identity.

**Static mutable singletons.** `public static final Cache CACHE = ...` is global state, shared across tests and across threads, and invisible in every signature that uses it.

**Injecting the container.** A class that takes `ApplicationContext` can reach anything, so its real dependencies are unknowable.

**Interfaces for everything.** DI does not require an interface per class. A `TemplateRenderer` with one implementation and no need for a fake can be injected as a concrete class. Interfaces belong at the seams Chapter 3 identified: storage, external systems, time, and anything that varies.

### 85.5.8 Testing: fakes, and contract tests that keep them honest

The payoff of both patterns arrives here. With a repository interface and constructor injection, a unit test needs no database:

```java
/** A real implementation of the interface, backed by a map. */
public class InMemoryShipmentRepository implements ShipmentRepository {

    private final Map<ShipmentId, Shipment> byId = new ConcurrentHashMap<>();

    @Override public Optional<Shipment> findById(ShipmentId id) {
        return Optional.ofNullable(byId.get(id));
    }

    @Override public Optional<Shipment> findByTrackingCode(TrackingCode code) {
        return byId.values().stream().filter(s -> s.trackingCode().equals(code)).findFirst();
    }

    @Override public List<ShipmentId> findOverdue(Instant asOf, int limit) {
        return byId.values().stream()
            .filter(s -> s.promisedBy().isBefore(asOf))
            .filter(s -> s.status() != TrackingStatus.DELIVERED)
            .sorted(Comparator.comparing(Shipment::promisedBy))
            .limit(limit)
            .map(Shipment::id)
            .toList();
    }

    @Override public void save(Shipment shipment) { byId.put(shipment.id(), shipment); }

    @Override
    public CursorPage<ShipmentSummary> findForCustomer(CustomerId customer, PageCursor cursor, int limit) {
        // Must match the SQL exactly: created_at desc, then id desc. PostgreSQL orders
        // UUIDs bytewise, which equals comparing their hex strings, NOT UUID.compareTo
        // (signed). A fake that used compareTo would page differently from production.
        Comparator<Shipment> newestFirst = Comparator
            .comparing(Shipment::createdAt)
            .thenComparing(s -> s.id().value().toString())
            .reversed();
        String idBefore = cursor.idBefore() == null ? "g" : cursor.idBefore().toString(); // "g" > any hex
        int bounded = Math.min(limit, 200);

        List<Shipment> matching = byId.values().stream()
            .filter(s -> s.customerId().equals(customer))
            .filter(s -> s.createdAt().isBefore(cursor.createdBefore())
                      || (s.createdAt().equals(cursor.createdBefore())
                          && s.id().value().toString().compareTo(idBefore) < 0))
            .sorted(newestFirst)
            .limit(bounded + 1)
            .toList();

        boolean hasMore = matching.size() > bounded;
        List<Shipment> page = hasMore ? matching.subList(0, bounded) : matching;
        Optional<PageCursor> next = hasMore
            ? Optional.of(new PageCursor(page.get(page.size() - 1).createdAt(),
                                         page.get(page.size() - 1).id().value()))
            : Optional.empty();
        return new CursorPage<>(page.stream().map(ShipmentSummary::of).toList(), next);
    }
}
```

**Notice the comment about UUID ordering.** It is precisely the kind of subtle disagreement between a fake and the real database that passes every unit test and pages differently in production.

**A fake is only useful if it behaves like the real thing.** If `InMemoryShipmentRepository.findOverdue` and the SQL version disagree about a shipment delivered exactly at the deadline, every unit test passes and production is wrong. The defence is a **contract test**: one abstract test class, run against every implementation.

```java
abstract class ShipmentRepositoryContract {

    protected abstract ShipmentRepository repository();

    @Test
    void overdue_excludes_delivered_and_respects_the_deadline() {
        Instant deadline = Instant.parse("2026-11-01T12:00:00Z");
        ShipmentRepository repo = repository();
        repo.save(aShipment().promisedBy(deadline.minusSeconds(60)).status(IN_TRANSIT).build());
        repo.save(aShipment().promisedBy(deadline.minusSeconds(60)).status(DELIVERED).build());
        repo.save(aShipment().promisedBy(deadline.plusSeconds(60)).status(IN_TRANSIT).build());

        assertThat(repo.findOverdue(deadline, 100)).hasSize(1);
    }

    @Test
    void customer_pages_are_newest_first_and_never_repeat() { /* ... */ }
}

class InMemoryShipmentRepositoryTest extends ShipmentRepositoryContract {
    private final InMemoryShipmentRepository repo = new InMemoryShipmentRepository();
    @Override protected ShipmentRepository repository() { return repo; }
}

@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Testcontainers
@Import({ JpaShipmentRepository.class, ShipmentMapper.class })
class JpaShipmentRepositoryTest extends ShipmentRepositoryContract {
    @Container @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16");

    @Autowired JpaShipmentRepository repo;
    @Override protected ShipmentRepository repository() { return repo; }
}
```

**The resulting shape of the suite** replaces Section 85.1's 41-minute, all-database suite:

```
Unit tests (services, domain, facades)     in-memory fakes      thousands, seconds
Repository contract tests                  fake AND Postgres    tens to hundreds, a few minutes
A handful of end-to-end tests              real everything      slowest, fewest
```

**The real database is still tested, once per query, in the one place that knows SQL.** Every other test trusts the fake because the contract proves it agrees with the real thing.

## 85.6 Architecture Diagram

```mermaid
graph TB
    subgraph IN[Inbound adapters]
        C[ShipmentController]
        K[ScanEventConsumer<br/>Kafka]
        J[OverdueJob<br/>scheduled]
    end

    subgraph DOM[Domain and application]
        S[RecordScanService<br/>@Transactional use case]
        D[Shipment aggregate<br/>invariants, transitions]
        P1[[ShipmentRepository<br/>interface, domain types]]
        P2[[ShipmentEvents<br/>interface]]
        P3[[Clock]]
    end

    subgraph OUT[Outbound adapters]
        A1[JpaShipmentRepository<br/>Spring Data behind it]
        A2[KafkaShipmentEvents]
        F1[InMemoryShipmentRepository<br/>tests only]
    end

    DB[(PostgreSQL)]
    KB[(Kafka)]

    C --> S
    K --> S
    J --> P1
    S --> D
    S --> P1
    S --> P2
    S --> P3
    A1 -.implements.-> P1
    F1 -.implements.-> P1
    A2 -.implements.-> P2
    A1 --> DB
    A2 --> KB

    CR[Composition root<br/>Spring container or main] -.injects.-> S
```

```
  INBOUND ADAPTERS          ShipmentController   ScanEventConsumer   OverdueJob
                                    \                  |                /
                                     +-------+---------+---------------+
                                             |  constructor-injected
  APPLICATION / DOMAIN               RecordScanService  (@Transactional: one use case)
                                             |
                                      Shipment aggregate (rules, transitions)
                                             |
        PORTS (interfaces owned by the domain, domain types only)
              ShipmentRepository        ShipmentEvents          Clock
                 |          |                 |
  OUTBOUND   JpaShipment  InMemory        KafkaShipment
  ADAPTERS   Repository   Repository      Events
                 |        (tests)             |
             PostgreSQL                     Kafka

  Dependencies point INWARD: adapters depend on ports, never the reverse.
  A schema change touches ONE box (JpaShipmentRepository).
  The composition root (Spring, or main) decides which adapter fills each port.
```

This shape has three common names: **ports and adapters** (Alistair Cockburn's hexagonal architecture), **onion architecture**, and **clean architecture**. They differ in vocabulary more than substance. The repository is a port; its implementations are adapters in exactly Chapter 84's sense; dependency injection is the mechanism that connects them.

## 85.7 Request Flow

A carrier scan arrives on Kafka and moves a shipment to `AT_DEPOT`:

```mermaid
sequenceDiagram
    participant K as ScanEventConsumer
    participant S as RecordScanService
    participant TX as Spring tx proxy
    participant R as JpaShipmentRepository
    participant SD as Spring Data
    participant DB as PostgreSQL
    participant O as OutboxRepository

    K->>TX: recordScan(MX40921, scan AD)
    TX->>DB: BEGIN
    TX->>S: recordScan(...)
    S->>R: findByTrackingCode(MX40921)
    R->>SD: findByTrackingCode("MX40921")
    SD->>DB: SELECT ... WHERE tracking_code = ?
    DB-->>SD: row
    SD-->>R: ShipmentEntity
    R-->>S: Shipment (domain object, via mapper)
    S->>S: shipment.applyScan(): IN_TRANSIT -> AT_DEPOT valid
    S->>R: save(shipment)
    R->>SD: save(entity)
    SD->>DB: INSERT shipment_status_events ...
    S->>O: append(ShipmentStatusChanged)
    O->>DB: INSERT outbox ...
    S-->>TX: return
    TX->>DB: COMMIT
    Note over TX,DB: status event and outbox row commit<br/>together, or neither does
```

1. **The consumer calls a use case,** not a repository. It translates a Kafka message into a domain call and nothing more.
2. **The transaction is opened by Spring's proxy around the use case** (Chapter 84), not by the repository.
3. **The service asks in domain terms,** `findByTrackingCode(TrackingCode)`, and receives a domain object.
4. **The rule lives in the aggregate.** `applyScan` rejects impossible transitions, such as `DELIVERED` back to `IN_TRANSIT`, whatever the storage.
5. **The repository writes whatever the current schema needs.** Today that is a row in `shipment_status_events`; before the migration it was an `UPDATE` of a column. The service code is identical in both.
6. **The outbox row commits in the same transaction,** so downstream consumers hear about every committed change and nothing else.

## 85.8 Internal Components

| Component | Responsibility | Failure mode | Guard |
|---|---|---|---|
| Repository interface | Domain-shaped access to an aggregate | Table-shaped names; ORM types in signatures | Lives in the domain package; domain types only |
| Repository implementation | Queries, mapping, schema knowledge | Logic creeps in; mapping bugs | No business rules; contract tests |
| Spring Data interface | Generated query plumbing | `findAll` and `deleteAll` exposed | Extend `Repository`, declare only what is needed |
| Mapper | Entity to domain and back | Fields silently dropped | Round-trip tests |
| Pagination | Bounded lists | Unbounded reads, deep offsets | Hard ceiling; keyset cursors |
| Use case service | Transaction boundary and orchestration | Transactions opened per repository call | `@Transactional` on the use case only |
| Outbox | Reliable events | Event and state diverge | Same transaction as the aggregate |
| Constructor injection | Explicit, required dependencies | Field injection hides them | `final` fields, single constructor |
| Composition root | Builds the object graph | Construction scattered through classes | All wiring in configuration or `main` |
| Scopes | Instance lifetime | Prototype or request bean frozen in a singleton | Scoped proxy or `ObjectProvider` |
| In-memory fake | Fast unit tests | Disagrees with the real implementation | Shared contract test suite |

## 85.9 Production Example

**Spring Data** is the most widely used repository implementation in the Java ecosystem, and its reference documentation explicitly supports the approach in Section 85.5.3: extend the minimal `Repository` marker interface and declare only the methods you want, or use `@RepositoryDefinition`, to keep generated CRUD methods from being exposed.

**The Spring Framework reference documentation** recommends constructor injection for mandatory dependencies, and **Spring Boot 2.6** changed the default to prohibit circular references, a deliberate move to surface tangled designs at start-up.

**Google's Guice and Dagger** are dependency injection frameworks built and published by Google. Dagger generates the wiring code at compile time rather than using reflection at runtime, which makes missing or circular dependencies compile errors and removes container start-up cost, a trade Android applications in particular care about. Both demonstrate that DI is a pattern, not a Spring feature.

**Netflix's engineering blog** has described its move toward hexagonal architecture for services whose data sources were expected to change, with the domain depending on repository-style interfaces and data source adapters swappable behind them. The motivation they gave, being able to change where data comes from without touching business logic, is Section 85.1's migration.

**Testcontainers**, now widely adopted across the Java ecosystem and supported directly by Spring Boot's `@ServiceConnection`, is the standard way to run the real-database half of Section 85.5.8's contract tests against a disposable PostgreSQL container rather than an in-memory substitute such as H2 whose SQL dialect differs from production.

## 85.10 Advantages

- **Schema changes touch one class,** because only the repository implementation knows the schema.
- **Business logic reads in domain language,** without SQL or ORM details mixed in.
- **Dangerous operations are impossible to call,** such as unbounded reads.
- **Unit tests run in milliseconds** with in-memory fakes and no infrastructure.
- **Dependencies are visible in every constructor,** so a class's coupling is reviewable at a glance.
- **Implementations swap by configuration,** such as a replica-backed repository for queries.
- **Wiring errors fail at start-up,** in CI, not on the first production request.
- **Tests cannot leak global state into each other,** because there is none.

## 85.11 Limitations

- **Mapping is work.** A separate persistence model doubles the classes and adds mapping code that can drift.
- **Repositories can hide expensive queries** behind innocent-looking method names.
- **Fakes can lie** unless contract tests hold them to the real behaviour.
- **Repository interfaces bloat** if every report becomes a method.
- **A DI container adds start-up time and magic,** and its errors can be hard to read.
- **Abstraction cannot hide everything about storage.** Transactions, consistency, and query cost leak through any interface.
- **Swapping databases is rarely as easy as swapping implementations,** because queries are shaped by what the database does well.

## 85.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Domain repository interface | Storage changes in one place | Another layer, mapping code | SQL spreads to every caller |
| Hide Spring Data behind it | No `findAll`, no ORM types in the domain | An adapter class per aggregate | Every caller has the whole table's power |
| Separate entity and domain model | Domain free of JPA constraints | Mapper to write and test | JPA rules shape the domain |
| Keyset pagination | Constant cost at any depth | No "jump to page 500" | Deep pages scan and discard |
| Transactions on use cases | Multi-aggregate atomicity, outbox | Must remember to annotate | Partial writes on failure |
| Constructor injection | Visible, required, testable | Long constructors are visible too | Hidden dependencies, untestable classes |
| Spring container | Wiring, scopes, lifecycle for free | Start-up cost, proxy behaviour | Hand-written composition root |
| Compile-time DI (Dagger) | Errors at compile time, fast start-up | Less dynamic configuration | Runtime wiring errors |
| In-memory fakes plus contract tests | Fast tests that are trustworthy | Two implementations to maintain | Slow tests, or fast tests that lie |

The trade at the centre: **you write more interfaces, adapters, and wiring so that the most change-resistant parts of the system, the schema and the infrastructure, can change without touching the parts that change most often, the business rules.** For a service with three tables and one consumer, that may not pay. For the tracking platform's shipment service, the first schema migration repaid it.

## 85.13 Common Mistakes

- **Exposing `JpaRepository` directly** to services and controllers, along with `findAll` and `deleteAll`.
- **Table-shaped repository methods,** `findByStatusAndUpdatedAtBefore`, that break when the schema changes.
- **ORM types in the domain interface:** `Specification`, `Pageable`, `EntityManager`.
- **Unbounded list methods** with no limit and no cursor.
- **One repository per table** instead of one per aggregate root.
- **`@Transactional` on repository methods** rather than on the use case.
- **Field injection,** hiding dependencies and blocking `final`.
- **`new` for collaborators with side effects,** including `Instant.now()` and `UUID.randomUUID()`.
- **Service locators and `getBean`** in business code.
- **Allowing circular dependencies** instead of fixing the tangled responsibility.
- **Injecting a prototype or request-scoped bean into a singleton** and expecting a fresh one per call.
- **Fakes without contract tests,** so fast tests verify behaviour production does not have.
- **H2 standing in for PostgreSQL,** passing tests that the real dialect would fail.

## 85.14 Interview Questions

1. What is the difference between a repository and a DAO?
2. Why should the repository interface live in the domain layer?
3. How do you prevent a repository from returning a million rows?
4. Where should `@Transactional` go, and why not on the repository?
5. What is dependency injection, and what problem does it solve that `new` does not?
6. Why is constructor injection preferred over field injection?
7. What is a composition root?
8. Why is a service locator considered an anti-pattern?
9. What happens when you inject a request-scoped bean into a singleton?
10. How do you trust an in-memory fake repository?
11. Should the domain class carry JPA annotations?
12. Why does Spring Boot reject circular dependencies by default?

## 85.15 Production Best Practices

- **One repository per aggregate root,** with the interface in the domain package.
- **Name methods after domain questions,** never after columns.
- **Bound every list:** hard ceilings in the implementation, keyset cursors for paging.
- **Extend Spring Data's `Repository`, not `JpaRepository`,** and keep the Spring Data interface package-private.
- **Return read projections for lists** and full aggregates only when they will be modified.
- **Put transactions on use cases,** and write outbox rows in the same transaction.
- **Constructor injection with `final` fields,** everywhere, for every required dependency.
- **Inject `Clock` and id generators** so time and identity are controllable.
- **Keep all wiring in configuration classes or `main`;** no `getBean` and no locators in business code.
- **Treat a circular dependency as a design bug,** and leave the Spring Boot default on.
- **Use scoped proxies or `ObjectProvider`** for shorter-lived beans inside singletons.
- **Write a contract test suite per repository** and run it against the fake and against real PostgreSQL in Testcontainers.
- **Watch constructor length;** past five or six dependencies, look for a second class.

## 85.16 Summary

Section 85.1's shipment service had no owner for two questions, and paid for both. **Nobody owned how shipments were stored,** so thirty-seven pieces of inline SQL across twelve classes knew the shape of the table, a column-to-table migration took four sprints, and the two queries grep missed sent eighteen thousand apology emails. **Nobody owned how objects were built,** so classes created their own Redis clients and fetched Kafka producers from a static locator, tests could not replace them, and the suite became slow and flaky enough that nobody ran it.

**A repository is a collection-like interface over an aggregate, named in the language of the domain.** It lives in the domain layer, uses only domain types, and offers only the operations the domain needs, which means no `findAll`, a limit on every list, and keyset cursors for paging. Its implementation is the one place that knows the schema, and Spring Data belongs behind it rather than in front of it: extending the minimal `Repository` interface and declaring only chosen methods keeps the table's full power away from the rest of the code. When the status column became an events table, the business logic, consumers, and overdue job called `findOverdue` and did not change.

Repositories save and load; **they do not own transactions.** The use case does, because one business operation may touch several aggregates and must write its outbox row atomically with the state change. JPA's persistence context is a unit of work that flushes managed entities automatically, which is convenient and surprising, and a separate domain model removes the surprise at the cost of a mapper.

**Dependency injection means a class receives its collaborators rather than creating or locating them.** Constructor injection with final fields makes dependencies visible, required, and replaceable, and all construction moves to one composition root, which Spring automates and a plain `main` method can do by hand. The container's sharp edges are scopes, where a shorter-lived bean inside a singleton needs a proxy, and circular dependencies, which Spring Boot now rejects because they signal tangled responsibilities. **Together the two patterns make the test suite fast and honest:** unit tests run against in-memory fakes in seconds, and one contract test suite, run against both the fake and real PostgreSQL, guarantees the fake tells the truth.

## 85.17 Quick Revision Notes

- **Repository = collection-like, domain-shaped interface over an aggregate.** One per aggregate root.
- **DAO is shaped like the table; repository is shaped like the domain.** Schema change: DAO changes callers, repository changes one implementation.
- **Interface in the domain package, domain types only.** No `Pageable`, `Specification`, `EntityManager`.
- **No `findAll`. Every list bounded. Keyset cursors, not offsets.**
- **Extend Spring Data `Repository`, not `JpaRepository`,** and hide it behind the domain interface.
- **Lists return projections; modifications load aggregates.**
- **`@Transactional` on the use case,** with the outbox row in the same transaction.
- **DI: receive collaborators, never construct or locate them.**
- **Constructor injection, final fields.** Ten parameters = ten responsibilities.
- **Composition root:** all `new` for infrastructure in one place.
- **Anti-patterns:** service locator, `getBean`, static singletons, `Instant.now()` inline.
- **Scopes:** singleton default; request or prototype inside a singleton needs a scoped proxy or `ObjectProvider`.
- **Circular dependency = design bug.** Spring Boot 2.6+ rejects it by default.
- **Fakes plus contract tests** run against fake AND real PostgreSQL (Testcontainers).

## 85.18 Mini Quiz

1. A colleague's repository has `findByStatusAndCarrierAndUpdatedAtBetween`. What is wrong with it?
2. Why extend `Repository` rather than `JpaRepository`?
3. A use case calls two repositories, each with its own `@Transactional`. What can go wrong?
4. A class has `private final Clock clock = Clock.systemUTC();`. Is that dependency injection?
5. A singleton service injects a request-scoped `TenantContext` and sees the first request's tenant on every call. Why?
6. Your unit tests pass with the in-memory repository and production returns different overdue shipments. What was missing?
7. Spring Boot refuses to start, reporting a circular reference between `ShipmentService` and `BillingService`. What do you do?

**Answers**

1. It is shaped like the table rather than the domain. The name encodes three column names and a comparison, so a schema change to any of them, such as moving status into an events table as in Section 85.1, breaks the method and every caller. It also pushes the meaning of the query onto callers: each one must know which statuses, carriers, and time range together mean the business concept it actually wants. The repository should expose the business question, for example `findStalledShipments(CarrierCode, Duration)`, and let the implementation decide which columns and joins answer it. Long derived-query names are a reliable sign that the query belongs in an `@Query` behind a domain-named method.

2. Because `JpaRepository` brings `findAll`, `findAll(Sort)`, `deleteAll`, `deleteAllInBatch`, `saveAll`, and more, generated and public, so every class that can reach the interface can load or delete the whole table. That is how Section 85.1's report endpoint loaded 1.8 million rows. Extending the minimal `Repository<T, ID>` marker means Spring Data generates only the methods you declare, so the dangerous operations do not exist. Keeping that interface package-private behind a domain repository goes further, because callers then cannot even see Spring Data's types.

3. Each repository call commits independently, so the use case is no longer atomic. If the first save commits and the process crashes, a timeout fires, or the second save fails validation, the database holds half of the business operation: a shipment marked delivered with no outbox row, so downstream services never hear of it, or a billing record with no matching shipment change. The transaction boundary must wrap the whole use case so that both writes commit together or neither does. Repositories participate in the caller's transaction; they should not begin their own.

4. No. The dependency exists but is created inside the class, so a test cannot control time without changing the system clock, and a test of "overdue after 48 hours" either waits 48 hours or cannot be written. Dependency injection would take `Clock` as a constructor parameter, so production passes `Clock.systemUTC()` from the composition root and tests pass `Clock.fixed(...)`. The same applies to anything non-deterministic or side-effecting: random identifiers, environment variables, network clients. The test of whether something is injected is whether a caller can replace it without changing the class.

5. Because a singleton is constructed once, and at that moment Spring injected one `TenantContext` instance, the one belonging to whichever request was active, or failed outright if none was. The singleton then keeps that reference forever. Request scope means "one instance per request", but nothing re-injects into a singleton per request. The fix is to inject a scoped proxy, which Spring generates as a stand-in that looks up the current request's instance on every method call, or to inject `ObjectProvider<TenantContext>` and call `getObject()` when needed. This is Chapter 84's proxy pattern solving a lifetime mismatch.

6. A contract test. The fake and the SQL implementation disagreed about some edge case, perhaps a shipment promised exactly at the deadline, a `null` promised date, or a status that only exists in the events table, and nothing compared them. A shared abstract test class that both implementations extend, with the SQL version running against real PostgreSQL in Testcontainers, would have failed on the first case where they differ. Without it, a fast test suite is fast and wrong, which is more dangerous than slow because it is trusted.

7. Fix the design rather than the setting. Two services that each need the other usually share a responsibility that belongs in neither. Typical resolutions are extracting the shared logic into a third bean that both depend on, inverting one direction by having one service publish a domain event that the other consumes, or noticing that one of the calls belongs inside the other service entirely. Re-enabling `spring.main.allow-circular-references` makes the application start but leaves two classes that cannot be understood, constructed, or tested independently, which is the problem Spring Boot is reporting.

## 85.19 Hands-on Exercise

**Part 1: feel the inline SQL.** Build a small Spring Boot shipment service with `status` as a column, and query it inline from a controller, a service, a Kafka consumer, and a scheduled job. Then migrate status to an events table and count every place you changed.

**Part 2: introduce the repository.** Define a domain `ShipmentRepository` with `findByTrackingCode`, `findOverdue`, `findForCustomer`, and `save`. Implement it with Spring Data behind it, extending `Repository` only. Repeat the migration and count again.

**Part 3: make `findAll` impossible.** Confirm that no class outside the persistence package can call any Spring Data method. Try to write the 1.8 million row report and observe that the interface does not allow it.

**Part 4: paginate both ways.** Seed one million shipments for one customer. Measure the latency of page 1 and page 5,000 with offset pagination, then with keyset pagination on `(created_at, id)`.

**Part 5: remove the hidden constructions.** Find every `new` of a client, every `Instant.now()`, and every static lookup. Replace each with constructor injection. Write a test for "overdue after 48 hours" using `Clock.fixed`.

**Part 6: write the composition root by hand.** Build the same service with no Spring at all, wiring everything in `main`. Note what Spring was doing for you and what you prefer seeing explicitly.

**Part 7: contract tests.** Write `ShipmentRepositoryContract` and run it against the in-memory fake and against PostgreSQL in Testcontainers. Deliberately introduce a deadline off-by-one in the fake and confirm the contract catches it.

**Part 8: break the scopes.** Inject a request-scoped bean into a singleton without a proxy and observe the result. Fix it with a scoped proxy, then with `ObjectProvider`.

## 85.20 Further Reading

- *Patterns of Enterprise Application Architecture*, Martin Fowler, for Repository, Data Mapper, Unit of Work, and Service Layer.
- *Domain-Driven Design*, Eric Evans, the chapters on aggregates and repositories.
- *Dependency Injection Principles, Practices, and Patterns*, Mark Seemann and Steven van Deursen, for composition roots, lifetimes, and the service locator anti-pattern.
- Martin Fowler's article "Inversion of Control Containers and the Dependency Injection pattern", which named the pattern.
- Alistair Cockburn's "Hexagonal Architecture" article, for ports and adapters.
- The Spring Data JPA reference documentation, on defining repository interfaces and selectively exposing methods.
- The Spring Framework reference documentation, sections on dependency injection, bean scopes, and scoped proxies.
- The Testcontainers documentation and Spring Boot's `@ServiceConnection` support.
- Chapter 3 of this book for seams and testability, Chapter 16 for transactions, Chapter 40 for keyset pagination and indexes, Chapter 56 for the transactional outbox, Chapter 57 for read models, Chapter 81 for single responsibility and dependency inversion, and Chapter 84 for the adapter and proxy patterns used throughout.

---

**Next chapter: Chapter 86, UML for Engineers: Class, Sequence, and ER Diagrams.** The three diagrams engineers actually draw, the notation that matters in each, and how a missing arrowhead or an unlabelled cardinality turns into weeks of rework.
