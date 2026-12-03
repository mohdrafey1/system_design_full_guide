# Chapter 125: Online Multiplayer Game

## 125.1 Problem Statement

A studio launches a five-versus-five competitive shooter. Launch weekend peaks at 1.4 million concurrent players, three times the forecast. Every part of the online stack fails in a different way.

**Matchmaking queues reach 14 minutes.** One matchmaker process holds the global queue in memory and scans it for compatible players. When the team runs four copies to keep up, **two matchmakers sometimes pick the same player,** and 9 percent of matches start with someone missing, because that player was sent to two servers and joined only one.

**The first netcode trusted the clients.** Each client simulated its own player and reported "I moved here" and "I hit him". Within 48 hours, cheat sellers shipped teleport and guaranteed-hit tools, because the server believed whatever it was told.

**The emergency fix made the server authoritative and made the game unplayable.** The server now runs the simulation at 20 ticks per second, and a client only moves its own character when the server says so. A player with 60 milliseconds of round-trip time waits 60 milliseconds plus up to 50 milliseconds of tick delay for every keypress to show on screen. **Reviews say movement feels like wading through mud.** And with no lag compensation, a player at 90 milliseconds must aim ahead of moving targets: **"I was on his head and it missed"** is the most common complaint in the forums.

**The servers live in one region,** so European players see 110 milliseconds before any of that. And on Sunday night, **the fleet autoscaler scales down by terminating the least loaded machines, including ones running live matches.** 3,200 matches end mid-round, and those players lose rating points for "abandoning".

**A multiplayer game is a distributed system whose consistency model is set by physics.** Light takes around 70 milliseconds to cross the Atlantic and return through fibre, and no design removes that. What a design decides is who is authoritative, what each player is allowed to know, and how latency is hidden so that every player believes the game is fair, which is a stronger requirement than being correct.

## 125.2 Why This Problem Exists

**Every player sees a different present.** With latency between each client and the server, no two participants observe the same state at the same moment. Chapter 18's eventual consistency is the normal condition, measured in tens of milliseconds, and the game must still declare one winner of every gunfight.

**Humans notice latency at a scale servers do not.** A web page that responds in 200 milliseconds feels fast. A character that moves 100 milliseconds after a keypress feels broken. **The latency budget is set by perception, not by an SLA.**

**Clients are adversarial.** The client runs on hardware the player controls, so any data it holds can be read and any message it sends can be forged. Trust has to sit on the server, which collides directly with the need for instant local feedback.

**Matches are stateful and short-lived.** A match is a process holding the whole game in memory for thirty minutes, so it cannot be load balanced like a stateless request (Chapter 24), cannot be migrated cheaply, and dies with its machine.

**And demand is spiky and global.** Launches, patches, and weekend evenings produce peaks several times the average, distributed across time zones, while each match needs to be close to all ten of its players at once.

## 125.3 Real World Analogy

A chess tournament played by post, with a referee in the middle, where everyone insists it should feel like playing over the board.

**The referee holds the only real board.** Players send moves to the referee, and the referee's board is what counts. A player who writes "I captured his queen" on a letter does not get the queen unless the referee's board agrees. That is the authoritative server, and it is what stops cheating.

**Waiting for the referee's reply before moving your own pieces on your home board** is correct and agonisingly slow. So each player moves their own piece at home immediately, assuming the referee will accept it, and corrects their board if the reply says otherwise. That is client-side prediction and reconciliation.

**The opponent's pieces** you can only show where the referee last said they were, and the letters arrive at uneven intervals. Rather than having pieces jump around, you replay the opponent's moves smoothly, a little behind the latest letter, so there is always a next position to move toward. That is entity interpolation.

**And when you claim "your knight was on that square when I attacked",** the referee checks the board as it stood when you sent the move, not as it stands now that your letter has arrived. That is lag compensation.

**Matchmaking** is the tournament organiser pairing players of similar strength who live near the same post office, without accidentally entering the same player in two games at once.

## 125.4 Simple Explanation

**An online multiplayer game puts players of similar skill into matches, runs each match on a server that alone decides what happens, and uses prediction and rewinding so that each player's experience feels instant despite the network.**

**Two halves, with completely different engineering:**

```
THE PLATFORM (ordinary backend, Chapters 1 to 79 apply directly)
  accounts, parties, friends, store, progression
  matchmaking: who plays whom, and where
  fleet: which machine runs which match
  results, ratings, leaderboards
  -> HTTP/gRPC, databases, Kafka, stateless services

THE GAME SERVER (a real-time simulation)
  one process per match, all state in memory
  fixed tick rate: 30, 64, or 128 simulation steps per second
  UDP, its own reliability layer, bytes counted carefully
  -> authoritative; the only place the truth exists
```

**The four techniques that make an authoritative server feel instant:**

```
CLIENT-SIDE PREDICTION    my own movement shows immediately
SERVER RECONCILIATION     if the server disagrees, I snap to it and
                          replay my unacknowledged inputs
ENTITY INTERPOLATION      other players are drawn ~2 ticks in the past,
                          smoothly, between two known snapshots
LAG COMPENSATION          when I shoot, the server rewinds everyone to
                          where I saw them, and checks the hit there
```

**And the rule that stops cheating:**

```
THE CLIENT SENDS INPUTS, NEVER OUTCOMES.

"W key held, mouse at yaw 182.4, fire pressed at tick 51,207"
   is something the server can validate and simulate.
"I am at (40, 12) and I hit player 7 in the head"
   is something a cheat writes.
```

## 125.5 Technical Deep Dive

### 125.5.1 Requirements

**Functional:**

- Sign in, form parties, see friends' presence.
- Queue for a mode (ranked, unranked) alone or as a party.
- Be matched with players of similar skill, in a region with acceptable latency for everyone.
- Play a real-time match on a dedicated server; reconnect after a dropped connection.
- Record results; update skill rating, progression, and leaderboards.
- Report players; detect cheating.

**Non-functional:**

| Property | Target | Why |
|---|---|---|
| Local input response | Under one frame (~16 ms) via prediction | Perceptual: anything later feels sluggish |
| Server tick rate | 64 Hz (ranked), 30 Hz (casual modes) | Responsiveness against compute cost |
| Network RTT to server | Under 60 ms for 90 percent of players | Region placement |
| Matchmaking time | p90 under 90 s at peak | Players quit long queues |
| Match quality | Predicted win probability between 40 and 60 percent | Fairness |
| Double assignment | Zero | Section 125.1's missing players |
| Match survival | Infrastructure never ends a live match deliberately | Section 125.1's autoscaler |
| Cheat resistance | No client-asserted outcomes; no hidden information sent | Section 125.1's teleport tools |
| Bandwidth | Under ~150 kbps per player downstream | Mobile, poor networks, and the egress bill |

### 125.5.2 Back of the envelope

Using Chapter 75's method for peak sizing and Chapter 79 for bandwidth.

