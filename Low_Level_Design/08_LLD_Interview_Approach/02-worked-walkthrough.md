# 7.2 — Worked Walkthrough: Design a Meeting Scheduler

> A full transcript-style walkthrough of an LLD interview. The problem — a meeting scheduler — is small enough to fit in this chapter but rich enough to exercise the whole loop: clarification, class design, sequence diagrams, pattern discussion. We narrate what the candidate says, draws, and decides.

## The problem

> *"Design a meeting scheduler — something like the one in Outlook or Google Calendar."*

That's the entire prompt. From here, time starts.

## Phase 1 — Clarify (minutes 0-7)

**Candidate:** Before I design, I'd like to confirm scope. A few questions:

- **Single tenant or multi?** Is this for one company, or a SaaS used by many?
- **Internal users only, or external too?** Can external participants (no account) join meetings?
- **One room, many rooms, no rooms?** Are we managing physical conference rooms, or virtual only?
- **Concurrency requirements?** What happens if two organisers try to book the same room at the same time?
- **Recurring meetings?** Daily standups, weekly reviews.
- **Notifications?** Email reminders, push notifications?
- **Cancellations and rescheduling?**
- **Capacity limits?** Max attendees per meeting? Max meetings per user per day?
- **Integration?** Calendar export (iCal, Google sync)?

**Interviewer:** Good questions. Let's say:

- Single tenant (one company).
- Internal users only.
- Physical conference rooms; we want to book a room.
- Two organisers attempting same room → first wins, second gets an error.
- Recurring meetings out of scope for now.
- Email notifications for invite, reminder, cancellation.
- No hard cap on attendees per meeting.
- iCal export out of scope.

**Candidate:** Got it. Let me draft requirements:

> **R1.** A user can create a meeting with subject, agenda, start time, end time, location (room), and attendees.
>
> **R2.** Each meeting has a single organiser.
>
> **R3.** Meetings book a physical room; a room can host one meeting at a time.
>
> **R4.** Attendees can accept, decline, or tentatively respond.
>
> **R5.** When two users book the same room, the first wins.
>
> **R6.** Notifications go out on create, update, cancel, and a reminder 15 minutes before.
>
> **R7.** Meeting can be cancelled by the organiser.
>
> **R8.** Meeting can be rescheduled by the organiser (different time, same attendees).
>
> **R9.** Users can search for available rooms in a time window.
>
> **R10.** Users have a calendar showing their upcoming meetings.

**Interviewer:** Looks good. Go ahead.

## Phase 2 — Sketch (minutes 7-25)

**Candidate (thinking out loud):**

Let me pick out the entities. Nouns in the requirements: user, meeting, subject, agenda, organiser, attendee, room, response, calendar, notification.

Candidate classes:

- `User` — has identity, calendar, sends/receives invites.
- `Meeting` — the central entity.
- `Room` — bookable physical resource.
- `Invite` (or `Attendance`) — the relationship between a user and a meeting, with response status.
- `Calendar` — a user's view of their meetings.
- `Notification` — outbound message.

I'm going to merge "attendee" and "invite" into one class — an `Invitation` with a status (PENDING / ACCEPTED / DECLINED / TENTATIVE).

For room conflicts (R5), I need atomic booking. I'll declare that `Room.book(meeting)` is the synchronisation point; under the hood it uses a database lock or a synchronized block.

Let me draw:

```
              ┌──────────────────┐
              │      User        │
              │──────────────────│
              │ id, name, email  │
              │──────────────────│
              │ createMeeting()  │
              │ respond(invite)  │
              │ calendar()       │
              └─────┬────────────┘
                    │ 1
                    │ ◇ has
                    ▼ 1
              ┌──────────────────┐
              │    Calendar      │
              │──────────────────│
              │ ownerId          │
              │──────────────────│
              │ meetingsBetween()│
              └──────────────────┘

              ┌──────────────────┐
              │     Meeting      │
              │──────────────────│
              │ id               │
              │ subject          │
              │ agenda           │
              │ startTime        │
              │ endTime          │
              │ status           │
              │──────────────────│
              │ cancel()         │
              │ reschedule()     │
              └──┬───────┬──────┬┘
                 │       │      │
            1    │       │ 1    │ 1   *
            org. │       │ in   │ ─────►Invitation
                 │       │      │
                 ▼       ▼      ▼
              ┌──────┐ ┌────┐  (next)
              │ User │ │Room│
              └──────┘ └────┘

              ┌─────────────────┐
              │     Room        │
              │─────────────────│
              │ name, capacity  │
              │─────────────────│
              │ book(meeting)   │
              │ release(meeting)│
              │ isFree(start,end)│
              └─────────────────┘

              ┌─────────────────┐
              │   Invitation    │
              │─────────────────│
              │ meeting, user   │
              │ status          │
              │─────────────────│
              │ accept()        │
              │ decline()       │
              │ tentative()     │
              └─────────────────┘

              ┌─────────────────┐
              │  Notification   │
              │─────────────────│
              │ recipient       │
              │ type            │
              │ body            │
              └─────────────────┘
```

