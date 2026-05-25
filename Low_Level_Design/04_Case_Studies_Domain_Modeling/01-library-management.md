# 4.1 — Library Management System

> The canonical first case study. A library has rich enough structure to exercise inheritance, composition, lifecycle modelling, and reservation queues — but the domain is so familiar that the OO concepts shine without distraction.

## Problem statement

Design a **library management system** that tracks books, members, loans, reservations, and fines.

## Requirements

Time-boxed clarification yields the following:

> **R1.** Members can search for books by title, author, subject, and publication date.
>
> **R2.** Each book has a unique identifier (ISBN), plus title, author, subject, publication date.
>
> **R3.** There can be multiple physical copies of a book; each copy is a *book item* with a barcode and a rack location.
>
> **R4.** The system tracks who borrowed each book and on what dates.
>
> **R5.** A member can borrow at most **5 books** at a time.
>
> **R6.** A book can be loaned for at most **10 days**.
>
> **R7.** Overdue books incur fines.
>
> **R8.** Members can reserve books that are currently unavailable.
>
> **R9.** The system sends notifications: reserved-book-now-available; overdue reminders.
>
> **R10.** Every book item and library card has a unique barcode the system can scan.

Two user roles: **Member** (search, borrow, reserve, renew, return) and **Librarian** (everything members can do, plus add/edit/remove books and accounts).

## Actors and use cases

```
              ┌─────────── Library Management ───────────┐
              │                                          │
  Member ────►│ ( search books )                         │
       ─────►│ ( borrow book )                          │
       ─────►│ ( reserve book )                         │
       ─────►│ ( renew book )                           │
       ─────►│ ( return book )                          │
              │                                          │
  Librarian ─►│ ( all member use cases )                 │
       ─────►│ ( add/edit/remove book )                 │
       ─────►│ ( register/cancel member )               │
              │                                          │
  System ───►│ ( send notification )                    │
       ─────►│ ( accrue fine on overdue )               │
              └──────────────────────────────────────────┘
```

## Identifying classes

Scanning requirements for nouns:

- **Library** — the central entity.
- **Book** — the abstract title (ISBN, author, subject, publish date).
- **BookItem** — a specific copy (barcode, rack, status).
- **Member** — a borrowing user.
- **Librarian** — an administrative user.
- **BookLending** — a loan record (member, item, issue/due/return dates).
- **BookReservation** — a hold (member, item, request date).
- **Fine** — overdue penalty.
- **Catalog** — search index.
- **Rack** — physical location.
- **Notification** — message sent to a member.
- **Address**, **Person** — value/parent abstractions.

Why split `Book` and `BookItem`? `Book` is the bibliographic record; `BookItem` is the physical copy. Two distinct concepts: ISBN is on a `Book`; barcode is on a `BookItem`. Trying to merge them creates a `Book` class that's both a bibliographic record *and* one specific copy's status — a recipe for confused state.

Why a separate `BookLending` class instead of fields on `Member`? `Member` would accumulate a list of loan-records; that loan-record has its own state (issue date, due date, return date, fine accrued). Promoting it to a class gives it a home and makes each loan an addressable entity.

Common enums:

```
enum BookFormat   { HARDCOVER, PAPERBACK, AUDIO_BOOK, EBOOK, JOURNAL }
enum BookStatus   { AVAILABLE, RESERVED, LOANED, LOST }
enum AccountStatus{ ACTIVE, CLOSED, BLACKLISTED, BLOCKED }
enum ReservationStatus { WAITING, PENDING, CANCELED }
```

## Class diagram (ASCII)

