# Chapter 93: Snake Game

## 93.1 Problem Statement

A game portal ships Snake: a 30 by 30 grid, 900 cells, the snake moving one cell every 120 milliseconds, a global leaderboard backed by a Spring Boot service. The game logic is Java, shared between the desktop client and the server. It took a week, and it is fun.

**Within a month, five bugs have names in the support queue.**

**"The snake goes faster on my new monitor."** The update ran once per rendered frame. On a 144 Hz display the snake moves 2.4 times faster than on a 60 Hz one, and on a throttled laptop rendering at 30 frames per second it moves at half speed. **The top 50 leaderboard scores all come from machines running at low frame rates**, because the game was simply slower and easier there.

**"I pressed up then left and died."** Moving right, a player presses up and then left within the same 120 millisecond tick. The input handler checks each key against the current direction: up is not the reverse of right, so it is accepted and becomes the current direction; left is not the reverse of up, so it is accepted too. The snake, which never actually moved up, now reverses into its own neck. **Telemetry shows 11 percent of all deaths happen within one tick of two key presses.**

**"I died chasing my own tail."** Moving into the cell the tail is about to leave is legal in classic Snake. The game checks for self-collision before the tail moves, so the snake collides with a cell that, by the end of the tick, it no longer occupies.

**"The game freezes when I win."** Food is placed by picking random cells until one is free. With 899 of 900 cells filled, that takes 900 attempts on average. **With all 900 filled, it never ends.** The game hangs at the single most satisfying moment it has.

**And roughly one session in 400 crashes** with `ConcurrentModificationException`. The renderer iterates over the snake's body on the UI thread while the game thread is adding a head and removing a tail.

None of these is a hard algorithm. **Each is an LLD decision about time, order, or ownership**: what drives the simulation, in what order the steps of a tick happen, how input is buffered between ticks, which structure answers "is this cell free?", and which thread is allowed to touch which state.

## 93.2 Why This Problem Exists

**Snake is a discrete simulation shown by a continuous renderer.** The game advances in whole steps, one cell at a time, but the screen refreshes at whatever rate the hardware chooses. Tying the two together makes the game's speed a property of the hardware.

**Input is asynchronous and faster than the simulation.** A player can press two or three keys inside a single tick. The game must decide what those presses mean in terms of ticks, and "apply each press immediately" is the wrong answer.

**The rules depend on the order of steps within a tick.** Move the head, then remove the tail, or the reverse? Check collision before or after? Grow now or next tick? Each ordering is a different game, and only one is classic Snake.

**Edge cases sit at the boundaries of the board's capacity.** An empty board and a nearly full board need different algorithms for the same operation, and the full board is a real state the game reaches if the player is good.

**And there are at least two threads:** one receiving input and drawing, one advancing the game. Any state that both touch without a protocol will eventually be read halfway through a change.

## 93.3 Real World Analogy

A board game played to a metronome, with a referee and a sketch artist.

**The metronome ticks, and on every tick the snake moves exactly one square.** Not when someone looks at the board, not when the artist finishes a drawing. The metronome alone sets the pace. That is the fixed timestep.

**Players shout directions whenever they like, and the referee writes them on a notepad.** On each tick the referee reads one instruction from the top of the pad. If the player shouts "up, left" quickly, the referee plays "up" on this tick and "left" on the next, and crosses out any instruction that would turn the snake straight back on itself, **judged against the last instruction on the pad, not against where the snake is now.** That is the input buffer.

**On each tick, the tail leaves its square before anyone asks whether the head's new square is free.** The referee knows that the square the tail is vacating is available, unless the snake has just eaten and its tail is staying put.

**The sketch artist draws as often as they like, but only from a photograph the referee takes after each tick.** The artist never looks at the real board while the referee is moving pieces, so a drawing can never show a snake with two heads or half a tail. That is the immutable snapshot passed from the game thread to the renderer.

## 93.4 Simple Explanation

**The data model is three structures and a few fields:**

```
body       Deque<Cell>     head at the front, tail at the back
free       FreeCells       every cell not occupied, O(1) membership and O(1) random pick
input      InputBuffer     up to two planned directions, validated on arrival
direction  Direction       the direction the snake moved on the last tick
food       Cell
growth     int             segments still to add (tail stays put while > 0)
```

**Every tick does the same six steps, in this order:**

```
1. direction = input.next(direction)            take at most ONE planned turn
2. next = head.step(direction)                  apply wall or wrap policy
3. eating = next == food;  if eating: growth += 1
4. if next is not free AND NOT (next == tail AND tail is leaving): GAME OVER
5. move: if growth > 0: growth -= 1  else: free the tail
         then occupy next and push it as the new head
6. if eating: score, place new food in a uniformly random free cell
         (no free cell left: the player has WON)
```

**And the loop runs ticks on a fixed timestep, independent of frames:**

```
accumulate real elapsed time
while accumulated >= tickInterval:   run one tick, subtract tickInterval
render the latest snapshot           as often as the screen wants
```

| Bug from Section 93.1 | Cause | Fix |
|---|---|---|
| Speed depends on monitor | One tick per frame | Fixed timestep with an accumulator |
| Up then left kills | Inputs validated against the current direction | Buffer; validate against the last planned direction; one turn per tick |
| Chasing the tail kills | Collision checked before the tail leaves | Treat the vacating tail cell as free |
| Freeze on win | Rejection sampling for food | Free-cell set with O(1) random pick; no free cell means victory |
| Random crashes | Renderer iterates a list the game mutates | Game thread owns state; renderer reads an immutable snapshot |

## 93.5 Technical Deep Dive

### 93.5.1 Requirements

**Functional:**

- A rectangular grid; the snake starts with length three, moving right.
- Arrow keys or swipes change direction; reversing directly onto the body is impossible.
- Eating food grows the snake by one and adds to the score; new food appears on a free cell.
- Colliding with a wall or with the body ends the game. A "wrap" mode lets the snake pass through edges instead.
- Speed increases as the score rises.
- Pause and resume; restart; a win when the snake fills the board.
- Scores submitted to a global leaderboard.

**Non-functional:**

- **Game speed independent of frame rate and hardware.**
- **No input lost, reordered, or turned into an impossible move.**
- O(1) work per tick regardless of snake length.
- No crashes or torn reads between the input, game, and render threads.
- **Deterministic simulation:** the same seed and the same inputs at the same ticks produce the same game, so replays work and the server can verify scores.
- Game logic testable without a screen, a clock, or threads.

### 93.5.2 Entities

```
A game has a grid, a snake, food, a score, and a state.
The snake is an ordered list of cells and moves in a direction.
The player gives directions; the game reads one per tick.
Food appears on a free cell. Hitting a wall or the snake ends the game.
The loop advances the game on a fixed timestep; the renderer draws snapshots.
```

| Candidate | Keep? | Reason |
|---|---|---|
| `Game` | Yes, aggregate root | Owns the tick and every rule; single-threaded by design |
| `Snake` | Yes | Body deque and pending growth |
| `Cell` | Yes, value object | Immutable coordinate |
| `Direction` | Yes, enum | Four values, with `isOpposite` |
| `Grid` / `FreeCells` | Yes | Occupancy and uniform random free cell, both O(1) |
| `BoundaryPolicy` | Yes, interface | Walls or wrap: a real axis of variation |
| `FoodSpawner` | Yes, interface | Uniform random in production, scripted in tests |
| `InputBuffer` | Yes | The fix for the up-then-left bug; crosses a thread boundary |
| `GameLoop` | Yes | Fixed timestep; the only place real time enters |
| `GameSnapshot` | Yes, immutable record | What the renderer and the network see |
| `GameListener` | Yes, interface | Sound, score display, leaderboard, analytics |
| `Food` | No, it is a `Cell` | Becomes a type only if multiple food kinds are added |
| `SnakeSegment` | No | A segment is a `Cell` in the deque; a class adds nothing |
| `GameManager` | No | Says nothing |

