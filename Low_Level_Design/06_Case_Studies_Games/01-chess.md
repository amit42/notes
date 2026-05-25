# 6.1 — Chess

> Chess is the case study where **inheritance pulls its weight**. The set of pieces is a closed, well-defined taxonomy: King, Queen, Rook, Bishop, Knight, Pawn — each with a different `canMove()` rule. This is one of the few designs where a deep abstract-base + concrete-subclass hierarchy is unambiguously the right choice. Also showcases the **Command pattern** (every move is a Command, replayable from a game log).

## Problem statement

Design an **online chess game** supporting two players, all standard rules, and a complete move log.

## Requirements

> **R1.** Two online players per game.
>
> **R2.** All standard international chess rules.
>
> **R3.** Each player is randomly assigned white or black.
>
> **R4.** Players alternate; white plays first.
>
> **R5.** Players cannot undo or roll back moves.
>
> **R6.** Maintain a log of all moves.
>
> **R7.** Initial setup: 8 pawns, 2 rooks, 2 bishops, 2 knights, 1 queen, 1 king per side.
>
> **R8.** End conditions: checkmate, stalemate, resignation, forfeit.

## Actors and use cases

```
              ┌─────────── Chess Game ───────────┐
              │                                   │
 Player  ──►│ ( make move )                     │
       ────►│ ( offer / accept draw )           │
       ────►│ ( resign )                        │
              │                                   │
 Admin   ──►│ ( ban / modify player )           │
              │                                   │
 System  ──►│ ( validate move )                 │
       ────►│ ( detect checkmate / stalemate )  │
       ────►│ ( record move )                   │
              └───────────────────────────────────┘
```

## Identifying classes

- **Game** — the game session.
- **Player** — one participant.
- **Account** — base; `PlayerAccount`, `AdminAccount`.
- **Board** — the 8×8 grid.
- **Box** — one square on the board (file × rank, optional piece).
- **Piece** — abstract; subclasses: **King**, **Queen**, **Rook**, **Bishop**, **Knight**, **Pawn**.
- **Move** — a single move (from-box, to-box, piece moved, captured piece if any, castling flag).
- **GameController** — receives player input.
- **GameView** — renders the game.

Enums:

```
enum GameStatus  { ACTIVE, BLACK_WIN, WHITE_WIN, FORFEIT, STALEMATE, RESIGNATION }
enum AccountStatus { ACTIVE, CLOSED, BLACKLISTED }
```

## Class diagram (ASCII)

```
                ┌──────────────────────┐
                │        Game          │
                │──────────────────────│
                │ players[2]           │
                │ board                │
                │ moves                │
                │ status               │
                │ currentTurn          │
                │──────────────────────│
                │ playerMove(p,from,to)│
                │ end()                │
                └─────┬────────────────┘
                      │ 1
        ┌─────────────┼─────────────┐
        │             │             │
        ◇ 1           ◆ 1           ◆ *
        ▼ 2           ▼             ▼
   ┌──────────┐  ┌──────────┐  ┌──────────┐
   │  Player  │  │  Board   │  │   Move   │
   │──────────│  │──────────│  │──────────│
   │ account  │  │ 8x8 grid │  │ start    │
   │ whiteSide│  │ resetBoard│ │ end      │
   └──────────┘  └────┬─────┘  │ pieceMoved│
                       │ ◆ *   │ pieceKilled│
                       ▼       │ castling  │
                  ┌──────────┐ │ player    │
                  │   Box    │ └────┬──────┘
                  │──────────│      │
                  │ x, y     │      │
                  │ piece    │      │ refs start, end
                  └────┬─────┘      │
                       │ 0..1       │
                       ▼            │
                 ┌──────────┐      │
                 │  Piece   │◄─────┘
                 │«abstract»│
                 │──────────│
                 │ white?   │
                 │ killed?  │
                 │──────────│
                 │canMove(...) │  abstract
                 └─────┬────┘
        ┌────┬────┬───┼────┬────┬────┐
        ▷ King ▷ Queen ▷ Rook ▷ Bishop ▷ Knight ▷ Pawn
```

Each piece subclass implements `canMove(Board board, Box start, Box end)` differently. That's where the chess rules live.

## Key sequence — playing a move

```
   Player    GameController    Game       Board      Box      Piece
   │ submitMove(from, to)│      │          │         │         │
   │────────────────────►│      │          │         │         │
   │                     │ playerMove(from, to)      │         │
   │                     │ ────►│          │         │         │
   │                     │      │ currentTurn?
   │                     │      │ ──┐      │         │         │
   │                     │      │◄─┘ this player's turn         │
   │                     │      │          │         │         │
   │                     │      │ box(from)│         │         │
   │                     │      │ ────────►│         │         │
   │                     │      │◄── box ──│         │         │
   │                     │      │          │         │         │
   │                     │      │ box(to)  │         │         │
   │                     │      │ ────────►│         │         │
   │                     │      │◄── box ──│         │         │
   │                     │      │ piece.canMove(board, from, to)
   │                     │      │ ──────────────────────────►│
   │                     │      │◄── true ──────                 │
   │                     │      │                                │
   │                     │      │ create Move(from, to, piece, killed) │
   │                     │      │ ──┐                              │
   │                     │      │◄─┘ move                          │
   │                     │      │ moves.add(move)                  │
   │                     │      │                                  │
   │                     │      │ from.piece = null                │
   │                     │      │ to.piece = piece                 │
   │                     │      │                                  │
   │                     │      │ check for checkmate / stalemate │
   │                     │      │ ──┐                              │
   │                     │      │◄─┘ updateStatus                  │
   │                     │      │                                  │
   │                     │      │ currentTurn = opponent           │
   │◄── moveResult ──────                                            │
```

