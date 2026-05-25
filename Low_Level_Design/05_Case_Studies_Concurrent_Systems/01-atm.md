# 5.1 — ATM (Automated Teller Machine)

> The ATM is the case study where **state matters most**. The machine is a hardware-driven state machine: it sits idle, accepts a card, prompts for a PIN, authenticates with the bank, and depending on success transitions between several modes. Transactions are first-class **Command** objects. This is the case study for showing State + Command in concert.

## Problem statement

Design an **ATM** that authenticates customers via card + PIN and supports balance inquiry, deposit, withdrawal, and transfer.

## Requirements

> **R1.** Hardware components: card reader, keypad, screen, cash dispenser, deposit slot, printer.
>
> **R2.** Communication infrastructure to the bank for transaction processing.
>
> **R3.** Customer has Checking and/or Savings accounts.
>
> **R4.** Transactions supported: balance inquiry, cash deposit, check deposit, cash withdrawal, fund transfer.
>
> **R5.** Customer inserts card; ATM holds it until session ends or customer cancels.
>
> **R6.** Authentication: card + PIN, validated via bank.
>
> **R7.** Check deposits subject to manual bank verification — not credited immediately.
>
> **R8.** ATM logs hardware faults for operator triage.
>
> **R9.** Operator can turn the ATM on/off, refill cash, refill receipt paper, refill ink, retrieve deposits.
>
> **R10.** Bank manager queries reports: total deposits, total withdrawals, remaining cash.

## Actors and use cases

```
              ┌────────── ATM System ──────────┐
              │                                │
 Customer ──►│ ( balance inquiry )             │
       ────►│ ( withdraw cash )               │
       ────►│ ( deposit cash )                │
       ────►│ ( deposit check )               │
       ────►│ ( transfer funds )              │
              │                                │
 Operator ──►│ ( turn on/off )                 │
       ────►│ ( refill cash / paper / ink )   │
       ────►│ ( collect deposits )            │
              │                                │
 BankMgr ──►│ ( report total deposits )       │
       ────►│ ( report total withdrawals )    │
       ────►│ ( check cash remaining )        │
              └────────────────────────────────┘
```

## Identifying classes

Two clusters: **hardware** and **transactions**.

Hardware:

- **ATM** — coordinator; owns the hardware components.
- **CardReader** — reads the magnetic stripe / chip.
- **Keypad** — input device.
- **Screen** — output device.
- **CashDispenser** — dispenses cash.
- **DepositSlot** — accepts cash or check.
- **Printer** — prints receipts.

Transactions (modelled as Command objects):

- **Transaction** — abstract.
- **BalanceInquiry**, **Deposit**, **Withdraw**, **Transfer** — concrete commands.
- **CashDeposit**, **CheckDeposit** — subclasses of Deposit.

External / shared:

- **Customer** — the user.
- **Card** — the customer's ATM card.
- **Account** — abstract; **CheckingAccount**, **SavingsAccount** subclasses.
- **Bank** — the external system; the ATM talks to it.

Enums:

```
enum TransactionType   { BALANCE_INQUIRY, DEPOSIT_CASH, DEPOSIT_CHECK,
                         WITHDRAW, TRANSFER }
enum TransactionStatus { SUCCESS, FAILURE, BLOCKED, FULL, PARTIAL }
enum CustomerStatus    { ACTIVE, BLOCKED, COMPROMISED, ARCHIVED, CLOSED }
```

## Class diagram (ASCII)