```
PLAYERS
  peak concurrent users (plan for)   2,000,000
  in a match at any moment           ~85%  -> 1.7 million
  players per match                  10
  concurrent matches                 170,000

GAME SERVER COMPUTE (Chapter 78)
  one match = one process at 64 Hz
  measured cost: ~0.5 vCPU per match (simulation + networking)
  per 32 vCPU host, leaving 30% headroom: ~44 matches
  hosts at peak                      170,000 / 44 = ~3,900
  + a warm buffer of ready servers (Section 125.5.9): ~10%

MATCHMAKING
  average match length               ~30 min = 1,800 s
  players entering queues            1.7M / 1,800 = ~950 per second
  matches formed                     ~95 per second, across all regions

GAME TRAFFIC PER PLAYER (Chapter 79)
  upstream: input command ~40 B x 64 Hz          = ~2.6 KB/s  (~20 kbps)
            with redundancy (last 3 inputs + headers per packet) -> ~75 kbps
  downstream: delta snapshot ~180 B x 64 Hz      = ~11.5 KB/s (~92 kbps)
            plus UDP/IP headers 28 B x 64        = ~1.8 KB/s
  downstream per player                           ~ 110 kbps

FLEET EGRESS
  1.7M players x 110 kbps            = ~187 Gbps at peak
  -> egress pricing is a top-three cost line; delta compression
     and interest management (Section 125.5.7) are cost controls,
     not only latency controls.

PLATFORM
  results writes: ~95 matches/s x ~10 KB = ~1 MB/s     trivial
  telemetry for anti-cheat: ~1 KB/s per player = 1.7 GB/s   NOT trivial
```

**What the estimate says.** The platform side is modest: 95 matches per second and a megabyte a second of results is a small backend. **The cost and difficulty are in the game servers:** thousands of hosts, almost 200 gigabits per second of egress, and a per-tick CPU budget. A full, uncompressed snapshot of ten players with positions, velocities, view angles, health and weapon state is around 1 KB; sent 64 times a second that is 512 kbps per player and five times the bill, which is why every byte in a snapshot is argued over.

### 125.5.3 APIs and protocols

**Platform APIs** are ordinary gRPC or HTTP (Chapters 69 and 70):

```http
POST /v1/matchmaking/tickets
  {"partyId": "p_19c", "mode": "RANKED_5V5",
   "regionLatencies": {"eu-west": 22, "eu-central": 31, "us-east": 96}}
  -> 201 {"ticketId": "t_8e1", "status": "SEARCHING"}

GET /v1/matchmaking/tickets/t_8e1        (or pushed over a WebSocket, Chapter 73)
  -> {"status": "ASSIGNED",
      "server": {"host": "203.0.113.41", "port": 7811},
      "matchToken": "eyJ...", "expiresInSeconds": 60}

DELETE /v1/matchmaking/tickets/t_8e1     (cancel)
```

**The game protocol is UDP,** because a lost position update is worthless by the time it would be retransmitted. TCP would stall every subsequent update behind the lost one, which is Chapter 72's head-of-line blocking in its purest form. The game builds the reliability it needs on top: unreliable for state, reliable and ordered for rare events like "round ended" or "you were kicked".

```protobuf
// Client -> server, every tick. Inputs, never outcomes.
message InputPacket {
  uint32 ack_snapshot_tick = 1;        // newest snapshot received (for deltas)
  repeated InputCommand commands = 2;  // this tick's input plus the last 2,
                                       // so one lost packet loses nothing
}

message InputCommand {
  uint32 sequence     = 1;   // monotonically increasing per client
  uint32 client_tick  = 2;
  uint32 buttons      = 3;   // bitfield: forward, back, jump, fire, ...
  sint32 yaw_milli    = 4;   // view angle, quantised
  sint32 pitch_milli  = 5;
  uint32 interp_ms    = 6;   // how far in the past this client renders others
}

// Server -> client, every tick. Delta against the last acknowledged snapshot.
message Snapshot {
  uint32 server_tick            = 1;
  uint32 baseline_tick          = 2;   // the snapshot this is a delta from
  uint32 last_processed_input   = 3;   // for reconciliation
  repeated EntityDelta entities = 4;   // only those that changed AND are relevant
  repeated GameEvent events     = 5;   // hits, deaths, sounds in range
}

message EntityDelta {
  uint32 entity_id = 1;
  optional sint32 x_cm = 2;            // positions quantised to centimetres
  optional sint32 y_cm = 3;
  optional sint32 z_cm = 4;
  optional sint32 yaw_milli = 5;
  optional uint32 health = 6;
  optional uint32 anim_state = 7;
}
```

In production the snapshot is usually a hand-written bit-packed format rather than protobuf, because quantising a position into exactly the bits it needs saves another third of the bytes. Protobuf is shown because it makes the structure readable.

**The match token** in the assignment is a signed, short-lived token (Chapter 67) naming the player, the match, and the server. The game server verifies it on connect, so only the ten assigned players can join, without the server calling any platform service.

### 125.5.4 Data model

| Data | Store | Key | Why |
|---|---|---|---|
| Accounts, inventory, purchases | PostgreSQL (Chapter 37) | `player_id` | Transactions on money and items |
| Skill ratings | PostgreSQL | `(player_id, mode)` | Small, updated once per match |
| Match history | Cassandra or DynamoDB (Chapter 38) | partition `player_id`, cluster by `ended_at DESC` | Append-only, read as "my last 20" |
| Matchmaking tickets | Redis, in-memory in matchmaker | `ticket_id`, indexed by pool | Short-lived, high churn |
| Presence, party state | Redis | `player_id` | Ephemeral |
| Leaderboards | Redis sorted sets (Chapter 35) | `lb:{season}:{region}` | Rank queries in O(log n) |
| Fleet state | Kubernetes resources via Agones, or GameLift | game server name | Lifecycle: Ready, Allocated, Shutdown |
| Telemetry, replays | Kafka to object storage | match id | Anti-cheat analysis, disputes |
| Live match state | **The game server's memory only** | | Nothing else is fast enough |

```sql
CREATE TABLE skill_ratings (
    player_id   BIGINT      NOT NULL,
    mode        TEXT        NOT NULL,
    mu          DOUBLE PRECISION NOT NULL DEFAULT 25.0,   -- estimated skill
    sigma       DOUBLE PRECISION NOT NULL DEFAULT 8.333,  -- uncertainty
    matches     INT         NOT NULL DEFAULT 0,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_match  UUID,                                     -- idempotency guard
    PRIMARY KEY (player_id, mode)
);
```

**A rating is two numbers, not one.** TrueSkill and Glicko-2 track an estimate (`mu`) and an uncertainty (`sigma`). A new player has high uncertainty, so their rating moves quickly and the matchmaker can be less strict about them; a veteran's rating barely moves. **The `last_match` column makes the update idempotent** (Chapter 20): a redelivered "match ended" event for a match already applied is ignored.

### 125.5.5 High level design

```mermaid
graph TB
    C[Game client] -->|HTTPS / WebSocket| GW[API gateway]
    GW --> AUTH[Auth + profile]
    GW --> PARTY[Party + presence]
    GW --> MM[Matchmaking frontend<br/>tickets]
    MM --> POOL[(Ticket pools<br/>per region + mode)]
    DIR[Matchmaker director<br/>one owner per pool] --> POOL
    DIR --> ALLOC[Allocator]
    ALLOC --> FLEET[Regional fleets<br/>Agones / GameLift<br/>Ready -> Allocated]
    C -->|UDP, match token| GS[Dedicated game server<br/>authoritative, 64 Hz]
    FLEET --- GS
    GS -->|match result| K[Kafka]
    GS -->|telemetry| K
    K --> RATE[Rating service]
    K --> PROG[Progression + rewards]
    K --> LB[Leaderboards<br/>Redis sorted sets]
    K --> AC[Anti-cheat analysis]
    PING[Region ping beacons] -.-> C
```