### 93.5.3 Class design

```mermaid
classDiagram
    class Game {
        -Snake snake
        -Grid grid
        -Cell food
        -Direction direction
        -GameState state
        -long tick
        -int score
        +tick()
        +snapshot() GameSnapshot
        +pause()
        +resume()
    }
    class Snake {
        -Deque~Cell~ body
        -int pendingGrowth
        +head() Cell
        +tail() Cell
        +tailLeavesThisTick() boolean
        +advance(Cell next) Cell
        +grow(int n)
    }
    class Grid {
        -FreeCells free
        +isFree(Cell) boolean
        +occupy(Cell)
        +release(Cell)
        +randomFree(RandomGenerator) Optional~Cell~
    }
    class InputBuffer {
        +offer(Direction)
        +next(Direction current) Direction
    }
    class BoundaryPolicy {
        <<interface>>
        +next(Cell head, Direction d) Optional~Cell~
    }
    class WallBoundary
    class WrapBoundary
    class FoodSpawner {
        <<interface>>
        +spawn(Grid) Optional~Cell~
    }
    class GameListener {
        <<interface>>
        +onFoodEaten(int score)
        +onGameOver(GameSnapshot)
    }
    class GameLoop {
        +run()
    }
    class GameSnapshot {
        <<record>>
        +List~Cell~ body
        +Cell food
        +int score
        +GameState state
        +long tick
    }

    Game *-- Snake
    Game *-- Grid
    Game --> InputBuffer
    Game --> BoundaryPolicy
    Game --> FoodSpawner
    Game --> GameListener
    BoundaryPolicy <|.. WallBoundary
    BoundaryPolicy <|.. WrapBoundary
    GameLoop --> Game
    Game ..> GameSnapshot : publishes
```

```
  UI thread                      game thread                       render
  ---------                      -----------                       ------
  key press                      GameLoop (fixed timestep)
     |                              | accumulator >= tickInterval?
     v                              v
  InputBuffer.offer(d) ------>   Game.tick()                       reads latest
  (lock-free queue,                 1. input.next(direction)       GameSnapshot
   never blocks)                    2. BoundaryPolicy.next(head)   (immutable,
                                    3. eating? growth += 1          from an
                                    4. collision (tail exception)   AtomicReference)
                                    5. Snake.advance + Grid             ^
                                    6. FoodSpawner.spawn(Grid)          |
                                    publish snapshot -------------------+
                                    GameListener events (sound, score)

  Game owns: Snake (Deque<Cell>, pendingGrowth), Grid (FreeCells), food, score, state
  Only the game thread ever mutates them.
```

### 93.5.4 The data structures, and why each one

| Question asked every tick | Naive | Chosen | Cost |
|---|---|---|---|
| Add a head, remove a tail | `ArrayList` (remove at 0 shifts everything) | **`ArrayDeque`** | O(1) both ends |
| Is this cell occupied? | `body.contains(cell)` | **`FreeCells` index**, or a `HashSet<Cell>` | O(1) instead of O(n) |
| Pick a random free cell | Random until free | **`FreeCells` swap array** | O(1) always, terminates always |
| Draw the snake | Iterate the live deque | **Immutable snapshot** | O(n) copy per tick, no races |

**The deque holds order; the occupancy structure holds membership.** A snake needs both questions answered quickly: "where are the head and tail?" and "is cell (14, 9) part of the body?" A single structure cannot do both in O(1), so there are two, and the game keeps them in step in exactly one method.

`FreeCells` is the structure that fixes two bugs at once. It keeps the indices of all free cells in the first `size` slots of an array, plus a reverse index from each cell to its slot. Occupying a cell swaps it with the last free slot and shrinks `size`; releasing appends it. Membership is a lookup in the reverse index, and a uniformly random free cell is a random slot below `size`.

```java
/** Every free cell, with O(1) occupy, release, membership, and uniform random pick. */
final class FreeCells {
    private final int width;
    private final int[] cells;        // cells[0..size) are the free cell indices
    private final int[] slotOf;       // cell index -> its slot in `cells`, or -1 if occupied
    private int size;

    FreeCells(int width, int height) {
        this.width = width;
        int n = width * height;
        cells = new int[n];
        slotOf = new int[n];
        for (int i = 0; i < n; i++) { cells[i] = i; slotOf[i] = i; }
        size = n;
    }

    boolean isFree(Cell c) { return slotOf[index(c)] >= 0; }

    void occupy(Cell c) {
        int idx = index(c), slot = slotOf[idx];
        if (slot < 0) throw new IllegalStateException(c + " already occupied");
        int last = cells[size - 1];   // move the last free cell into the vacated slot
        cells[slot] = last;
        slotOf[last] = slot;
        slotOf[idx] = -1;
        size--;
    }

    void release(Cell c) {
        int idx = index(c);
        if (slotOf[idx] >= 0) throw new IllegalStateException(c + " already free");
        cells[size] = idx;
        slotOf[idx] = size;
        size++;
    }

    Optional<Cell> random(RandomGenerator rnd) {
        if (size == 0) return Optional.empty();      // the board is full: a win, not a hang
        int idx = cells[rnd.nextInt(size)];
        return Optional.of(new Cell(idx % width, idx / width));
    }

    int freeCount() { return size; }
    private int index(Cell c) { return c.y() * width + c.x(); }
}
```

**Why not rejection sampling?** Its expected number of attempts is `total / free`. On a 900-cell board with 450 free that is two attempts, which is why it passes every test anyone writes by hand. With one free cell it is 900 attempts per spawn, and with none it never terminates. The cost grows exactly as the player gets good, and the failure is a hang at the moment of victory. **An algorithm whose cost depends on how well the user is doing needs a bound, and `FreeCells` makes the bound O(1).**

**The `IllegalStateException`s are deliberate.** Occupying an occupied cell or releasing a free one means the deque and the occupancy structure have diverged, which is a bug in the tick. Failing loudly in tests is far better than a snake that can pass through a ghost segment in production.

### 93.5.5 The tick, in the only correct order

The value types first:

```java
public record Cell(int x, int y) {
    public Cell step(Direction d) { return new Cell(x + d.dx, y + d.dy); }
}

public enum Direction {
    UP(0, -1), DOWN(0, 1), LEFT(-1, 0), RIGHT(1, 0);

    final int dx, dy;
    Direction(int dx, int dy) { this.dx = dx; this.dy = dy; }

    public boolean isOpposite(Direction o) { return dx == -o.dx && dy == -o.dy; }
}

public enum GameState { READY, RUNNING, PAUSED, GAME_OVER, WON }
```

The snake knows its shape and nothing about the board:

