# Chapter 92: Chess

## 92.1 Problem Statement

An online chess app launches with a web client, a mobile client, and a Spring Boot game service. **In its first week, 210,000 games are played.** The rules engine was written in four days by a developer who plays chess well and had a working prototype on day two.

**One game in 350 contains an illegal move.** The validator checks that each piece moves in its own pattern: knights in an L, bishops diagonally, and so on. It never checks what the move does to the mover's own king. Pinned pieces step out of the pin, kings walk next to enemy queens, and a player in check ignores it and pushes a pawn.

**Stalemates are scored as wins.** The end-of-game check says "the side to move has no legal moves, so it has lost". That is checkmate only when the king is also in check. Without check it is stalemate, a draw. Ratings move by the wrong amount in the wrong direction for every one of those games, and they have to be recomputed by hand.

**Castling is allowed after the king has moved and come back,** and allowed through a square the opponent attacks. **En passant is not implemented at all**, so players report that a legal capture is refused, and the support team, who are not chess players, close the tickets as user error.

**The clock is kept by the client.** Each client reports how long its player took. Within three days a modified client reporting 0.2 seconds per move is at the top of the blitz leaderboard.

**And a mobile client retries a move after a timeout.** The retry reaches a second instance while the first is still processing the original. Both validate the move against the same position, both write, and **0.2 percent of games end with a board where one player moved twice in a row.**

None of this is a chess problem. Each is a design problem with a name: **legality is a property of the resulting position, not of the piece's movement; the position is more than where the pieces stand; and the server, not either player, is the authority on both the board and the time.**

## 92.2 Why This Problem Exists

**The rules are a short general principle with a long tail of exceptions.** "Pieces move in their pattern" covers ninety percent of moves. Castling, en passant, promotion, check, pins, stalemate, and the draw rules are the other ten percent, and each touches state that the general principle never needs.

**Legality is global.** Whether a knight on c3 may move depends on whether a bishop on a4 pins it to the king on e1. No piece can decide its own legal moves by looking only at itself.

**A position is not a picture.** Two boards with identical pieces can differ in whose turn it is, which castling rights remain, whether en passant is available, and how many moves have passed since the last capture or pawn move. Every one of those changes which moves are legal or whether the game is drawn. A design that stores only the piece placement cannot implement the rules.

**Networked players are untrusted.** Any check performed only on the client can be skipped by a modified client. Time measured by the client is time the client chooses to report.

**And a game is a sequence that must be applied exactly once, in order,** while networks duplicate, delay, and reorder messages. Two moves validated against the same position cannot both be applied, and nothing in a stateless request handler prevents it without help.

## 92.3 Real World Analogy

A tournament game with an arbiter.

**The players move the pieces, but they do not decide what is legal.** If a player touches a pinned knight and moves it, the arbiter does not ask "can a knight go there?" The arbiter asks "after this move, is your king attacked?" **That second question is the definition of legality, and it is about the whole board afterwards, not the piece.**

**The arbiter keeps the scoresheet.** It is how a threefold repetition is proven, how a disputed position is reconstructed, and how the game is replayed afterwards. The board shows only the present; the scoresheet is the history that some rules depend on.

**The clock sits between the players and is not owned by either.** Each player presses it, but neither may adjust it, and if the arbiter suspects the clock, the arbiter's judgement stands. **That is the server-side clock.**

**And moves happen one at a time, from the player whose turn it is.** If both players reach for the board at once, the arbiter accepts the move from the player on turn and refuses the other. That is the sequence number on every move in Section 92.5.10.

## 92.4 Simple Explanation

**Four ideas carry the whole design.**

**1. Pseudo-legal first, then legal.**

```
PSEUDO-LEGAL MOVE   follows the piece's movement pattern and board occupancy
                    (cheap, per piece, ignores king safety)

LEGAL MOVE          a pseudo-legal move after which the mover's own king
                    is NOT attacked

legalMoves(position) = pseudoLegal(position)
                         .filter(m -> !inCheck(position.apply(m), mover))
```

Pins, moving into check, ignoring check, and the strange en passant pin all fall out of that one filter, with no special cases.

**2. A position is six things, not one.**

```
1. piece placement               where every piece stands
2. side to move                  whose turn it is
3. castling rights               which of K, Q, k, q are still possible
4. en passant target             the square a pawn just skipped, if any
5. halfmove clock                plies since the last capture or pawn move
6. fullmove number               for notation and display
```

These are exactly the six fields of FEN, the standard text format for a chess position, which is good evidence that nothing is missing.

**3. The game is the position plus its history.** Repetition draws need the list of past positions; undo needs the list of past moves; PGN export needs both.

**4. The server is authoritative.** Clients propose moves; the server validates, applies, timestamps, and broadcasts. Each move carries the ply number it was made at, and the server applies it only if the game is still at that ply.

| Concern | Owned by | Not by |
|---|---|---|
| Is this move legal? | `Rules` on the server | The piece; the client |
| What is the position? | `Position`, immutable | A mutable board shared between threads |
| Is the game over? | `EndConditions` | The UI |
| How much time is left? | Server `ChessClock` | The client |
| Was this move already applied? | Ply number and client move id | Hope |

## 92.5 Technical Deep Dive

### 92.5.1 Requirements

**Functional:**

- Two players, standard FIDE rules: every piece's movement, check, castling, en passant, promotion to queen, rook, bishop, or knight.
- Game end by checkmate, stalemate, resignation, timeout, draw by agreement, threefold repetition (claimable), fivefold repetition (automatic), fifty-move rule (claimable), seventy-five-move rule (automatic), and insufficient material.
- Time controls with an increment, for example 3+2: three minutes each, plus two seconds per move.
- Online play between two clients, with spectators; reconnect without losing the game.
- Local analysis mode with undo and redo.
- Import and export positions as FEN and games as PGN.
- Pluggable players: a human over the network, or an engine.

**Non-functional:**

- **Zero illegal moves accepted,** regardless of the client.
- Move validation well under a millisecond, so validation never shows in latency.
- Each move applied exactly once, in order, even with retries and multiple instances.
- Clock accuracy within network lag, measured on the server.
- Rules engine usable without a server, a database, or a network, so it can be tested exhaustively.

### 92.5.2 Entities

```
A game is between two players and has a time control.
The game has a current position and a history of moves and positions.
A position has a board of 64 squares, some holding pieces,
plus side to move, castling rights, en passant target, and two counters.
A piece has a type and a colour.
A move goes from one square to another, and may capture, castle, take en passant, or promote.
Each player has a clock.
```

| Candidate | Keep? | Reason |
|---|---|---|
| `Game` | Yes, aggregate root | Owns history, status, clock; the only thing that changes over time |
| `Position` | **Yes, immutable** | The six FEN fields; `apply(move)` returns a new one |
| `Board` | Merged into `Position` | Placement is meaningless without the other five fields |
| `Square` | Yes, value object | File and rank, with an index |
| `Piece` | Yes, value object | Type and colour. **No behaviour** (see below) |
| `Move` | Yes, value object | From, to, promotion, flag |
| `MoveGenerator` | Yes, interface | One strategy per movement style |
| `Rules` | Yes | Legal moves, check detection, the pseudo-legal filter |
| `EndConditions` | Yes | Checkmate, stalemate, draws |
| `ChessClock` | Yes | Server-side time, with increment |
| `Player` | Yes, interface | Human or engine choose moves differently |
| `Cell` | No | A square with a piece is just `Position.pieceAt(square)` |
| `ChessManager` | No | Says nothing |

### 92.5.3 Class design