```
  GAME CLIENT
    |  HTTPS / WebSocket                         UDP (match token)
    v                                                   |
  API GATEWAY -> auth, profile, party, presence         |
    |                                                   |
  MATCHMAKING                                           |
    tickets -> pools keyed by (region, mode)            |
    director: ONE owner per pool -> no double assignment|
    match function: skill + latency + wait time         |
    |                                                   |
  ALLOCATOR -> regional fleet (Agones / GameLift)       |
    picks a READY server, marks it ALLOCATED            |
    returns host:port + signed match token ------------>|
                                                        v
                                     DEDICATED GAME SERVER (one per match)
                                       authoritative simulation, 64 Hz
                                       prediction support, lag compensation
                                       interest management, delta snapshots
                                                        |
                                    match result + telemetry
                                                        v
                                                     KAFKA
                          rating | progression | leaderboards | anti-cheat
```

**The platform and the game servers share almost nothing at runtime.** Once a match is allocated, the game server talks only to its ten clients and, at the end, to Kafka. **A platform outage during a match does not stop the match,** and a game server crash affects ten players, not the platform. That separation is the most important property of the architecture.

### 125.5.6 Deep dive 1: matchmaking

**A ticket is a request to play; a match is a set of tickets.** The matchmaker's job is to find sets that are good enough, soon enough, and to assign each ticket exactly once.

**Partition the queue into pools** by `(region, mode)`, and give each pool **exactly one owner at a time.** Section 125.1's double assignment came from four matchmakers scanning one shared queue; with one owner per pool, a ticket can only be proposed by one process. Ownership comes from a lease in etcd or ZooKeeper, or from Kafka partition assignment, with fencing on the assignment write (Chapter 51), so a paused former owner cannot assign a ticket the new owner already used.

```
pools:  (eu-west, RANKED_5V5)   -> matchmaker-3
        (eu-west, CASUAL)       -> matchmaker-1
        (us-east, RANKED_5V5)   -> matchmaker-7
        ...
A party with good latency to two regions is placed in its best region's
pool, and moved to the second region's pool after 45 s of waiting.
```

**Region choice is by measured latency, not geography.** The client pings a beacon in each region on startup and sends the results with the ticket. A player in Warsaw might measure 18 milliseconds to Frankfurt and 30 to Stockholm; the ticket goes to Frankfurt's pool.

**The match function trades quality against wait time.** A strict skill window produces fair matches and long queues; a loose one produces short queues and stomps. **The window widens with time in queue:**

```java
// Runs every matchmaking cycle (~1 s) over one pool's tickets.
// Greedy over tickets sorted by skill; the window widens as a ticket waits.
public List<Match> formMatches(List<Ticket> pool, Instant now) {
    pool.sort(Comparator.comparingDouble(Ticket::rating));
    List<Match> matches = new ArrayList<>();
    Set<String> used = new HashSet<>();

    for (int i = 0; i < pool.size(); i++) {
        Ticket anchor = pool.get(i);
        if (used.contains(anchor.id())) continue;

        double window = skillWindow(anchor.waited(now));   // widens over time
        List<Ticket> group = new ArrayList<>(List.of(anchor));
        int players = anchor.partySize();

        for (int j = i + 1; j < pool.size() && players < 10; j++) {
            Ticket t = pool.get(j);
            if (used.contains(t.id())) continue;
            if (t.rating() - anchor.rating() > window) break;   // sorted: stop early
            if (players + t.partySize() > 10) continue;
            group.add(t);
            players += t.partySize();
        }

        if (players == 10) {
            Optional<Match> m = balanceTeams(group);            // 5 v 5 by rating
            if (m.isPresent() && m.get().predictedWinProbability() > 0.40
                              && m.get().predictedWinProbability() < 0.60) {
                matches.add(m.get());
                group.forEach(t -> used.add(t.id()));
            }
        }
    }
    return matches;
}

private double skillWindow(Duration waited) {
    // Start tight, widen by 50 rating points every 10 s, cap at 600.
    return Math.min(600, 100 + 50 * (waited.toSeconds() / 10));
}
```

**Team balancing** splits ten players into two teams of five with equal expected strength. With 126 possible splits (10 choose 5, halved), brute force is fine; parties must stay together, which prunes the search further.

**Assignment must be atomic with allocation.** The director removes the tickets from the pool, asks the allocator for a server, and only then publishes the assignment. If allocation fails (no capacity in the region), the tickets return to the pool **at their original queue time,** so a player is not punished for an infrastructure failure.

**Google's Open Match** structures this as a director that requests proposals, match functions that propose candidate matches in parallel, and an **evaluator that rejects overlapping proposals,** so even with many match functions running concurrently, no ticket appears in two accepted matches. That is the alternative to one owner per pool when a pool is too large for one process.

### 125.5.7 Deep dive 2: the authoritative server, the tick, and the bytes

**The server runs a fixed-timestep loop.** Each tick: apply every client input that has arrived for this tick, advance the simulation by exactly one step, then send each client a snapshot. **A fixed step makes the simulation deterministic for a given input sequence,** which is what lets clients predict it and lets the server rewind it.

```java
// One match. Single-threaded by design: the simulation owns all state,
// so no locks, and a tick's work is bounded and measurable.
public final class MatchServer implements Runnable {
    private static final int TICK_HZ = 64;
    private static final long TICK_NANOS = 1_000_000_000L / TICK_HZ;   // 15.625 ms

    private final World world = new World();
    private final InputBuffer inputs = new InputBuffer();      // filled by the network thread
    private final HitboxHistory history = new HitboxHistory(TICK_HZ);   // 1 s of past states
    private long tick = 0;

    @Override
    public void run() {
        long next = System.nanoTime();
        while (!world.matchOver()) {
            // 1. Apply inputs. Each command is validated, never trusted:
            //    speed caps, fire-rate caps, view-angle sanity.
            for (PlayerInput in : inputs.drainForTick(tick)) {
                world.applyValidated(in, tick, history);       // shots use lag compensation
            }

            // 2. Advance physics by exactly one fixed step.
            world.step(1.0 / TICK_HZ);
            history.record(tick, world.hitboxSnapshot());

            // 3. Per-client snapshot: only what that client may know.
            for (Client c : world.clients()) {
                c.send(snapshots.build(world, c, tick));       // delta vs c's last ack
            }
            tick++;

            // 4. Sleep until the next tick. If a tick overran, do not try to
            //    "catch up" by running several at once: log it, it is a capacity bug.
            next += TICK_NANOS;
            long sleep = next - System.nanoTime();
            if (sleep > 0) LockSupport.parkNanos(sleep);
            else { metrics.tickOverrun(-sleep); next = System.nanoTime(); }
        }
        results.publish(world.result());                       // to Kafka, then exit
    }
}
```

