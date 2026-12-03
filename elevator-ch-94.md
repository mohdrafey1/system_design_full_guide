# Chapter 94: Elevator

## 94.1 Problem Statement

A forty-storey office tower has a bank of six elevator cars serving 3,000 occupants. The building owner replaces the vendor's ageing group controller with new software written in-house, because the old one cannot be integrated with the access-control system. The new controller passes acceptance testing on a quiet Sunday.

On the first Monday, between 08:30 and 09:00, roughly 2,400 people arrive through the lobby.

**Average lobby wait goes from 22 seconds to 71 seconds. The longest recorded wait is six minutes.** A queue forms out of the lobby doors and onto the street.

The incident review finds five separate faults, and none of them is in the motor drives or the doors.

**Bunching.** The dispatcher sends every hall call to the nearest car. After the first few minutes all six cars are travelling together in a pack, arriving at the lobby within seconds of each other and then leaving it empty for ninety seconds at a time.

**Duplicate dispatch.** People press a hall button four or five times. Each press is treated as a new call, so two and sometimes three cars stop at the same floor for the same person, and every extra stop costs about ten seconds for everyone already inside.

**Lost calls.** A car is switched to maintenance mode by a technician at 08:41. It had seven hall calls assigned to it. **Those calls stay lit and are never served**, because nothing reassigns them. On floors 23 and 31, people wait until someone presses the button again on a different direction.

**Starvation.** A car serving a busy run between the lobby and floors 2 to 6 keeps picking up new calls in its current direction and never reaches a passenger on floor 34 who called it four minutes earlier.

**And one safety event.** Under a race between a door-obstruction signal and a dwell timer firing, the software issues a `move` command while the doors report not fully closed. The hardware safety circuit, which is independent of the controller, refuses to move the car. **The software was wrong, and only the hardware interlock prevented an accident.**

**Every one of these faults is a low level design fault: a missing state machine, a missing idempotency key, a missing reassignment path, a scheduling algorithm with no fairness, and shared mutable state touched by two threads.** None would appear on an architecture diagram, because the architecture diagram is one box labelled "group controller".

## 94.2 Why This Problem Exists

**An elevator is a physical machine with hard invariants.** A car must never move with its doors open, never open its doors between floors, and never reverse direction while carrying a passenger who is going the other way unless it has to. Those rules must hold no matter what order events arrive in, which means they must be enforced by structure rather than by careful coding.

**Events arrive concurrently from many sources.** Hall buttons on forty floors, car buttons in six cars, floor sensors, door sensors, overload sensors, obstruction beams, timers, and an operator console all produce events independently. Code that lets several threads mutate a car's state directly will eventually interleave them in an order nobody tested.

**Scheduling is an optimisation problem with no perfect answer.** Minimising average wait, minimising the longest wait, minimising energy, and minimising time-to-destination pull in different directions. The obvious greedy rule, "send the nearest car", optimises the next call and makes the next hundred worse.

**Traffic changes shape through the day.** Morning up-peak is almost all lobby-to-upper-floors, lunch is two-way, evening down-peak is upper-floors-to-lobby. An algorithm tuned for one is poor for the others, so the scheduling policy is an axis of variation in the Chapter 3 sense.

**And cars fail.** They go out of service for maintenance, overload, fire service, or faults. Any design that assumes a call, once assigned, will be served by the car it was assigned to will lose calls.

## 94.3 Real World Analogy

A team of taxi drivers working one long street, with a dispatcher on the radio.

**Each driver drives in one direction along the street, picking up and dropping off everyone heading that way,** and only turns around at the last address anyone needs. Nobody gets dropped and picked up in a random zigzag, because a zigzag wastes everyone's time. That is the LOOK algorithm a single car runs.

**The dispatcher decides which taxi gets a new fare.** Sending the nearest taxi sounds right, until all the taxis are driving in a convoy because each fare was given to whichever one happened to be closest. A good dispatcher asks a different question: which taxi will reach this fare soonest, counting the stops it has already promised to make? That is the group controller's cost function.

**Each driver only listens to their own radio channel and only acts on instructions one at a time.** They do not have two dispatchers grabbing the steering wheel. That is the single-threaded car with its own message queue.

**When a taxi breaks down, its fares go back to the dispatcher** and are handed to other drivers. A dispatcher who forgets those fares leaves people standing on the pavement indefinitely, which is Section 94.1's lost-call fault.

**And the taxis have a mechanical rule the driver cannot override:** the car will not pull away with a door open. That is the hardware safety circuit. A good driver never relies on it.

## 94.4 Simple Explanation

**An elevator system is a group controller that assigns hall calls to cars, and a set of cars, each of which runs its own state machine and its own stop schedule.**

```
HALL CALL     a button on a landing: "I am on floor 12 and want to go UP"
CAR CALL      a button inside a car: "take me to floor 30"

GROUP CONTROLLER    decides WHICH car answers each hall call
CAR                 decides in WHICH ORDER to visit its stops
                    and enforces its own safety state machine
```

**Three decisions, three different places in the design:**

| Decision | Owner | Pattern |
|---|---|---|
| Which car answers a hall call | `GroupController` using a `DispatchStrategy` | Strategy (Chapter 83) |
| In what order a car visits its stops | `StopPlanner` inside each car | LOOK algorithm, two sorted sets |
| Whether the car may move or open its doors | `ElevatorCar` state machine | Explicit transition table |
| Who hears about arrivals and floor changes | `CarListener` subscribers | Observer (Chapter 83) |
| How the software talks to motors and doors | `Motor` and `DoorOperator` interfaces | Adapter (Chapter 84) |

**The scheduling algorithm inside one car:**

```
LOOK: keep moving in the current direction while there is any stop
      ahead in that direction. When there is none, reverse.
      If there are no stops at all, go idle.

      Never reverse with a stop still ahead.   -> no zigzag
      Always reverse when nothing is ahead.    -> no wasted travel to the end
```

**And the concurrency rule that removes most of Section 94.1's bugs:**

```
EACH CAR'S STATE IS MUTATED BY EXACTLY ONE THREAD.

Buttons, sensors, timers, and the controller do not touch the car.
They put a command on the car's queue. The car's own thread takes
commands one at a time and is the only code that changes its floor,
direction, door state, or stop list.
```

## 94.5 Technical Deep Dive

### 94.5.1 Requirements

Clarify scope first, as Chapter 5 describes. An interviewer who says "design an elevator" usually means the control software for a group of cars, not the mechanics.

**Functional requirements:**

1. A passenger on a landing presses UP or DOWN. A car eventually arrives, opens its doors, and indicates its direction.
2. A passenger inside a car presses a destination floor. The car stops there.
3. A group controller assigns each hall call to exactly one car.
4. Each car serves its stops without zigzagging, and reverses only when nothing remains ahead.
5. Doors open on arrival, stay open for a dwell time, reopen if obstructed, and close before the car moves.
6. Cars can be taken out of service (maintenance, fault, fire service). Their hall calls are reassigned.
7. A full car (load above a threshold) bypasses hall calls.
8. Displays, hall lanterns, and a monitoring system are notified of car position, direction, and arrivals.
9. The dispatch policy can change with traffic pattern (up-peak, down-peak, two-way) without code changes to the cars.

**Non-functional requirements:**

| Property | Target | Why |
|---|---|---|
| Safety | Car never moves with doors not closed; doors never open while moving | Non-negotiable, and enforced in two places: software and hardware |
| Responsiveness | Hall call assigned within 100 ms of the press | Passengers press again if the lamp does not light |
| Fairness | No hall call waits more than a bounded time (say 120 s) | Section 94.1's floor 34 |
| Average wait | Under 30 s at up-peak for an office building | Industry traffic design targets are of this order |
| Robustness | No call lost when a car leaves service | Section 94.1's floors 23 and 31 |
| Testability | Full simulation without hardware | You cannot test scheduling on a real building |

**Out of scope:** motor control loops, acceleration profiles, the safety circuit itself, and the building management network. The design treats motors and doors as hardware behind interfaces.

### 94.5.2 Entities and responsibilities

Applying Chapter 3's five-step method to the requirement sentences gives these candidates, filtered to the ones that own a decision or carry data across a boundary.

