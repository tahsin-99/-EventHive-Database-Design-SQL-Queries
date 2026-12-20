# EventHive Event Management System

## Project Overview

EventHive is a PostgreSQL database project for an event management system. It stores users, events, and bookings, and answers practical questions such as which bookings have been made, which events have never been booked, which upcoming tech events have available seats, and how much revenue each event has generated.

The project demonstrates relational database design using primary keys, foreign keys, constraints, and four core SQL query concepts: joins, existence checks, filtering, and grouping.

---

## Design Considerations

- The database has three tables: `users`, `events`, and `bookings`.
- A user can organize multiple events, and each event belongs to one organizer.
- A user can make multiple bookings, and each booking belongs to one attendee.
- An event can have multiple bookings, and each booking belongs to one event.
- User roles use CHECK constraints to allow only `attendee` and `organizer`.
- Booking statuses use CHECK constraints to allow only `confirmed` and `cancelled`.
- The `available_seats` value must always stay between zero and `total_seats`.
- Event prices and booking totals cannot be negative.
- A booking stores its original `total_price`. If an event's price changes later, existing booking totals remain unchanged.
- Every table has `created_at` and `updated_at` timestamps that are populated automatically.
- SQL keywords are written in UPPERCASE, and table aliases are used to make queries easier to read.

---

## Database Tables

### Users Table

Stores all users registered in the EventHive system, including attendees and organizers.

**Attributes:**

- `id` (Primary Key, auto-generated)
- `name` (required)
- `email` (Unique, required)
- `password` (required, hashed)
- `role` (attendee or organizer, default attendee)
- `created_at`, `updated_at`

---

### Events Table

Stores the events created by organizers.

**Attributes:**

- `id` (Primary Key, auto-generated)
- `title` (required)
- `category` (required)
- `date` (required)
- `location` (required)
- `total_seats` (greater than 0)
- `available_seats` (between 0 and total_seats)
- `price` (0 or more, two decimal places)
- `organizer_id` (Foreign Key referencing Users)
- `created_at`, `updated_at`

---

### Bookings Table

Stores every booking made by an attendee for an event.

**Attributes:**

- `id` (Primary Key, auto-generated)
- `event_id` (Foreign Key referencing Events)
- `attendee_id` (Foreign Key referencing Users)
- `tickets_booked` (at least 1)
- `total_price` (0 or more, fixed at booking time)
- `status` (confirmed or cancelled, default confirmed)
- `created_at`, `updated_at`

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|---|---|---|
| User → Events | 1:N | N:1 | One organizer can create multiple events. Each event belongs to one organizer. |
| User → Bookings | 1:N | N:1 | One attendee can make multiple bookings. Each booking belongs to one attendee. |
| Event → Bookings | 1:N | N:1 | One event can have multiple bookings. Each booking belongs to one event. |
| Users ↔ Events | M:N (through Bookings for attendance) | M:N | Attendees can book many events, and an event can have bookings from many attendees. The bookings table stores the booking details. |

---

## ERD

[EventHive Database ERD](https://drawsql.app/teams/tahsin-sikder/diagrams/eventhive)

---

## queries.sql Explanation

All four queries are written in the `queries.sql` file, in order, and each query is labelled with a comment.

### Query 1: INNER JOIN

**Requirement:**  
Show every booking with the attendee's name, event details, ticket quantity, original booking total, and booking status. Include cancelled bookings and order by booking ID from lowest to highest.

**Explanation:**  
The `bookings` table is joined to the `users` table through `attendee_id` and to the `events` table through `event_id`, using `INNER JOIN` for both relationships.

Every booking has a valid attendee and event because of the foreign keys. Cancelled bookings are also included because there is no status filter in the query. The results are ordered by booking ID in ascending order.

### Query 2: NOT EXISTS

**Requirement:**  
Find events that have never been booked.

**Explanation:**  
For each event, the inner SELECT checks whether any booking record exists for that event.

`NOT EXISTS` keeps an event only when no matching booking is found. This includes events with no booking history at all.

An event with only cancelled bookings is not included because a cancelled booking still exists as a record in the bookings table.

### Query 3: WHERE

**Requirement:**  
List upcoming tech events starting from February 1, 2027, at 9:00 AM, that still have available seats.

**Explanation:**  
The query uses three conditions with `AND`:

- The event category must be `tech`.
- The event date must be on or after February 1, 2027, at 9:00 AM.
- The event must have more than zero available seats.

The `>=` operator includes an event starting exactly at the specified date and time. The results are ordered by event date, then by event ID.

### Query 4: GROUP BY and HAVING

**Requirement:**  
Show events with more than two confirmed bookings, including the number of confirmed bookings, total tickets sold, and total revenue.

**Explanation:**  
`WHERE` first removes cancelled bookings, leaving only confirmed bookings.

`GROUP BY` groups the remaining booking records by event ID and title, so the calculations are performed separately for each event.

- `COUNT(b.id)` counts the confirmed booking records.
- `SUM(b.tickets_booked)` calculates the total number of tickets sold.
- `SUM(b.total_price)` calculates the revenue using the original booking totals.

`HAVING` keeps only events with more than two confirmed bookings because it filters groups after aggregation.

Finally, the results are ordered by revenue from highest to lowest, then by event ID.

---

## Key Features

- Three-table relational database design with primary and foreign keys
- Proper constraints for user roles, booking statuses, seats, and prices
- Original booking totals preserved even when event prices change
- Use of INNER JOIN, NOT EXISTS, WHERE, GROUP BY, HAVING, COUNT, and SUM
- Queries tested in PostgreSQL against sample data (5 users, 7 events, and 15 bookings)

---

## Viva Video

**Video submission link:**  
[https://drive.google.com/drive/folders/1Io0raqn1Rrkyo9iobjdYptCq_9RAYma8]

Make sure the video link is publicly accessible to anyone with the link.

---

## Conclusion

EventHive demonstrates how an event management system can be designed using three related PostgreSQL tables. It applies relational database concepts and SQL queries to retrieve booking information, identify events without booking history, filter upcoming events, and calculate confirmed bookings, ticket sales, and revenue.