```mermaid
classDiagram
    class Game {
        +UUID id
        +Position current
        +List~Move~ moves
        +GameStatus status
        +ChessClock clock
        +play(Move, Color) MoveResult
        +resign(Color)
        +offerDraw(Color)
    }
    class Position {
        -Piece[] board
        +Color sideToMove
        +EnumSet~CastlingRight~ castling
        +Square enPassant
        +int halfmoveClock
        +int fullmoveNumber
        +pieceAt(Square) Piece
        +apply(Move) Position
        +zobristKey() long
        +fromFen(String) Position
    }
    class Piece {
        +PieceType type
        +Color color
    }
    class Move {
        +Square from
        +Square to
        +PieceType promotion
        +MoveFlag flag
    }
    class Rules {
        +legalMoves(Position) List~Move~
        +isLegal(Position, Move) boolean
        +inCheck(Position, Color) boolean
    }
    class AttackMap {
        +isAttacked(Position, Square, Color) boolean
    }
    class MoveGenerator {
        <<interface>>
        +generate(Position, Square, List~Move~)
    }
    class SlidingGenerator
    class StepGenerator
    class PawnGenerator
    class CastlingGenerator
    class EndConditions {
        +evaluate(Game) GameStatus
    }
    class ChessClock {
        +press(Color)
        +remaining(Color) Duration
    }
    class Player {
        <<interface>>
        +chooseMove(Position, List~Move~) Move
    }

    Game *-- Position
    Game *-- ChessClock
    Game --> Rules
    Game --> EndConditions
    Position *-- Piece
    Rules --> MoveGenerator
    Rules --> AttackMap
    MoveGenerator <|.. SlidingGenerator
    MoveGenerator <|.. StepGenerator
    MoveGenerator <|.. PawnGenerator
    MoveGenerator <|.. CastlingGenerator
    Player <|.. HumanPlayer
    Player <|.. EnginePlayer
```

```
  Game (aggregate root: the only mutable thing)
   |-- current: Position (immutable)  -- apply(move) -> new Position
   |-- history: List<Move>, List<Long> zobrist keys
   |-- status:  ONGOING | CHECKMATE | STALEMATE | DRAW_* | RESIGNED | TIMEOUT
   |-- clock:   ChessClock (server time, increment)
   |
   +--> Rules
   |      legalMoves = pseudo-legal moves, filtered by "own king not attacked after"
   |      |
   |      +--> MoveGenerator (Strategy, one per movement style)
   |      |      SlidingGenerator(directions)   bishop, rook, queen
   |      |      StepGenerator(offsets)         knight, king (one step)
   |      |      PawnGenerator                  pushes, captures, en passant, promotion
   |      |      CastlingGenerator              rights, empty path, not through check
   |      |
   |      +--> AttackMap.isAttacked(position, square, byColour)
   |
   +--> EndConditions: checkmate vs stalemate, repetition, 50/75-move, material

  Position: Piece[64], sideToMove, castling rights, en passant, halfmove, fullmove
  Piece:    record(type, colour), no behaviour
  Move:     record(from, to, promotion, flag)
```

### 92.5.4 Why `Piece` has no behaviour

The textbook object-oriented model gives each piece a method: `abstract class Piece { abstract List<Move> moves(Board b); }` with `Knight`, `Bishop`, and so on as subclasses. It is a reasonable first draft, and it has three problems that show up quickly.

**A piece cannot compute its legal moves alone.** Legality depends on the king's safety, so every subclass ends up calling back into the board to ask about other pieces. The "behaviour" belongs to the rules, not to the piece.

**The hierarchy invites the wrong reuse.** `Queen extends Rook` and adds diagonals, which looks like reuse and is a Liskov violation (Chapter 81): a queen is not a kind of rook, and code that relies on rook-specific behaviour, such as castling, now quietly accepts queens.

**Promotion changes a piece's type mid-game.** With classes, a pawn object must be replaced by a queen object. With a value `Piece(type, colour)`, promotion is putting a different value in a square.

**The design that works keeps pieces as data and movement as strategy.** Movement comes in a small number of styles: sliding in directions until blocked (bishop, rook, queen), stepping by fixed offsets (knight, king), and the pawn, which is its own thing. One `MoveGenerator` per style, configured with direction or offset data, covers all six piece types without a single subclass of `Piece`. That is the Strategy pattern from Chapter 83, chosen because movement style is the axis that varies.

```java
public enum Color {
    WHITE, BLACK;
    public Color opposite() { return this == WHITE ? BLACK : WHITE; }
}

public enum PieceType { PAWN, KNIGHT, BISHOP, ROOK, QUEEN, KING }

public record Piece(PieceType type, Color color) { }

public record Square(int file, int rank) {           // file 0..7 = a..h, rank 0..7 = 1..8
    public Square {
        if (!onBoard(file, rank)) throw new IllegalArgumentException(file + "," + rank);
    }
    public static boolean onBoard(int file, int rank) {
        return file >= 0 && file < 8 && rank >= 0 && rank < 8;
    }
    public int index() { return rank * 8 + file; }
    public static Square parse(String s) {             // "e4"
        return new Square(s.charAt(0) - 'a', s.charAt(1) - '1');
    }
    @Override public String toString() {
        return "" + (char) ('a' + file) + (char) ('1' + rank);
    }
}

public enum MoveFlag { NORMAL, DOUBLE_PAWN_PUSH, EN_PASSANT, CASTLE, PROMOTION }

public record Move(Square from, Square to, PieceType promotion, MoveFlag flag) {
    public static Move normal(Square f, Square t) { return new Move(f, t, null, MoveFlag.NORMAL); }
}
```

### 92.5.5 The board representation

| Representation | How | Good for |
|---|---|---|
| **8x8 array** (`Piece[64]`) | One slot per square | Clarity; game servers; this chapter |
| 0x88 | 128-slot array where `index & 0x88 != 0` means off board | Cheap bounds checks in older engines |
| **Bitboards** | One 64-bit word per piece type and colour | Engines: move generation with bit operations |

**A game server validates one move every few seconds per game, so clarity wins.** Bitboards are how Stockfish and every strong engine work, and they are worth understanding, but they optimise for searching hundreds of millions of positions per second, which a server that validates human moves never does.

**`Position` is immutable, and `apply` returns a new one.** Copying 64 references per move is trivial at human speed, and immutability buys four things at once: undo is popping a stack, the repetition history is a list of values that cannot be altered after the fact, a position can be handed to a spectator broadcaster or an engine thread without locks, and tests can compare positions with `equals`. Engines instead use make/unmake on a mutable board to avoid allocation in deep search; that is a performance decision for a different workload.

```java
public final class Position {
    private final Piece[] board;                       // index = rank * 8 + file
    private final Color sideToMove;
    private final EnumSet<CastlingRight> castling;
    private final Square enPassant;                    // null if none
    private final int halfmoveClock;
    private final int fullmoveNumber;

    // private constructor; build via fromFen or apply. Getters return copies where mutable.

    public Piece pieceAt(Square s)        { return board[s.index()]; }
    public Piece pieceAt(int file, int r) { return board[r * 8 + file]; }

    public Position apply(Move m) {
        Piece[] b = board.clone();
        Piece moving = b[m.from().index()];
        boolean capture = b[m.to().index()] != null;

        b[m.from().index()] = null;
        b[m.to().index()] = m.promotion() != null
                ? new Piece(m.promotion(), sideToMove)
                : moving;

        if (m.flag() == MoveFlag.EN_PASSANT) {
            // The captured pawn is beside the mover, not on the target square.
            b[new Square(m.to().file(), m.from().rank()).index()] = null;
            capture = true;
        }
        if (m.flag() == MoveFlag.CASTLE) {
            int rank = m.from().rank();
            boolean kingSide = m.to().file() == 6;
            Square rookFrom = new Square(kingSide ? 7 : 0, rank);
            Square rookTo   = new Square(kingSide ? 5 : 3, rank);
            b[rookTo.index()] = b[rookFrom.index()];
            b[rookFrom.index()] = null;
        }

        // Any move from or to a king or rook home square removes the matching rights:
        // the king moved, the rook moved, or the rook was captured.
        EnumSet<CastlingRight> rights = EnumSet.copyOf(castling);
        rights.removeIf(r -> r.involves(m.from()) || r.involves(m.to()));

        Square ep = m.flag() == MoveFlag.DOUBLE_PAWN_PUSH
                ? new Square(m.from().file(), (m.from().rank() + m.to().rank()) / 2)
                : null;

        int halfmove = (moving.type() == PieceType.PAWN || capture) ? 0 : halfmoveClock + 1;
        int fullmove = sideToMove == Color.BLACK ? fullmoveNumber + 1 : fullmoveNumber;

        return new Position(b, sideToMove.opposite(), rights, ep, halfmove, fullmove);
    }
}

public enum CastlingRight {
    WHITE_KING_SIDE ("e1", "h1"), WHITE_QUEEN_SIDE("e1", "a1"),
    BLACK_KING_SIDE ("e8", "h8"), BLACK_QUEEN_SIDE("e8", "a8");

    private final Square king, rook;
    CastlingRight(String king, String rook) {
        this.king = Square.parse(king); this.rook = Square.parse(rook);
    }
    public boolean involves(Square s) { return s.equals(king) || s.equals(rook); }
}
```