| Class | One-sentence responsibility |
|---|---|
| `Direction` | Enum: `UP`, `DOWN`, `IDLE` |
| `HallCall` | Immutable value: a floor and the requested direction |
| `Stop` | Immutable value: a floor and the direction the car will serve on arrival |
| `StopPlanner` | Decides the next floor a single car should stop at |
| `ElevatorCar` | Owns one car's floor, direction, door state, and stops, and is the only code that changes them |
| `CarState` | Enum of the car's states with the legal transitions between them |
| `CarCommand` | Sealed set of messages a car accepts: assign a call, a button press, sensor events, timers |
| `CarSnapshot` | Immutable copy of a car's state, published for the controller to read without locks |
| `GroupController` | Receives hall calls, deduplicates them, asks a strategy which car, and reassigns on failure |
| `DispatchStrategy` | Chooses a car for a hall call given snapshots of every car |
| `TrafficModeSelector` | Chooses which strategy is active right now |
| `Motor`, `DoorOperator` | Hardware seams: commands out, sensor events back in |
| `CarListener` | Receives position, arrival, and state-change events |

**Names rejected:** `ElevatorManager` (says nothing), `Floor` as a class (a floor has no behaviour in this design; it is an `int` with bounds checked at the boundary), `Button` as a class (a button press is an event, not an object with a lifecycle).

**Data ownership**, following Chapter 3's rule that exactly one class may modify a given piece of state:

```
ElevatorCar        owns  floor, direction, CarState, the StopPlanner's sets
GroupController    owns  the hall-call assignment map
Hardware           owns  physical truth; software only learns it via events
```

### 94.5.3 Class design

```mermaid
classDiagram
    class GroupController {
        -List~ElevatorCar~ cars
        -TrafficModeSelector modes
        -ConcurrentMap~HallCall,Integer~ assigned
        +onHallButton(HallCall)
        +onCarArrived(int, int, Direction)
        +onCarOutOfService(int, Set~HallCall~)
    }
    class DispatchStrategy {
        <<interface>>
        +choose(HallCall, List~CarSnapshot~) int
    }
    class EstimatedTimeStrategy
    class UpPeakZoningStrategy
    class TrafficModeSelector {
        +current() DispatchStrategy
    }
    class ElevatorCar {
        -int id
        -int floor
        -Direction direction
        -CarState state
        -StopPlanner planner
        -BlockingQueue~CarCommand~ inbox
        +submit(CarCommand)
        +snapshot() CarSnapshot
        +run()
    }
    class StopPlanner {
        -NavigableSet~Integer~ upStops
        -NavigableSet~Integer~ downStops
        +addHallCall(HallCall)
        +addCarCall(int, int)
        +next(int, Direction) Optional~Stop~
        +remove(Stop)
    }
    class CarState {
        <<enumeration>>
        IDLE
        MOVING
        DOORS_OPENING
        DOORS_OPEN
        DOORS_CLOSING
        OUT_OF_SERVICE
    }
    class CarCommand {
        <<sealed>>
    }
    class Motor {
        <<interface>>
        +travelOneFloor(Direction)
        +stopAtNextFloor()
    }
    class DoorOperator {
        <<interface>>
        +open()
        +close()
        +closeSlowly()
    }
    class CarListener {
        <<interface>>
        +onFloorChanged(int, int)
        +onArrived(int, int, Direction)
        +onStateChanged(int, CarState)
        +onOutOfService(int, Set~HallCall~)
        +onNudging(int)
    }
    class CarSnapshot {
        <<record>>
    }

    GroupController --> TrafficModeSelector
    TrafficModeSelector --> DispatchStrategy
    DispatchStrategy <|.. EstimatedTimeStrategy
    DispatchStrategy <|.. UpPeakZoningStrategy
    GroupController --> ElevatorCar
    ElevatorCar --> StopPlanner
    ElevatorCar --> CarState
    ElevatorCar --> Motor
    ElevatorCar --> DoorOperator
    ElevatorCar ..> CarCommand
    ElevatorCar --> CarListener
    ElevatorCar ..> CarSnapshot
    GroupController ..|> CarListener
```

ASCII version:

```
                         +--------------------+
   hall buttons -------> |  GroupController   | <---- CarListener events
                         |  assigned: Map     |       (arrived, out of service)
                         +--------------------+
                            |              |
                 TrafficModeSelector       |  submit(AssignHallCall)
                            |              v
                 DispatchStrategy   +----------------+   +----------------+
                 <<interface>>      | ElevatorCar #1 |   | ElevatorCar #2 | ...
                   |         |      | inbox (queue)  |   | inbox (queue)  |
     EstimatedTime   UpPeak  |      | one thread     |   | one thread     |
       Strategy     Zoning   |      | CarState       |   |                |
                             |      | StopPlanner    |   |                |
            reads CarSnapshot ----> | snapshot (ref) |   |                |
            (immutable, no locks)   +----------------+   +----------------+
                                       |        |    ^
                                     Motor  DoorOperator  sensor events
                                    <<interface>>         (FloorReached,
                                       |        |          DoorsOpened...)
                                    vendor drive adapters  back into inbox
```

### 94.5.4 The car's state machine

Section 94.1's safety event came from code that checked "are the doors closed?" inside a method that could be reached from two threads. The fix is to make the legal transitions data, check every transition against it, and make the car the only thing that performs them.

```
             assign / car call
     IDLE ----------------------> MOVING
      ^ |                          |   ^
      | | call at this floor       |   | next stop elsewhere
      | v                          v   |
      | DOORS_OPENING <---- (arrive at stop)
      |       |                         |
      |       v                         |
      |   DOORS_OPEN <----- obstructed --+
      |       |                         |
      |       | dwell elapsed           |
      |       v                         |
      +-- DOORS_CLOSING ----------------+
            | obstructed -> DOORS_OPENING

  any state except MOVING ---> OUT_OF_SERVICE ---> IDLE
  (MOVING finishes its floor first, then goes out of service)
```

| From | Allowed next states | Notes |
|---|---|---|
| `IDLE` | `MOVING`, `DOORS_OPENING`, `OUT_OF_SERVICE` | Doors closed |
| `MOVING` | `DOORS_OPENING`, `MOVING`, `IDLE` | Never `OUT_OF_SERVICE` mid-shaft |
| `DOORS_OPENING` | `DOORS_OPEN` | |
| `DOORS_OPEN` | `DOORS_CLOSING`, `OUT_OF_SERVICE` | |
| `DOORS_CLOSING` | `IDLE`, `MOVING`, `DOORS_OPENING` | Reopen on obstruction |
| `OUT_OF_SERVICE` | `IDLE` | Returned to service |

```java
public enum CarState {
    IDLE, MOVING, DOORS_OPENING, DOORS_OPEN, DOORS_CLOSING, OUT_OF_SERVICE;

    private static final Map<CarState, Set<CarState>> ALLOWED = new EnumMap<>(Map.of(
        IDLE,           EnumSet.of(MOVING, DOORS_OPENING, OUT_OF_SERVICE),
        MOVING,         EnumSet.of(MOVING, DOORS_OPENING, IDLE),
        DOORS_OPENING,  EnumSet.of(DOORS_OPEN),
        DOORS_OPEN,     EnumSet.of(DOORS_CLOSING, OUT_OF_SERVICE),
        DOORS_CLOSING,  EnumSet.of(IDLE, MOVING, DOORS_OPENING),
        OUT_OF_SERVICE, EnumSet.of(IDLE)));

    public boolean canTransitionTo(CarState next) {
        return ALLOWED.get(this).contains(next);
    }

    /** The one rule everything else depends on. */
    public boolean doorsClosed() {
        return this == IDLE || this == MOVING || this == OUT_OF_SERVICE;
    }
}
```

**Why a transition table and not the full State pattern?** The State pattern (a close relative of Strategy, Chapter 83) puts each state's behaviour in its own class. It earns its place when each state handles most events differently and the behaviour per state is large, which is the vending machine in Chapter 95. Here the behaviour lives mostly in the car's event handlers and the states mainly gate what is allowed, so a table is smaller and the whole rule set is visible on one screen. **Both approaches make illegal transitions impossible to perform silently, and that is the property that matters.**

The state is one axis, direction is another. Keeping them separate avoids an explosion of combined states (`MOVING_UP_DOORS_CLOSING` does not exist and should not).

