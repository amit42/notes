# 6.2 — Blackjack and a Deck of Cards

> The Blackjack design surfaces two distinct skills: (1) modelling a **deck of cards** as a reusable abstraction (every card game uses one), and (2) modelling the **game flow** of Blackjack as a finite state machine involving bets, hits, splits, and dealer rules. The deck-of-cards portion is reusable for poker, solitaire, bridge — design it cleanly and you've made a library.

## Problem statement

Design a **Blackjack game** with a casino-style dealer and one or more players.

## Requirements

> **R1.** Standard 52-card deck (or multiple decks combined in a shoe).
>
> **R2.** Each card has a suit and a face value.
>
> **R3.** Each player starts with two cards face up; dealer has one face up and one face down (the hole card).
>
> **R4.** Card values: number cards 2-10 face value; face cards (J/Q/K) = 10; Ace = 1 or 11.
>
> **R5.** Player can: **hit** (draw), **stand**, **double** (double bet, one more card), **split** (if two same-rank cards), accept **insurance** (if dealer shows Ace).
>
> **R6.** Dealer must hit on 16 or less, stand on 17 or more.
>
> **R7.** Goal: hand closer to 21 than dealer's without going over (bust).
>
> **R8.** Blackjack (Ace + 10-value as initial two) pays 3:2; other wins pay 1:1.

## Actors and use cases

```
              ┌────────── Blackjack ──────────┐
              │                                │
 Player  ──►│ ( place bet )                  │
       ────►│ ( hit )                        │
       ────►│ ( stand )                      │
       ────►│ ( double down )                │
       ────►│ ( split )                      │
       ────►│ ( accept / decline insurance ) │
              │                                │
 Dealer  ──►│ ( deal hands )                 │
       ────►│ ( play dealer hand )           │
       ────►│ ( resolve bets )               │
              └────────────────────────────────┘
```

## Identifying classes

The deck-of-cards layer (reusable):

- **Card** — suit + face value.
- **Deck** — 52 cards.
- **Shoe** — multiple decks combined (casino practice).
- **Hand** — a collection of cards held by a player.

Blackjack-specific layer:

- **BlackjackCard** — extends Card; encodes Blackjack-specific value (Ace = 1 or 11, face cards = 10).
- **BlackjackHand** — extends Hand; computes hard/soft totals; detects "blackjack".
- **Player** — places bets, plays a hand.
- **Dealer** — special player; follows fixed rules.
- **Bet** — an amount staked.
- **Game** — orchestrates the round.

Bet types:

- **AnteBet** — initial mandatory bet.
- **InsuranceBet** — half ante, when dealer shows Ace.
- **SplitBet** — match of original ante to split.
- **DoubleDownBet** — match of original ante to double down.

Enums:

```
enum Suit  { HEART, SPADE, CLUB, DIAMOND }
enum HandOutcome { WIN, LOSE, PUSH, BLACKJACK_WIN }
```

## Class diagram (ASCII)