Enums:

```
enum MeetingStatus     { SCHEDULED, CANCELED, COMPLETED }
enum InvitationStatus  { PENDING, ACCEPTED, DECLINED, TENTATIVE }
enum NotificationType  { INVITE, UPDATE, CANCEL, REMINDER }
```

**Interviewer:** What's the relationship between `Meeting` and `Room` exactly?

**Candidate:** A meeting holds a reference to a `Room` — association. The room knows nothing about which meetings have used it historically; that's the Calendar's job. The `Room.book(meeting)` method records the booking only for the current/future state; historical "this room hosted this meeting" lives on the `Meeting`.

**Interviewer:** Why is `Invitation` a class and not a list on `Meeting`?

**Candidate:** Because each invitation has its own state — the response (`accepted`, `declined`, etc.) plus, in extensions, fields like "responseTimestamp" or "delegatedTo". Promoting it to a class gives it a home. A `List<User>` on `Meeting` would force me to track parallel arrays for response state.

**Interviewer:** Good. Continue.

## Phase 3 — Walk through (minutes 25-35)

**Candidate:** Let me trace "create a meeting". This is the central use case.

```
   Organiser    User    MeetingSvc   Room      Meeting   Invitation   Notifier
   │ create(subj, start, end, room, attendees)
   │──────────►│        │            │         │         │            │
   │           │ create call         │         │         │            │
   │           │───────►│            │         │         │            │
   │           │        │ room.isFree(start, end)?       │            │
   │           │        │───────────►│         │         │            │
   │           │        │◄── yes ────│         │         │            │
   │           │        │ atomic block:        │         │            │
   │           │        │   create Meeting     │         │            │
   │           │        │ ──────────────────────►│      │            │
   │           │        │   room.book(meeting) │         │            │
   │           │        │ ──────────►│         │         │            │
   │           │        │            │ book itself      │            │
   │           │        │            │ if free, fail-fast otherwise │
   │           │        │◄── ok ─────│         │         │            │
   │           │        │ create Invitation per attendee  │            │
   │           │        │ ─────────────────────────────►│            │
   │           │        │ schedule reminder, send invites             │
   │           │        │ ─────────────────────────────────────────►│
   │           │◄── meeting ────                                       │
   │◄── meeting ─       │            │         │         │            │
```

**Candidate:** The interesting part is the "atomic block" for R5 (first-write-wins on room booking). Two ways to handle:

1. **Pessimistic:** `Room.book(meeting)` acquires a database lock on the room's row; if a second booker tries while the first is mid-transaction, they wait. Slow under contention.
2. **Optimistic:** `Room.book(meeting)` does a conditional INSERT — "insert if no overlapping booking exists". If the constraint fails, return failure to the caller.

I'd lean optimistic — under low contention it's faster, and conflicts are rare.

**Interviewer:** What happens if `room.book` fails — say someone beats this organiser?

**Candidate:** The meeting creation rolls back; the user sees "room unavailable". The `Meeting` object should not have been persisted. So I'd reorder: book the room *first*, then create the meeting + invitations. If the room booking fails, fail fast before creating anything else.

Let me redraw:

```
   Organiser    MeetingSvc   Room      Meeting   Invitation   Notifier
   │ create(...)            │         │         │            │
   │───────────►│           │         │         │            │
   │            │ room.book(start, end, meetingId)           │
   │            │──────────►│         │         │            │
   │            │           │ tryConditionalInsert           │
   │            │           │ ──┐     │         │            │
   │            │           │◄─┘ ok / conflict                │
   │            │           │         │         │            │
   │            │       (if conflict)                         │
   │            │◄────────── fail ────                         │
   │◄── error ──             │         │         │            │
   │            │       (if ok)                               │
   │            │ create Meeting       │         │            │
   │            │ ────────────────────►│         │            │
   │            │ create Invitation per attendee              │
   │            │ ────────────────────────────►│             │
   │            │ schedule reminder, send invites             │
   │            │ ─────────────────────────────────────────►│
   │◄── meeting ─
```

**Interviewer:** Good revision. What about cancellations?

**Candidate:** Cancellation is simpler — only the organiser can do it. `Meeting.cancel()` sets status to `CANCELED`, releases the room (`Room.release(meeting)`), and triggers cancellation notifications to all invitees. Existing invitations are not deleted (audit trail), but they're moot.