Shown in Java to match the rest of the book; production game servers are usually C++ or C#, for control over memory layout and garbage collection pauses, because **a 20 millisecond GC pause is a lost tick and a visible stutter for ten players.**

**Tick rate is a dial between feel and cost:**

| Tick rate | Step | Worst-case added delay | Relative CPU and bandwidth | Typical use |
|---|---|---|---|---|
| 20 Hz | 50 ms | ~50 ms | 1x | Section 125.1's mistake for a shooter; fine for slower genres |
| 30 Hz | 33 ms | ~33 ms | 1.5x | Battle royale with 100 players, casual modes |
| 64 Hz | 15.6 ms | ~16 ms | 3.2x | Competitive shooters |
| 128 Hz | 7.8 ms | ~8 ms | 6.4x | Top-tier competitive (Riot publishes 128 for VALORANT) |

**Doubling the tick rate roughly doubles the fleet and the egress bill,** so the right answer depends on how much the genre rewards precision. A hundred-player battle royale at 128 Hz would cost far more per player than a 10-player arena, because both the per-tick work and the snapshot size grow with player count.

**Delta compression.** Each client acknowledges the newest snapshot it received. The server encodes the next snapshot as changes against that acknowledged baseline, so a player standing still costs almost nothing. If packets are lost, the baseline is simply older and the delta larger; nothing is retransmitted, because the next snapshot supersedes the lost one.

**Interest management** sends each client only the entities relevant to it: those within range, and in competitive shooters, **only enemies the player could actually see.** That second rule is anti-cheat as much as bandwidth: a wallhack cannot reveal an enemy whose position the client never received. Riot has published how VALORANT's server computes visibility each tick and withholds positions of hidden enemies, sending them just before they could become visible so they do not pop in.

**Validation on every input.** The server recomputes movement from inputs, so a client cannot teleport; it enforces fire rate from weapon state, so a client cannot shoot faster; it checks view angle changes, which is the raw material for aimbot detection.

### 125.5.8 Deep dive 3: hiding latency

Section 125.1's two complaints were "movement feels like mud" and "I was on his head and it missed". Each has a specific technique.

**Client-side prediction and reconciliation fix the mud.** The client runs the same movement code as the server. When the player presses forward, the client applies the input locally at once and sends it with a sequence number. The server's snapshot reports the last input sequence it processed and the authoritative position after it.

```java
// Client side (shown in Java; engines use C++ or C#).
public void onSnapshot(Snapshot s) {
    // 1. Accept the server's authoritative state for my character.
    me.setState(s.myState());

    // 2. Throw away inputs the server has already applied.
    pendingInputs.removeIf(in -> in.sequence() <= s.lastProcessedInput());

    // 3. Re-apply the inputs the server has NOT yet seen, on top of the
    //    authoritative state. If prediction was right, the result equals
    //    what is already on screen and the player notices nothing.
    for (InputCommand in : pendingInputs) {
        movement.apply(me, in, FIXED_STEP);
    }

    // 4. If the corrected position differs a little, blend toward it over
    //    ~100 ms instead of snapping, so small corrections are invisible.
    renderer.smoothCorrection(me);
}
```

**Prediction is right almost all the time,** because the client runs the same deterministic code on the same input. It is wrong when something the client did not know about intervened: another player blocked a doorway, the player was stunned. Then the player sees a small correction, which is the price of responsiveness.

**Entity interpolation fixes jitter for everyone else.** The client cannot predict other players, because it does not have their inputs. Instead it renders them **slightly in the past,** typically about two snapshot intervals, interpolating between the two snapshots that bracket the render time:

```
snapshots arrive:   tick 100 ... tick 101 ... tick 102 ...   (every 15.6 ms)
render time:        now - interp delay (e.g. 2 ticks = ~31 ms)

Draw each enemy at a position between snapshot 100 and 101,
so there is always a "next" known position to move toward,
and one lost packet does not cause a visible jump.
```

**The cost is that you see enemies where they were,** about 30 milliseconds plus half the round trip ago. Which is exactly why the next technique is needed.

**Lag compensation fixes "I was on his head".** When the shooter fired, they were looking at the enemy as rendered on their screen: the past. If the server checks the hit against where the enemy is now, it misses. So the server **rewinds** every other player's hitbox to the moment the shooter saw, checks the shot there, and restores.

```java
// Server side, inside applyValidated() for a FIRE input.
public HitResult resolveShot(Player shooter, InputCommand cmd, long serverTick) {
    // What time was the shooter looking at?
    //   now - (one-way latency) - (the shooter's interpolation delay)
    double rttMs   = shooter.smoothedRttMs();
    double viewedMs = rttMs / 2.0 + cmd.interpMs();

    // Cap the rewind: beyond this, a high-latency player would be able to
    // hit targets that have been safely behind cover for a long time.
    viewedMs = Math.min(viewedMs, MAX_REWIND_MS);              // e.g. 200 ms

    long targetTick = serverTick - Math.round(viewedMs / TICK_MS);
    HitboxFrame past = history.at(targetTick);                 // ring buffer, 1 s deep

    // Trace the shot against the PAST positions of every other player.
    return Raycast.against(past.hitboxesExcluding(shooter.id()),
                           shooter.eyePosition(), cmd.aimDirection());
}
```

**This is "favour the shooter", and it has a known victim.** A player who has just run behind a wall can still be hit, because on the shooter's screen they were not yet behind it. **The lower-latency player always feels this more,** and the cap on rewind bounds how unfair it can get. A related effect, **peeker's advantage,** comes from the same delays: the player moving around a corner sees the stationary defender slightly before the defender sees them. Riot has published a detailed breakdown of where each millisecond of peeker's advantage comes from and which ones higher tick rates and better networking remove.

**Valve's Source engine documentation** describes exactly this combination: a default interpolation delay of 100 milliseconds, prediction for the local player, and a server that keeps a one second history of player positions to rewind for hit detection.

### 125.5.9 Deep dive 4: the fleet, allocation, and keeping matches alive

**Game servers have a lifecycle, and the platform must respect it.** Agones (Kubernetes) and Amazon GameLift both model it explicitly:

```
STARTING -> READY      process up, map loaded, waiting for a match
READY -> ALLOCATED     the allocator assigned a match; players connecting
ALLOCATED -> SHUTDOWN  match over, results published, process exits

The fleet autoscaler may remove READY servers.
It must NEVER remove ALLOCATED servers.
```

**Section 125.1's autoscaler killed 3,200 live matches** because it treated game servers like stateless web instances (Chapter 23) and chose victims by load. A stateful process holding a live match is Chapter 24's problem: **scale down only by removing idle Ready servers, and drain hosts by waiting for their matches to end.**

**Keep a buffer of Ready servers per region.** Starting a game server takes seconds (process start, map load); a new host takes minutes. The matchmaker forms 95 matches per second at peak, so each region keeps a buffer of Ready servers sized to cover the next few minutes of formation, and the autoscaler adds hosts when the buffer falls below its target. **Allocation from a warm buffer is a state change, not a startup.**