```java
public final class Snake {
    private final Deque<Cell> body = new ArrayDeque<>();   // head first
    private int pendingGrowth;

    Snake(List<Cell> initialHeadFirst) { body.addAll(initialHeadFirst); }

    public Cell head() { return body.peekFirst(); }
    public Cell tail() { return body.peekLast(); }
    public int length() { return body.size(); }

    /** The tail leaves its cell this tick unless the snake is still growing. */
    public boolean tailLeavesThisTick() { return pendingGrowth == 0; }

    public void grow(int segments) { pendingGrowth += segments; }

    /** Moves one cell. Returns the cell vacated by the tail, or null if growing. */
    Cell advance(Cell next) {
        Cell vacated = null;
        if (pendingGrowth > 0) pendingGrowth--;
        else vacated = body.removeLast();
        body.addFirst(next);
        return vacated;
    }

    List<Cell> copyHeadFirst() { return List.copyOf(body); }
}
```

And the tick, which is the heart of the chapter:

```java
public final class Game {

    private final Snake snake;
    private final Grid grid;
    private final InputBuffer input;
    private final BoundaryPolicy boundary;
    private final FoodSpawner spawner;
    private final List<GameListener> listeners;
    private final SpeedCurve speed;

    private Direction direction = Direction.RIGHT;
    private Cell food;
    private GameState state = GameState.READY;
    private long tick;
    private int score;

    // constructor places the snake on the grid and spawns the first food

    /** Called only by the game thread. Never by the UI. */
    public void tick() {
        if (state != GameState.RUNNING) return;
        tick++;

        // 1. At most one planned turn per tick (Section 93.5.6).
        direction = input.next(direction);

        // 2. Where does the head go? Walls end the game; wrap mode never does.
        Optional<Cell> maybeNext = boundary.next(snake.head(), direction);
        if (maybeNext.isEmpty()) { end(GameState.GAME_OVER); return; }
        Cell next = maybeNext.get();

        // 3. Eating decides whether the tail stays, so it comes BEFORE collision.
        boolean eating = next.equals(food);
        if (eating) snake.grow(1);

        // 4. Self-collision, with the tail exception: the cell the tail is leaving
        //    this tick is free by the time the head arrives.
        boolean intoLeavingTail = next.equals(snake.tail()) && snake.tailLeavesThisTick();
        if (!grid.isFree(next) && !intoLeavingTail) { end(GameState.GAME_OVER); return; }

        // 5. Move. Release the tail BEFORE occupying the head: when next == tail,
        //    the reverse order would try to occupy an occupied cell.
        Cell vacated = snake.advance(next);
        if (vacated != null) grid.release(vacated);
        grid.occupy(next);

        // 6. Score and respawn. No free cell means the snake fills the board.
        if (eating) {
            score += 1;
            listeners.forEach(l -> l.onFoodEaten(score));
            Optional<Cell> f = spawner.spawn(grid);
            if (f.isEmpty()) { end(GameState.WON); return; }
            food = f.get();
        }
    }

    public long tickIntervalNanos() { return speed.intervalFor(score).toNanos(); }

    public GameSnapshot snapshot() {
        return new GameSnapshot(snake.copyHeadFirst(), food, score, state, direction, tick);
    }

    private void end(GameState terminal) {
        state = terminal;
        GameSnapshot s = snapshot();
        listeners.forEach(l -> l.onGameOver(s));
    }
}
```

**Read steps 3 to 5 again, because each line answers one of Section 93.1's bugs.**

**Eating is decided before collision** because it changes whether the tail leaves. If the head moves onto food, the tail stays this tick, so the tail's cell is not free. Food is never placed on the snake, so `next` cannot be both food and tail, but a snake that is still growing from earlier food (`pendingGrowth > 0`) also keeps its tail, and the same rule covers both.

**The tail exception is one boolean.** Classic Snake lets the head enter the cell the tail is leaving, because by the end of the tick there is no overlap. Checking `grid.isFree(next)` alone treats the tail as solid and kills the player for a legal move.

**Release before occupy is not style.** When the head moves into the leaving tail's cell, `next` and `vacated` are the same cell. Occupying first would find it already occupied; with a `HashSet`, adding first and removing second would delete the new head from the set and leave a ghost hole in the snake. **The order of two lines decides whether the occupancy structure stays true.**

**The wall check comes from a strategy,** so walls versus wrap-around is configuration, not an `if` inside the tick:

```java
public interface BoundaryPolicy {
    Optional<Cell> next(Cell head, Direction d);
}

public record WallBoundary(int width, int height) implements BoundaryPolicy {
    public Optional<Cell> next(Cell head, Direction d) {
        Cell n = head.step(d);
        boolean inside = n.x() >= 0 && n.x() < width && n.y() >= 0 && n.y() < height;
        return inside ? Optional.of(n) : Optional.empty();
    }
}

public record WrapBoundary(int width, int height) implements BoundaryPolicy {
    public Optional<Cell> next(Cell head, Direction d) {
        Cell n = head.step(d);
        return Optional.of(new Cell(Math.floorMod(n.x(), width), Math.floorMod(n.y(), height)));
    }
}
```

`Math.floorMod` rather than `%` matters: in Java, `-1 % 30` is `-1`, while `Math.floorMod(-1, 30)` is `29`, which is the wrap the player expects when leaving the left edge.

### 93.5.6 Input: the bug that kills people who play well

The up-then-left bug is subtle because each individual check is correct. The mistake is **what each key is checked against.**

```
moving RIGHT. Within one tick the player presses UP, then LEFT.

WRONG: validate against the current direction, and apply immediately.
  UP:   not opposite of RIGHT -> direction = UP
  LEFT: not opposite of UP    -> direction = LEFT
  tick: snake was moving RIGHT and now moves LEFT -> into its own neck. Dead.

RIGHT: validate against the LAST PLANNED direction, apply ONE per tick.
  UP:   not opposite of RIGHT (last planned) -> plan [UP]
  LEFT: not opposite of UP    (last planned) -> plan [UP, LEFT]
  tick 1: UP.  tick 2: LEFT.  A tight U-turn, exactly what the player meant.
```

```java
/**
 * Bridges the UI thread and the game thread. The UI thread only enqueues;
 * the game thread validates and plans. No locks on either side.
 */
public final class InputBuffer {

    private static final int MAX_PLANNED = 2;

    private final Queue<Direction> raw = new ConcurrentLinkedQueue<>();  // UI -> game
    private final Deque<Direction> planned = new ArrayDeque<>();          // game thread only

    /** UI thread. Never blocks, never validates, never touches game state. */
    public void offer(Direction d) { raw.offer(d); }

    /** Game thread, once per tick. Returns the direction for THIS tick. */
    public Direction next(Direction current) {
        Direction d;
        while ((d = raw.poll()) != null) {
            Direction last = planned.isEmpty() ? current : planned.peekLast();
            if (d == last || d.isOpposite(last)) continue;   // no-op or reversal: drop it
            if (planned.size() < MAX_PLANNED) planned.addLast(d);
        }
        return planned.isEmpty() ? current : planned.pollFirst();
    }

    public void clear() { raw.clear(); planned.clear(); }
}
```

**Three choices here, each with a reason.**

**Validation against the last planned direction** is the fix itself. The question is never "is this the reverse of where the snake is going now?" but "is this the reverse of where the snake will be going when this input takes effect?"

**One turn per tick** preserves the player's intent. Pressing up then left is a U-turn that needs two ticks to perform; collapsing it into one tick is what produced the reversal.

**A cap of two planned inputs** keeps the game responsive. An unbounded buffer lets a player mash keys and then watch the snake execute stale instructions for a second, which feels like lag. Two is enough for the fastest legitimate manoeuvre and short enough that the snake always does what the player meant recently.