```
   ┌──────────┐
   │   Card   │
   │──────────│
   │ suit     │
   │ faceValue│
   └─────┬────┘
         │
         ▷ BlackjackCard
           ┌──────────────────┐
           │  BlackjackCard   │
           │──────────────────│
           │ pointValue()     │
           │ isAce()          │
           └──────────────────┘

   ┌──────────┐ 1   *   ┌────────────┐
   │   Deck   │◆────────│    Card    │
   │──────────│         └────────────┘
   │ shuffle()│
   │ deal()   │
   └──────────┘

   ┌──────────┐ 1   *   ┌────────────┐
   │   Shoe   │◆────────│    Deck    │
   │──────────│         └────────────┘
   │ deal()   │
   └──────────┘

   ┌────────────────┐ 1   *  ┌────────────┐
   │      Hand      │◆───────│    Card    │
   │────────────────│        └────────────┘
   │ add(card)      │
   │ size()         │
   └─────┬──────────┘
         │
         ▷ BlackjackHand
           ┌────────────────────┐
           │   BlackjackHand    │
           │────────────────────│
           │ hardTotal()        │
           │ softTotal()        │
           │ bestTotal()        │
           │ isBlackjack()      │
           │ isBust()           │
           └────────────────────┘

   ┌──────────┐ 1   *   ┌──────────────┐
   │  Player  │◆────────│ BlackjackHand│
   │──────────│         └──────────────┘
   │ name     │
   │ stake    │
   │──────────│
   │ placeBet │
   │ hit/stand│ etc.
   └──────────┘

   ┌──────────────┐
   │   Dealer     │
   │──────────────│
   │ hand         │
   │──────────────│
   │ play() — fixed-rule
   └──────────────┘

   ┌───────────────────┐
   │      Game         │
   │───────────────────│
   │ shoe              │
   │ players           │
   │ dealer            │
   │───────────────────│
   │ playRound()       │
   │ offerBets()       │
   │ resolve()         │
   └───────────────────┘

   ┌────────┐
   │  Bet   │ «abstract»
   └───┬────┘
       ├──▷ AnteBet, InsuranceBet, SplitBet, DoubleDownBet
```

## Key sequence — one round of play

```
   Player        Game           Shoe         Dealer        Hand
   │ placeBet     │              │             │            │
   │─────────────►│              │             │            │
   │              │ deal()       │             │            │
   │              │─────────────►│             │            │
   │              │◄── card ─────              │            │
   │              │ ... two cards each (player, dealer)     │
   │              │                                          │
   │              │ dealerUpCard.isAce()?                    │
   │              │ ──┐                                       │
   │              │◄─┘ no                                     │
   │              │                                          │
   │              │ player.bestTotal() == 21?                │
   │              │ ──┐                                       │
   │              │◄─┘ no                                     │
   │              │                                          │
   │  hit/stand?  │                                          │
   │◄─────────────│                                          │
   │ hit          │                                          │
   │─────────────►│ deal()                                   │
   │              │ ─────────────►│                          │
   │              │◄── card ──    │                          │
   │              │ hand.add(card)│                          │
   │              │ bust?                                     │
   │              │ ──┐                                       │
   │              │◄─┘ no                                     │
   │ stand        │                                          │
   │─────────────►│                                          │
   │              │ dealer.play() │                          │
   │              │ ─────────────────────►│                  │
   │              │                       │ while hard < 17 │
   │              │                       │   draw           │
   │              │                       │◄┐                │
   │              │◄──── final ───────────│ │                │
   │              │ resolve()                                │
   │              │ ──┐                                       │
   │              │◄─┘ outcome → settle bets                  │
   │◄── outcome ──                                            │
```

## State diagram — Player's hand (within a round)

```
        ●
        │
        ▼
   ( DEALT_TWO )
       │ │ │ │
       │ │ │ └─ blackjack (21) ──► ( STAND )
       │ │ │
       │ │ └─ same rank ──► ( CAN_SPLIT )
       │ │
       │ └─ hit ──► ( PLAYING )
       │              │
       │              ├─ hit → ( PLAYING )
       │              ├─ bust → ( BUST )
       │              ├─ stand → ( STAND )
       │              └─ double → ( DOUBLED )
       │                              │
       │                              └─ one card → ( STAND_AFTER_DOUBLE )
       │
       └─ stand ──► ( STAND )
```

The lifecycle has a few absorbing states (`BUST`, `STAND`) and a couple of branching options (`SPLIT`, `DOUBLED`).

## Design pattern callouts

- **Inheritance hierarchy.** `Card`, `Hand`, `Bet` all use inheritance for genuine taxonomies.
- **Strategy.** Dealer's play strategy is fixed (hit on 16, stand on 17). Player's strategy is interactive (driven by user input). Could be modelled with a `Strategy` interface — `InteractivePlayerStrategy` vs. `DealerStrategy` vs. `BotStrategy`.
- **State.** Each hand traverses states within a round.
- **Factory.** Building `BlackjackCard` from a generic `Card`. Building specific `Bet` subtypes.

