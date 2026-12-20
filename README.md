
# EventHive - Database Design

## Project Overview
EventHive is an event management and booking database system built with PostgreSQL.

The database manages users, events, and event bookings. It supports event organizers, attendees, ticket booking, cancellations, and revenue tracking.

## Database Tables

### 1. Users
Stores user information, including name, email, password, and role.

- Primary Key: `id`
- Unique field: `email`
- Roles: `attendee`, `organizer`
- Default role: `attendee`

### 2. Events
Stores event details such as title, category, date, location, seats, price, and organizer.

- Primary Key: `id`
- Foreign Key: `organizer_id` references `users(id)`
- `total_seats` must be greater than zero.
- `available_seats` must be between zero and total seats.
- `price` cannot be negative.

### 3. Bookings
Stores ticket booking information and booking status.

- Primary Key: `id`
- Foreign Key: `event_id` references `events(id)`
- Foreign Key: `attendee_id` references `users(id)`
- `tickets_booked` must be at least one.
- Booking status: `confirmed` or `cancelled`.

## Relationships

1. One user can organize many events.
2. One user can make many bookings.
3. One event can receive many bookings.

The `bookings` table connects users and events and represents their many-to-many attendance relationship.

## Technologies Used

- PostgreSQL
- SQL
- GitHub
- diagrams.net

## SQL Queries

Four SQL queries are available in `queries.sql`:

1. Booking history
2. Events never booked
3. Available tech events
4. Ticket sales and revenue