**The thread boundary is a lock-free queue, and the UI side does nothing else.** All validation happens on the game thread, against state only the game thread owns. The UI thread cannot block on the game, and the game cannot see a half-written input.

### 93.5.7 The game loop: time enters in exactly one place

```java
public final class GameLoop implements Runnable {

    private static final long FRAME_NANOS = 1_000_000_000L / 60;   // render target
    private static final int MAX_TICKS_PER_FRAME = 5;               // spiral-of-death guard

    private final Game game;
    private final AtomicReference<GameSnapshot> latest;
    private volatile boolean running = true;

    public GameLoop(Game game, AtomicReference<GameSnapshot> latest) {
        this.game = game;
        this.latest = latest;
    }

    @Override
    public void run() {
        long previous = System.nanoTime();
        long accumulator = 0;

        while (running) {
            long now = System.nanoTime();
            long elapsed = now - previous;
            previous = now;

            if (game.state() == GameState.RUNNING) {
                accumulator += elapsed;
            } else {
                accumulator = 0;          // paused time must not be "caught up" on resume
            }

            int ticks = 0;
            while (accumulator >= game.tickIntervalNanos() && ticks < MAX_TICKS_PER_FRAME) {
                accumulator -= game.tickIntervalNanos();
                game.tick();
                ticks++;
            }
            if (ticks == MAX_TICKS_PER_FRAME) accumulator = 0;   // fell badly behind: drop it

            latest.set(game.snapshot());  // the renderer reads this, nothing else
            sleepUntil(now + FRAME_NANOS);
        }
    }

    public void stop() { running = false; }

    private static void sleepUntil(long deadline) {
        long remaining = deadline - System.nanoTime();
        if (remaining > 0) LockSupport.parkNanos(remaining);
    }
}
```

**This is the fixed timestep from Glenn Fiedler's well-known article, "Fix Your Timestep!".** Real time accumulates; the simulation consumes it in fixed slices. A 144 Hz machine runs the outer loop more often and finds less than one tick's worth of time each pass; a 30 Hz machine finds more and runs two ticks in one pass. **Both advance the snake exactly once per 120 milliseconds of real time**, which closes Section 93.1's leaderboard bug.

**Two guards turn a correct idea into a robust one.**

**Pause resets the accumulator.** Without that, ten seconds of pause leaves ten seconds in the accumulator, and on resume the loop would try to run 83 ticks at once: the snake teleports across the board and dies before the player's hand is back on the keys.

**A cap on ticks per frame prevents the spiral of death.** If the machine stalls (a garbage collection pause, the laptop lid closing), the accumulator can hold seconds of time. Running all of it makes the next frame late too, which accumulates more, forever. Capping at five ticks and discarding the rest means the game slows down briefly under stress instead of spiralling.

**`Game.tick()` never reads a clock.** It counts ticks. Speed curves, timers, and power-up durations are all expressed in ticks. That single rule is what makes the simulation deterministic, and Section 93.5.10 depends on it.

**For a server-side game**, a `ScheduledExecutorService` with one thread can replace the hand-written loop, since there is no frame to render. The same principles apply: one thread owns the game, ticks are fixed, and late executions are handled deliberately rather than bursting.

### 93.5.8 Threads: one owner, and immutable snapshots for everyone else

| State | Written by | Read by | Mechanism |
|---|---|---|---|
| `Snake`, `Grid`, food, score, state | Game thread only | Game thread only | No sharing at all |
| Raw input | UI thread | Game thread | `ConcurrentLinkedQueue` |
| Latest snapshot | Game thread | Render thread, network | `AtomicReference<GameSnapshot>` of an immutable record |
| Pause and resume requests | UI thread | Game thread | Enqueued as commands, applied on a tick boundary |

```java
public record GameSnapshot(List<Cell> body,          // List.copyOf: unmodifiable
                           Cell food,
                           int score,
                           GameState state,
                           Direction direction,
                           long tick) { }

// Render thread
GameSnapshot s = latest.get();
for (Cell c : s.body()) drawSegment(c);              // cannot throw ConcurrentModificationException
drawFood(s.food());
drawScore(s.score());
```

**This is the single-writer principle from Chapter 3's concurrency section, applied to a game.** The crash in Section 93.1 came from the renderer iterating a live `ArrayDeque` while the game thread modified it. Wrapping every access in `synchronized` would also fix it, at the cost of the renderer and the game blocking each other on every frame. **Copying a few hundred cells into an immutable list once per tick costs microseconds**, and in exchange the renderer can read whenever it likes, a snapshot can be sent over the network or recorded for a replay without further thought, and the game thread never waits for anyone.

**Commands from the UI, such as pause, take the same route as input.** `game.pause()` called directly from the UI thread would mutate `state` from the wrong thread; enqueueing a `PauseCommand` that the game thread applies at the start of its next pass keeps every mutation on one thread.

### 93.5.9 Speed, states, and food as strategies

**Speed is a pure function of score**, expressed so that it never reads a clock:

```java
public record SpeedCurve(Duration start, Duration floor, Duration stepPerFood) {
    public Duration intervalFor(int score) {
        Duration d = start.minus(stepPerFood.multipliedBy(score));
        return d.compareTo(floor) < 0 ? floor : d;
    }
}
// start 120 ms, 2 ms faster per food, never below 50 ms
```

**The game state is a small state machine:**

```
READY --start--> RUNNING --pause--> PAUSED --resume--> RUNNING
                    |
                    +--collision--> GAME_OVER --restart--> READY
                    +--board full-> WON       --restart--> READY
```

An enum with guarded transitions is enough here. A full State pattern, with one class per state, earns its keep only when states have substantially different behaviour, such as a menu, a level transition with animation, and a replay viewer; in this game, `tick()` returning early when not `RUNNING` is the whole of the per-state behaviour.

**Food spawning is a strategy,** which is what makes the game testable:

```java
public interface FoodSpawner {
    Optional<Cell> spawn(Grid grid);
}

/** Production: uniform over free cells, seeded so games can be replayed. */
public record RandomSpawner(RandomGenerator rnd) implements FoodSpawner {
    public Optional<Cell> spawn(Grid grid) { return grid.randomFree(rnd); }
}

/** Tests: food appears exactly where the test says. */
public final class ScriptedSpawner implements FoodSpawner {
    private final Deque<Cell> script;
    public ScriptedSpawner(List<Cell> cells) { this.script = new ArrayDeque<>(cells); }
    public Optional<Cell> spawn(Grid grid) { return Optional.ofNullable(script.pollFirst()); }
}
```

```java
@Test
void head_may_enter_the_cell_the_tail_is_leaving() {
    // A length-4 snake in a 2x2 loop: the head's next cell is the current tail.
    Game game = GameFixtures.loop2x2(new ScriptedSpawner(List.of(new Cell(9, 9))));
    game.start();
    game.tick();
    assertThat(game.snapshot().state()).isEqualTo(GameState.RUNNING);
}

@Test
void up_then_left_in_one_tick_is_a_u_turn_not_a_reversal() {
    Game game = GameFixtures.movingRight(new ScriptedSpawner(List.of(new Cell(0, 0))));
    game.start();
    game.input().offer(Direction.UP);
    game.input().offer(Direction.LEFT);
    game.tick();
    game.tick();
    assertThat(game.snapshot().state()).isEqualTo(GameState.RUNNING);
    assertThat(game.snapshot().direction()).isEqualTo(Direction.LEFT);
}

@Test
void filling_the_board_is_a_win_not_a_hang() {
    Game game = GameFixtures.oneFreeCellLeftWithFoodOnIt();
    game.start();
    assertTimeoutPreemptively(Duration.ofMillis(100), game::tick);
    assertThat(game.snapshot().state()).isEqualTo(GameState.WON);
}
```

