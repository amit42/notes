# 5.3 — Cricinfo / Sports Tracking

> The cricket statistics website is the case study where **domain-specific aggregation hierarchies** dominate the design. A match has innings, an innings has overs, an over has balls — six balls per over, ten wickets per innings, a fixed pattern. Modelling this hierarchy correctly, plus the stats / commentary cross-cuts, is the design challenge.

(If cricket is unfamiliar: this is the world's second-most-watched sport. A match is structured into innings, an innings is broken into overs, an over is six balls. Each ball can produce runs, a wicket, or extras. Two batters bat at a time; bowlers rotate. The stats produced are deep and historical.)

## Problem statement

Design a **sports-tracking website** for cricket: schedule matches, record ball-by-ball play, compute stats, serve commentary.

## Requirements

> **R1.** Track all cricket-playing teams and their matches.
>
> **R2.** Live ball-by-ball commentary.
>
> **R3.** International cricket rules followed.
>
> **R4.** Each tournament has a squad per team; each match a playing-eleven from the squad.
>
> **R5.** Track stats for players, matches, tournaments.
>
> **R6.** Answer global queries: "highest wicket taker of all time", "most 100s in tests", etc.
>
> **R7.** Support match types: ODI, T20, Test.

## Actors and use cases

```
              ┌──────────── Cricinfo ───────────┐
              │                                  │
 Admin   ──►│ ( add/edit team )                │
       ────►│ ( add/edit player )              │
       ────►│ ( add tournament )               │
       ────►│ ( add match )                    │
       ────►│ ( record ball )                  │
       ────►│ ( record wicket )                │
              │                                  │
 Commen-  ──►│ ( add commentary for ball )      │
   tator    │                                  │
              │                                  │
 Reader   ──►│ ( view match / scorecard )       │
       ────►│ ( query stats )                  │
              │                                  │
 System   ──►│ ( aggregate stats )              │
              └──────────────────────────────────┘
```

## Identifying classes

Hierarchy of play:

- **Tournament** — a competition.
- **Match** — one game within a tournament; abstract; concrete types: **TestMatch**, **ODIMatch**, **T20Match**.
- **Innings** — one team batting.
- **Over** — six balls (within an innings).
- **Ball** — atomic unit; produces runs, a wicket, or extras.
- **Run** — runs from a ball; subclassed by type (Wide, NoBall, LegBye, Bye, Four, Six, etc.).
- **Wicket** — a dismissal.

Entities:

- **Team**, **Player**.
- **TournamentSquad** — a team's squad for a tournament.
- **Playing11** — selected eleven for a match.
- **Stadium**, **Umpire**, **Referee**, **Commentator**.

Stats:

- **Stat** — per-player, per-match, per-tournament aggregates.
- **StatQuery** — represents a query and its computed answer.
- **Commentary** — text attached to a ball.

Enums:

```
enum MatchFormat  { ODI, T20, TEST }
enum MatchResult  { LIVE, FINISHED, DRAWN, CANCELED }
enum WicketType   { BOWLED, CAUGHT, STUMPED, RUN_OUT, LBW, RETIRED_HURT,
                    HIT_WICKET, OBSTRUCTING }
enum BallType     { NORMAL, WIDE, NO_BALL, WICKET }
enum RunType      { NORMAL, FOUR, SIX, LEG_BYE, BYE, NO_BALL, OVERTHROW }
enum UmpireType   { FIELD, RESERVED, TV }
```

## Class diagram (ASCII)

```
                   ┌────────────────┐
                   │  Tournament    │
                   │────────────────│
                   │ name, year     │
                   │ pointsTable    │
                   └───────┬────────┘
                           │ 1
                           │ ◆ owns
                           ▼ *
                   ┌────────────────┐
                   │     Match      │ «abstract»
                   │────────────────│
                   │ id, date       │
                   │ teamA, teamB   │
                   │ stadium        │
                   │ result         │
                   └───────┬────────┘
              ┌────────────┼────────────┐
              │            │            │
              ▷ ODIMatch   ▷ T20Match   ▷ TestMatch
                           │ 1
                           │ ◆ owns
                           ▼ 1..* (1 or 2 for ODI/T20; 4 for Test)
                   ┌────────────────┐
                   │    Innings     │
                   │────────────────│
                   │ battingTeam    │
                   │ runs, wickets  │
                   └───────┬────────┘
                           │ 1
                           │ ◆ owns
                           ▼ *
                   ┌────────────────┐
                   │     Over       │
                   │────────────────│
                   │ number, bowler │
                   └───────┬────────┘
                           │ 1
                           │ ◆ owns
                           ▼ *
                   ┌────────────────┐
                   │     Ball       │
                   │────────────────│
                   │ batter, bowler │
                   │ ballType       │
                   │ commentary     │
                   └───┬─────────┬──┘
                       │         │
                       │ 0..*    │ 0..1
                       ▼         ▼
                  ┌────────┐  ┌──────────┐
                  │  Run   │  │  Wicket  │
                  └────────┘  └──────────┘

   ┌────────┐ 1   *   ┌──────────┐
   │  Team  │─────────│ Player   │
   └────────┘         └──────────┘
        │ 1                      *
        │ has *                  │ from
        ▼                        │
   ┌─────────────────┐           │
   │TournamentSquad  │ ──────────┘
   └────┬────────────┘
        │ 1
        │ 1   selects 11
        ▼
   ┌──────────────┐
   │  Playing11   │
   │──────────────│
   │ captain      │
   │ keeper       │
   └──────────────┘

   ┌────────┐
   │  Stat  │
   │────────│
   │ player or team or tournament reference
   │ value
   └────────┘
```

## Recording a ball — the central operation

The act of recording a ball is the most frequent operation; it must cleanly propagate to many aggregates.

```
   Admin       Match       Innings    Over      Ball       Stat
   │ recordBall(bowler, batter, runType, wicket?)
   │──────────►│           │          │         │           │
   │           │ currentInnings()    │          │           │
   │           │──┐         │         │         │           │
   │           │◄─┘ innings1│         │         │           │
   │           │           │ currentOver()                  │
   │           │           │──┐       │         │           │
   │           │           │◄─┘ over3 │         │           │
   │           │           │ recordBall(...)    │           │
   │           │           │ ─────────►│         │           │
   │           │           │          │ create  │           │
   │           │           │          │ Ball/Run│           │
   │           │           │          │ ───────►│           │
   │           │           │          │         │ updateStats(batter, bowler, type)
   │           │           │          │         │ ──────────►│
   │           │           │ updateInningsTotal()           │
   │           │           │ ◄┐                              │
   │           │           │  │                              │
   │           │           │◄┘                               │
   │           │ updateMatchScore()                          │
   │           │◄┐                                            │
   │           │ │                                            │
   │◄───── ok ─│ │                                            │
```

Each level of the aggregate (Match → Innings → Over) is updated; the `Stat` collaborator is notified for player/team stats.

## State diagram — Match

```
              ●
              │
              ▼
         ( SCHEDULED )
              │
        toss-and-start
              ▼
         (   LIVE   )
              │
       ┌──────┼──────┐
       │      │      │
   finished drawn  abandoned/canceled
       │      │      │
       ▼      ▼      ▼
   ( FINISHED ) ( DRAWN ) ( CANCELED ) ──► ◎
```

## Design pattern callouts

- **Composite (sort of).** Match contains Innings contains Over contains Ball — a tree, but each level has its own type rather than a uniform interface. The classical Composite would require a `MatchComponent` shared base, useful if you want, e.g., to ask any level for "total runs scored".
- **Strategy.** Match-type-specific rules (Test vs. ODI) — `Match` subclasses encode the differences (number of innings, max overs, follow-on rules).
- **Observer.** When a `Ball` is recorded, observers update `Stat`s, `Commentary`, and any live-scorecard listeners.
- **Factory.** Different ball outcomes (Wide, Six, Wicket) produce different `Run` and `Wicket` subtypes.

## Code skeleton

```java
public abstract class Match {
    protected String id;
    protected LocalDate date;
    protected Team teamA;
    protected Team teamB;
    protected Stadium stadium;
    protected MatchResult result;
    protected List<Innings> innings = new ArrayList<>();

    public abstract int maxInningsPerSide();
    public abstract int maxOversPerInnings(); // -1 for unlimited (Test)

    public Innings currentInnings() {
        return innings.isEmpty() ? null : innings.get(innings.size() - 1);
    }
}

public class T20Match extends Match {
    public int maxInningsPerSide() { return 1; }
    public int maxOversPerInnings() { return 20; }
}

public class TestMatch extends Match {
    public int maxInningsPerSide() { return 2; }
    public int maxOversPerInnings() { return -1; }
}

public class Innings {
    private Team battingTeam;
    private int totalRuns;
    private int wicketsFallen;
    private List<Over> overs = new ArrayList<>();

    public Over currentOver() {
        return overs.isEmpty() ? null : overs.get(overs.size() - 1);
    }

    public void recordBall(Player batter, Player bowler,
                            BallType type, int runs, Wicket wicket) {
        Over o = needsNewOver() ? new Over(bowler) : currentOver();
        Ball b = new Ball(batter, bowler, type, runs, wicket);
        o.add(b);
        totalRuns += runs;
        if (wicket != null) wicketsFallen++;
        EventBus.publish(new BallRecordedEvent(b, this));
    }
}

public class StatUpdater {
    @Subscribe
    public void onBall(BallRecordedEvent e) {
        Ball b = e.ball();
        Stat batterStat = Stat.forPlayer(b.batter());
        batterStat.runsScored += b.runs();
        if (b.runs() == 4) batterStat.fours++;
        if (b.runs() == 6) batterStat.sixes++;
        // bowler stats similarly
    }
}
```

## Common pitfalls

- **Flat Ball list on Match.** Loses the over and innings boundaries; many stats (run rate per over, partnership) need that structure.
- **Coupling stats updates to Match.** Stats are cross-cutting; use an event bus / observer so adding new stats doesn't touch core domain code.
- **Hard-coding 6-balls-per-over.** Mostly true, but no-balls extend an over. The over's `add(Ball)` should account for that.
- **No subclass for match formats.** Trying to use one `Match` class with mode flags makes the rule logic a tangle of conditionals.
- **Commentary as a field on Ball.** Fine for one commentary, but multiple commentators (text + audio + Hindi + English) suggest a separate `Commentary` entity associated with `Ball`.

## Extension exercises

- **DRS (Decision Review System).** Each team has limited reviews; track them per innings.
- **Player-vs-player stats.** "How does batter X average against bowler Y?" — derivable, but expensive without pre-aggregation.
- **Multi-language commentary.** A `Commentary` aggregated entity with `(language, text)` tuples.

## Summary

| Concept | Choice |
|---|---|
| Match hierarchy | Match → Innings → Over → Ball |
| Match format | Subclass per format |
| Stats | Observer / event-driven |
| Wickets and runs | Separate entities attached to `Ball` |
| Patterns | Composite-like, Observer, Strategy (match rules) |

Next: [Case Studies — Games](../06_Case_Studies_Games/01-chess.md).