### 94.5.5 Scheduling inside one car: LOOK with two sorted sets

The classic algorithm is **SCAN**: sweep to the end of the shaft in one direction, then reverse. **LOOK** is the practical refinement: reverse as soon as there is nothing further ahead, rather than travelling to the top floor for nobody.

The data structure falls out of the questions the algorithm asks:

```
"What is the next UP stop at or above floor 12?"     -> ceiling(12)
"What is the next DOWN stop at or below floor 12?"   -> floor(12)
"What is the highest DOWN stop anywhere?"            -> last()
"What is the lowest UP stop anywhere?"               -> first()

All O(log n) on a TreeSet. A List would make each one a scan.
This is Chapter 3's rule: name the structure the question asks for.
```

**Two sets, not one,** because a hall call is directional. A passenger on floor 12 who pressed DOWN must not be picked up by a car passing floor 12 on its way up: they would ride to the top and back. So `UP` hall calls live in `upStops`, `DOWN` hall calls in `downStops`, and car calls go in whichever set matches their position relative to the car.

```java
public record Stop(int floor, Direction serve) { }

/** Not thread safe by design: only the owning car's thread touches it. */
public final class StopPlanner {

    private final NavigableSet<Integer> upStops = new TreeSet<>();
    private final NavigableSet<Integer> downStops = new TreeSet<>();

    public void addHallCall(HallCall call) {
        (call.direction() == Direction.UP ? upStops : downStops).add(call.floor());
    }

    /** A destination pressed inside the car has no direction of its own. */
    public void addCarCall(int destination, int currentFloor) {
        (destination >= currentFloor ? upStops : downStops).add(destination);
    }

    /**
     * LOOK. Keep going while anything is ahead in the travel direction;
     * otherwise turn at the furthest stop of the opposite sweep.
     */
    public Optional<Stop> next(int floor, Direction travel) {
        if (travel == Direction.DOWN) {
            Integer below = downStops.floor(floor);
            if (below != null)          return Optional.of(new Stop(below, Direction.DOWN));
            if (!upStops.isEmpty())     return Optional.of(new Stop(upStops.first(), Direction.UP));
            if (!downStops.isEmpty())   return Optional.of(new Stop(downStops.last(), Direction.DOWN));
            return Optional.empty();
        }
        // UP, or IDLE: an idle car prefers to look upward first.
        Integer above = upStops.ceiling(floor);
        if (above != null)              return Optional.of(new Stop(above, Direction.UP));
        if (!downStops.isEmpty())       return Optional.of(new Stop(downStops.last(), Direction.DOWN));
        if (!upStops.isEmpty())         return Optional.of(new Stop(upStops.first(), Direction.UP));
        return Optional.empty();
    }

    public void remove(Stop stop) {
        (stop.serve() == Direction.UP ? upStops : downStops).remove(stop.floor());
    }

    public boolean isEmpty() { return upStops.isEmpty() && downStops.isEmpty(); }

    public Set<HallCall> pendingHallCalls() {
        Set<HallCall> calls = new HashSet<>();
        upStops.forEach(f -> calls.add(new HallCall(f, Direction.UP)));
        downStops.forEach(f -> calls.add(new HallCall(f, Direction.DOWN)));
        return calls;
    }

    public int highest() { return Math.max(upStops.isEmpty() ? Integer.MIN_VALUE : upStops.last(),
                                           downStops.isEmpty() ? Integer.MIN_VALUE : downStops.last()); }
    public int lowest()  { return Math.min(upStops.isEmpty() ? Integer.MAX_VALUE : upStops.first(),
                                           downStops.isEmpty() ? Integer.MAX_VALUE : downStops.first()); }
    public int size()    { return upStops.size() + downStops.size(); }
}
```

**Trace it once to believe it.** Car at floor 3 going up. Up stops `{5, 9}`, down stops `{12, 2}`.

```
at 3, UP:   ceiling(3) in up = 5        -> stop at 5, serve UP
at 5, UP:   ceiling(5) in up = 9        -> stop at 9, serve UP
at 9, UP:   nothing above in up;
            down.last() = 12            -> travel UP to 12, serve DOWN
at 12, DOWN: floor(12) in down = 2      -> stop at 2, serve DOWN
at 2, DOWN: nothing left                -> IDLE
```

The car travels 3 to 12 to 2: no zigzag, and it turned at 12 rather than at floor 40.

**Two refinements that a real controller needs, and that an interview answer should mention:**

**The committable floor.** A car travelling at speed cannot stop at the next floor if it is already inside the braking distance. Real controllers track the nearest floor the car can still stop at, and a new call for a floor the car has already committed past joins the next sweep. In this design that is a property of the `Motor` adapter: `FloorReached` events arrive at the decision point for each floor, not when the car is level with it.

**Fairness.** Pure LOOK inside one car does not starve anyone, because the car must eventually reverse. Section 94.1's starvation came from the group level: the dispatcher kept assigning new calls to a car that was already heavily loaded, while the floor-34 call sat behind them. The fix lives in the cost function (Section 94.5.6), which adds a penalty for the age of the oldest call a car already holds, and in a hard rule that any call older than the fairness bound is reassigned to the car with the lowest estimated time regardless of other cost terms.

### 94.5.6 Dispatching across cars: Strategy, with a cost function

"Send the nearest car" fails in two ways. It ignores the car's direction (the nearest car may be travelling away), and it ignores the stops the car has already promised, so every call goes to the same few cars and they bunch.

**The better question is: which car will reach this call soonest, counting everything it has already committed to?**

```java
/** Immutable, so the controller can read it from any thread without locks. */
public record CarSnapshot(
        int carId,
        int floor,
        Direction direction,
        CarState state,
        int highestStop,
        int lowestStop,
        int pendingStops,
        double loadFactor,
        Duration oldestCallAge) {

    public boolean available() {
        return state != CarState.OUT_OF_SERVICE;
    }
}

public interface DispatchStrategy {
    /** Returns the id of the car that should serve this call. */
    int choose(HallCall call, List<CarSnapshot> cars);
}
```

```java
public final class EstimatedTimeStrategy implements DispatchStrategy {

    private static final double SECONDS_PER_FLOOR = 1.5;
    private static final double SECONDS_PER_STOP  = 10.0;   // decelerate, doors, dwell, close
    private static final double BYPASS_LOAD       = 0.8;    // full cars do not stop for hall calls
    private static final double AGE_WEIGHT        = 0.5;    // fairness: penalise cars holding old calls

    @Override
    public int choose(HallCall call, List<CarSnapshot> cars) {
        return cars.stream()
            .filter(CarSnapshot::available)
            .filter(c -> c.loadFactor() < BYPASS_LOAD)
            .min(Comparator.comparingDouble(c -> cost(c, call)))
            .map(CarSnapshot::carId)
            .orElseThrow(() -> new NoCarAvailableException(call));
    }

    double cost(CarSnapshot car, HallCall call) {
        return eta(car, call) + AGE_WEIGHT * car.oldestCallAge().toSeconds();
    }

    /** An estimate, not a simulation. It only has to rank cars correctly. */
    double eta(CarSnapshot car, HallCall call) {
        int from = car.floor();
        int to = call.floor();

        if (car.direction() == Direction.IDLE) {
            return Math.abs(to - from) * SECONDS_PER_FLOOR;
        }

        boolean ahead   = car.direction() == Direction.UP ? to >= from : to <= from;
        boolean sameWay = car.direction() == call.direction();

        if (ahead && sameWay) {
            // On the way: only the stops between here and there delay it.
            // Approximated as a share of pending stops proportional to distance.
            int span = Math.max(1, Math.abs(car.highestStop() - car.lowestStop()));
            double stopsOnTheWay = car.pendingStops() * Math.min(1.0, (double) Math.abs(to - from) / span);
            return Math.abs(to - from) * SECONDS_PER_FLOOR + stopsOnTheWay * SECONDS_PER_STOP;
        }

        // Must finish the current sweep, turn, and come back.
        int turn = car.direction() == Direction.UP
            ? Math.max(Math.max(car.highestStop(), from), to)
            : Math.min(Math.min(car.lowestStop(), from), to);
        int distance = Math.abs(turn - from) + Math.abs(turn - to);
        return distance * SECONDS_PER_FLOOR + car.pendingStops() * SECONDS_PER_STOP;
    }
}
```