**Every one of Section 93.1's gameplay bugs is now a test that runs in milliseconds**, with no window, no clock, and no threads, because the tick is a plain method on a plain object and every source of variation is injected.

### 93.5.10 Determinism, replays, and an honest leaderboard

A leaderboard that accepts `{"score": 9000}` from a client is a leaderboard of whoever edits the request first. **Because the simulation is deterministic, the server can check the score by replaying the game.**

**Three rules make the simulation deterministic:** the random generator is seeded, the tick never reads a clock, and input is recorded as the tick on which each direction was offered. Given the same seed, configuration, and input log, the game produces the same sequence of states on any machine.

```json
{
  "sessionId": "8f6c2b1e-6c1d-4a40-9d1e-0f3b7a2c5d11",
  "claimedScore": 214,
  "inputs": [ {"tick": 3, "dir": "UP"}, {"tick": 3, "dir": "LEFT"},
              {"tick": 17, "dir": "DOWN"} ]
}
```

```java
@RestController
@RequestMapping("/api/snake")
public class ScoreController {

    private final SessionStore sessions;        // seed issued by the server at game start
    private final ReplayVerifier verifier;
    private final Leaderboard leaderboard;

    // constructor omitted

    @PostMapping("/scores")
    public ResponseEntity<ScoreResult> submit(@AuthenticationPrincipal Player player,
                                              @RequestBody ScoreSubmission body) {
        // Single use: a session can be submitted once, and only by its owner.
        GameSession session = sessions.consume(body.sessionId(), player.id())
            .orElseThrow(() -> new ResponseStatusException(HttpStatus.CONFLICT));

        Replay replay = verifier.replay(session.seed(), session.config(), body.inputs());

        // A real game cannot run faster than its own tick schedule allows.
        boolean plausibleDuration =
            replay.minimumRealTime().compareTo(session.elapsedSinceIssued()) <= 0;

        if (replay.score() != body.claimedScore() || !plausibleDuration) {
            return ResponseEntity.unprocessableEntity().build();
        }
        leaderboard.record(player.id(), replay.score(), replay.ticks());
        return ResponseEntity.ok(new ScoreResult(replay.score()));
    }
}
```

```java
public final class ReplayVerifier {
    public Replay replay(long seed, GameConfig config, List<InputEvent> inputs) {
        Game game = GameFactory.create(config, new RandomSpawner(new SplittableRandom(seed)));
        Iterator<InputEvent> it = inputs.iterator();
        InputEvent pending = it.hasNext() ? it.next() : null;
        game.start();
        while (game.state() == GameState.RUNNING && game.tickCount() < config.maxTicks()) {
            // Inputs recorded for tick t were offered before tick t ran.
            while (pending != null && pending.tick() == game.tickCount() + 1) {
                game.input().offer(pending.dir());
                pending = it.hasNext() ? it.next() : null;
            }
            game.tick();
        }
        return new Replay(game.score(), game.tickCount(), config.minimumRealTime(game.tickCount()));
    }
}
```

**The server reuses the exact `Game` class the client runs.** That is the payoff of keeping the game logic free of rendering, clocks, and threads: the same code is a desktop game, a test fixture, and a server-side referee. **The seed comes from the server at game start**, so a player cannot search for a lucky seed offline, and the session is single use. The plausibility check closes the remaining gap: a bot can play perfectly, but it cannot play faster than the tick schedule, and the minimum real time a game of a given length takes is known.

**This does not stop a bot that plays in real time.** It stops forged scores and replayed sessions, which are most cheating. Detecting superhuman play is a statistical problem on top, beyond the LLD. Score submission also belongs behind a per-player rate limit (Chapter 62).

### 93.5.11 An AI player, behind the same interface

The player is a `Controller` that offers directions to the input buffer. A human controller forwards key presses; an AI controller computes a move every tick from the snapshot. Neither the game nor the loop knows the difference.

```java
public interface Controller {
    void onTick(GameSnapshot snapshot, InputBuffer input);
}

/** Chase food by shortest path, but only if the tail is still reachable afterwards. */
public final class GreedySafeController implements Controller {

    private final int width, height;
    public GreedySafeController(int width, int height) { this.width = width; this.height = height; }

    @Override
    public void onTick(GameSnapshot s, InputBuffer input) {
        Set<Cell> blocked = new HashSet<>(s.body().subList(0, s.body().size() - 1)); // tail leaves
        Cell head = s.body().get(0), tail = s.body().get(s.body().size() - 1);

        Optional<Direction> toFood = firstStep(head, s.food(), blocked);
        if (toFood.isPresent() && staysSafe(s, toFood.get())) { input.offer(toFood.get()); return; }

        firstStep(head, tail, blocked).ifPresent(input::offer);   // fall back: follow the tail
    }

    /** Breadth-first search; returns the first move of a shortest path. */
    Optional<Direction> firstStep(Cell from, Cell to, Set<Cell> blocked) {
        Map<Cell, Direction> firstMove = new HashMap<>();
        Deque<Cell> queue = new ArrayDeque<>(List.of(from));
        Set<Cell> seen = new HashSet<>(List.of(from));
        while (!queue.isEmpty()) {
            Cell c = queue.poll();
            if (c.equals(to)) return Optional.ofNullable(firstMove.get(c));
            for (Direction d : Direction.values()) {
                Cell n = c.step(d);
                if (n.x() < 0 || n.y() < 0 || n.x() >= width || n.y() >= height) continue;
                if (blocked.contains(n) || !seen.add(n)) continue;
                firstMove.put(n, c.equals(from) ? d : firstMove.get(c));
                queue.add(n);
            }
        }
        return Optional.empty();
    }

    // staysSafe: simulate the path to the food on a copy and check the new tail is reachable.
}
```

**Breadth-first search on a 900-cell grid is a few microseconds**, so an AI can run every tick. The "can I still reach my tail?" check is the standard safety heuristic: a snake that can always follow its own tail can never be trapped. Battlesnake, in Section 93.9, is a whole competitive community built on refining this kind of controller.

### 93.5.12 Patterns used, and where

| Pattern | Chapter | Where | Why here |
|---|---|---|---|
| Strategy | 83 | `BoundaryPolicy`, `FoodSpawner`, `Controller`, `SpeedCurve` | Walls vs wrap, random vs scripted, human vs AI are real axes |
| Observer | 83 | `GameListener` for sound, score display, analytics | The tick does not know who is listening |
| Factory | 82 | `GameFactory.create(config, spawner)` | One place builds a consistent game for client, tests, and server |
| Facade | 84 | `Game` in front of snake, grid, input, and spawner | The loop and the server call three methods |
| Repository | 85 | `Leaderboard`, `SessionStore` on the server | Persistence kept out of the game |
| Command | GoF | Input events and UI commands, recorded per tick | Replays and thread-safe UI actions |
| Game Loop, Double Buffer | Nystrom | `GameLoop`; snapshot published by the game thread | Fixed timestep; readers never see a half-updated world |
| State machine | 83's family | `GameState` enum with guarded transitions | Small enough that an enum is the right tool |

**What is deliberately not done:** a `SnakeSegment` class, a `Cell` with behaviour, a full State-pattern class per game state, and an event bus. Each would add indirection with no variation behind it.

