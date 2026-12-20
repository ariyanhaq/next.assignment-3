# EventHive — Database Design & SQL Queries

EventHive is a PostgreSQL database design and reporting assignment for an event ticketing platform. Organizers create events with limited seating, attendees (and organizers booking someone else's event) purchase one or more tickets per booking, and cancelled bookings release their seats back while keeping the booking record in history.

## Schema Overview

The database has three tables, all using `id` as the primary key along with `created_at` and `updated_at` (`TIMESTAMPTZ`) timestamps.

- **`users`**: Stores user accounts (`id`, `name`, unique `email`, hashed `password`, `role`). `role` defaults to `attendee` and can also be `organizer`.
- **`events`**: Stores event details (`id`, `title`, `description`, `category`, `date`, `location`, `total_seats`, `available_seats`, `price`, `organizer_id`). Different events can share a title. `total_seats` must be positive, `available_seats` starts equal to `total_seats` and stays between `0` and `total_seats`, and `price` is stored with two decimal places (`>= 0`).
- **`bookings`**: Stores ticket reservations (`id`, `event_id`, `attendee_id`, `tickets_booked`, `total_price`, `status`). A booking reserves at least one ticket (`tickets_booked >= 1`), snapshots `tickets_booked * price` at booking time in `total_price`, and defaults `status` to `confirmed` (with `cancelled` as the only other allowed value).

## Table Relationships

| Relationship | Forward | Reverse | Description |
|---|:---:|:---:|---|
| User organizes events | 1:N | N:1 | An organizer can run zero or more events; each event belongs to one organizer (`events.organizer_id -> users.id`). |
| User makes bookings | 1:N | N:1 | A user can make zero or more bookings, including multiple bookings for the same event (`bookings.attendee_id -> users.id`). |
| Event receives bookings | 1:N | N:1 | An event can have zero or more bookings; each booking belongs to one event (`bookings.event_id -> events.id`). |

Attendance is **M:N** between `users` and `events` (a user can attend many events and an event can have many attendees), modeled through `bookings` via the last two 1:N relationships above. The organizer relationship is separate, and organizers cannot book their own events.

## ERD

- [EventHive ERD (DrawSQL)](https://drawsql.app/teams/ariyan-haque/diagrams/eventhive)

## SQL Queries (`queries.sql`)

All four reporting queries are in [`queries.sql`](./queries.sql) in order:

1. **Query 1 — Booking history (`INNER JOIN`)**: Joins `bookings`, `users`, and `events` to return every booking (both `confirmed` and `cancelled`), sorted by `booking_id` ascending.
2. **Query 2 — Events with no booking history (`NOT EXISTS`)**: Finds events that have never had any row in `bookings`. Events whose bookings were all cancelled still count as having booking history.
3. **Query 3 — Available tech events (`WHERE`, `AND`, `ORDER BY`)**: Filters `tech` events with `available_seats > 0` starting on or after `2027-02-01 09:00:00+06`, sorted by start time and then `event_id`.
4. **Query 4 — Ticket sales and revenue (`WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`)**: Filters out cancelled bookings before grouping by `e.id, e.title` (keeping events with the same title separate), keeps events with `COUNT(b.id) > 2`, and sorts by highest `revenue` then smaller `event_id`.

## Viva

- [Viva Video Folder (Google Drive)](https://drive.google.com/drive/folders/1cT1vZdtXqJ_UHtZ2DvdwMaThoBuRk1sa?usp=sharing)