**Read the cost terms as the fixes for Section 94.1:**

```
distance and direction        -> the nearest car going AWAY is no longer chosen
pending stops x 10 s          -> busy cars look expensive, so load spreads: no bunching
load factor bypass            -> a full car does not stop for people who cannot board
oldest call age penalty       -> a car sitting on an old call is not given more work
```

**Traffic modes swap the strategy, not the cars.** At up-peak almost every call is "lobby, going up", and a cost function built for two-way traffic is the wrong tool. A common technique is **zoning**: divide the upper floors into contiguous zones and dedicate cars to them, so each car's round trip has fewer, closer stops.

```java
public final class UpPeakZoningStrategy implements DispatchStrategy {

    private final List<FloorRange> zones;          // e.g. 2-14, 15-27, 28-40
    private final Map<Integer, Integer> zoneOfCar; // car id -> zone index
    private final DispatchStrategy fallback;       // for calls outside the up-peak pattern

    @Override
    public int choose(HallCall call, List<CarSnapshot> cars) {
        if (call.floor() == Building.LOBBY && call.direction() == Direction.UP) {
            // The car at or nearest the lobby loads next. The lobby indicator
            // shows which zone it serves, so passengers for other zones wait
            // for their own car, and each car makes fewer, closer stops.
            return cars.stream()
                .filter(CarSnapshot::available)
                .min(Comparator.comparingInt(c -> Math.abs(c.floor() - Building.LOBBY)))
                .map(CarSnapshot::carId)
                .orElseThrow(() -> new NoCarAvailableException(call));
        }
        // Elsewhere: prefer cars whose zone covers this floor, and let the
        // general cost function rank them.
        List<CarSnapshot> inZone = cars.stream()
            .filter(c -> zones.get(zoneOfCar.get(c.carId())).contains(call.floor()))
            .toList();
        return fallback.choose(call, inZone.isEmpty() ? cars : inZone);
    }
}

public final class TrafficModeSelector {

    private final DispatchStrategy twoWay;
    private final DispatchStrategy upPeak;
    private final LobbyArrivalMeter meter;   // arrivals per minute at the lobby

    public DispatchStrategy current() {
        // Detect up-peak from measured traffic, not only from the clock:
        // a public holiday or a fire drill makes clock-based switching wrong.
        return meter.upwardShareLastFiveMinutes() > 0.8 ? upPeak : twoWay;
    }
}
```

**Destination dispatch goes further.** Passengers enter their destination at a keypad in the lobby instead of pressing UP, and the controller tells them which car to take. Because the controller now knows destinations before boarding, it can group people going to nearby floors into the same car.

```
Conventional up-peak:  12 people board car A, press 12 different floors
                       -> 12 stops on the way up, long round trip

Destination dispatch:  12 people told: car A for 20-23, car B for 24-27, ...
                       -> 3 or 4 stops per car, much shorter round trips
```

In this design destination dispatch is one more `DispatchStrategy` plus a different input type (`DestinationCall(fromFloor, toFloor)`), which the car turns into one hall stop and one car stop. **No car code changes, which is the test from Chapter 3 that the seam is in the right place.**

### 94.5.7 Concurrency: one thread per car, commands in a queue

Section 94.1's safety event is the textbook shared-state race. Two threads, the door sensor callback and the dwell timer, both mutated the car:

```java
// THE BUG. Two threads, one mutable object, a check-then-act gap.
public void onDwellTimeout() {            // timer thread
    if (doorState == CLOSED) motor.move(direction);   // reads CLOSED...
}
public void onObstruction() {             // sensor thread
    doorState = OPENING;                   // ...while this runs in between
    doors.open();
}
```

Adding `synchronized` to every method would work, but it spreads locking throughout the class and invites the next developer to forget one. **The cleaner design removes shared mutable state entirely**: every event becomes a message, and one thread per car processes messages in order.

```java
public sealed interface CarCommand {
    record AssignHallCall(HallCall call) implements CarCommand { }
    record CarButtonPressed(int floor) implements CarCommand { }
    record FloorReached(int floor) implements CarCommand { }
    record DoorsOpened() implements CarCommand { }
    record DoorsClosed() implements CarCommand { }
    record DoorObstructed() implements CarCommand { }
    record DwellElapsed(long generation) implements CarCommand { }
    record TakeOutOfService(String reason) implements CarCommand { }
    record ReturnToService() implements CarCommand { }
}
```

```java
public final class ElevatorCar implements Runnable {

    private static final Duration DWELL = Duration.ofSeconds(3);
    private static final int MAX_REOPENS = 5;

    private final int id;
    private final Motor motor;
    private final DoorOperator doors;
    private final LoadSensor loadSensor;
    private final ScheduledExecutorService timers;
    private final List<CarListener> listeners;
    private final BlockingQueue<CarCommand> inbox = new LinkedBlockingQueue<>();
    private final AtomicReference<CarSnapshot> snapshot = new AtomicReference<>();
    private final Clock clock;

    // ---- Mutated ONLY by this car's own thread. No locks needed. ----
    private final StopPlanner planner = new StopPlanner();
    private final Map<HallCall, Instant> hallCallSince = new HashMap<>();
    private int floor;
    private Direction direction = Direction.IDLE;
    private CarState state = CarState.IDLE;
    private long dwellGeneration;
    private int reopens;

    public ElevatorCar(int id, int startFloor, Motor motor, DoorOperator doors,
                       LoadSensor loadSensor, ScheduledExecutorService timers,
                       List<CarListener> listeners, Clock clock) {
        this.id = id;
        this.floor = startFloor;
        this.motor = motor;
        this.doors = doors;
        this.loadSensor = loadSensor;
        this.timers = timers;
        this.listeners = List.copyOf(listeners);
        this.clock = clock;
        publishSnapshot();
    }

    /** Safe from any thread: buttons, sensors, timers, the controller. */
    public void submit(CarCommand command) { inbox.add(command); }

    /** Safe from any thread: an immutable copy, replaced atomically. */
    public CarSnapshot snapshot() { return snapshot.get(); }

    @Override
    public void run() {
        while (!Thread.currentThread().isInterrupted()) {
            try {
                handle(inbox.take());
                publishSnapshot();
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
    }

    private void handle(CarCommand command) {
        switch (command) {
            case CarCommand.AssignHallCall a -> {
                if (state == CarState.OUT_OF_SERVICE) {
                    // Chosen from a stale snapshot. Bounce the call straight back.
                    listeners.forEach(l -> l.onOutOfService(id, Set.of(a.call())));
                    return;
                }
                planner.addHallCall(a.call());
                hallCallSince.putIfAbsent(a.call(), clock.instant());
                if (state == CarState.IDLE) proceed();
            }
            case CarCommand.CarButtonPressed p -> {
                planner.addCarCall(p.floor(), floor);
                if (state == CarState.IDLE) proceed();
            }
            case CarCommand.FloorReached f       -> onFloorReached(f.floor());
            case CarCommand.DoorsOpened d        -> onDoorsOpened();
            case CarCommand.DwellElapsed d       -> onDwellElapsed(d.generation());
            case CarCommand.DoorObstructed o     -> onObstructed();
            case CarCommand.DoorsClosed c        -> { transition(CarState.IDLE); proceed(); }
            case CarCommand.TakeOutOfService t   -> takeOutOfService();
            case CarCommand.ReturnToService r    -> transition(CarState.IDLE);
        }
    }
```

The movement and door logic, which can now be read top to bottom without thinking about threads:

```java
    private void proceed() {
        Optional<Stop> next = planner.next(floor, direction);
        if (next.isEmpty()) {
            direction = Direction.IDLE;
            return;                                   // stays IDLE
        }
        Stop stop = next.get();
        if (stop.floor() == floor) {
            arriveAt(stop);
            return;
        }
        direction = stop.floor() > floor ? Direction.UP : Direction.DOWN;
        transition(CarState.MOVING);                  // throws if doors are not closed
        motor.travelOneFloor(direction);              // hardware will send FloorReached
    }

    private void onFloorReached(int reached) {
        floor = reached;
        listeners.forEach(l -> l.onFloorChanged(id, floor));
        // Re-plan at every floor: calls may have arrived while we travelled.
        Optional<Stop> next = planner.next(floor, direction);
        if (next.isPresent() && next.get().floor() == floor) {
            motor.stopAtNextFloor();
            arriveAt(next.get());
        } else if (next.isPresent()) {
            direction = next.get().floor() > floor ? Direction.UP : Direction.DOWN;
            motor.travelOneFloor(direction);
        } else {
            motor.stopAtNextFloor();
            direction = Direction.IDLE;
            transition(CarState.IDLE);
        }
    }

    private void arriveAt(Stop stop) {
        planner.remove(stop);
        direction = planner.isEmpty() ? Direction.IDLE : stop.serve();
        hallCallSince.remove(new HallCall(floor, stop.serve()));
        reopens = 0;
        transition(CarState.DOORS_OPENING);
        doors.open();
        // Lanterns show the direction; the controller clears the hall call.
        listeners.forEach(l -> l.onArrived(id, floor, stop.serve()));
    }

    private void onDoorsOpened() {
        transition(CarState.DOORS_OPEN);
        scheduleDwell();
    }

    private void scheduleDwell() {
        long generation = ++dwellGeneration;
        timers.schedule(() -> submit(new CarCommand.DwellElapsed(generation)),
                        DWELL.toMillis(), TimeUnit.MILLISECONDS);
    }

    private void onDwellElapsed(long generation) {
        // A stale timer from before a reopen must not close the doors early.
        if (generation != dwellGeneration || state != CarState.DOORS_OPEN) return;
        transition(CarState.DOORS_CLOSING);
        doors.close();
    }

    private void onObstructed() {
        if (state != CarState.DOORS_CLOSING) return;
        if (++reopens > MAX_REOPENS) {
            // Real controllers switch to "nudging": close slowly with a buzzer.
            listeners.forEach(l -> l.onNudging(id));
            doors.closeSlowly();
            return;
        }
        transition(CarState.DOORS_OPENING);
        doors.open();
    }

    private void takeOutOfService() {
        if (state == CarState.MOVING) {
            // Never stop mid-shaft: make the next floor a stop.
            planner.addCarCall(direction == Direction.UP ? floor + 1 : floor - 1, floor);
        }
        if (state != CarState.IDLE && state != CarState.DOORS_OPEN) {
            // Moving, or doors in motion: let that finish, then try again.
            timers.schedule(() -> submit(new CarCommand.TakeOutOfService("deferred")),
                            1, TimeUnit.SECONDS);
            return;
        }
        // Every pending stop, car calls included. The controller redispatches
        // only the ones it actually assigned to this car and ignores the rest.
        Set<HallCall> orphaned = planner.pendingHallCalls();
        orphaned.forEach(c -> planner.remove(new Stop(c.floor(), c.direction())));
        hallCallSince.clear();
        transition(CarState.OUT_OF_SERVICE);
        // Section 94.1's lost calls: hand them back so they are reassigned.
        listeners.forEach(l -> l.onOutOfService(id, orphaned));
    }

    private void transition(CarState next) {
        if (next == CarState.MOVING && !state.doorsClosed()) {
            throw new IllegalStateException(
                "Car " + id + " asked to move while " + state);
        }
        if (!state.canTransitionTo(next)) {
            throw new IllegalStateException(
                "Car " + id + ": illegal transition " + state + " -> " + next);
        }
        if (state != next) {
            state = next;
            listeners.forEach(l -> l.onStateChanged(id, next));
        }
    }

    private void publishSnapshot() {
        Duration oldest = hallCallSince.values().stream()
            .min(Comparator.naturalOrder())
            .map(t -> Duration.between(t, clock.instant()))
            .orElse(Duration.ZERO);
        snapshot.set(new CarSnapshot(id, floor, direction, state,
            planner.highest(), planner.lowest(), planner.size(),
            loadSensor.fractionOfRatedLoad(), oldest));
    }
}
```

**What this structure buys:**

```
Only one thread ever mutates floor, direction, state, or the planner.
  -> no locks, no data races, no check-then-act gaps

Every event, from any source, is serialised through the inbox.
  -> the dwell timer and the obstruction sensor cannot interleave;
     they are processed one after the other, in arrival order

The controller reads an immutable snapshot published via AtomicReference.
  -> it never sees a half-updated car, and never blocks the car

Timers carry a generation number.
  -> a stale timer from before a reopen is recognised and ignored
```

This is the **actor model** in miniature, and it is the same reasoning as Chapter 24's single-writer principle for stateful services. The cost is that every interaction is asynchronous: the controller cannot ask a car a question and wait for the answer, which is why snapshots exist.

**The software interlock is not the last line, and must not behave as if it were.** Real elevators have a hardware safety circuit (door contacts wired in series) that physically prevents motion with a door open. The `transition` check is defence in depth: it turns a software bug into a loud exception and a car taken out of service, instead of a command the hardware has to refuse.

### 94.5.8 The group controller: deduplication and reassignment

```java
@Component
public class GroupController implements CarListener {

    private final Map<Integer, ElevatorCar> cars;
    private final TrafficModeSelector modes;
    private final HallLamps lamps;

    // Which car holds each outstanding hall call. Written from the button
    // thread and from car threads, so it must be concurrent.
    private final ConcurrentMap<HallCall, Integer> assigned = new ConcurrentHashMap<>();

    public GroupController(List<ElevatorCar> cars, TrafficModeSelector modes, HallLamps lamps) {
        this.cars = cars.stream().collect(Collectors.toUnmodifiableMap(
            c -> c.snapshot().carId(), c -> c));
        this.modes = modes;
        this.lamps = lamps;
    }

    /** Called for EVERY press. People press four or five times. */
    public void onHallButton(HallCall call) {
        if (assigned.containsKey(call)) return;          // cheap fast path for repeats
        dispatch(call);
    }

    private void dispatch(HallCall call) {
        List<CarSnapshot> snapshots = cars.values().stream()
            .map(ElevatorCar::snapshot).toList();
        int carId = modes.current().choose(call, snapshots);

        // putIfAbsent is the idempotency check: of two racing presses,
        // exactly one wins and exactly one car receives the call.
        if (assigned.putIfAbsent(call, carId) == null) {
            cars.get(carId).submit(new CarCommand.AssignHallCall(call));
            lamps.light(call);
        }
    }

    @Override
    public void onArrived(int carId, int floor, Direction served) {
        HallCall call = new HallCall(floor, served);
        // Two-argument remove: clear it only if THIS car still holds it.
        if (assigned.remove(call, carId)) {
            lamps.clear(call);
        }
    }

    @Override
    public void onOutOfService(int carId, Set<HallCall> orphaned) {
        for (HallCall call : orphaned) {
            if (assigned.remove(call, carId)) {
                dispatch(call);                           // Section 94.1's lost calls
            }
        }
    }

    /** Safety net: any call older than the fairness bound is reassigned. */
    @Scheduled(fixedDelay = 5_000)
    public void reassignStaleCalls() { /* compare call age with the bound, redispatch */ }
}
```

Each line answers one of Section 94.1's faults:

| Fault | Fix |
|---|---|
| Duplicate dispatch from repeated presses | `assigned.putIfAbsent`: the hall call is the idempotency key (Chapter 20) |
| Calls lost when a car left service | The car hands back its calls; the controller redispatches them |
| A call cleared by the wrong car | `remove(call, carId)` only clears it if that car holds it |
| Starvation | Age penalty in the cost function plus a periodic stale-call sweep |
| Bunching | Cost function counts committed stops, not just distance |

### 94.5.9 Testing with a simulated building

You cannot test a scheduling change on a real tower at 08:45 on a Monday. **The `Motor` and `DoorOperator` interfaces exist as much for simulation as for vendor portability.**

```java
/** A fake motor that reports FloorReached after a simulated travel time. */
public final class SimulatedMotor implements Motor {

    private final SimulatedClock clock;
    private final Supplier<ElevatorCar> car;
    private int position;

    @Override
    public void travelOneFloor(Direction direction) {
        int target = position + (direction == Direction.UP ? 1 : -1);
        clock.after(Duration.ofMillis(1500), () -> {
            position = target;
            car.get().submit(new CarCommand.FloorReached(target));
        });
    }

    @Override
    public void stopAtNextFloor() { /* nothing to simulate: travel is per floor */ }
}
```