## 93.6 Architecture Diagram

```mermaid
graph TB
    subgraph UI thread
        K[Keyboard / swipe] --> IB[InputBuffer.offer<br/>lock-free queue, no validation]
        UC[Pause / resume / restart] --> CQ[Command queue]
    end

    subgraph Game thread: the ONLY writer
        GL[GameLoop<br/>fixed timestep, accumulator<br/>pause resets, max 5 ticks per frame]
        GL --> G[Game.tick]
        G --> IN[1. input.next: one planned turn<br/>validated vs LAST PLANNED]
        G --> BP[2. BoundaryPolicy<br/>Wall or Wrap]
        G --> EAT[3. eating? grow BEFORE collision]
        G --> COL[4. collision, tail exception]
        G --> MV[5. release tail, then occupy head]
        G --> FS[6. FoodSpawner on FreeCells<br/>none free = WON]
        G --> L[GameListeners<br/>sound, score, analytics]
    end

    IB --> IN
    CQ --> GL
    G -->|snapshot per tick| AR[(AtomicReference<br/>GameSnapshot, immutable)]
    AR --> R[Renderer<br/>any frame rate]
    AR --> REC[Replay recorder<br/>seed + inputs per tick]
    REC --> API[Score API<br/>Spring Boot]
    API --> RV[ReplayVerifier<br/>same Game class]
    RV --> LB[(Leaderboard)]
```

```
  UI THREAD                    GAME THREAD (only writer)              RENDER / SERVER
  ---------                    -------------------------              ---------------
  key -> InputBuffer.offer     GameLoop: accumulate real time
         (lock-free queue)       paused -> accumulator = 0
  pause -> command queue         at most 5 ticks per frame
                                 |
                                 v
                               Game.tick()
                                 1 direction = input.next(direction)
                                     one turn per tick, vs LAST PLANNED
                                 2 next = BoundaryPolicy.next(head)
                                 3 eating? grow (tail stays)
                                 4 blocked and not the leaving tail -> GAME OVER
                                 5 release tail, THEN occupy head
                                 6 eaten -> FoodSpawner(FreeCells): none -> WON
                                 |
                                 +-- snapshot --> AtomicReference --> renderer
                                 |                                 --> replay log
                                 +-- events --> sound, score         (seed + inputs)
                                                                          |
                                                    Score API -> ReplayVerifier
                                                    (same Game class, server seed,
                                                     plausibility of duration)
                                                                          |
                                                                     leaderboard
```

## 93.7 Request Flow

One tick on a fast machine, with a quick double key press and a render running concurrently.

```mermaid
sequenceDiagram
    participant U as UI thread
    participant IB as InputBuffer
    participant L as GameLoop
    participant G as Game
    participant S as Snapshot ref
    participant R as Renderer

    Note over G: moving RIGHT, tick 41
    U->>IB: offer(UP)
    U->>IB: offer(LEFT)
    R->>S: get() (tick 41 snapshot)
    L->>L: accumulator 121 ms >= 120 ms
    L->>G: tick()
    G->>IB: next(RIGHT)
    IB-->>G: UP (plan now [LEFT])
    G->>G: next cell, not food, free -> advance
    G-->>L: done (tick 42)
    L->>S: set(snapshot 42)
    R->>S: get() (tick 42 snapshot)
    Note over L: next frames: accumulator below 120 ms, render only
    L->>G: tick() (tick 43)
    G->>IB: next(UP)
    IB-->>G: LEFT
    G->>G: next cell is food: grow, then advance
    G->>G: FoodSpawner picks a free cell in O(1)
    L->>S: set(snapshot 43)
```

1. **The UI thread only enqueues;** it never validates or touches game state.
2. **The loop runs a tick only when a full interval of real time has accumulated,** whatever the frame rate.
3. **The tick consumes at most one planned turn,** validated against the last planned direction, so up then left is a U-turn over two ticks.
4. **Eating is decided before collision, and the tail is released before the head is occupied.**
5. **Food is placed in O(1) on a free cell,** and a full board ends the game as a win.
6. **The renderer only ever reads complete, immutable snapshots.**

## 93.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| `GameLoop` | Converts real time to ticks | One tick per frame: speed depends on hardware | Fixed timestep with accumulator |
| Pause handling | Stops time | Catch-up burst on resume | Reset accumulator while not running |
| Catch-up cap | Bounded recovery | Spiral of death after a stall | At most N ticks per frame, then drop |
| `InputBuffer` | Turns key presses into per-tick turns | Two presses in a tick reverse the snake | Validate vs last planned; one per tick; cap of two |
| Body deque | Order of segments | `ArrayList` head insertion is O(n) | `ArrayDeque` |
| Occupancy | Is a cell blocked? | `List.contains` O(n) | `FreeCells` or `HashSet` |
| Tail rule | Moving into the leaving tail | Collision checked before tail leaves | Tail exception when not growing |
| Update order | Keeps occupancy true | Occupy before release when head meets tail | Release, then occupy |
| Food spawn | New food on a free cell | Rejection sampling hangs on a full board | Swap-array free list; empty means WON |
| Boundary | Walls or wrap | `%` gives negative coordinates | Strategy; `Math.floorMod` |
| Snapshot | Renderer and network view | Renderer iterates live state | Immutable record via `AtomicReference` |
| UI commands | Pause, restart | Mutating state from the UI thread | Enqueued, applied by the game thread |
| Determinism | Replays and verification | Clock reads or unseeded randomness in the tick | Ticks only; seeded generator |
| Score API | Leaderboard | Trusting a client's number | Server seed, replay verification, single-use session |

## 93.9 Production Example

**Snake as most people first met it shipped on the Nokia 6110 in 1997,** programmed by Taneli Armanto, and the idea goes back to the 1976 arcade game Blockade. On a phone with a tiny monochrome screen and a fixed-rate main loop, the game's speed was naturally tied to a fixed tick, which is exactly the property Section 93.1 lost by moving to a frame-driven loop on modern hardware.

**Battlesnake** is a competitive programming game in which each player writes a web server that controls a snake. On every turn, the game engine sends the full board state as JSON to each snake's `/move` endpoint and expects a response such as `{"move": "up"}` within a time limit. It is the `Controller` interface of Section 93.5.11 turned into an HTTP API, and its engine is an authoritative server running discrete turns, which is the multiplayer shape of this chapter. The engine and rules are open source.

**Glenn Fiedler's "Fix Your Timestep!"** is the standard reference for Section 93.5.7, and the accumulator loop it describes is used across game engines. **Robert Nystrom's *Game Programming Patterns*** documents Game Loop, Update Method, Double Buffer, Command, Observer, and State in exactly the setting of this chapter, with the reasoning behind each.

**Multiplayer game servers in general** simulate the world in fixed ticks on an authoritative server, as Valve's published documentation on Source engine networking describes, with clients sending inputs and receiving snapshots. A multiplayer Snake in the style of Slither.io is this chapter's single-player design with the game thread moved to a server and the snapshot sent over a WebSocket, and Chapter 125 covers that system at scale.

**Deterministic replay for verification** is how many games with competitive leaderboards check submitted runs: record inputs against a fixed seed, and re-simulate on a trusted machine. Speedrunning communities rely on the same property of deterministic games when they verify runs with input recordings.

## 93.10 Advantages