```
                       ┌──────────────────────┐
                       │       Library        │
                       │──────────────────────│
                       │ name                 │
                       │ address              │
                       │──────────────────────│
                       │ addBook(item)        │
                       │ addMember(member)    │
                       └────────┬─────────────┘
                                │ 1
              ┌─────────────────┼──────────────────┐
              │ ◆ owns          │ ◇ has            │ ◆ owns
              ▼ *               ▼ *                ▼ 1..*
       ┌──────────┐       ┌────────────┐    ┌──────────────┐
       │  Rack    │       │  Member    │    │   Catalog    │
       │──────────│       │────────────│    │──────────────│
       │ number   │       │ id, name   │    │ updatedAt    │
       │ location │       │ status     │    │──────────────│
       └──────────┘       │ totalBooks │    │ searchByTitle│
                          │────────────│    │ searchByAuthor│
                          │ checkout() │    │ searchBySubject│
                          │ return()   │    │ searchByDate │
                          │ reserve()  │    └──────┬───────┘
                          │ renew()    │           │ indexes
                          └─────┬──────┘           ▼ *
                                │ 1         ┌──────────────┐
                                │           │     Book     │
                                │ holds     │──────────────│
                                ▼ 0..5      │ isbn         │
                          ┌─────────────┐   │ title        │
                          │ BookLending │   │ subject      │
                          │─────────────│   │ author       │
                          │ issueDate   │   │ publishDate  │
                          │ dueDate     │   │ format       │
                          │ returnDate  │   └──────┬───────┘
                          │ fine        │          │ 1
                          └─────┬───────┘          │
                                │                  ▼ *
                                │ 1         ┌──────────────┐
                                │ on        │  BookItem    │
                                └──────────►│──────────────│
                                            │ barcode      │
                                            │ status       │
                                            │ rack         │
                                            └──────┬───────┘
                                                   │ 1
                                                   │ may have
                                                   ▼ 0..1
                                            ┌────────────────┐
                                            │BookReservation │
                                            │────────────────│
                                            │ requestedDate  │
                                            │ status         │
                                            │ member         │
                                            └────────────────┘

   Person ◁── Member, Librarian
   Notifier ◁┄ EmailNotifier
```

Key relationships:

- `Library` *composes* its `Rack`s and `Catalog`s — physical and logical structures owned by the library.
- `Library` *aggregates* `Member`s — members exist independently of the library going out of business.
- `Book` *has* many `BookItem`s — one bibliographic record, many physical copies.
- `Member` has up to 5 `BookLending`s — the borrowing cap encoded as multiplicity.
- `BookItem` has at most one `BookLending` and at most one `BookReservation` at a time — the queue is FIFO and modelled as one current reservation per item.

## Key sequence — borrowing a book

```
   Member       Catalog       BookItem       BookLending     Notifier
   │ search(title)│            │              │              │
   │─────────────►│            │              │              │
   │◄── list ─────│            │              │              │
   │                                          │              │
   │ checkout(item)            │              │              │
   │─────────────────────────►│              │              │
   │             │             │ status?      │              │
   │             │             │──┐           │              │
   │             │             │◄─┘ AVAILABLE │              │
   │             │             │              │              │
   │             │             │ create(member, item, today, today+10) │
   │             │             │─────────────►│              │
   │             │             │              │              │
   │             │             │ status=LOANED│              │
   │             │             │──┐           │              │
   │             │             │◄─┘           │              │
   │             │             │              │              │
   │             │             │ scheduleReminder(lending)   │
   │             │             │────────────────────────────►│
   │◄───────────────────────── lending ──────                │
```

The interaction surfaces design questions:

- **Is the 5-book cap checked here?** Yes — `BookItem.checkout` first asks `Member.canBorrowMore()` (not drawn).
- **What if the book is reserved by someone else?** `BookItem.checkout` refuses; an alt fragment would show this.
- **Who computes the due date?** A `LoanPolicy` value (10 days) encapsulates the rule; both `BookLending` and the renewal flow consult it.

## State diagram — BookItem

```
              ●
              │
              ▼
        ( AVAILABLE )
         │       ▲
   loan  │       │ return
         ▼       │
       ( LOANED )│
         │       │
   reserved-while-loaned
         ▼       │
       ( LOANED ) (with reservation queue)
         │
   not-returned-in-time / fine accrues
         │
   member-loses-book / report LOST
         ▼
        ( LOST ) ──► ◎
```

(The state diagram simplifies — a real book item can cycle through LOANED → AVAILABLE many times.)

## Design pattern callouts