```yaml
# Agones: keep 10% of the fleet, at least 200 servers, Ready at all times.
apiVersion: autoscaling.agones.dev/v1
kind: FleetAutoscaler
metadata:
  name: ranked-eu-west
spec:
  fleetName: ranked-eu-west
  policy:
    type: Buffer
    buffer:
      bufferSize: 10%
      minReplicas: 200
      maxReplicas: 20000
```

**Placement packs, then spreads.** Pack new matches onto already-busy hosts so that quiet hosts empty out and can be released; this is Agones's "Packed" scheduling strategy. Spread across availability zones so one zone's failure loses a fraction of matches rather than all of them.

**Reconnects.** A player whose connection drops keeps their slot for a few minutes. The client reconnects with the same match token; the server re-sends a full (non-delta) snapshot and resumes. Mobile networks switching between Wi-Fi and cellular make this a routine event, not an edge case.

**A game server crash loses the match.** Replicating a 64 Hz simulation to a standby is possible but rarely worth it for 30-minute matches; the practical design is to make crashes rare (testing, tick overrun alarms) and **make their consequences fair:** a match ended by infrastructure is voided, nobody loses rating, and the players are returned to matchmaking with priority. That last part is a platform rule, implemented by the result consumer recognising an abnormal end.

**Network path.** Public internet routing between a player's ISP and a game region is optimised for cost, not latency, and can add tens of milliseconds and jitter. Riot published how it built Riot Direct, its own network with peering into ISPs, to carry game traffic on predictable paths. Cloud providers' premium network tiers and global accelerators offer a smaller version of the same idea.

### 125.5.10 Results, ratings, and cheating

**Results flow through Kafka** (Chapter 53), keyed by match id. Consumers are independent: ratings, progression and rewards, leaderboards, match history, anti-cheat. Each is idempotent on match id, so a redelivered result is harmless.

```java
@KafkaListener(topics = "match-results", groupId = "rating-service")
@Transactional
public void onMatchResult(MatchResult r) {
    if (r.endReason() == EndReason.SERVER_FAILURE) return;      // voided, no rating change

    List<Rating> before = ratings.lockFor(r.playerIds(), r.mode());
    if (before.stream().anyMatch(x -> r.matchId().equals(x.lastMatch()))) return; // applied

    List<Rating> after = trueSkill.update(before, r.teams(), r.ranking());
    ratings.saveAll(after, r.matchId());                       // sets last_match
}
```

**Leaderboards** are Redis sorted sets keyed by season and region: `ZADD lb:s7:eu 2841 player:9912`, `ZREVRANK` for "my rank", `ZREVRANGE 0 99 WITHSCORES` for the top hundred. A global leaderboard with tens of millions of entries fits in one sorted set; for larger ones, shard by rating band.

**Anti-cheat is layered, and the server is the strongest layer:**

```
SERVER AUTHORITY      inputs only; movement and fire rate recomputed
INFORMATION CONTROL   never send hidden enemies (fog of war)
CLIENT ANTI-CHEAT     detects known cheat software and memory tampering
                      (kernel-level in some games, which is controversial)
STATISTICAL ANALYSIS  telemetry to Kafka: view-angle snaps, reaction
                      times, hit distributions; models flag outliers
REPLAYS + REVIEW      server-recorded inputs let a match be re-simulated
REPORTING             player reports weighted by reporter reliability
```

**Bans should be delayed and batched,** so cheat developers cannot easily tell which change was detected.

### 125.5.11 Scaling and failure handling