With a simulated clock you can replay a recorded morning of 2,400 arrivals in a few seconds of CPU time, compare average and maximum wait for two strategies, and assert on invariants for every event:

```java
@Test
void doors_never_open_while_moving_under_a_full_morning_peak() {
    var building = SimulatedBuilding.of(40, 6, new EstimatedTimeStrategy());
    var violations = new InvariantRecorder();
    building.addListener(violations);

    building.replay(TrafficTraces.mondayUpPeak());

    assertThat(violations.doorOpenWhileMoving()).isZero();
    assertThat(violations.lostCalls()).isZero();
    assertThat(building.stats().maxWait()).isLessThan(Duration.ofSeconds(120));
}
```

**This is how Section 94.1's controller should have been accepted:** not on a quiet Sunday, but against a replayed peak with assertions on safety, lost calls, and the fairness bound.

## 94.6 Architecture Diagram

```mermaid
graph TB
    HB[Hall buttons<br/>40 floors x UP/DOWN] -->|HallCall| GC[GroupController<br/>assigned: ConcurrentMap<br/>putIfAbsent = idempotency]
    TM[TrafficModeSelector] --> GC
    TM --> S1[EstimatedTimeStrategy]
    TM --> S2[UpPeakZoningStrategy]
    GC -->|reads immutable snapshots| SN[CarSnapshot x 6]
    GC -->|AssignHallCall| Q1[Car 1 inbox]
    GC -->|AssignHallCall| Q2[Car 2..6 inbox]
    CB[Car buttons] -->|CarButtonPressed| Q1
    HW[Floor, door, load sensors<br/>dwell timers] -->|events| Q1
    Q1 --> C1[ElevatorCar 1<br/>ONE thread<br/>CarState + StopPlanner]
    C1 --> M[Motor adapter]
    C1 --> D[DoorOperator adapter]
    C1 -->|onArrived, onOutOfService| GC
    C1 --> OBS[Observers:<br/>displays, lanterns, monitoring]
    SAFE[Hardware safety circuit<br/>independent of software] -.-> M
```

```
   hall buttons ---> GroupController ---- TrafficModeSelector
                     | assigned map        |-- EstimatedTimeStrategy
                     | (putIfAbsent)       |-- UpPeakZoningStrategy
                     |
        reads snapshots (immutable)        on arrive: remove(call, carId)
                     |                     on out of service: REDISPATCH
                     v
      +--------------+--------------+------------ ... (6 cars)
      |                             |
   inbox (queue)                 inbox (queue)
      ^   ^   ^                     ^
      |   |   +-- sensors, timers   |
      |   +------ car buttons       |
      |                             |
   ElevatorCar 1: ONE thread     ElevatorCar 2 ...
     CarState (transition table)
     StopPlanner (LOOK, two TreeSets)
      |            |
    Motor     DoorOperator      <-- adapters over vendor hardware
      |            |                (simulated in tests)
   [ hardware safety circuit: refuses motion with doors open ]
```

## 94.7 Request Flow

A passenger on floor 12 presses DOWN twice. Car 3 is chosen, arrives, and the doors are briefly obstructed.

```mermaid
sequenceDiagram
    participant P as Passenger (floor 12)
    participant GC as GroupController
    participant ST as DispatchStrategy
    participant C3 as Car 3 (own thread)
    participant M as Motor
    participant D as Doors

    P->>GC: HallCall(12, DOWN)
    GC->>ST: choose(call, snapshots)
    ST-->>GC: car 3 (lowest estimated time)
    GC->>GC: putIfAbsent(call, 3) wins
    GC->>C3: submit(AssignHallCall)
    P->>GC: HallCall(12, DOWN) again
    GC->>GC: already assigned, ignored
    C3->>C3: planner.next(9, UP) = Stop(12, DOWN)
    C3->>M: travelOneFloor(UP)
    M-->>C3: FloorReached(10), (11), (12)
    C3->>C3: next stop is this floor
    C3->>M: stopAtNextFloor()
    C3->>D: open()
    C3-->>GC: onArrived(3, 12, DOWN)
    GC->>GC: remove(call, 3), clear lamp
    D-->>C3: DoorsOpened
    C3->>C3: schedule DwellElapsed(gen 41)
    Note over C3: dwell elapses, doors start closing
    D-->>C3: DoorObstructed
    C3->>D: open() and schedule DwellElapsed(gen 42)
    Note over C3: a stale gen 41 timer is ignored
    D-->>C3: DoorsClosed
    C3->>C3: transition IDLE, proceed to next stop
```

1. **The press is deduplicated at the controller,** so repeat presses never become extra stops.
2. **The strategy ranks cars by estimated time,** using snapshots it can read without locking any car.
3. **The assignment is a message,** so the car's thread is the only one that adds the stop.
4. **The car re-plans at every floor,** so calls that arrive during travel are picked up if they are ahead.
5. **Arrival clears the hall call only for the car that held it.**
6. **The door sequence is a state machine driven by events and generation-stamped timers,** so an obstruction and a stale timer cannot combine into a move with open doors.

## 94.8 Internal Components

| Component | Responsibility | Failure mode if done naively | Guard |
|---|---|---|---|
| `GroupController` | Assign each hall call to one car | Duplicate dispatch on repeated presses | `putIfAbsent` on the hall call |
| `DispatchStrategy` | Rank cars for a call | Nearest-car rule causes bunching | Cost counts committed stops and direction |
| `TrafficModeSelector` | Pick the active strategy | Clock-based switching wrong on holidays | Switch on measured traffic |
| `ElevatorCar` | Own one car's state | Mutated from many threads | One thread, command inbox |
| `CarState` | Legal transitions | Implicit booleans, illegal combinations | Explicit transition table, checked on every change |
| `StopPlanner` | Order of stops | Zigzag, or travel to the end for nobody | LOOK with two `TreeSet`s |
| `CarSnapshot` | Cross-thread view of a car | Controller reads half-updated state | Immutable record via `AtomicReference` |
| Dwell timer | Close doors after a delay | Stale timer closes doors early | Generation number |
| Out-of-service path | Remove a car safely | Calls lost; car stops mid-shaft | Hand back calls; finish to the next floor first |
| `Motor`, `DoorOperator` | Hardware seam | Vendor lock-in; untestable | Adapter interfaces plus simulation |
| Listeners | Displays and monitoring | Display code inside the car class | Observer interface |
| Hardware safety circuit | Last line of defence | Treated as the only line | Software interlock as well |

## 94.9 Production Example

**Destination dispatch is the published production answer to up-peak.** Schindler's Miconic 10 in the 1990s was among the first commercial destination control systems, and Otis (CompassPlus), KONE (Polaris), and Schindler (PORT) all sell destination dispatch today. The principle is the one in Section 94.5.6: knowing destinations before passengers board lets the controller group them, cutting stops per round trip. Architecturally it is the strongest evidence that dispatch policy is the axis of variation: the cars and their safety logic are the same, and the group controller's strategy is what changed.

**Elevator traffic analysis is a mature engineering field.** Gina Barney's *Elevator Traffic Handbook* and the CIBSE Guide D formalise the quantities used in this chapter: round trip time, interval, average waiting time, and handling capacity (the share of the building population moved in five minutes at up-peak). Office buildings are commonly designed for a handling capacity in the range of roughly 12 to 15 percent of the population in five minutes. Those formulas, not intuition, are how the number of cars in a bank is chosen, and they are the back-of-the-envelope method of Chapter 75 applied to a building.

**The elevator algorithm escaped into operating systems.** Disk scheduling's SCAN and LOOK algorithms are named for exactly this problem: a disk head sweeping across tracks has the same zigzag-versus-sweep trade-off as a car in a shaft. Linux historically called its block I/O schedulers "elevators" (the `elevator=` boot parameter selected among them), and the request-merging and sorting they performed is Section 94.5.5's two-sorted-sets idea applied to sectors.

**Group dispatch has been an optimisation research problem for decades.** Crites and Barto's 1996 paper on reinforcement learning for elevator dispatching is a well-known example, training a dispatcher in simulation against the hand-tuned heuristics of the time. Its relevance to LLD is structural: it is only possible because dispatch sits behind one interface and the building can be simulated, which is Section 94.5.9.

**And the safety architecture is genuinely layered.** Elevator codes such as ASME A17.1 and EN 81 require hardware safety circuits independent of the control software. The control software is designed to never need them, which is the right attitude for any LLD where an invariant matters.