- **Speed is identical on every machine,** because time enters only through the fixed-timestep loop.
- **No input becomes an impossible move,** because turns are validated against the last planned direction and applied one per tick.
- **Every tick is O(1)** in snake length, including food placement, so a near-full board is as fast as an empty one.
- **Winning is a state, not a hang.**
- **No locks and no torn reads,** because one thread owns the game and everyone else reads immutable snapshots.
- **The game is a plain object,** so every rule is a millisecond unit test.
- **Determinism makes replays and server-side score verification possible,** with the same `Game` class on client and server.
- **Walls, food, speed, and players vary behind small interfaces.**

## 93.11 Limitations

- **A snapshot per tick is an O(n) copy,** trivial here and worth replacing with a structural or diffed snapshot only at much larger scales.
- **A buffer of two inputs is a judgement call;** some players will find it either too forgiving or not forgiving enough.
- **Dropping ticks after a stall** briefly slows the game, which in a competitive setting is itself unfair.
- **Determinism is fragile:** one stray clock read, unseeded random call, or iteration over a `HashSet` whose order affects the game breaks replays silently.
- **Replay verification does not detect a bot** playing within the rules in real time.
- **The occupancy structure must be kept in step with the deque by discipline,** which is why the fail-loud checks exist.

## 93.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Fixed timestep | Hardware-independent speed; determinism | A loop with an accumulator and two guards | Speed depends on frame rate |
| Tick per frame instead | Simplest loop | Game speed varies with hardware | (the Section 93.1 bug) |
| Input buffer, one turn per tick | Intent preserved; no reversal | Up to two ticks of queued input latency | Reversal deaths on fast play |
| Apply input immediately instead | Zero buffering latency | Two presses in a tick can reverse the snake | (the Section 93.1 bug) |
| `FreeCells` swap array | O(1) membership and random pick; terminates | More code than a `HashSet` | Rejection sampling and the win-hang |
| `HashSet<Cell>` occupancy | Simple, O(1) membership | No O(1) uniform random free cell | Need a separate spawn structure |
| Single game thread + snapshots | No locks; renderer never blocks | O(n) copy per tick | Locks or crashes |
| Seeded randomness, tick-only time | Replays, verification, reproducible bugs | Discipline in all game code | Unverifiable scores; bugs that cannot be replayed |
| Strategy for boundary and spawner | Modes and tests without branching | A few small interfaces | `if (wrapMode)` inside the tick |

The trade at the centre: **the design spends a little memory and a little structure to take time, order, and threads out of the game rules entirely.** The tick becomes a pure step from one state to the next, and everything difficult about real time lives in one small loop and one small buffer.

## 93.13 Common Mistakes

- **Advancing the game once per rendered frame.**
- **Validating input against the current direction** and applying it immediately.
- **No cap on the input buffer,** so stale mashed keys play out seconds later.
- **Checking self-collision before the tail moves,** killing a legal tail chase.
- **Occupying the new head before releasing the tail.**
- **Deciding growth after collision,** treating the tail as leaving when it is not.
- **`List.contains` for collision** on a long snake.
- **Rejection sampling for food,** and no handling of a full board.
- **Using `%` for wrap-around** and getting negative coordinates.
- **Rendering from live game state** on another thread.
- **Calling pause or restart directly from the UI thread.**
- **Not resetting the accumulator on pause,** so resume fires a burst of ticks.
- **No cap on catch-up ticks** after a stall.
- **Reading the clock or an unseeded random generator inside the tick.**
- **Trusting client-submitted scores.**

## 93.14 Interview Questions

1. What data structures would you use for the snake, and why two of them?
2. Walk through one tick in order. Which orderings matter and why?
3. Can the snake's head move into the cell its tail occupies? Under what condition?
4. The player presses two arrow keys within one tick and dies. Explain the bug and fix it.
5. How do you place food so that it never lands on the snake and always terminates?
6. How do you make the game run at the same speed on every machine?
7. What happens on resume after a long pause, and how do you prevent it?
8. Which threads exist, what does each own, and how do they communicate?
9. How would you support wrap-around edges without touching the tick logic?
10. How would you stop players from submitting fake high scores?
11. How would you add an AI player?
12. What changes to make it multiplayer?

## 93.15 Production Best Practices

- **Run the simulation on a fixed timestep;** render independently and as often as the display wants.
- **Reset the accumulator while paused, and cap catch-up ticks per frame.**
- **Buffer input: validate against the last planned direction, apply one turn per tick, cap the buffer at two.**
- **Use an `ArrayDeque` for the body and an O(1) occupancy structure for membership.**
- **Decide eating before collision; allow the leaving tail; release before occupy.**
- **Place food with an O(1) uniform pick over free cells; treat a full board as a win.**
- **Let one thread own all game state;** publish immutable snapshots through an `AtomicReference`.
- **Route UI commands through a queue** to the game thread.
- **Keep the tick free of clocks, threads, and rendering,** and inject randomness with a seed.
- **Use strategies for boundary, spawning, speed, and control.**
- **Fail loudly on occupancy inconsistencies** in development and tests.
- **Verify leaderboard scores by server-side replay** from a server-issued seed, with single-use sessions, a duration plausibility check, and a rate limit.
- **Write every gameplay bug as a tick-level unit test** before fixing it.

## 93.16 Summary

Snake is small enough to build in a week, and Section 93.1 shows that every one of its classic bugs comes from an LLD decision rather than from the game's rules. Running one update per rendered frame made the snake 2.4 times faster on a 144 Hz monitor and handed the leaderboard to slow machines. Validating each key press against the current direction let two quick presses reverse the snake into its own neck. Checking collisions before the tail moved killed players for a legal move. Picking random cells until one was free made food placement slower the better the player got, and an infinite loop at the moment of winning. And a renderer iterating the live body while the game thread changed it crashed one session in 400.

**The fixes share a theme: take time, order, and threads out of the rules.** A fixed-timestep loop is the only place real time enters; it accumulates elapsed time and runs whole ticks, so every machine moves the snake once per interval, and two guards make it robust: the accumulator resets while paused, and catch-up is capped so a stall cannot spiral. Input crosses from the UI thread through a lock-free queue and is planned on the game thread, each new direction validated against the last planned one and applied one per tick, which turns "up then left" into the U-turn the player intended rather than a reversal.

**Inside the tick, order is everything.** Eating is decided first, because it determines whether the tail stays. Collision allows the head into the cell the tail is leaving. The tail's cell is released before the head's is occupied, because when they are the same cell the reverse order corrupts the occupancy structure. The body is an `ArrayDeque` for order and a free-cell swap array for membership, which also gives a uniform random free cell in constant time, so food placement never degrades and a full board ends the game as a win.

**One thread owns the game; everyone else reads immutable snapshots.** That removes locks and crashes at the cost of a small copy per tick, and the same snapshots feed the renderer, the network, and the replay recorder. Because the tick reads no clock and uses a seeded generator, the simulation is deterministic, which lets the server verify a submitted score by replaying the recorded inputs through the very same `Game` class. Strategies for the boundary, food spawning, speed, and the controller keep game modes, tests, and an AI player out of the tick entirely, and every bug in Section 93.1 becomes a unit test that runs in milliseconds.

## 93.17 Quick Revision Notes