- **Observer.** The reservation system observes returns: when a `BookItem` transitions to `AVAILABLE`, any pending `BookReservation` is notified.
- **Strategy.** Search algorithms in `Catalog` (by title, author, subject, date) are interchangeable strategies; or, more simply, four methods on one class.
- **Singleton (cautious).** `Catalog` is naturally one-per-library; if you make it a Singleton, document why DI wouldn't work.
- **Factory.** `Notification` factory to create the right channel (email, SMS, in-app).

## Code skeleton (Java-flavoured pseudo)

```java
public abstract class Person {
    protected String name;
    protected Address address;
    protected String email;
    protected String phone;
}

public class Member extends Person {
    private String id;
    private AccountStatus status;
    private int totalBorrowed;

    public boolean checkout(BookItem item) {
        if (totalBorrowed >= LoanPolicy.MAX_BOOKS) return false;
        if (item.getStatus() != BookStatus.AVAILABLE) return false;
        BookLending.create(this, item, LocalDate.now());
        item.markLoaned();
        totalBorrowed++;
        return true;
    }

    public boolean reserve(BookItem item) { ... }
    public boolean renew(BookItem item)   { ... }
    public void returnItem(BookItem item) { ... }
}

public class Book {
    private String isbn;
    private String title;
    private List<Author> authors;
    private String subject;
    private LocalDate publishDate;
    private BookFormat format;
}

public class BookItem {
    private String barcode;
    private BookStatus status;
    private Rack rack;
    private Book book;

    public void markLoaned()  { status = BookStatus.LOANED; }
    public void markReturned(){ status = BookStatus.AVAILABLE; }
}

public class BookLending {
    private LocalDate issueDate;
    private LocalDate dueDate;
    private LocalDate returnDate;
    private double fine;
    private Member member;
    private BookItem item;

    public static BookLending create(Member m, BookItem i, LocalDate now) {
        BookLending bl = new BookLending();
        bl.issueDate = now;
        bl.dueDate = now.plusDays(LoanPolicy.MAX_DAYS);
        bl.member = m;
        bl.item = i;
        // persist
        return bl;
    }

    public boolean isOverdue() {
        return returnDate == null && LocalDate.now().isAfter(dueDate);
    }
}

public class LoanPolicy {
    public static final int MAX_BOOKS = 5;
    public static final int MAX_DAYS  = 10;
    public static final double FINE_PER_DAY = 0.50;
}
```

## Common pitfalls

- **Single `Book` class.** Merging Book and BookItem is the most common antipattern in this case study. Push back firmly: ISBN vs. barcode = two concepts.
- **`Member.books : List<Book>`.** Lacks the loan metadata (dates, fines). Use `BookLending` as the join entity.
- **`Fine` as a field, not an entity.** It's a defensible choice for simple systems but loses fine-grained history (when accrued, when waived, when paid).
- **Forgetting the System actor.** Overdue notifications are not triggered by any human action; they need a scheduled job.
- **Hardcoding 5 and 10.** Centralise in a `LoanPolicy` constant or configuration.

## Extension exercises

Try designing the following without restructuring the core:

- Multi-branch library: one `Library` aggregates many `Branch` objects, each with its own racks and catalogue.
- E-book support: a `BookItem` subclass `EBookItem` with no rack, no return — different lifecycle.
- Inter-library loan: a `BookLending` that may span branches.

If you can answer these by adding classes rather than editing existing ones, your OCP discipline is holding.

## Summary

| Concept | Choice |
|---|---|
| Title vs. copy | `Book` vs. `BookItem` |
| Loan record | `BookLending` (entity, with dates) |
| Reservation | `BookReservation` (entity, with queue position) |
| Borrowing limit | `LoanPolicy.MAX_BOOKS = 5` (centralised) |
| Notifications | `Notifier` interface, multiple implementations |
| Patterns | Observer (reservation), Strategy (search), Singleton (Catalog, cautious) |

The library is the friendliest of the case studies. Master it; the rest get easier.

Next: [Parking Lot](./02-parking-lot.md).