```
                       ┌──────────────────────────┐
                       │           ATM            │
                       │──────────────────────────│
                       │ atmID, location          │
                       │──────────────────────────│
                       │ authenticate(card, pin)  │
                       │ runTransaction(t)        │
                       └────────┬─────────────────┘
                                │ 1
              ┌─────────────────┼──────────────┬────────────┬──────────┐
              │ ◆               │ ◆            │ ◆          │ ◆        │ ◆
              ▼ 1               ▼ 1            ▼ 1          ▼ 1        ▼ 1
       ┌──────────┐       ┌──────────┐  ┌──────────┐ ┌──────────┐ ┌──────────┐
       │CardReader│       │  Keypad  │  │  Screen  │ │CashDisp  │ │ Printer  │
       └──────────┘       └──────────┘  └──────────┘ └──────────┘ └──────────┘

                       ┌──────────────┐
                       │  DepositSlot │
                       └──────────────┘

   ┌──────────────┐    1     0..1     ┌──────────┐
   │   Customer   │◇──────────────────│   Card   │
   │──────────────│                   └──────────┘
   │ name, email  │
   │ status       │
   └─────┬────────┘
         │ 1
         │ ◇ has
         ▼ 1..*
   ┌──────────────┐
   │   Account    │ «abstract»
   │──────────────│
   │ number       │
   │ totalBal     │
   │ availBal     │
   └──┬───────────┘
      │
      ├──▷ CheckingAccount  (withdrawLimit)
      └──▷ SavingsAccount   (interestRate)

   ┌──────────────┐                  ┌──────────┐
   │ Transaction  │ «abstract»       │   Bank   │
   │──────────────│ ◇───────────────►│──────────│
   │ id           │ talks to         │ url      │
   │ status       │                  └──────────┘
   │ amount       │
   │──────────────│
   │ execute()    │
   └──┬───────────┘
      │
      ├──▷ BalanceInquiry
      ├──▷ Withdraw
      ├──▷ Deposit ──▷ CashDeposit, CheckDeposit
      └──▷ Transfer
```

## Key sequence — cash withdrawal

```
   Customer  CardReader     ATM        Bank          Account       CashDisp
   │ insertCard │            │           │            │             │
   │───────────►│            │           │            │             │
   │            │ readCard() │           │            │             │
   │            │───────────►│           │            │             │
   │ enterPIN   │            │           │            │             │
   │───────────►│            │           │            │             │
   │            │            │ authenticate(card,pin)│             │
   │            │            │──────────►│            │             │
   │            │            │           │ verify()   │             │
   │            │            │           │───────────►│             │
   │            │            │           │◄── ok ────│             │
   │            │            │◄── token ─│            │             │
   │            │            │           │            │             │
   │ withdraw($200, CHECKING)│           │            │             │
   │─────────────────────────►│          │            │             │
   │            │            │ create Withdraw cmd    │             │
   │            │            │ execute()              │             │
   │            │            │ ─────────►│            │             │
   │            │            │           │ debit($200, CHECKING)   │
   │            │            │           │───────────►│            │
   │            │            │           │◄── ok ────│            │
   │            │            │◄── ok ───│            │            │
   │            │            │ dispense($200)                      │
   │            │            │─────────────────────────────────────►│
   │            │            │◄── cash ─────────────────────────── │
   │            │            │ printReceipt()                       │
   │            │            │──────────────────────► Printer       │
   │◄── cash + receipt ───── │                                       │
```

## State diagram — ATM session

```
              ●
              │
              ▼
        ( IDLE )
              │
        cardInserted
              ▼
        ( CARD_INSERTED )
              │
        pinEntered
              ▼
        ( AUTHENTICATING )
            │       │
       success     fail
            │       └──► ( AUTH_FAILED ) ──► ( IDLE )
            ▼
       ( AUTHENTICATED )
            │
        chooseTxn
            ▼
       ( TXN_IN_PROGRESS )
            │
        complete / cancel
            ▼
       ( EJECTING_CARD )
            │
            ▼
        ( IDLE )
```

The state diagram makes explicit that the ATM is a hardware finite state machine. Each transition is triggered by an external event (card inserted, PIN entered) or an internal completion (transaction done).

## Design pattern callouts