- **Body: `ArrayDeque<Cell>`** (head first). **Occupancy: O(1) structure** (`FreeCells` or `HashSet`).
- **Tick order:** turn, next cell, **eating (grow) before collision**, **collision with leaving-tail exception**, **release tail then occupy head**, respawn food.
- **Leaving tail is free** only when not growing.
- **Input:** lock-free queue from UI; **validate vs LAST PLANNED direction; one turn per tick; cap two.**
- **Food:** uniform random over free cells in O(1) (swap array). **No free cell = WON.** Never rejection sampling.
- **Fixed timestep** with accumulator. **Reset on pause. Cap ticks per frame** (spiral of death).
- **Wrap with `Math.floorMod`,** never `%`.
- **One game thread owns everything;** renderer reads an **immutable snapshot** via `AtomicReference`.
- **UI commands go through a queue** to the game thread.
- **Deterministic:** seeded random, tick counts not clocks. **Replays verify scores on the server** with the same `Game` class.
- **Strategies:** `BoundaryPolicy`, `FoodSpawner`, `SpeedCurve`, `Controller`. **Observer:** `GameListener`.

## 93.18 Mini Quiz

1. Why does tying the update to the frame rate break both gameplay and the leaderboard?
2. Moving right, the player presses down then left within one tick. What should happen?
3. When may the head move into the cell the tail currently occupies?
4. Why must the tail be released before the head is occupied?
5. What is wrong with picking random cells until a free one is found?
6. Why does the renderer read a snapshot instead of the live snake?
7. How does the server know a submitted score is real?

**Answers**

1. Because the game's speed becomes a property of the hardware rather than of the design. A machine rendering 144 frames per second advances the snake 144 times a second if each frame runs a tick, so the game is 2.4 times faster than on a 60 Hz display, and a throttled machine at 30 frames per second runs at half speed. Gameplay is inconsistent for every player, and the leaderboard compares scores from effectively different games, rewarding whoever has the slowest machine. A fixed timestep fixes both by accumulating real time and running a tick only per full interval, so every machine advances the snake at the same rate and the renderer simply draws more or fewer frames of the same simulation.

2. The snake should move down on this tick and left on the next, making a tight U-turn. Down is checked against the last planned direction, which is right, and is accepted. Left is then checked against the last planned direction, which is now down, not against the current direction, and is also accepted, queued behind down. Taking one planned turn per tick means the snake actually moves down before it turns left, so it never reverses onto its own neck. The bug in Section 93.1 came from checking left against a direction the snake had not yet moved in and applying both within one tick.

3. When the snake is not growing on this tick, meaning it has not just eaten and has no pending growth from earlier food. In that case the tail leaves its cell during the same tick that the head enters it, so at the end of the tick there is no overlap, and classic Snake treats the move as legal. If the snake is growing, the tail stays where it is, and moving into it is a collision. The collision check must therefore be made after deciding whether this tick's move eats food, which is why eating comes before collision in the tick.

4. Because when the head moves into the cell the tail is leaving, they are the same cell. With the swap-array structure, occupying first fails because the cell is still marked occupied by the tail. With a `HashSet`, adding the head first does nothing because the cell is already present, and then removing the tail deletes that cell from the set entirely, leaving a hole in the snake where its head is. The snake could then pass through its own head on a later tick. Releasing the vacated tail first and then occupying the head keeps the occupancy structure consistent in every case, including this one.

5. Its expected cost is the total number of cells divided by the number of free cells, so it grows as the snake grows. On a half-empty board it takes about two attempts, which is why it passes casual testing. With one free cell on a 900-cell board it averages 900 attempts per spawn, and when the board is completely full it never terminates, hanging the game at the moment the player wins. Keeping a swap array of free cells, where occupying and releasing are constant time and a random index below the free count is a uniform free cell, gives a constant-time pick that always terminates and reports an empty board as a win.

6. Because the game thread changes the snake's body every tick, adding a head and removing a tail, and a renderer iterating the same deque on another thread can observe it mid-change or throw `ConcurrentModificationException`. Locking both would make the renderer and the game wait on each other every frame. Publishing an immutable snapshot through an `AtomicReference` once per tick lets the renderer read a complete, consistent state whenever it likes without blocking or being blocked, and the same snapshot can be sent over a network or recorded for replays. The cost is a copy of a few hundred cells per tick, which is negligible.

7. It replays the game. At the start of the game the server issues a random seed and a single-use session; the client records the tick on which each direction was offered. On submission, the server builds a fresh game from the same configuration and seed, feeds in the recorded inputs at their ticks using the very same `Game` class the client runs, and compares the resulting score with the claimed one. It also checks that the game could not have been played faster than its tick schedule allows given the time since the session began. This works only because the tick reads no clock and draws randomness only from the seeded generator, which makes the simulation deterministic.

## 93.19 Hands-on Exercise

**Part 1: build the naive version.** One update per frame, input applied immediately, `ArrayList` body with `contains`, rejection-sampled food, and a renderer reading live state. Reproduce all five bugs from Section 93.1 and write each down with the exact steps.

**Part 2: write the tests first.** Express each gameplay bug as a tick-level unit test against a `Game` with a `ScriptedSpawner`: the tail chase, the up-then-left reversal, and the full-board win. Watch them fail against Part 1.

**Part 3: build the tick.** Implement `Snake`, `FreeCells`, `InputBuffer`, `BoundaryPolicy`, and `Game.tick()` from Section 93.5. Make every test pass. Then swap the two lines that release and occupy, and confirm a test catches it.

**Part 4: the loop.** Implement the fixed-timestep `GameLoop`. Run it with the render target at 30, 60, and 144 frames per second and log ticks per second; confirm they match. Pause for ten seconds, resume, and confirm no burst. Simulate a three-second stall and confirm the cap holds.

**Part 5: threads.** Run the renderer on its own thread reading the `AtomicReference` snapshot. Add a stress test that offers random input from four threads for a minute while rendering continuously, and assert no exceptions and no occupancy inconsistencies.

**Part 6: wrap mode and an AI.** Add `WrapBoundary` without editing `Game`. Implement `GreedySafeController` and measure its average score over 1,000 seeded games, with and without the tail-reachability check.

**Part 7: verify scores.** Build the Spring Boot score endpoint with server-issued seeds, single-use sessions, and `ReplayVerifier`. Submit a genuine replay, a replay with an inflated score, a reused session, and a replay claiming a 5,000-tick game played in ten seconds. Confirm only the first is accepted.

## 93.20 Further Reading

- Glenn Fiedler, "Fix Your Timestep!", for the accumulator loop and its guards.
- Robert Nystrom, *Game Programming Patterns*, especially Game Loop, Update Method, Double Buffer, Command, Observer, and State.
- Battlesnake documentation and its open-source rules engine, for snake AI controllers and an authoritative turn-based server.
- Valve Developer Community, "Source Multiplayer Networking", for fixed server ticks and client snapshots in a production engine.
- *Java Concurrency in Practice*, Goetz et al., on confinement, immutability, and safe publication, the three ideas behind Section 93.5.8.
- The Java documentation for `ArrayDeque`, `ConcurrentLinkedQueue`, `AtomicReference`, and `java.util.random.RandomGenerator`.
- Chapter 3 for single-writer concurrency in LLD, Chapter 83 for Strategy and Observer, Chapter 82 for factories, Chapter 20 for single-use sessions as idempotency, Chapter 62 for rate limiting score submissions, Chapter 92 for another turn-based game with a server as referee, and Chapter 125 for real-time multiplayer games at system scale.

---

**Next chapter: Chapter 94, Elevator.** A design where many requests compete for a few moving resources: modelling elevator state, choosing which car answers a call, the scheduling strategies from first-come-first-served to the SCAN family, and keeping the controller correct while cars move and buttons are pressed concurrently.