## 94.10 Advantages

- **Safety invariants are structural,** enforced by a transition table that every state change passes through.
- **No shared mutable state** inside a car, so the whole class of races in Section 94.1 cannot occur.
- **Dispatch policy is swappable** per traffic mode, with zero changes to car code.
- **Idempotent hall calls,** so repeated presses cost nothing.
- **No lost calls,** because leaving service hands calls back explicitly.
- **Fairness is bounded,** by both the cost function and a stale-call sweep.
- **Fully simulatable,** so scheduling changes are evaluated on replayed peaks before reaching a building.
- **Hardware-vendor neutral,** through adapter interfaces.

## 94.11 Limitations

- **The cost function is a heuristic.** It ranks cars well under ordinary load and can still make poor choices in unusual patterns.
- **Snapshots are slightly stale.** The controller decides on state that may be a few milliseconds old; two calls in quick succession can both pick the same car.
- **Asynchronous messaging complicates reasoning about "now".** The controller cannot ask a car a question and wait.
- **Per-car threads do not scale to thousands of cars,** though no building has thousands. A shared executor with per-car serial queues fixes it if needed.
- **LOOK is not optimal for every pattern,** only free of zigzag and starvation within one car.
- **Simulation is only as good as the traffic model.** A replayed Monday does not predict a fire drill.
- **Destination dispatch changes the user interface,** and passengers who do not understand it board the wrong car.

## 94.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| One thread per car with an inbox | No locks, no races, sequential reasoning | Asynchronous interactions; snapshots needed | Locks everywhere, or Section 94.1's race |
| Transition table | Illegal states impossible to enter silently | A little ceremony per state change | Safety rests on every developer remembering |
| Transition table vs State pattern | Whole rule set on one screen | Behaviour per state lives in handlers | State classes: more files, better when behaviour differs per state |
| LOOK | No zigzag, no wasted end-of-shaft travel | Not globally optimal | SCAN wastes travel; nearest-first zigzags and starves |
| Cost function dispatch | Spreads load, avoids bunching | Tuning constants; heuristic | Nearest car bunches the fleet |
| Zoning at up-peak | Shorter round trips | Cars idle in a quiet zone | Long round trips with many stops |
| Destination dispatch | Fewest stops per trip | New passenger interface, keypads | Conventional up-peak throughput |
| Immutable snapshots | Lock-free reads by controller | Slight staleness | Controller locks cars, or reads torn state |
| Age penalty | Bounded waits | Sometimes picks a slightly slower car | Starvation of unlucky floors |

**The central trade is between average wait and worst wait.** A pure efficiency objective minimises the average by neglecting a few unlucky floors; a fairness term protects those floors at a small cost to the average. Section 94.1's floor 34 is what you get when only the average is optimised.

## 94.13 Common Mistakes

- **Nearest-car dispatch,** which bunches cars within minutes of the morning peak.
- **Treating each button press as a new call,** producing duplicate stops.
- **No reassignment when a car leaves service,** so its calls are lit and never served.
- **Mutating car state from sensor callbacks and timers directly,** creating check-then-act races.
- **Combining state and direction into one enum,** multiplying states until nobody can audit them.
- **Booleans instead of a state machine** (`isMoving`, `doorOpen`, `isIdle`), allowing combinations that cannot exist physically.
- **One sorted list of stops ignoring direction,** so a DOWN passenger is collected by a car going up.
- **Timers with no generation stamp,** so a stale timer closes doors after a reopen.
- **Stopping a car mid-shaft** when taking it out of service.
- **Switching traffic mode by the clock alone,** wrong on holidays and during drills.
- **Accepting a controller on a quiet day** instead of a replayed peak.
- **Relying on the hardware safety circuit** to catch software bugs.

## 94.14 Interview Questions

**Q: What are the main classes, and who owns what state?**
A group controller owning hall-call assignments, cars owning their floor, direction, door state and stops, a planner per car, a strategy for dispatch, and hardware interfaces. Each piece of state has exactly one writer.

**Q: How does a single car decide which floor to visit next?**
LOOK: continue in the current direction while any stop lies ahead, otherwise reverse. Two sorted sets, one per direction, make every query O(log n).

**Q: Why two sets rather than one list of floors?**
Hall calls are directional. A DOWN passenger must not be collected by a car going up, so up and down stops must be distinguishable.

**Q: How do you choose which car answers a hall call?**
Estimate time to arrival for each available car, counting direction, distance, and committed stops; exclude full and out-of-service cars; add a fairness term for cars holding old calls; pick the minimum. Make it a Strategy so traffic modes can swap it.

**Q: How do you make the design thread safe?**
Give each car a single thread and a command queue so its state has one writer. Publish immutable snapshots for the controller. Use a concurrent map with `putIfAbsent` for assignments.

**Q: A passenger presses the button five times. What happens?**
The first press wins `putIfAbsent`; the rest see the call already assigned and do nothing. The hall call value is the idempotency key.

**Q: A car goes into maintenance with calls assigned. What happens?**
It finishes to the next floor if moving, hands its pending hall calls back, and the controller removes and redispatches each one.

**Q: How do you prevent the doors opening while moving?**
An explicit state machine whose transition function refuses `MOVING` unless doors are closed, every state change going through it, and all events serialised through one thread. Hardware interlocks are a second layer, not the first.

**Q: How would you support destination dispatch?**
A new input type carrying origin and destination, and a new strategy that groups by destination. The car receives one hall stop and one car stop, so car code is unchanged.

**Q: How would you test a new dispatch algorithm?**
Simulated motors and doors with a simulated clock, replaying recorded traffic, asserting on safety invariants, lost calls, average wait and maximum wait, and comparing against the current strategy.

## 94.15 Production Best Practices

- **Write the state machine down as data** and route every change through one checked transition function.
- **Give each car exactly one writer thread,** and turn every input into a message.
- **Publish immutable snapshots** for anything that reads car state from outside.
- **Stamp timers with a generation** and ignore stale ones.
- **Make hall calls idempotent** at the controller.
- **Hand back calls explicitly** when a car leaves service, and sweep for stale calls as a safety net.
- **Include a fairness term** in dispatch, and a hard bound on call age.
- **Put dispatch behind a strategy interface,** and switch on measured traffic, not only the clock.
- **Keep hardware behind adapters,** and build a simulator from day one.
- **Accept changes against replayed peak traffic,** with invariant assertions on every event.
- **Treat hardware safety circuits as defence in depth,** never as the plan.
- **Log every state transition** with car id, floor, and cause, so incidents can be replayed.

## 94.16 Summary

An elevator system is a group controller that assigns hall calls to cars, and a set of cars that each run their own state machine and stop schedule. Section 94.1's controller failed on its first busy morning in five ways, and every one was a low level design fault inside a box that the architecture diagram showed as a single component.

**The car's correctness comes from structure.** Its states and their legal transitions are written as data, every change passes through one function that checks them, and the rule that a car never moves unless its doors are closed is enforced in that function rather than remembered at each call site. Its state has exactly one writer: buttons, sensors, timers and the controller all send messages to the car's inbox, and the car's own thread handles them one at a time. That single decision removes the race that produced Section 94.1's safety event, and generation-stamped timers remove the subtler version where a stale dwell timer acts after a reopen.

**Each car orders its stops with LOOK**, using two sorted sets so that directional hall calls are respected and every scheduling question is a logarithmic lookup. It keeps moving while anything lies ahead and turns as soon as nothing does, which avoids both zigzagging and pointless travel to the end of the shaft.

**The group controller decides which car answers each call**, and the nearest-car rule is the wrong answer because it bunches the fleet. A cost function that estimates time to arrival, counting direction and committed stops, spreads the load; a penalty for old calls and a periodic stale-call sweep bound the worst wait. Dispatch sits behind a strategy interface so up-peak zoning or destination dispatch can replace it without touching the cars, which is the Chapter 3 test that the seam is on the axis that varies.

Two smaller decisions close Section 94.1's remaining faults: the hall call itself is the idempotency key, so repeated presses do nothing, and a car leaving service hands its calls back to be redispatched. Finally, hardware sits behind adapter interfaces, which makes the whole building simulatable, and a controller should be accepted against a replayed peak with safety and fairness assertions rather than on a quiet Sunday.

