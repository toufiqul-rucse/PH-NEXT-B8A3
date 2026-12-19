# EventHive Event Booking System

## Project Overview

EventHive is a PostgreSQL database design for event organizers and ticket buyers. Organizers can track sales and find events that have never received a booking. Buyers can reserve several tickets at once and see earlier reservations, including cancellations.

## Design Considerations

- Both roles can buy tickets. Only organizers can host events, and they cannot book their own events.
- A new event starts with all seats available. A reservation must check and deduct the requested seats in one transaction. If the remaining seats cannot cover the request, the transaction must fail.
- A booking starts as `confirmed`. Changing it to `cancelled` restores its tickets once and preserves the booking record.
- The booking total records the ticket count multiplied by the unit price at purchase. Changing the event price affects future purchases only.

## Database Tables

All fields are required (`NOT NULL`). Each table has an identity primary key. Both timestamps default to `CURRENT_TIMESTAMP`, and a before-update trigger should refresh `updated_at` on every change.

| Table      | Purpose                                                        | Constraints                                                                                                                              |
| ---------- | -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `users`    | Stores names, sign-in details and roles.                       | Each email is unique. Passwords are stored as hashes. A role check allows only `attendee` (default) or `organizer`.                      |
| `events`   | Describes when and where an event takes place and who runs it. | Titles may repeat. Capacity must be positive, availability must stay within capacity and prices may be zero.                             |
| `bookings` | Records one purchase by one user for one event.                | Each booking covers at least one ticket. Status is limited to `confirmed` and `cancelled`. The same buyer may book the same event again. |

## Table Relationships

| Relationship                                                               | Cardinality | Foreign key                                  |
| -------------------------------------------------------------------------- | ----------- | -------------------------------------------- |
| An organizer can host zero or more events. Each event has one organizer.   | 1:N         | `events.organizer_id` references `users.id`  |
| A user can make zero or more bookings. Each booking has one buyer.         | 1:N         | `bookings.attendee_id` references `users.id` |
| An event can receive zero or more bookings. Each booking covers one event. | 1:N         | `bookings.event_id` references `events.id`   |

Attendance is many-to-many through `bookings`. A user's role as an event host is independent of their attendance at other events.

## ERD

[Open the EventHive ERD in DrawSQL](https://drawsql.app/teams/toufiqul-islam/diagrams/eventhive)

Each `||` end means exactly one. Each `o{` end means zero or many. All columns are non-null. The diagram uses PostgreSQL's `decimal` type with two fractional digits for both monetary fields.

```mermaid
erDiagram
    users ||--o{ events : organizes
    users ||--o{ bookings : makes
    events ||--o{ bookings : receives

    users {
        bigint id PK "identity"
        text name
        text email UK
        text password "hash"
        text role "attendee (default) or organizer"
        timestamptz created_at "default now()"
        timestamptz updated_at "default now(), refreshed on update"
    }

    events {
        bigint id PK "identity"
        text title
        text description
        text category
        timestamptz date
        text location
        integer total_seats "greater than 0"
        integer available_seats "0 to total_seats, initially full capacity"
        decimal price "numeric(12,2), minimum 0"
        bigint organizer_id FK "organizer only"
        timestamptz created_at "default now()"
        timestamptz updated_at "default now(), refreshed on update"
    }

    bookings {
        bigint id PK "identity"
        bigint event_id FK
        bigint attendee_id FK "cannot be this event's organizer"
        integer tickets_booked "minimum 1, subject to availability"
        decimal total_price "numeric(22,2), quantity times original price"
        text status "confirmed (default) or cancelled"
        timestamptz created_at "default now()"
        timestamptz updated_at "default now(), refreshed on update"
    }
```

## queries.sql Explanation

Run [queries.sql](queries.sql) against a populated EventHive database. The examples below use the [assignment sample data](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/QUERY.md). The file contains the four reports only.

### Query 1 — Booking history

Two `INNER JOIN` clauses connect each booking to its buyer and event. Joining on `attendee_id` gives the buyer's name even when the buyer is an organizer. All 15 bookings appear in ascending booking ID order.

### Query 2 — Events with no booking history

`NOT EXISTS` checks for any booking with the current event ID. Events 103 and 105 qualify. Event 106 has a cancelled reservation, so it still has a booking history.

### Query 3 — Available tech events

`WHERE` selects tech events with seats remaining that start at or after 9 AM in Dhaka on 1 February 2027. Event 103 starts exactly at the cutoff and appears before event 101. Event ID breaks ties in start time.

### Query 4 — Ticket sales and revenue

`WHERE` removes cancellations before grouping by event ID and title. `HAVING COUNT(*) > 2` selects events with at least three confirmed bookings. Separate sums give the ticket count and revenue. Events 101 and 107 each earned 3000.00, so the smaller ID comes first.

## Key Features

The two SQL Bootcamp events illustrate why the reports use event IDs and stored totals. Event 104 sold six tickets across four bookings at two different prices. Its revenue is 1950.00, while event 101 earned 3000.00 from the same number of tickets.

## Viva Video

Recording link pending.

## Conclusion

Booking history answers whether anyone ever reserved a seat. Confirmed bookings answer how many tickets are still sold and how much revenue those sales generated.