| Failure | Effect | Response |
|---|---|---|
| Matchmaker owner dies | Pool stops forming matches | Lease expires; new owner takes the pool; fenced writes |
| Two owners briefly | Double assignment | Fencing token on assignment; evaluator rejects overlaps |
| Region out of Ready servers | Tickets wait | Return tickets at original queue time; buffer autoscaling; overflow to next-best region after a wait |
| Game server crash | One match lost | Void the match, no rating change, priority re-queue |
| Host or zone loss | Matches on it lost | Spread across zones; same voiding rule |
| Tick overrun | Stutter for ten players | Overrun metrics; headroom per host; reduce matches per host |
| Player packet loss | Jitter, rubber-banding | Redundant inputs; interpolation buffer; delta against last ack |
| Player disconnect | Team plays a player down | Slot held for reconnect; full snapshot on rejoin |
| Platform outage mid-match | None for live matches | Game servers independent; results buffered and published on recovery |
| Kafka unavailable at match end | Result not recorded | Game server retries with local spool; idempotent consumers |
| Launch spike | Queue times rise | Pre-scaled fleets; queue admission at login if needed (Chapter 124's waiting room) |

## 125.6 Architecture Diagram

```mermaid
graph TB
    subgraph Client["Player device"]
        PRED[Prediction + reconciliation]
        INTERP[Interpolation buffer]
    end
    subgraph Platform["Platform (stateless services)"]
        GW[Gateway] --> MMF[Matchmaking frontend]
        MMF --> P1[(Pool eu-west ranked)]
        MMF --> P2[(Pool us-east ranked)]
        D1[Director, owner of eu pools<br/>fenced lease] --> P1
        D2[Director, owner of us pools] --> P2
        D1 --> AL[Allocator]
        D2 --> AL
    end
    subgraph Region["Region eu-west"]
        F[Fleet: Ready buffer 10%<br/>never scale down Allocated]
        GS1[Game server: match A<br/>64 Hz, lag compensation,<br/>fog of war, deltas]
        GS2[Game server: match B]
        F --- GS1
        F --- GS2
    end
    AL --> F
    PRED <-->|UDP inputs / snapshots| GS1
    GS1 -->|result, telemetry| K[Kafka]
    K --> RT[Ratings]
    K --> LBD[Leaderboards]
    K --> ACH[Anti-cheat]
```

```
 PLAYER DEVICE                                REGION eu-west
 +---------------------------+               +---------------------------------+
 | prediction + reconcile    |  UDP 64 Hz    | GAME SERVER (one per match)     |
 | interpolation (~2 ticks)  |<------------->|  inputs validated, never trusted|
 +---------------------------+  inputs up    |  fixed-step simulation          |
        | HTTPS                 deltas down  |  1 s hitbox history -> rewind   |
        v                                    |  fog of war per client          |
 PLATFORM                                    +---------------------------------+
   gateway -> matchmaking frontend                  ^           | result,
     pools by (region, mode)                        |           | telemetry
     ONE fenced owner per pool                      |           v
     window widens with wait                        |         KAFKA
       |                                            |   ratings | progression
       v                                            |   leaderboards | anti-cheat
   ALLOCATOR -> fleet: READY -> ALLOCATED ----------+
                buffer of READY servers
                autoscaler removes READY only, NEVER ALLOCATED
```

## 125.7 Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Matchmaker
    participant A as Allocator
    participant G as Game server
    participant K as Kafka

    C->>C: ping region beacons
    C->>M: ticket (party, mode, latencies)
    M->>M: pool eu-west ranked, window widens with wait
    M->>A: allocate for 10 players
    A-->>M: server 203.0.113.41:7811 (READY -> ALLOCATED)
    M-->>C: assignment + match token
    C->>G: connect (UDP, token)
    G-->>C: full snapshot

    loop every tick (15.6 ms)
        C->>C: predict own movement immediately
        C->>G: inputs (seq 812, 813, 814)
        G->>G: validate, simulate, record hitboxes
        G-->>C: delta snapshot, last processed 813
        C->>C: reconcile, replay 814; interpolate enemies
    end

    C->>G: fire at tick 51,207 (interp 31 ms)
    G->>G: rewind hitboxes by RTT/2 + 31 ms, raycast, restore
    G-->>C: hit confirmed

    G->>K: match result
    G->>G: SHUTDOWN
```

1. **Latency is measured, not guessed,** and the ticket goes to the best region's pool.
2. **One owner per pool forms the match,** so no player is assigned twice.
3. **Allocation picks an already Ready server,** so the match starts in seconds.
4. **The token lets the game server admit exactly the assigned players** with no platform call.
5. **The client predicts its own movement** and reconciles against each snapshot.
6. **Shots are resolved against rewound hitboxes,** so what the shooter saw is what counts, within the rewind cap.
7. **The result goes to Kafka** and the server exits; everything downstream is asynchronous.

## 125.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Region beacons | Measure player latency per region | Geography-based routing | Client-measured pings with the ticket |
| Ticket pools | Waiting players per region and mode | Shared scan by many matchmakers | One fenced owner per pool |
| Match function | Forms fair matches | Strict window, endless queues | Window widens with wait time |
| Evaluator | Resolves overlapping proposals | Double assignment | Reject overlaps before assignment |
| Allocator | Turns a match into a server | Cold start on every match | Ready buffer per region |
| Fleet autoscaler | Matches capacity to demand | Kills live matches | Remove Ready only; drain hosts |
| Game server loop | Authoritative simulation | Tick overrun, GC pause | Fixed step; headroom; overrun alarms |
| Input buffer | Inputs per tick | Lost packets | Redundant inputs in each packet |
| Snapshot builder | Per-client state | Bandwidth blowout | Deltas, quantisation, interest management |
| Hitbox history | Lag compensation | Unbounded rewind | One second buffer; rewind cap |
| Client predictor | Instant local response | Visible snapping | Same movement code; smoothed correction |
| Result pipeline | Ratings and progression | Double application | Idempotent on match id |
| Anti-cheat | Detect and ban | Client trust | Server authority; fog of war; telemetry |

## 125.9 Production Example

**Valve's Source Multiplayer Networking documentation** is the classic public description of Sections 125.5.7 and 125.5.8: a server that simulates in discrete ticks, clients that send user commands, entity interpolation with a default 100 millisecond delay, local input prediction, and lag compensation that keeps a one second history of player positions and rewinds them to the moment the shooter saw. Nearly every competitive shooter since uses the same model.

**Riot Games' "Peeking into VALORANT's Netcode"** explains the choice of 128-tick servers and quantifies peeker's advantage: which delays come from the network, the tick, the client's frame rate and buffering, and which of them engineering can shrink. Riot's separate posts on fog of war describe the server withholding hidden enemies' positions to defeat wallhacks, and its posts on **Riot Direct** describe building a dedicated network backbone because public internet routing added latency and jitter the game could not hide.

**Blizzard's GDC talk on Overwatch's gameplay architecture and netcode** describes an entity component system with a deterministic simulation shared by client and server, so client prediction and server rollback run the same code, and a design philosophy of favouring the shooter within limits.

**Agones**, an open-source project started by Google Cloud and Ubisoft, implements Section 125.5.9 on Kubernetes: GameServer resources with Ready, Allocated and Shutdown states, Fleets, buffer-based FleetAutoscalers that never remove allocated servers, and Packed scheduling. **Google's Open Match** is the companion matchmaking framework with the director, match function, and evaluator split from Section 125.5.6. **Amazon GameLift** provides the managed equivalent, with **FlexMatch** for rule-based matchmaking that relaxes constraints as wait time grows.

**Microsoft Research's TrueSkill** paper and **Glickman's Glicko-2** define the rating systems with an explicit uncertainty term used in Section 125.5.4, and both explain why a single Elo number matches new players badly.

**Glenn Fiedler's "Gaffer On Games" articles** and **Gabriel Gambetta's "Fast-Paced Multiplayer"** series are the clearest walkthroughs of fixed timesteps, snapshot interpolation, client-side prediction, and reconciliation, and are worth reading alongside this chapter.

## 125.10 Advantages

- **Cheating by asserting outcomes is impossible,** because the server simulates everything from inputs.
- **Hidden information is never sent,** so wallhacks have nothing to reveal.
- **Local movement feels instant** despite server authority, through prediction.
- **Shots land where the shooter aimed,** within a bounded rewind, through lag compensation.
- **Matches are fair and fast,** by trading skill strictness against wait time explicitly.
- **No player is assigned twice,** by giving each pool one fenced owner.
- **A crash affects ten players,** and the platform keeps running.
- **Live matches are never killed by scaling,** because the lifecycle is explicit.

## 125.11 Limitations

- **Latency is hidden, not removed.** Corrections, rubber-banding, and shots behind cover still happen.
- **Favouring the shooter disadvantages the target,** especially low-latency targets of high-latency shooters.
- **High tick rates are expensive,** roughly linear in fleet size and egress.
- **A game server crash loses the match;** live state is rarely replicated.
- **Region placement cannot serve a party spread across continents** well for everyone.
- **Matchmaking quality degrades off-peak** and at the extremes of skill, where pools are thin.
- **Client-side anti-cheat is intrusive** and still beaten by hardware-level cheats.
- **Deterministic simulation across client and server** constrains engine and floating-point choices.

## 125.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Authoritative server | Cheat resistance; one truth | Latency on every outcome | Clients assert outcomes; Section 125.1's teleports |
| Client-side prediction | Instant local movement | Occasional visible corrections | Movement waits a round trip |
| Entity interpolation | Smooth enemies despite jitter | Enemies shown ~2 ticks in the past | Jumping, stuttering enemies |
| Lag compensation | Hits land where aimed | Shot behind cover; rewind cost | Players must lead targets by their latency |
| Rewind cap | Bounds unfairness to targets | High-latency players miss more | One bad connection ruins the match for others |
| 64 or 128 Hz tick | Precision, lower delay | 3x to 6x the compute and egress of 20 Hz | Section 125.1's mud |
| UDP with custom reliability | No head-of-line blocking | A protocol to build and maintain | Stalls on every lost packet |
| Fog of war | Defeats wallhacks; saves bytes | Visibility computed per client per tick | Wallhacks see everything |
| Widening skill window | Bounded queue times | Less even matches after long waits | Endless queues or constant stomps |
| One owner per pool | No double assignment | Pool throughput limited to one process | Section 125.1's missing players |
| Ready buffer | Matches start in seconds | Idle servers cost money | Cold start per match |

**The trade at the centre: you give up a single, shared, instantaneous truth, which physics makes impossible anyway, and replace it with one authoritative truth on the server plus a set of carefully bounded illusions on each client.** Every technique in this chapter is either keeping the truth on the server or making the illusion convincing, and every limitation is a place where the illusion shows.

## 125.13 Common Mistakes

- **Trusting the client** with positions, hits, or damage.
- **Making the server authoritative without prediction,** so movement waits a round trip.
- **No lag compensation,** so players must aim ahead by their latency.
- **Unbounded rewind,** so one player's terrible connection lets them hit anyone, anywhere.
- **Sending every entity to every client,** wasting bandwidth and enabling wallhacks.
- **TCP for real-time state,** stalling on every lost packet.
- **Variable timestep simulation,** which makes prediction and rewind diverge.
- **Several matchmakers scanning one shared queue** without ownership or an evaluator.
- **Routing players to regions by geography** rather than measured latency.
- **Autoscaling game servers like web servers,** terminating live matches.
- **Cold-starting a server per match** instead of keeping a Ready buffer.
- **Penalising players for infrastructure failures.**
- **Non-idempotent result processing,** double-applying rating changes on redelivery.
- **Garbage-collection pauses in the tick loop** treated as acceptable.

## 125.14 Interview Questions

1. Why must the server be authoritative, and how do you stop that from making the game feel slow?
2. Explain client-side prediction and reconciliation with input sequence numbers.
3. Why are other players rendered in the past, and what does that cost?
4. How does lag compensation work, and who pays for it?
5. How do you choose a tick rate? What does doubling it cost?
6. Why UDP rather than TCP? What reliability do you still need?
7. Estimate the game server fleet and egress for 2 million concurrent players in 10-player matches.
8. How do you avoid assigning the same player to two matches?
9. How do you balance match quality against queue time?
10. How should the fleet autoscaler behave differently from a web autoscaler?
11. A game server crashes mid-match. What happens to the players and their ratings?
12. How does the server help defeat wallhacks?

## 125.15 Production Best Practices

- **Clients send inputs only;** the server validates and simulates everything.
- **Fixed timestep simulation,** shared deterministically between client and server where possible.
- **Predict local movement; reconcile with input sequence numbers;** smooth small corrections.
- **Interpolate remote entities** about two snapshot intervals in the past.
- **Lag compensate shots with a capped rewind** and a one second hitbox history.
- **Choose tick rate per mode** from the genre's precision needs and the cost per player.
- **UDP with delta snapshots, quantisation, redundant inputs,** and a small reliable channel for events.
- **Interest management and fog of war** in every competitive mode.
- **Route by measured latency** to region beacons.
- **One fenced owner per matchmaking pool,** or an evaluator that rejects overlaps.
- **Widen the skill window with wait time;** constrain predicted win probability.
- **Keep a Ready buffer per region;** never scale down Allocated servers; pack, then spread across zones.
- **Void infrastructure-ended matches** without rating loss; hold slots for reconnects.
- **Publish results to Kafka;** make every consumer idempotent on match id.
- **Alarm on tick overruns** as a capacity signal, and keep GC out of the tick.

## 125.16 Summary

An online multiplayer game has two halves with completely different engineering. The platform, covering accounts, parties, matchmaking, the fleet, ratings and leaderboards, is an ordinary backend where every earlier chapter applies. The game server is a real-time simulation where one process per match holds all state in memory, ticks dozens of times a second, and talks UDP to ten clients. Section 125.1's launch failed in both halves: matchmakers double-assigned players, the first netcode trusted clients, the fix ran at 20 Hz with no prediction, and the autoscaler killed live matches.

**Authority belongs on the server, and clients send inputs, never outcomes.** The server validates every input, recomputes movement and fire rate, and sends each client only what that client is allowed to know, so neither teleport tools nor wallhacks have anything to work with. The cost of authority is latency on every outcome, and four techniques hide it: client-side prediction applies a player's own inputs instantly and reconciles against the server's acknowledged input sequence, entity interpolation draws other players smoothly a couple of ticks in the past, and lag compensation rewinds hitboxes to the moment the shooter saw so shots land where they were aimed, with a cap that bounds how unfair this can be to the target. Tick rate is a dial between responsiveness and cost, and every byte in a snapshot is controlled through delta compression against the last acknowledged state, quantisation, and interest management.

**Matchmaking is about forming good matches quickly and assigning each player exactly once.** Players measure their latency to each region and queue in the best region's pool; each pool has a single fenced owner, or an evaluator rejects overlapping proposals, which removes double assignment. The skill window widens with time in queue, trading match quality against wait in an explicit, tunable way, and ratings carry an uncertainty term so new players settle quickly.

**The fleet must respect the lifecycle of a stateful process.** Game servers move from Ready to Allocated to Shutdown; the autoscaler maintains a buffer of Ready servers so matches start in seconds and only ever removes Ready ones, never a live match. A crashed match is voided without rating loss, disconnected players can rejoin, and results flow through Kafka to idempotent consumers. The result is a system that cannot give every player the same instant truth, which physics forbids, but gives them one authoritative truth and an illusion good enough that each of them believes the game was fair.

## 125.17 Quick Revision Notes

- **Two halves:** platform (ordinary backend) and game server (real-time simulation, one process per match).
- **Clients send INPUTS, never OUTCOMES.** Server validates and simulates.
- **Prediction + reconciliation:** apply own input instantly; on snapshot, accept server state, drop acked inputs, replay the rest.
- **Interpolation:** render others ~2 ticks in the past between two snapshots.
- **Lag compensation:** rewind hitboxes by RTT/2 + interp delay; **cap the rewind** (~200 ms); 1 s history.
- **Favour the shooter** means the target sometimes dies behind cover. Peeker's advantage comes from the same delays.
- **Tick rate:** 20 / 30 / 64 / 128 Hz; **cost roughly linear in tick rate.**
- **UDP:** no head-of-line blocking. Deltas vs last ack, quantisation, redundant inputs, reliable channel for rare events.
- **Fog of war:** do not send hidden enemies. Anti-cheat and bandwidth in one.
- **Estimate:** 2M CCU -> 170k matches -> ~3,900 hosts; ~110 kbps per player -> ~187 Gbps egress.
- **Matchmaking:** pools by (region, mode), **one fenced owner per pool**; window **widens with wait**; ratings have **mu and sigma.**
- **Fleet:** Ready -> Allocated -> Shutdown. **Ready buffer.** **Never scale down Allocated.** Pack, then spread across zones.
- **Crash:** void the match, no rating loss, priority re-queue. **Results via Kafka, idempotent on match id.**

## 125.18 Mini Quiz

1. Why does making the server authoritative without client-side prediction make movement feel sluggish, and how does prediction fix it without giving up authority?
2. Why are other players drawn in the past, and why does that make lag compensation necessary?
3. Why cap how far the server rewinds for lag compensation?
4. Why is UDP used for game state when TCP is reliable?
5. Four matchmakers scan one shared queue and sometimes assign a player twice. What are the two standard fixes?
6. Why must the fleet autoscaler never remove Allocated servers, and how does it scale down at all?
7. Why does sending only visible enemies help against cheating, not just bandwidth?

**Answers**

1. Because every keypress must travel to the server, wait for the next tick, be simulated, and come back in a snapshot before the client moves the character, so the player feels a full round trip plus up to one tick interval of delay on every input; at 60 milliseconds of latency and 20 Hz that is up to 110 milliseconds, which is clearly perceptible. Prediction runs the same movement code on the client and applies each input immediately, so the character moves within a frame. Authority is preserved because the server still simulates every input itself and its snapshot is final: the client accepts the server's state, discards inputs the server has acknowledged, and replays the unacknowledged ones on top. When prediction was right, which is almost always, nothing visible changes; when it was wrong, the client corrects to the server's answer.

2. Because the client receives other players' positions only in snapshots, which arrive at intervals and with jitter, and it cannot predict them since it does not have their inputs. Drawing them at the latest snapshot would make them jump and stutter whenever a packet was late or lost, so the client renders them a couple of snapshot intervals in the past and interpolates between two known positions, which is always smooth. The consequence is that what the shooter aims at is where the enemy was, by the interpolation delay plus half the round trip. If the server checked shots against current positions, accurate aim would miss. Lag compensation rewinds the server's hitboxes to that earlier moment, so the hit is judged against what the shooter actually saw.

3. Because rewinding favours the shooter at the target's expense, and the unfairness grows with the shooter's latency. A target who has already moved behind cover on their own screen can still be hit if the shooter saw them in the open, and with a 400 millisecond connection the shooter could hit targets that had been safely hidden for almost half a second, which feels to everyone else like being shot through walls. A cap of around 200 milliseconds bounds the worst case: players with reasonable connections get full compensation, and players beyond the cap must lead their targets slightly. It moves the cost of a bad connection back onto the player who has it, instead of spreading it across the other nine.

4. Because game state is only useful while it is current, and TCP's reliability works against that. TCP delivers bytes in order, so when one packet is lost every later packet waits in the receive buffer until the retransmission arrives, typically at least one round trip later. During that time the client receives no new positions at all, even though newer snapshots are sitting in the buffer, and when the stall clears it receives a burst of stale data. With UDP, a lost snapshot is simply skipped and the next one, which supersedes it, is used immediately. The game builds only the reliability it needs: redundant copies of recent inputs in each packet so a lost packet loses no input, deltas against the last acknowledged snapshot so loss just makes the next delta larger, and a small reliable ordered channel for rare events that must arrive.

5. The first is ownership: partition the tickets into pools by region and mode, and give each pool exactly one owner at a time through a lease in a coordination service, with a fencing token on the assignment write so a former owner that paused and woke up cannot assign tickets the new owner has already used. Since only one process proposes matches for a pool, a ticket cannot be chosen twice. The second, for pools too large for one process, is to let several match functions propose candidate matches in parallel and pass all proposals through a single evaluator that accepts non-overlapping ones and rejects any that share a ticket with an already accepted match. Open Match uses this second structure. Either way, tickets are removed from the pool atomically with allocation, and returned at their original queue time if allocation fails.

6. Because an Allocated server is a live match holding ten players' game in memory, and terminating it ends the match for all of them, typically with rating penalties, which is exactly Section 125.1's 3,200 lost matches. Game servers are stateful in Chapter 24's sense and cannot be treated like interchangeable web instances. The autoscaler therefore only adds or removes Ready servers, the idle ones waiting for a match, to maintain a target buffer. To shrink the number of hosts, the scheduler packs new matches onto already busy hosts so others gradually empty, marks hosts for draining so they receive no new allocations, and releases each host only once its last match has ended naturally.

7. Because a wallhack works by reading enemy positions out of the client's memory and drawing them through walls, and it can only reveal information the client actually has. If the server computes, for each client each tick, which enemies that player could plausibly see, and sends positions only for those, the cheat has nothing to draw for enemies behind cover. It shifts protection from detecting the cheat, which is an arms race, to denying it the data, which is a property of the design. The server must send positions slightly before an enemy could become visible so they do not pop into view late, which leaks a small amount of information, but far less than broadcasting everything. The bandwidth saving is real but secondary.

## 125.19 Hands-on Exercise

**Part 1: a tick loop.** Write a fixed-timestep server in Java that simulates players moving on a 2D plane at 64 Hz, receiving inputs over UDP. Log tick overruns, then add an artificial 30 millisecond pause and observe them.

**Part 2: feel the mud.** Build a minimal client that moves only on server snapshots. Add 100 milliseconds of artificial latency (Linux `tc netem`) and play. Then add client-side prediction with input sequence numbers and reconciliation, and compare.

**Part 3: interpolation.** Render a second player at the latest snapshot position, add 20 milliseconds of jitter and 2 percent loss, and watch the stutter. Add a two-tick interpolation buffer and compare.

**Part 4: lag compensation.** Add hitscan shooting. With 120 milliseconds of latency, try to hit a moving target without compensation, then with a one second hitbox history and rewind. Add a 200 millisecond cap and test with 400 milliseconds of latency.

**Part 5: count the bytes.** Send full snapshots for ten players at 64 Hz and measure bandwidth. Add quantisation, deltas against the last acknowledged snapshot, and range-based interest management, measuring after each.

**Part 6: matchmaking.** Generate 50,000 tickets with ratings and region pings. Implement the widening-window match function and team balancing. Plot queue time against match quality for three widening rates.

**Part 7: double assignment.** Run four matchmakers on one shared Redis queue and count tickets assigned twice. Fix it with per-pool ownership via an etcd lease, then separately with an evaluator, and confirm zero duplicates.

**Part 8: the fleet.** Install Agones on a local Kubernetes cluster (kind or minikube), create a Fleet with a Buffer autoscaler, allocate servers, then scale the fleet down and confirm Allocated servers survive.

## 125.20 Further Reading

- Valve Developer Community, "Source Multiplayer Networking" and "Latency Compensating Methods in Client/Server In-game Protocol Design and Optimization" (Yahn Bernier).
- Riot Games Technology blog: "Peeking into VALORANT's Netcode," the posts on fog of war and anti-cheat, and the Riot Direct series on fixing the internet for real-time games.
- Tim Ford, "Overwatch Gameplay Architecture and Netcode," GDC 2017.
- Glenn Fiedler, "Gaffer On Games": "Fix Your Timestep!", "Snapshot Interpolation," and "Networked Physics."
- Gabriel Gambetta, "Fast-Paced Multiplayer," parts I to IV.
- Agones documentation (GameServer lifecycle, Fleets, FleetAutoscaler, Packed scheduling) and the Open Match documentation.
- Amazon GameLift and FlexMatch documentation, for managed fleets and rule-based matchmaking.
- Herbrich, Minka and Graepel, "TrueSkill: A Bayesian Skill Rating System," and Glickman, "Example of the Glicko-2 System."
- Chapter 18 for eventual consistency, Chapter 20 for idempotency, Chapter 24 for stateful services, Chapter 35 for Redis sorted sets, Chapter 51 for leases and fencing, Chapter 53 for Kafka, Chapter 67 for signed tokens, Chapter 72 for head-of-line blocking, Chapter 73 for WebSockets, Chapters 75 to 79 for the estimates in Section 125.5.2, Chapter 92 for the LLD of a chess game, and Chapter 124 for waiting rooms during launch spikes.

---

**Next chapter: Chapter 126, Google Docs: Real-time Collaboration.** Many people editing one document at once, each seeing their own keystrokes instantly: operational transformation and CRDTs, why concurrent edits must converge to the same text everywhere, and how the server orders a stream of edits from clients that are always slightly out of date.