The Player → GameController → Game flow keeps the UI decoupled from the rules: GameController is the orchestrator, Game is the rule enforcer.

## State diagram — Game

```
              ●
              │
              ▼
         (  ACTIVE  )
            │ │ │ │
       ─────┼─┼─┼─────┐
       │    │ │ │     │
   white  black │   resign / forfeit
   wins   wins  │     │
       │    │ stalemate
       ▼    ▼   │     ▼
   ( WHITE )( BLACK )( STALE  )( RESIG- /
    _WIN)    _WIN)   MATE)     FORFEIT)
       │     │       │          │
       └─────┴───────┴──────────┘
                  │
                  ▼
                  ◎
```

## Design pattern callouts

- **Inheritance hierarchy.** This is the textbook case for inheritance: a closed set of subtypes (six piece kinds), each with substantially different behaviour in the same operation (`canMove`). LSP is honoured because every subclass genuinely answers the same question.
- **Command (light).** Each `Move` is a Command — it captures the request as an object. The move log is a stream of Commands. In principle, this enables undo (though R5 forbids it) and replay.
- **Strategy (implicit).** The `canMove` per-piece is a strategy, but the natural way to express it is via subclassing, not a separate Strategy interface.
- **State.** Game lifecycle has 5+ terminal states; an enum + transition methods.

## Code skeleton

```java
public class Game {
    private Player[] players;
    private Player currentTurn;
    private GameStatus status;
    private Board board;
    private List<Move> moves = new ArrayList<>();

    public boolean playerMove(Player p, int startX, int startY,
                               int endX, int endY) {
        if (p != currentTurn) return false;
        if (status != GameStatus.ACTIVE) return false;

        Box start = board.box(startX, startY);
        Box end   = board.box(endX, endY);

        Piece piece = start.getPiece();
        if (piece == null || piece.isWhite() != p.isWhiteSide()) return false;

        if (!piece.canMove(board, start, end)) return false;

        Piece killed = end.getPiece();
        Move move = new Move(p, start, end, piece, killed);

        if (killed != null) killed.setKilled(true);
        if (killed instanceof King) {
            status = p.isWhiteSide() ? GameStatus.WHITE_WIN
                                     : GameStatus.BLACK_WIN;
        }

        moves.add(move);
        end.setPiece(piece);
        start.setPiece(null);

        if (status == GameStatus.ACTIVE) {
            currentTurn = (p == players[0]) ? players[1] : players[0];
        }
        return true;
    }
}

public class Board {
    private Box[][] boxes = new Box[8][8];

    public Board() { resetBoard(); }

    public Box box(int x, int y) { return boxes[x][y]; }

    public void resetBoard() {
        // place white back rank
        boxes[0][0] = new Box(0, 0, new Rook(true));
        boxes[0][1] = new Box(0, 1, new Knight(true));
        boxes[0][2] = new Box(0, 2, new Bishop(true));
        boxes[0][3] = new Box(0, 3, new Queen(true));
        boxes[0][4] = new Box(0, 4, new King(true));
        boxes[0][5] = new Box(0, 5, new Bishop(true));
        boxes[0][6] = new Box(0, 6, new Knight(true));
        boxes[0][7] = new Box(0, 7, new Rook(true));
        for (int y = 0; y < 8; y++) boxes[1][y] = new Box(1, y, new Pawn(true));
        // mirror for black; empty squares in middle
        // ...
    }
}

public abstract class Piece {
    protected boolean white;
    protected boolean killed;

    public Piece(boolean white) { this.white = white; }

    public abstract boolean canMove(Board board, Box start, Box end);
}

public class Knight extends Piece {
    public Knight(boolean white) { super(white); }

    public boolean canMove(Board board, Box start, Box end) {
        // Same color piece blocks?
        if (end.getPiece() != null &&
            end.getPiece().isWhite() == this.white) return false;
        int dx = Math.abs(start.getX() - end.getX());
        int dy = Math.abs(start.getY() - end.getY());
        return (dx == 2 && dy == 1) || (dx == 1 && dy == 2);
    }
}

public class King extends Piece {
    private boolean castlingDone;
    public King(boolean white) { super(white); }
    public boolean canMove(Board board, Box start, Box end) { ... }
}
```

## Common pitfalls

- **Storing the board as `List<Piece>` not `Box[][]`.** You lose the spatial structure. A board is a grid; a grid maps to a 2D array.
- **Moving piece's `canMove` into Game.** Then Game has a switch on piece type — an OCP violation. Keep `canMove` polymorphic on `Piece`.
- **Forgetting castling, en passant, promotion.** Edge cases of chess; mention them and decide whether to model.
- **Mutating Box.piece without tracking captured pieces.** The captured piece should be in the `Move` record for completeness (and replay).
- **Mixing UI with game.** `Game` should be UI-agnostic; `GameView` renders.

## Extension exercises

- **AI opponent.** Replace one `Player` with a `BotPlayer` that uses minimax. The Game model doesn't change.
- **Time control.** Each player has a clock; if it runs out, that player forfeits.
- **Save/restore game.** The move log is sufficient to replay any game.

## Summary

| Concept | Choice |
|---|---|
| Piece variants | Inheritance — abstract `Piece`, six subclasses |
| `canMove` | Polymorphic per subclass |
| Move log | List of `Move` (Command-pattern-light) |
| Board | `Box[8][8]` |
| Patterns | Inheritance + polymorphism, Command (light), State (lifecycle) |

Next: [Blackjack and Deck of Cards](./02-blackjack.md).