**Section 92.1's castling bug is impossible here.** Rights are removed the first time the king leaves its square and are never restored, because nothing in `apply` ever adds a right back. "The king moved and came back" is not a state the model can express as castle-eligible.

### 92.5.6 Move generation: one strategy per movement style

```java
public interface MoveGenerator {
    void generate(Position p, Square from, List<Move> out);
}

/** Bishop, rook, queen: slide in each direction until blocked. */
public final class SlidingGenerator implements MoveGenerator {
    static final int[][] ORTHOGONAL = {{1,0},{-1,0},{0,1},{0,-1}};
    static final int[][] DIAGONAL   = {{1,1},{1,-1},{-1,1},{-1,-1}};

    private final int[][] directions;
    public SlidingGenerator(int[][] directions) { this.directions = directions; }

    @Override
    public void generate(Position p, Square from, List<Move> out) {
        Color us = p.pieceAt(from).color();
        for (int[] d : directions) {
            int f = from.file() + d[0], r = from.rank() + d[1];
            while (Square.onBoard(f, r)) {
                Piece target = p.pieceAt(f, r);
                if (target == null) {
                    out.add(Move.normal(from, new Square(f, r)));
                } else {
                    if (target.color() != us) out.add(Move.normal(from, new Square(f, r)));
                    break;                                   // blocked either way
                }
                f += d[0]; r += d[1];
            }
        }
    }
}

/** Knight and king: fixed offsets, one step. */
public final class StepGenerator implements MoveGenerator {
    static final int[][] KNIGHT = {{1,2},{2,1},{2,-1},{1,-2},{-1,-2},{-2,-1},{-2,1},{-1,2}};
    static final int[][] KING   = {{1,0},{1,1},{0,1},{-1,1},{-1,0},{-1,-1},{0,-1},{1,-1}};

    private final int[][] offsets;
    public StepGenerator(int[][] offsets) { this.offsets = offsets; }

    @Override
    public void generate(Position p, Square from, List<Move> out) {
        Color us = p.pieceAt(from).color();
        for (int[] o : offsets) {
            int f = from.file() + o[0], r = from.rank() + o[1];
            if (!Square.onBoard(f, r)) continue;
            Piece target = p.pieceAt(f, r);
            if (target == null || target.color() != us) out.add(Move.normal(from, new Square(f, r)));
        }
    }
}
```

The pawn is the only piece whose movement depends on its colour, its rank, and the previous move, so it gets its own generator and absorbs all three special pawn rules.

```java
public final class PawnGenerator implements MoveGenerator {
    private static final List<PieceType> PROMOTIONS =
        List.of(PieceType.QUEEN, PieceType.ROOK, PieceType.BISHOP, PieceType.KNIGHT);

    @Override
    public void generate(Position p, Square from, List<Move> out) {
        Color us = p.pieceAt(from).color();
        int dir = us == Color.WHITE ? 1 : -1;
        int startRank = us == Color.WHITE ? 1 : 6;
        int lastRank  = us == Color.WHITE ? 7 : 0;
        int f = from.file(), r = from.rank() + dir;
        if (!Square.onBoard(f, r)) return;

        // Single push, and double push from the start rank if both squares are empty.
        if (p.pieceAt(f, r) == null) {
            add(from, new Square(f, r), MoveFlag.NORMAL, lastRank, out);
            if (from.rank() == startRank && p.pieceAt(f, r + dir) == null) {
                out.add(new Move(from, new Square(f, r + dir), null, MoveFlag.DOUBLE_PAWN_PUSH));
            }
        }
        // Diagonal captures, including en passant onto the skipped square.
        for (int df : new int[]{-1, 1}) {
            if (!Square.onBoard(f + df, r)) continue;
            Square to = new Square(f + df, r);
            Piece target = p.pieceAt(to);
            if (target != null && target.color() != us) {
                add(from, to, MoveFlag.NORMAL, lastRank, out);
            } else if (to.equals(p.enPassant())) {
                out.add(new Move(from, to, null, MoveFlag.EN_PASSANT));
            }
        }
    }

    private void add(Square from, Square to, MoveFlag flag, int lastRank, List<Move> out) {
        if (to.rank() == lastRank) {
            for (PieceType t : PROMOTIONS) out.add(new Move(from, to, t, MoveFlag.PROMOTION));
        } else {
            out.add(new Move(from, to, null, flag));
        }
    }
}
```

**Promotion produces four distinct moves.** A client that sends "e7 to e8" without a piece has sent an incomplete move, and the server rejects it rather than guessing queen. Underpromotion to a knight is sometimes the only winning move, and a rules engine that cannot represent it is wrong.

### 92.5.7 Legality: the one filter that fixes Section 92.1

The attack check looks outward from the target square, which is far cheaper than generating every enemy move:

```java
public final class AttackMap {

    public boolean isAttacked(Position p, Square sq, Color by) {
        int f = sq.file(), r = sq.rank();

        // A white pawn attacks diagonally upward, so look one rank DOWN for it.
        int pawnRank = r + (by == Color.WHITE ? -1 : 1);
        if (is(p, f - 1, pawnRank, PieceType.PAWN, by) || is(p, f + 1, pawnRank, PieceType.PAWN, by))
            return true;

        for (int[] o : StepGenerator.KNIGHT)
            if (is(p, f + o[0], r + o[1], PieceType.KNIGHT, by)) return true;
        for (int[] o : StepGenerator.KING)
            if (is(p, f + o[0], r + o[1], PieceType.KING, by)) return true;

        return ray(p, sq, SlidingGenerator.ORTHOGONAL, by, PieceType.ROOK)
            || ray(p, sq, SlidingGenerator.DIAGONAL,   by, PieceType.BISHOP);
    }

    private boolean ray(Position p, Square sq, int[][] dirs, Color by, PieceType slider) {
        for (int[] d : dirs) {
            int f = sq.file() + d[0], r = sq.rank() + d[1];
            while (Square.onBoard(f, r)) {
                Piece x = p.pieceAt(f, r);
                if (x != null) {
                    if (x.color() == by && (x.type() == slider || x.type() == PieceType.QUEEN))
                        return true;
                    break;                                   // first piece blocks the ray
                }
                f += d[0]; r += d[1];
            }
        }
        return false;
    }

    private boolean is(Position p, int f, int r, PieceType t, Color c) {
        if (!Square.onBoard(f, r)) return false;
        Piece x = p.pieceAt(f, r);
        return x != null && x.type() == t && x.color() == c;
    }
}
```

And the rules, which are short because the generators and the attack map carry the detail:

```java
public final class Rules {

    private final Map<PieceType, MoveGenerator> generators = Map.of(
        PieceType.PAWN,   new PawnGenerator(),
        PieceType.KNIGHT, new StepGenerator(StepGenerator.KNIGHT),
        PieceType.BISHOP, new SlidingGenerator(SlidingGenerator.DIAGONAL),
        PieceType.ROOK,   new SlidingGenerator(SlidingGenerator.ORTHOGONAL),
        PieceType.QUEEN,  new SlidingGenerator(concat(SlidingGenerator.ORTHOGONAL,
                                                      SlidingGenerator.DIAGONAL)),
        PieceType.KING,   new StepGenerator(StepGenerator.KING));

    private final CastlingGenerator castling;
    private final AttackMap attacks;

    public Rules(AttackMap attacks) {
        this.attacks = attacks;
        this.castling = new CastlingGenerator(attacks);
    }

    private static int[][] concat(int[][] a, int[][] b) {
        return Stream.concat(Arrays.stream(a), Arrays.stream(b)).toArray(int[][]::new);
    }

    public List<Move> legalMoves(Position p) {
        Color us = p.sideToMove();
        List<Move> pseudo = new ArrayList<>(64);
        for (int i = 0; i < 64; i++) {
            Square sq = new Square(i % 8, i / 8);
            Piece piece = p.pieceAt(sq);
            if (piece != null && piece.color() == us) {
                generators.get(piece.type()).generate(p, sq, pseudo);
            }
        }
        castling.generate(p, pseudo);

        List<Move> legal = new ArrayList<>(pseudo.size());
        for (Move m : pseudo) {
            Position next = p.apply(m);
            if (!attacks.isAttacked(next, next.kingSquare(us), us.opposite())) {
                legal.add(m);                         // our king is safe afterwards
            }
        }
        return legal;
    }

    public boolean inCheck(Position p, Color side) {
        return attacks.isAttacked(p, p.kingSquare(side), side.opposite());
    }

    /** Validates a client's proposal by membership, so the client cannot invent move flags. */
    public Optional<Move> match(Position p, Square from, Square to, PieceType promotion) {
        return legalMoves(p).stream()
            .filter(m -> m.from().equals(from) && m.to().equals(to)
                      && Objects.equals(m.promotion(), promotion))
            .findFirst();
    }
}
```

**That filter handles, with no further code:** pinned pieces, moving into check, failing to answer check, a king capturing a defended piece, and the en passant case that catches nearly every hand-written rules engine, where capturing en passant removes two pawns from one rank and exposes the king to a rook along it. **Apply the move, then ask whether your king is attacked.** Every special case of king safety is that question.

**`match` validates by membership.** The client sends only from, to, and an optional promotion piece. The server finds the move in its own legal list and uses the server's move, with the server's flag. A client cannot send `flag = CASTLE` for a king that has moved, because flags never come from the client.

### 92.5.8 Castling, the most conditional move

```java
public final class CastlingGenerator {

    private final AttackMap attacks;
    public CastlingGenerator(AttackMap attacks) { this.attacks = attacks; }

    public void generate(Position p, List<Move> out) {
        Color us = p.sideToMove();
        Color them = us.opposite();
        int rank = us == Color.WHITE ? 0 : 7;
        Square king = new Square(4, rank);

        // 1. Not out of check.
        if (attacks.isAttacked(p, king, them)) return;

        if (p.castling().contains(us == Color.WHITE ? CastlingRight.WHITE_KING_SIDE
                                                    : CastlingRight.BLACK_KING_SIDE)
                && empty(p, rank, 5, 6)                      // 2. f and g empty
                && safe(p, rank, them, 5, 6)) {              // 3. not through or into check
            out.add(new Move(king, new Square(6, rank), null, MoveFlag.CASTLE));
        }
        if (p.castling().contains(us == Color.WHITE ? CastlingRight.WHITE_QUEEN_SIDE
                                                    : CastlingRight.BLACK_QUEEN_SIDE)
                && empty(p, rank, 1, 2, 3)                   // b, c, d empty
                && safe(p, rank, them, 3, 2)) {              // d and c not attacked (b may be)
            out.add(new Move(king, new Square(2, rank), null, MoveFlag.CASTLE));
        }
    }

    private boolean empty(Position p, int rank, int... files) {
        for (int f : files) if (p.pieceAt(f, rank) != null) return false;
        return true;
    }
    private boolean safe(Position p, int rank, Color them, int... files) {
        for (int f : files) if (attacks.isAttacked(p, new Square(f, rank), them)) return false;
        return true;
    }
}
```

**Note the asymmetry on the queen side.** The b-file square must be empty, because the rook passes over it, but it may be attacked, because the king does not. That rule is a favourite of rules-engine bugs and of interviewers. The "into check" condition on g1 or c1 is checked here and again by the generic legality filter, which is harmless redundancy.

### 92.5.9 Ending the game

```java
public final class EndConditions {

    private final Rules rules;
    public EndConditions(Rules rules) { this.rules = rules; }

    public GameStatus evaluate(Game game) {
        Position p = game.current();
        if (rules.legalMoves(p).isEmpty()) {
            // Section 92.1's stalemate bug, in one line:
            return rules.inCheck(p, p.sideToMove()) ? GameStatus.CHECKMATE : GameStatus.STALEMATE;
        }
        if (game.repetitions(p.zobristKey()) >= 5) return GameStatus.DRAW_FIVEFOLD;
        if (p.halfmoveClock() >= 150)               return GameStatus.DRAW_SEVENTY_FIVE_MOVES;
        if (insufficientMaterial(p))                return GameStatus.DRAW_INSUFFICIENT_MATERIAL;
        return GameStatus.ONGOING;
    }

    /** Claimable draws: offered to the player, not applied automatically. */
    public boolean canClaimDraw(Game game) {
        return game.repetitions(game.current().zobristKey()) >= 3
            || game.current().halfmoveClock() >= 100;
    }

    private boolean insufficientMaterial(Position p) {
        // K v K, K+minor v K, and K+B v K+B with bishops on the same colour.
        List<Piece> nonKings = p.pieces().stream()
            .filter(x -> x.type() != PieceType.KING).toList();
        if (nonKings.isEmpty()) return true;
        if (nonKings.size() == 1) {
            PieceType t = nonKings.get(0).type();
            return t == PieceType.BISHOP || t == PieceType.KNIGHT;
        }
        return p.onlyBishopsAllOnSameSquareColour();   // no mate is possible
    }
}
```

**The counters are in plies, half-moves.** The fifty-move rule is fifty moves by each player, so the halfmove clock reaches 100; the seventy-five-move rule is 150. FIDE made fivefold repetition and the seventy-five-move rule automatic in 2014, so a server must end those games without a claim, while threefold and fifty-move remain claims a player makes.

**Repetition needs a definition of "same position".** Under FIDE rules it is the same placement, the same side to move, the same castling rights, and the same en passant possibilities. Comparing whole `Position` objects would also compare the move counters, which always differ. **Zobrist hashing** gives a 64-bit key over exactly the fields that count: one fixed random number per (piece, square), one for side to move, one per castling right, one per en passant file, combined with XOR.

```java
final class Zobrist {
    private static final long[][] PIECE_SQUARE = new long[12][64];
    private static final long BLACK_TO_MOVE;
    private static final long[] CASTLING = new long[4];
    private static final long[] EP_FILE = new long[8];

    static {
        SplittableRandom rnd = new SplittableRandom(0x5EED);   // fixed seed: stable keys
        for (long[] row : PIECE_SQUARE) for (int i = 0; i < 64; i++) row[i] = rnd.nextLong();
        BLACK_TO_MOVE = rnd.nextLong();
        for (int i = 0; i < 4; i++) CASTLING[i] = rnd.nextLong();
        for (int i = 0; i < 8; i++) EP_FILE[i] = rnd.nextLong();
    }

    static long key(Position p) {
        long k = 0;
        for (int i = 0; i < 64; i++) {
            Piece x = p.pieceAt(new Square(i % 8, i / 8));
            if (x != null) k ^= PIECE_SQUARE[x.color().ordinal() * 6 + x.type().ordinal()][i];
        }
        if (p.sideToMove() == Color.BLACK) k ^= BLACK_TO_MOVE;
        for (CastlingRight r : p.castling()) k ^= CASTLING[r.ordinal()];
        // Strictly, FIDE counts en passant only when a capture is actually possible;
        // a careful implementation includes the file only in that case.
        if (p.enPassantCapturePossible()) k ^= EP_FILE[p.enPassant().file()];
        return k;
    }
}
```