## 94.17 Quick Revision Notes

- **Two levels:** group controller picks WHICH car; each car picks the ORDER of its stops.
- **Car state as an explicit transition table.** Every change through one checked function. **Never MOVING unless doors closed.**
- **State and direction are separate axes.** Do not multiply them into one enum.
- **LOOK:** keep going while anything is ahead, reverse when nothing is. **Two `TreeSet`s:** up stops and down stops.
- **Hall calls are directional;** car calls go in whichever set matches their position.
- **One thread per car, commands in a queue.** No shared mutable state, no locks.
- **Immutable `CarSnapshot` via `AtomicReference`** for the controller to read.
- **Generation-stamped timers** so stale dwell timers are ignored.
- **Dispatch = Strategy.** Cost = estimated time to arrival: distance, direction, committed stops, load bypass, age penalty.
- **Nearest-car dispatch bunches the fleet.**
- **`putIfAbsent(call, carId)` makes repeated presses idempotent.** `remove(call, carId)` clears only the right car's call.
- **Out of service: finish to the next floor, hand calls back, redispatch.**
- **Traffic modes:** up-peak zoning, destination dispatch, two-way. Switch on measured traffic.
- **Motor and doors behind adapters;** simulate and replay peaks before accepting changes.
- **Hardware safety circuit is defence in depth,** not the design.

## 94.18 Mini Quiz

1. Why does "send the nearest car" produce bunching?
2. Why does the planner use two sorted sets rather than one?
3. A car is at floor 6 going up with up stops `{8}` and down stops `{3, 15}`. List the order of stops.
4. Why does each car get its own thread and inbox rather than synchronized methods?
5. What goes wrong without a generation number on the dwell timer?
6. A technician takes a moving car out of service. What should happen, step by step?
7. Why should traffic mode switch on measured traffic rather than the clock?

**Answers**

1. Because the nearest-car rule ignores how much work each car has already committed to. When a cluster of calls arrives, the car nearest to each one is often the same car or a neighbouring one, so cars converge on the busiest region and end up travelling together. Once they are together, every subsequent call has several equally near cars, and they all head the same way, so the pack persists and the building sees long gaps followed by several cars at once. A cost function that adds a penalty per committed stop makes a busy car look expensive, so the next call goes to a car with spare capacity, and the fleet spreads out over time instead of converging.

2. Because hall calls carry a direction and car calls do not, and the distinction changes behaviour. A passenger on floor 12 who pressed DOWN should be collected only by a car that will leave floor 12 going down. If both directions were in one set, a car sweeping upward would stop at 12, the passenger would board, and they would ride to the top of the sweep before coming back down, which is slower for them and adds a stop for everyone else. Two `TreeSet`s also give every scheduling question a direct, logarithmic answer: next up stop at or above here is `ceiling`, next down stop at or below is `floor`, and the turning points are `first` and `last`.

3. Floor 8 (serving up), then floor 15 (the car continues up because the highest down stop is above it, and serves 15 going down), then floor 3 (serving down), then idle. At 6 going up, `ceiling(6)` in the up set is 8. At 8 nothing remains above in the up set, so the planner takes the highest down stop, 15, and travels up to reach it. At 15 the car now serves downward, and `floor(15)` in the down set is 3. After 3 both sets are empty. The car never zigzags and turns exactly at the highest floor anyone needs.

4. Because the car's state is touched by many independent sources, and locks spread across every method are fragile: one forgotten `synchronized`, or a check-then-act pair split across two locked methods, reintroduces the race. Serialising every event through one queue consumed by one thread means only that thread ever reads or writes the car's floor, direction, state, and stops, so no interleaving between, say, an obstruction signal and a dwell timer is possible: they are processed one after the other. The design cost is that the outside world cannot synchronously query the car, which is why it publishes an immutable snapshot after each command for the controller to read lock-free.

5. A stale timer can close the doors early. Doors open, a three-second dwell timer is scheduled, someone breaks the beam during closing, the car reopens and schedules a new dwell timer. The original timer then fires and, without a way to tell it apart from the new one, triggers closing while passengers are still boarding, or worse, contributes to a sequence that ends in a move request with the doors not closed. A generation number incremented on every scheduling lets the handler discard any timer whose generation is not the current one, which costs one `long` and removes the whole class of bug.

6. The command is queued like any other, and when the car handles it, it checks its state. A moving car must not stop mid-shaft, so it adds a stop at the next floor in its direction of travel and defers the out-of-service command. Once it has stopped and the doors have cycled, it collects all pending hall calls from its planner, removes them, transitions to `OUT_OF_SERVICE`, and notifies its listeners with the set of orphaned calls. The controller removes each call from its assignment map only if that car still holds it, then dispatches it again using current snapshots, which exclude the out-of-service car. Car calls belong to passengers inside the car and are simply cleared once they exit.

7. Because the clock is a proxy for the real condition, and the proxy fails exactly when it matters. On a public holiday, the 08:30 switch to up-peak zoning dedicates cars to zones nobody is travelling to; during a fire drill or a large event, a down-peak happens at an hour the schedule calls two-way. Measuring the share of recent calls that originate at the lobby going up detects up-peak whenever it actually occurs. The clock can still be used as a prior or a tie-breaker, but the selector should be driven by observed traffic.

## 94.19 Hands-on Exercise

**Part 1: build the planner.** Implement `StopPlanner` with two `TreeSet`s. Write table-driven tests covering the trace in Section 94.5.5, a car idle at the lobby, a DOWN call above an upward-moving car, and an UP call below it.

**Part 2: build one car with a simulated motor and doors.** Implement the command inbox, the transition table, and generation-stamped dwell timers. Write a test that sends an obstruction followed by a stale timer and asserts the doors do not close early.

**Part 3: break it deliberately.** Replace the inbox with direct method calls from a timer thread and a sensor thread. Run 10,000 randomised door sequences and count how often a move is requested with doors not closed. Restore the inbox and confirm the count is zero.

**Part 4: dispatch.** Implement nearest-car and the estimated-time strategy. Simulate a 40-floor, 6-car building with 2,400 lobby arrivals over 30 minutes. Plot average and maximum wait for both, and look for bunching by charting car positions over time.

**Part 5: fairness.** Remove the age penalty and construct a traffic pattern that starves an upper floor. Add the penalty and the stale-call sweep, and confirm maximum wait stays under the bound.

**Part 6: failure.** Take a car out of service at minute 11 of the simulation while it is moving. Assert that it stops at a floor, that no hall call is lost, and that every orphaned call is served by another car.

**Part 7: destination dispatch.** Add a `DestinationCall` input and a grouping strategy. Compare stops per round trip and average time to destination against conventional up-peak. Count how many files outside the dispatch package you modified; the answer should be one or two.

## 94.20 Further Reading

- Gina Barney, *Elevator Traffic Handbook: Theory and Practice*, the standard reference for round trip time, interval, and handling capacity.
- CIBSE Guide D, *Transportation Systems in Buildings*, for design targets and up-peak analysis.
- Robert Crites and Andrew Barto, "Improving Elevator Performance Using Reinforcement Learning" (NeurIPS 1996), for dispatch as an optimisation problem trained in simulation.
- Gamma, Helm, Johnson, Vlissides, *Design Patterns*, for State, Strategy, Observer, and Adapter.
- Brian Goetz et al., *Java Concurrency in Practice*, for confinement, immutability, and safe publication, the three ideas behind Section 94.5.7.
- The operating systems literature on disk scheduling (SCAN, LOOK, C-SCAN), for the same algorithm applied to a disk head.
- Manufacturer documentation on destination dispatch (Otis CompassPlus, KONE Polaris, Schindler PORT) for how the concept is presented to passengers.
- Chapter 3 for the LLD method used here, Chapter 20 for idempotency, Chapter 24 for the single-writer principle, Chapter 75 for capacity estimation, Chapter 83 for Strategy and Observer, Chapter 84 for Adapter, Chapter 86 for class and sequence diagrams, and Chapter 95 for a full State pattern implementation.

---

**Next chapter: Chapter 95, Vending Machine.** A smaller machine with a harder money problem: the State pattern implemented in full, making change with a limited supply of coins, authorising cards before dispensing, and recovering correctly when the power fails halfway through a sale.