## Code skeleton

```java
public class Card {
    private final Suit suit;
    private final int faceValue;  // 1 = Ace, 11/12/13 = J/Q/K

    public Card(Suit s, int v) { suit = s; faceValue = v; }
}

public class BlackjackCard extends Card {
    public BlackjackCard(Suit s, int v) { super(s, v); }

    public int pointValue() {
        int v = getFaceValue();
        if (v == 1) return 11;            // Ace high by default
        if (v >= 11 && v <= 13) return 10; // face cards
        return v;
    }

    public boolean isAce() { return getFaceValue() == 1; }
}

public class BlackjackHand {
    private final List<BlackjackCard> cards = new ArrayList<>();

    public void add(BlackjackCard c) { cards.add(c); }

    public int hardTotal() {
        return cards.stream()
            .mapToInt(c -> c.isAce() ? 1 : c.pointValue()).sum();
    }

    public int softTotal() {
        int total = hardTotal();
        boolean hasAce = cards.stream().anyMatch(BlackjackCard::isAce);
        if (hasAce && total + 10 <= 21) return total + 10;
        return total;
    }

    public int bestTotal() {
        int soft = softTotal();
        return soft <= 21 ? soft : hardTotal();
    }

    public boolean isBlackjack() {
        return cards.size() == 2 && bestTotal() == 21;
    }

    public boolean isBust() { return hardTotal() > 21; }
}

public class Dealer {
    private BlackjackHand hand;

    public void play(Shoe shoe) {
        while (hand.hardTotal() <= 16) {
            hand.add((BlackjackCard) shoe.deal());
        }
    }
}

public class Game {
    private Shoe shoe;
    private List<Player> players;
    private Dealer dealer;

    public void playRound() {
        offerBets();
        dealInitial();
        for (Player p : players) playerHand(p);
        dealer.play(shoe);
        resolve();
    }

    private void playerHand(Player p) {
        while (!p.isDone()) {
            PlayerAction action = p.chooseAction(dealer.upCard());
            switch (action) {
                case HIT:    p.hand().add((BlackjackCard) shoe.deal()); break;
                case STAND:  p.stand(); break;
                case DOUBLE: p.doubleDown(); 
                             p.hand().add((BlackjackCard) shoe.deal());
                             p.stand(); break;
                case SPLIT:  p.split(); break;
            }
            if (p.hand().isBust()) p.resolveAsLoss();
        }
    }
}
```

## Common pitfalls

- **Ace as a single value.** Aces need *dual* valuation (1 or 11) computed at evaluation time. Don't hard-code one.
- **Hand without soft/hard distinction.** Even casual Blackjack code stumbles here.
- **Dealer as a special-case `Player`.** Better: `Dealer` is its own class; the role is genuinely different (fixed rules, special card visibility).
- **Bets as primitives.** Modelling `bet` as `double` everywhere loses semantic types — Insurance is distinct from Ante.
- **Resolving payouts inline.** Pull payout rules into a method or a `PayoutCalculator` value.

## Extension exercises

- **Surrender option.** A player can surrender for half their bet before any other action.
- **Card counting fairness.** Switch from one deck to a six-deck shoe to reduce counting effectiveness.
- **Multi-table tournament.** Many `Game` instances; aggregate winnings.

## Summary

| Concept | Choice |
|---|---|
| Card abstraction | Generic `Card` → `BlackjackCard` |
| Hand valuation | Hard/soft total with Ace duality |
| Dealer | Distinct class with fixed-rule `play()` |
| Bets | Typed (`Ante`, `Insurance`, `Split`, `Double`) |
| Patterns | Inheritance, State (light), Strategy (player vs. dealer) |

Next: [Online Stock Brokerage](./03-online-stock-brokerage.md).