The `Game` keeps a `Map<Long, Integer>` of key counts. Engines update the key incrementally with XOR on each move rather than recomputing it, which is why Zobrist hashing is universal in chess programming; for a game server, recomputing per move is fine.

### 92.5.10 Online play: one move at a time, exactly once

Section 92.1's last bug was two instances each applying one move against the same position. **The game needs a single writer**, and there are two standard ways to get one.

| Approach | How | Trade-off |
|---|---|---|
| **Optimistic, ply as version** | Store the game with its ply count; `UPDATE ... WHERE ply = :expected` | Stateless instances; one database write per move |
| **In-memory owner per game** | Route every message for a game to one node, which processes them sequentially (an actor or a single-threaded executor) | Very low latency; needs sticky routing and a recovery path when the node dies |

**Both rely on the same idea: every move names the ply it was made at.** A move made at ply 31 is only meaningful in the position at ply 31. If the game is already at ply 32, the move is either a duplicate (the same player's move, already applied) or stale (made against a position that no longer exists), and it must not be applied.

```java
@Service
public class GameService {

    private final GameRepository games;
    private final Rules rules;
    private final EndConditions end;
    private final GameEventPublisher events;           // Observer: players and spectators
    private final java.time.Clock clock;

    // constructor omitted

    @Transactional
    public MoveOutcome submitMove(UUID gameId, Color by, MoveRequest req) {
        GameRecord rec = games.load(gameId);            // includes ply and last client move id

        // Idempotency: the same client move delivered twice returns the same result.
        if (req.clientMoveId().equals(rec.lastClientMoveId())) {
            return MoveOutcome.alreadyApplied(rec.ply());
        }
        if (req.ply() != rec.ply())                       return MoveOutcome.stale(rec.ply());
        if (rec.status() != GameStatus.ONGOING)           return MoveOutcome.gameOver(rec.status());
        if (rec.position().sideToMove() != by)            return MoveOutcome.notYourTurn();

        Move move = rules.match(rec.position(), req.from(), req.to(), req.promotion())
                         .orElse(null);
        if (move == null)                                 return MoveOutcome.illegal();

        Game game = rec.toGame();
        game.clock().press(by, clock.instant());          // server time, Section 92.5.11
        if (game.clock().flagged(by))                     return finish(rec, GameStatus.TIMEOUT);
        game.play(move);
        game.setStatus(end.evaluate(game));

        // Compare-and-set on ply: if another instance applied a move first, zero rows.
        boolean saved = games.saveIfPly(game, rec.ply(), req.clientMoveId());
        if (!saved) {
            throw new ConcurrentMoveException(gameId);    // rolls back; client refetches
        }
        events.afterCommit(new MovePlayed(gameId, rec.ply() + 1, move, game.clock().snapshot()));
        return MoveOutcome.applied(rec.ply() + 1);
    }
}
```

```sql
-- saveIfPly: the database decides which of two racing writers wins.
UPDATE game
   SET fen = :fen, ply = :ply + 1, status = :status,
       white_ms = :whiteMs, black_ms = :blackMs,
       last_client_move_id = :clientMoveId, updated_at = now()
 WHERE id = :id AND ply = :ply;

INSERT INTO game_move (game_id, ply, uci, played_at, client_move_id)
VALUES (:id, :ply + 1, :uci, now(), :clientMoveId);   -- PRIMARY KEY (game_id, ply)
```

**The `(game_id, ply)` primary key on `game_move` is a second, independent guarantee**: even if the conditional update were removed by mistake, two moves at one ply cannot both be stored. That is the database-enforced exclusion from Chapter 51, applied to a game.

**Why not a lock around the game?** A JVM lock fails across instances for the same reason it did in Chapter 91, and a distributed lock adds a lease and a failure mode (Chapter 51) to protect something a version check protects for free. At the rate humans move, the optimistic approach almost never conflicts, and when it does, the loser was a duplicate or a stale premove that should fail.

**The in-memory alternative** is what high-volume chess servers tend to do, because a move then costs no database round trip on the hot path: one node owns each live game, processes its messages sequentially, and writes moves to storage asynchronously. The cost is the machinery of Chapter 24: routing every message for a game to its owner, and reloading the game elsewhere when that node dies, replaying from the stored moves.

### 92.5.11 The clock belongs to the server

```java
public final class ChessClock {

    private final Duration increment;
    private final EnumMap<Color, Duration> remaining = new EnumMap<>(Color.class);
    private Color running;                              // whose clock is ticking
    private Instant turnStartedAt;

    public ChessClock(Duration initial, Duration increment) {
        this.increment = increment;
        remaining.put(Color.WHITE, initial);
        remaining.put(Color.BLACK, initial);
    }

    /** Called with the SERVER's receive time when `mover` completes a move. */
    public void press(Color mover, Instant now) {
        if (running == null) {                          // first move: start opponent's clock
            running = mover.opposite();
            turnStartedAt = now;
            return;
        }
        if (running != mover) throw new IllegalStateException("not " + mover + "'s clock");
        Duration used = Duration.between(turnStartedAt, now);
        Duration left = remaining.get(mover).minus(used);
        remaining.put(mover, left.isNegative() ? left : left.plus(increment));
        running = mover.opposite();
        turnStartedAt = now;
    }

    public Duration remaining(Color c, Instant now) {
        Duration r = remaining.get(c);
        return c == running ? r.minus(Duration.between(turnStartedAt, now)) : r;
    }

    public boolean flagged(Color c) { return remaining.get(c).isNegative(); }
}
```

**Three details matter.**

**The server's receive time is what counts,** never a duration reported by the client. That closes Section 92.1's cheating bug completely. The client still runs its own display clock for smoothness, and the server corrects it with every broadcast.

**Lag compensation is a deliberate policy, not an accident.** A player on a slow connection loses the network round trip on every move. Serious servers measure each player's lag and credit back a bounded amount per move; the bound is what stops a client from claiming unlimited lag. Lichess documents doing this. Whatever the policy, it lives in the server's clock code.

**Timeouts need a timer, not just a check on the next move.** A player who stops moving never submits the move that would trigger `flagged`. The server schedules a check at `turnStartedAt + remaining`; when it fires, it re-enters through the same single-writer path as a move, verifies the ply has not advanced, and ends the game. If the ply has advanced, the timer was stale and does nothing.

### 92.5.12 Players, history, undo, and notation

**Players are a Strategy.** `HumanPlayer` waits for a network message; `EnginePlayer` asks an engine process (Stockfish speaks the UCI protocol over standard input and output) for its best move with a time budget. The `Game` does not know the difference, which is what makes "play the computer" and "analyse with an engine" small features rather than rewrites.

```java
public interface Player {
    CompletableFuture<Move> chooseMove(Position position, List<Move> legal, Duration timeLeft);
}
```

**Undo in analysis mode is trivial because positions are immutable.** The game keeps a stack of positions; undo pops, redo pushes back. In the Command pattern sense (a classic behavioural pattern alongside those in Chapter 83), each `Move` is a command whose inverse does not need to be written, because the previous state is simply retained. Rated online games have no undo; "takeback" is a request to the opponent that, if accepted, rewinds the server-side game by one ply through the same single-writer path.

**Notation is a view, not state.** Store moves in UCI form (`e2e4`, `e7e8q`), which is unambiguous and trivial to parse. Produce SAN (`e4`, `Nbd2`, `exd6 e.p.`, `O-O`, `e8=Q+`) only for display and PGN export, because SAN needs the position to disambiguate and to add check and mate symbols.

### 92.5.13 Testing a move generator: perft

**Hand-written unit tests cannot cover chess rules.** There are too many interactions. The standard technique is **perft**: count every leaf of the legal move tree to a fixed depth from a known position, and compare with published values.

```java
long perft(Position p, int depth) {
    if (depth == 0) return 1;
    long nodes = 0;
    for (Move m : rules.legalMoves(p)) nodes += perft(p.apply(m), depth - 1);
    return nodes;
}
```

| Depth | Start position | "Kiwipete" test position |
|---|---|---|
| 1 | 20 | 48 |
| 2 | 400 | 2,039 |
| 3 | 8,902 | 97,862 |
| 4 | 197,281 | 4,085,603 |
| 5 | 4,865,609 | |

**The start position barely exercises the hard rules**, because castling, en passant, and promotion do not occur in the first few plies. Kiwipete (`r3k2r/p1ppqpb1/bn2pnp1/3PN3/1p2P3/2N2Q1p/PPPBBPPP/R3K2R w KQkq -`) is a position from the Chess Programming Wiki built to contain all of them. **A rules engine that matches the published perft numbers on a handful of such positions is correct with very high confidence**, which no amount of example-based testing achieves. When a count is wrong, "divide" (perft per root move) compared against a reference engine finds the exact move that is mis-generated.

### 92.5.14 Patterns used, and where

| Pattern | Chapter | Where | Why here |
|---|---|---|---|
| Strategy | 83 | `MoveGenerator` per movement style; `Player` | Movement style and player type are the axes of variation |
| Observer | 83 | `GameEventPublisher` to players and spectators | The game does not know who is watching |
| Factory method | 82 | `Position.fromFen`, `Position.initial()` | Named construction from a standard format |
| Builder | 82 | Test positions: `PositionBuilder.with("Ke1").with("Ra1")...` | Readable setup of unusual positions |
| Repository | 85 | `GameRepository` | Rules engine has no persistence code at all |
| Facade | 84 | `GameService` in front of rules, clock, persistence, events | One entry point for the WebSocket handler |
| Immutable value objects | 80 | `Position`, `Move`, `Piece`, `Square` | Undo, repetition, thread safety, equality for free |
| Command | GoF | `Move` with retained prior positions | Undo and replay |

**What is deliberately not done:** a `Piece` class hierarchy, a mutable shared `Board`, and a "rules per piece" design. Each was considered in Section 92.5.4 and rejected for a concrete reason.

## 92.6 Architecture Diagram

```mermaid
graph TB
    C1[White client] -->|WebSocket: move from,to,promo,ply,clientMoveId| WS[WebSocket gateway]
    C2[Black client] --> WS
    SP[Spectators] --> WS
    WS --> GS[GameService<br/>Facade, single writer per game]

    subgraph Rules engine: no I/O, fully testable
        R[Rules<br/>pseudo-legal then filter by king safety]
        MG[MoveGenerators<br/>Sliding, Step, Pawn, Castling]
        AM[AttackMap]
        EC[EndConditions<br/>mate vs stalemate, repetition,<br/>50/75 move, material]
        P[Position, immutable<br/>six FEN fields + Zobrist key]
    end

    GS --> R
    R --> MG
    R --> AM
    GS --> EC
    GS --> CL[ChessClock<br/>SERVER receive time<br/>bounded lag credit]
    GS --> REPO[(game: ply as version<br/>game_move: PK game_id, ply)]
    GS -->|after commit| EV[GameEventPublisher<br/>Observer]
    EV --> WS
    T[Flag timer<br/>re-enters via single writer] --> GS
    E[EnginePlayer<br/>UCI process] -.-> GS
```

```
  white client    black client    spectators
       \               |              /
        +---- WebSocket gateway -----+
                       |
                 GameService (Facade; single writer per game)
                       |
     +-----------------+------------------+---------------------+
     |                 |                  |                     |
  RULES ENGINE      ChessClock         Repository            Events (Observer)
  (no I/O)          server receive     game.ply = version    after commit ->
   Position          time only;        UPDATE ... WHERE      players, spectators
   (immutable,       bounded lag       ply = :expected
    6 FEN fields)    credit            game_move PK
   MoveGenerators                      (game_id, ply)
    Sliding/Step/
    Pawn/Castling
   AttackMap
   legal = pseudo-legal
     filtered by "own king
     not attacked after"
   EndConditions

  Move request carries: from, to, promotion, ply, clientMoveId
    duplicate clientMoveId -> alreadyApplied
    ply mismatch           -> stale
    not in legal list      -> illegal (flags never come from the client)
  Flag timer fires at turnStart + remaining, re-enters through the same path
```

## 92.7 Request Flow

A normal move, a duplicate retry, and a race between two instances.

```mermaid
sequenceDiagram
    participant W as White client
    participant I1 as Instance 1
    participant I2 as Instance 2
    participant DB as Game store
    participant B as Black client

    W->>I1: move e2e4, ply 0, id m1
    I1->>DB: load game (ply 0)
    I1->>I1: match against legal moves, press clock (server time)
    I1->>DB: UPDATE game ... WHERE ply = 0
    DB-->>I1: 1 row
    I1-->>W: applied, ply 1
    I1-->>B: MovePlayed e2e4, clocks

    Note over W: response lost on mobile network, client retries
    W->>I2: move e2e4, ply 0, id m1
    I2->>DB: load game (ply 1, last id m1)
    I2-->>W: alreadyApplied, ply 1

    Note over B,I2: Black double-taps; two copies race on two instances
    B->>I1: move e7e5, ply 1, id m2
    B->>I2: move e7e5, ply 1, id m2
    I1->>DB: UPDATE ... WHERE ply = 1
    I2->>DB: UPDATE ... WHERE ply = 1
    DB-->>I1: 1 row
    DB-->>I2: 0 rows
    I2-->>B: concurrent move, refetch (state shows m2 applied)
    I1-->>W: MovePlayed e7e5, clocks
```

1. **The client sends intent only:** from, to, promotion, the ply it saw, and a client move id.
2. **The server matches the intent against its own legal move list,** so flags and legality never come from the client.
3. **Time is taken from the server's clock at receipt.**
4. **The write is conditional on the ply,** so of two racing copies exactly one is applied.
5. **A retried move with the same id returns "already applied",** not an error and not a second move.
6. **Events are published after commit** to both players and every spectator.

## 92.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| `Position` | The six FEN fields | Placement only, so castling and en passant cannot be decided | All six fields; immutable |
| Move generators | Pseudo-legal moves per movement style | Deep `Piece` hierarchy; `Queen extends Rook` | Strategy per style, pieces as data |
| Legality filter | Removes moves leaving own king attacked | Checking movement patterns only | Apply, then `isAttacked(king)` |
| Attack map | Is a square attacked? | Generating all enemy moves (slow, and recursive with castling) | Look outward from the square |
| Castling | Rights, path, attacked squares | Rights restored; through-check allowed; b-file confusion | Rights only ever removed; explicit square checks |
| En passant | Capture of a just-skipped pawn | Missing; or expiring wrongly | `enPassant` set only by a double push, cleared by every other move |
| Promotion | Four choices | Auto-queen; promotion piece from client unchecked | Four distinct legal moves; match by membership |
| End conditions | Mate, stalemate, draws | Stalemate scored as a loss | No legal moves: check means mate, otherwise stalemate |
| Repetition | Same position counting | Comparing full positions including counters | Zobrist key over FIDE-relevant fields |
| Clock | Time per player | Client-reported time | Server receive time; bounded lag credit |
| Flag timer | Timeout without a move | Game never ends when a player leaves | Scheduled check through the single writer |
| Move write | Apply exactly once | Two instances apply two moves | Ply compare-and-set; `(game_id, ply)` key |
| Retry handling | Duplicate submissions | Retry rejected as illegal, or applied twice | Client move id, "already applied" |
| Events | Broadcast to clients | Broadcast before commit | After-commit publication |

## 92.9 Production Example

**Lichess is open source**, which makes it the best public reference for this chapter. Its main server, lila, is written in Scala; the rules live in a separate library, scalachess, with no server dependencies, which is exactly the separation in Section 92.6. WebSocket connections are handled by a separate service, lila-ws, which communicates with the main server over Redis. Active games are held in memory and processed sequentially per game, with game data persisted to MongoDB, which is the in-memory-owner approach from Section 92.5.10. Lichess also documents compensating players for network lag on the server side, the policy described in Section 92.5.11.

**Stockfish**, the strongest open-source engine, is the reference for the engine side: bitboards, incremental Zobrist keys, and make/unmake on a mutable board, all chosen because it searches enormous numbers of positions per second. Comparing its design with this chapter's immutable `Position` is a clean illustration of the same domain shaped by two different workloads.

**The Chess Programming Wiki** maintains the perft results used in Section 92.5.13, including Kiwipete and other positions designed to break move generators, and every serious engine author validates against them.

**FIDE's Laws of Chess** are the specification. The 2014 revision that made fivefold repetition and the seventy-five-move rule automatic is why a modern server must end those games itself rather than wait for a claim.

**UCI (Universal Chess Interface)** is the text protocol between a GUI or server and an engine, and it is the reason `EnginePlayer` can wrap Stockfish or any other engine behind the same `Player` interface.

## 92.10 Advantages

- **No illegal move can be accepted,** because legality is decided by one filter on the server against the server's own move list.
- **Special rules have no special-case legality code,** because pins, check, and the en passant pin all reduce to "is my king attacked afterwards?"
- **The rules engine is pure,** with no I/O, so perft can test it exhaustively in milliseconds.
- **Immutable positions make undo, repetition, and concurrency simple.**
- **Each move is applied exactly once,** through ply compare-and-set and client move ids.
- **Time cannot be forged,** because the server measures it.
- **New player types and new piece movement styles** (variants such as Chess960) fit behind existing interfaces.

## 92.11 Limitations

- **Generating all legal moves to validate one** is wasteful in principle; it is irrelevant at human speed but wrong for an engine.
- **Immutable positions allocate on every move,** which an engine searching deeply cannot afford.
- **Optimistic concurrency costs a database write per move,** which matters for bullet games at very high volume.
- **The in-memory owner approach needs sticky routing and failover,** which is real infrastructure.
- **Lag compensation is a policy judgement,** and any bound can be gamed slightly within it.
- **Zobrist keys can collide,** with negligible probability at 64 bits for a single game, but not zero.
- **Chess960 changes castling** (the king and rook start on varying files), so the castling generator needs a generalisation, not just new data.

## 92.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Pieces as data, movement as strategy | No hierarchy; promotion is a value change | Less "textbook OOP" | Subclass per piece, Liskov traps, piece replacement on promotion |
| Pseudo-legal then filter | One rule for all king safety | Applies every candidate move | Special-case code for pins, check, and en passant |
| Immutable `Position` | Undo, repetition, thread safety, equality | Allocation per move | Make/unmake bugs, shared mutable board |
| 8x8 array | Clarity | Slower than bitboards | Bitboards: fast but harder to read and change |
| Server-authoritative moves | No illegal moves from modified clients | A round trip per move | Trust in every client |
| Ply compare-and-set | Exactly once, stateless instances | A write per move; conflicts surface as errors | Double moves under retries |
| In-memory owner per game | No database on the hot path | Routing, failover, replay | A write per move |
| Server clock | Unforgeable time | Network lag counted against players | Client-reported time and cheating |
| Bounded lag credit | Fairness on slow connections | A small exploitable margin | Players on poor networks lose on time |
| Perft testing | Near-certain correctness | Needs reference values | Rules bugs found by users |

The trade at the centre: **the design spends computation (generating and filtering every move, copying positions) to buy correctness that is easy to argue and to test.** At human speed that cost is invisible. An engine makes the opposite trade, and that is the right call for an engine.

## 92.13 Common Mistakes

- **Validating movement patterns but not king safety.**
- **Scoring every "no legal moves" as checkmate,** forgetting stalemate.
- **Storing only piece placement,** losing castling rights, en passant, and counters.
- **Restoring castling rights** when a king or rook returns to its square.
- **Forgetting the rook-captured-on-its-corner case** for castling rights.
- **Castling out of, through, or into check;** or requiring the b-file square to be unattacked.
- **No en passant, or en passant available for more than one ply.**
- **Auto-queening, or trusting a promotion piece from the client** without matching it to a legal move.
- **Accepting move flags from the client.**
- **Counting the fifty-move rule in full moves** instead of plies.
- **Comparing whole positions for repetition,** including counters that always differ.
- **Client-reported clock times.**
- **No timer for a player who stops moving.**
- **No ply or idempotency key,** so retries and double taps apply moves twice.
- **A `Piece` class hierarchy with `Queen extends Rook`.**
- **Testing by example only,** never with perft.

## 92.14 Interview Questions

1. How do you represent a chess position? What must it contain beyond piece placement, and why?
2. Would you give each piece type its own class? Defend your answer.
3. How do you decide whether a move is legal, including pins and check, without special cases?
4. Walk through every condition for castling.
5. How does en passant work in your model, and why does the legality filter handle the en passant pin automatically?
6. How do you distinguish checkmate from stalemate?
7. How do you detect threefold repetition efficiently?
8. How do you prevent a player from moving twice when a request is retried or sent to two instances?
9. Who owns the clock, and how do you handle a player who stops moving?
10. How would you test the move generator?
11. How would you support playing against an engine, and undo in analysis mode?
12. What would you change to build an engine instead of a game server?

## 92.15 Production Best Practices

- **Keep the rules engine free of I/O,** in its own module, testable without Spring or a database.
- **Model `Position` with all six FEN fields,** immutable, with `apply` returning a new position.
- **Generate pseudo-legal moves per movement style and filter by king safety.**
- **Validate client moves by membership in the server's legal list;** never accept flags from clients.
- **Remove castling rights on any move from or to a king or rook home square,** and never restore them.
- **Require an explicit promotion piece.**
- **Implement mate versus stalemate in one place,** and the automatic draws (fivefold, seventy-five moves, insufficient material) without waiting for claims.
- **Use Zobrist keys over the FIDE-relevant fields** for repetition.
- **Measure time on the server** and apply a bounded, documented lag credit.
- **Schedule flag timers** that re-enter through the same single-writer path.
- **Carry a ply and a client move id on every move;** apply with compare-and-set on ply.
- **Back the move table with a `(game_id, ply)` primary key.**
- **Publish events after commit.**
- **Run perft on several standard positions in CI.**
- **Store moves in UCI form; render SAN for display and PGN.**

## 92.16 Summary

Chess looks like a domain where the rules are the hard part, and Section 92.1 shows that most of the failures were design failures wearing chess clothing. A validator that checked how pieces move but not what the move did to the mover's king let one game in 350 contain an illegal move. A game-over check that ignored whether the king was in check scored stalemates as wins. Castling rights that were not part of the stored state let a king castle after it had moved. A client-reported clock was forged within days, and retries hitting two instances applied the same move twice.

**The model that fixes these starts with what a position really is**: not a picture of the board but six pieces of state, placement, side to move, castling rights, en passant target, and two counters, which is why FEN has exactly those fields. The position is immutable and `apply` returns a new one, which makes undo a stack pop, repetition detection a count over stored keys, and sharing with spectators or engines free of locks. **Pieces are values, not objects with behaviour**, because a piece cannot decide its own legality and because a class hierarchy invites traps such as `Queen extends Rook` and forces object replacement on promotion. Movement is a strategy per style: sliding generators configured with directions, step generators with offsets, and a pawn generator that absorbs pushes, captures, en passant, and promotion.

**Legality is one filter**: generate pseudo-legal moves, apply each, and keep only those after which the mover's king is not attacked. Pins, answering check, refusing to walk into check, and the en passant pin all fall out of that single rule. Castling adds its own explicit conditions about rights, empty squares, and attacked squares, with the queen-side asymmetry that the b-file must be empty but may be attacked. Game end distinguishes checkmate from stalemate by whether the king is in check, counts the fifty and seventy-five move rules in plies, and uses Zobrist keys over exactly the fields that define "the same position" for repetition.

**Online, the server is the authority on both the board and time.** Clients send intent, the server matches it against its own legal moves, timestamps it with its own clock, and applies it only if the game is still at the ply the client saw, with a client move id turning retries into harmless "already applied" responses. Whether the single writer is a compare-and-set on a stored ply or an in-memory owner per game is a latency trade-off, not a correctness one. And because the rules engine has no I/O, perft can compare its move counts with published values to depth five on positions built to break it, which is how a rules engine becomes trustworthy rather than merely plausible.

## 92.17 Quick Revision Notes

- **Position = six FEN fields:** placement, side to move, castling rights, en passant target, halfmove clock, fullmove number. **Immutable; `apply` returns new.**
- **Pieces are data** (`type`, `colour`). **Movement is a Strategy per style:** sliding, step, pawn, castling.
- **Legal = pseudo-legal filtered by "own king not attacked after the move".** Pins, check, en passant pin: all free.
- **Attack check looks outward from the square:** pawns, knight offsets, king offsets, orthogonal and diagonal rays.
- **Castling:** right still held, path empty, not in check, not through or into check. **Queen side: b-file empty but may be attacked.**
- **Castling rights are only ever removed:** any move from or to e1, a1, h1, e8, a8, h8.
- **En passant target set only by a double push,** gone after one ply.
- **Promotion = four distinct moves;** never auto-queen.
- **No legal moves: in check = checkmate, else stalemate.**
- **Fifty-move = 100 plies (claim); seventy-five = 150 (automatic); threefold claim, fivefold automatic.**
- **Zobrist key** for repetition over placement, side, castling, en passant.
- **Server authoritative:** match client intent to the server's legal list; flags never from the client.
- **Every move carries ply + client move id;** compare-and-set on ply; `(game_id, ply)` primary key.
- **Server clock** with bounded lag credit; **flag timer** for absent players.
- **Perft** on standard positions (start: 20, 400, 8,902, 197,281).

## 92.18 Mini Quiz

1. Why is "the piece moves in its pattern" not a sufficient legality check?
2. A position has no legal moves for the side to move. How do you decide the result?
3. Why must castling rights be stored in the position rather than derived from the board?
4. Why is `Queen extends Rook` a bad design?
5. Why does the server ignore any move flag a client sends?
6. Two copies of the same move reach two instances at once. What guarantees only one is applied?
7. Why is perft a better test than a set of hand-written move tests?

**Answers**

1. Because legality depends on the safety of the mover's own king, which is a property of the whole board after the move, not of the moving piece. A knight pinned to its king by a bishop moves in a perfect L and is still illegal, because the move exposes the king. A king stepping beside an enemy queen follows its pattern and is illegal. A player in check who makes any move that does not resolve the check has made an illegal move, however correct the movement. The robust rule is to generate pattern-correct moves, apply each one, and discard any after which the mover's king is attacked, which handles all of these cases and the en passant pin with no special code.

2. Check whether the side to move is in check. If it is, the game is checkmate and that side loses; if it is not, the game is stalemate, which is a draw. Section 92.1's bug was treating "no legal moves" as a loss unconditionally, which converted every stalemate into a win for the side that had, in chess terms, blundered a winning position into a draw. The decision belongs in one place in the end-conditions code, tested with known stalemate positions, because a mistake there corrupts results and ratings rather than producing a visible error.

3. Because the board does not record history. A king standing on e1 with a rook on h1 looks identical whether neither has ever moved or the king walked to f1 and back. Only the first case permits castling. The rights must therefore be part of the position's state, removed permanently the first time the king or the relevant rook leaves its home square, or the rook is captured there, and never restored. This is also why FEN stores castling rights as their own field: they are information the placement cannot supply.

4. Because a queen is not a kind of rook, and inheritance asserts that it is. Any code written for rooks, such as checking which pieces may participate in castling or which piece sits on a home corner, will accept a queen through the type system, which is the substitutability problem the Liskov principle in Chapter 81 warns about. The reuse it seems to offer, orthogonal sliding, is better obtained by composition: a sliding move generator configured with orthogonal directions for a rook, diagonal for a bishop, and both for a queen. Inheritance also makes promotion awkward, since a pawn object must be replaced by a queen object, whereas a value-based piece simply changes the value in a square.

5. Because flags encode facts that the server must establish for itself: whether a move is a castle, an en passant capture, a double push, or a promotion. A client that may set them can claim a castle for a king that has moved or an en passant capture when none is available, and if the server applied the flag's side effects, such as moving the rook or removing the captured pawn, it would be executing an illegal move. Accepting only from, to, and the requested promotion piece, then finding the matching move in the server's own legal move list, means every flag comes from the server's rules and every side effect is the correct one.

6. Both instances read the game at the same ply and both find the move legal, but each writes with `UPDATE game ... WHERE id = :id AND ply = :ply`. The database applies the first and increments the ply; the second updates zero rows because the ply no longer matches, and its transaction rolls back. The move table's primary key on `(game_id, ply)` is an independent second guard that refuses a second move at the same ply even if the conditional update were removed. The client move id then lets a later retry of the same move receive "already applied" rather than an error. No lock, distributed or otherwise, is required.

7. Because chess rules interact in ways nobody enumerates by hand. A set of example tests checks the cases its author thought of, and rules bugs live precisely in the cases nobody thought of: castling rights after a rook capture, en passant exposing a king along a rank, promotion with capture into check. Perft counts every leaf of the legal move tree to a given depth from a known position and compares the total with published values computed by many independent engines. A single wrong move anywhere in that tree changes the count, and the divide variant pinpoints which root move is wrong. Matching the published numbers on positions designed to contain every special rule is evidence of correctness that example tests cannot approach.

## 92.19 Hands-on Exercise

**Part 1: build the naive validator.** Implement pattern-only move checking and construct three positions where it accepts an illegal move: a pinned piece, a king moving into check, and ignoring check. Write each as a failing test.

**Part 2: build the rules engine.** Implement `Position`, the four generators, `AttackMap`, and `Rules` from Section 92.5. Make Part 1's tests pass without adding any special-case code.

**Part 3: run perft.** Implement perft and divide. Match the start position to depth 5 and Kiwipete to depth 3, then add two more standard positions from the Chess Programming Wiki. Record every bug perft found that your unit tests had not.

**Part 4: end conditions.** Implement checkmate, stalemate, insufficient material, fivefold repetition with Zobrist keys, and the seventy-five-move rule. Write a test for each from a known position.

**Part 5: put it online.** Build `GameService` with ply compare-and-set and client move ids behind a WebSocket endpoint, running two instances. Write a test that sends every move twice, concurrently, to both instances, and assert that every game ends with a valid move history.

**Part 6: the clock.** Implement the server-side `ChessClock` with an injected `java.time.Clock` so tests control time. Add a flag timer and test a player who disconnects mid-game.

**Part 7: an engine player.** Wrap Stockfish through UCI behind the `Player` interface and play a full game against it, with the server validating the engine's moves like any other player's.

**Part 8: reflect.** For each interface you created, write one sentence on the axis of variation it serves. Delete any that serve none.

## 92.20 Further Reading

- FIDE Laws of Chess, the current edition, especially the articles on castling, en passant, promotion, and the drawn-game rules.
- The Chess Programming Wiki: perft results, Zobrist hashing, board representations, 0x88, bitboards, and move generation.
- Lichess source code on GitHub: lila (server), scalachess (rules library), and lila-ws (WebSocket service).
- Stockfish source code and documentation, for the engine-side design choices.
- The UCI protocol specification, for engine integration.
- The PGN standard (Steven J. Edwards) and the FEN specification it includes.
- *Effective Java*, Joshua Bloch, on immutability and favouring composition over inheritance.
- Chapter 80 (OOP) and Chapter 81 (SOLID, especially Liskov), Chapter 82 for factories and builders, Chapter 83 for Strategy and Observer, Chapter 24 for stateful services and ownership, Chapter 51 for why a version check beats a lock here, Chapter 73 for WebSockets, Chapter 91 for the same compare-and-set idea applied to seats, and Chapter 125 for real-time multiplayer games at system scale.

---

**Next chapter: Chapter 93, Snake Game.** A real-time game with a single player and a clock that never stops: the game loop and fixed timesteps, why a deque and a hash set are the whole data model, the input bug that kills players who press two keys too quickly, and how to keep the game thread and the input thread from corrupting each other.