- **Command.** `Transaction` is a textbook Command: each transaction type is an object with `execute()`. Commands are easy to log, retry, audit. The ATM doesn't know the difference between `Withdraw` and `Deposit` — it just calls `execute()`.
- **State.** The ATM session is a finite state machine. Production implementations often use the State pattern with one class per state. For interviews, an enum + switch suffices.
- **Strategy.** Different `Account` subclasses (Checking vs. Savings) have different `withdraw()` behaviour (withdrawal limits, fees). This is technically Strategy via inheritance.
- **Singleton.** The ATM hardware is one instance; conceptually a Singleton.
- **Facade.** The ATM class is a Facade over its hardware components — the customer interacts with the ATM, not directly with each device.

## Code skeleton

```java
public class ATM {
    private String atmID;
    private Address location;
    private CardReader cardReader;
    private Keypad keypad;
    private Screen screen;
    private CashDispenser dispenser;
    private DepositSlot depositSlot;
    private Printer printer;

    private Bank bank;
    private Customer currentCustomer;
    private double cashOnHand;

    public boolean authenticate(Card card, int pin) {
        return bank.verify(card, pin);
    }

    public boolean executeTransaction(Transaction t) {
        return t.execute();
    }
}

public abstract class Transaction {
    protected String id;
    protected TransactionStatus status;
    protected double amount;
    protected Customer customer;
    public abstract boolean execute();
}

public class Withdraw extends Transaction {
    private Account account;
    private CashDispenser dispenser;

    @Override
    public boolean execute() {
        if (account.getAvailableBalance() < amount) {
            status = TransactionStatus.FAILURE;
            return false;
        }
        if (!account.debit(amount)) {
            status = TransactionStatus.FAILURE;
            return false;
        }
        if (!dispenser.dispense(amount)) {
            account.credit(amount);  // rollback
            status = TransactionStatus.FAILURE;
            return false;
        }
        status = TransactionStatus.SUCCESS;
        return true;
    }
}

public abstract class Account {
    protected int accountNumber;
    protected double totalBalance;
    protected double availableBalance;

    public boolean debit(double amount) {
        if (availableBalance < amount) return false;
        availableBalance -= amount;
        totalBalance -= amount;
        return true;
    }

    public void credit(double amount) {
        availableBalance += amount;
        totalBalance += amount;
    }
}

public class CheckingAccount extends Account {
    private double withdrawLimit;

    @Override
    public boolean debit(double amount) {
        if (amount > withdrawLimit) return false;
        return super.debit(amount);
    }
}
```

## Common pitfalls

- **Coupling ATM to specific account types.** The ATM should call `account.debit(amount)` polymorphically, not switch on type.
- **No rollback on dispenser failure.** If the bank debited but the dispenser jammed, you've created a phantom withdrawal. Always rollback or compensate.
- **Mixing presentation and logic in ATM.** `ATM.showBalance()` shouldn't compute the balance — `Account.getAvailableBalance()` does, then the screen renders.
- **Forgetting the operator actor.** Many candidates skip refilling cash and dealing with hardware errors.
- **Holding a thread for the entire session.** Real ATMs run a state machine driven by events; don't model as a blocking sequence.

## Extension exercises

- **Concurrent transactions.** Two sessions across two ATMs hitting the same account — the bank, not the ATM, is the source of truth and uses optimistic or pessimistic locking.
- **Card-less withdrawal.** A token from a mobile app replaces the card; same Command, different authentication.
- **Cash management.** Add a `CashManager` that tracks denominations and refuses requests that can't be dispensed in available bills.

## Summary

| Concept | Choice |
|---|---|
| Transaction model | Command pattern (`Transaction.execute()`) |
| Session model | Finite state machine |
| Account variants | Inheritance with polymorphic `debit()` |
| Hardware | Composition under `ATM`; `ATM` as facade |
| External dependency | `Bank` modelled as a collaborator |
| Patterns | Command, State, Facade, Strategy |

Next: [Stack Overflow](./02-stack-overflow.md).