## Phase 4 — Extend and discuss (minutes 35-45)

**Candidate:** A few patterns I'm using:

- **Observer / event-driven for notifications.** When meeting state changes, the notification service observes and dispatches. This decouples meeting logic from email/SMS specifics.
- **State (light) for Meeting and Invitation.** Both have small state machines; I'd use enums + transition methods, not the full State pattern.
- **Strategy for notification channel.** Email, SMS, push — interchangeable. A `Notifier` interface with concrete implementations.

For extension points:

- **Recurring meetings (R: out of scope).** I'd add a `RecurrenceRule` value on `Meeting` (frequency, end date, exceptions). The booking would expand into many `Meeting` records or a single record with a `recurrence` field — design choice. Single record is more compact; many records simplify the calendar lookup.
- **External attendees.** Add an `ExternalAttendee` (no `User` account, just an email). `Invitation.user` becomes `Invitation.invitee` — an abstraction with two implementations.
- **Multi-tenant.** Each `Room`, `User`, `Meeting` has a `tenantId`. Authorization checks filter by tenant.

**Interviewer:** Where's the System actor in your design?

**Candidate:** Good catch. The System sends the 15-minute reminder. I'd implement that as a scheduled job: when a meeting is created, schedule a job at `meeting.startTime - 15min` that fires the reminder. The scheduler is external infrastructure (e.g., a cron-like service); in the OO model, I'd encapsulate it as a `Scheduler` collaborator that `MeetingService` calls.

**Interviewer:** One last question — how would you support double-booking of users? Like, if I'm already in a meeting at 10am and someone invites me to another at 10am.

**Candidate:** Currently I don't enforce that — the new invitation is just `PENDING`. To enforce, I'd:

- At invitation creation, check `Calendar.meetingsBetween(start, end)` for the invitee.
- If overlap, either reject with "already busy" or mark as `CONFLICT` and let the user resolve.

The choice depends on policy. R5 was about *rooms*; the spec didn't say about *users*. I'd surface this in the design as a `BookingPolicy` extension point — currently it allows user double-booking, but the seam exists.

## Recap

In 45 minutes the candidate:

1. **Clarified** scope (7 min).
2. **Drew** a class diagram with 7 classes, 3 enums (15 min).
3. **Traced** the create-meeting sequence including concurrency handling (8 min).
4. **Discussed** patterns (Observer, State, Strategy), extension points (recurrence, external attendees, multi-tenant), and the System actor (10 min).

Notice what the candidate did *well*:

- **Asked clarifying questions before designing.**
- **Iterated.** When the interviewer asked about failure ordering, the candidate revised the sequence diagram.
- **Surfaced trade-offs.** Optimistic vs. pessimistic locking; recurrence as single record vs. expanded.
- **Acknowledged scope cuts.** "Recurrence is out of scope; here's where it would plug in."
- **Volunteered patterns with reasons.** Not just "I'd use Observer", but "I'd use Observer so notification logic is decoupled from meeting logic".

Notice what the candidate did *not* do:

- Did not start coding.
- Did not list every pattern they know.
- Did not get defensive about the room-booking question.
- Did not skip the System actor (after a nudge).

## A note on variations

Real interviewers vary. Some will:

- Push you to code one class fully.
- Push you to design the database schema (technically out of OOD scope; politely note the boundary).
- Push you to discuss scaling (also out of LLD scope; redirect to HLD).
- Stay silent and let you drive.

The framework is the same. Clarify, sketch, walk through, discuss.

## Common failure modes (post-interview reflection)

If an interview goes badly, the post-mortem usually surfaces one of these:

- **Spent too long clarifying.** Went 15 minutes deep on requirements; ran out of time for design.
- **Spent too long on the class diagram.** Forty minutes of "should this be inheritance or composition" and never traced an interaction.
- **Built without a plan.** Dove straight in; classes proliferated; couldn't articulate what each was for.
- **Got married to a wrong choice.** When the interviewer hinted at a problem, doubled down instead of revising.
- **Did not narrate.** Long silences; interviewer couldn't follow.

The fix for all of these is the same: practice the loop, time yourself, and *talk*.

## Summary

The meeting scheduler walkthrough illustrates the loop:

- Clarify → numbered requirements.
- Sketch → class diagram with 7-10 entities, clear relationships.
- Walk through → one sequence diagram for the central use case; revise on feedback.
- Extend → patterns, trade-offs, extension points, System actor.

That's it. The same shape applies to any LLD problem in chapters 4-6 and to any unfamiliar problem the interviewer throws at you.

