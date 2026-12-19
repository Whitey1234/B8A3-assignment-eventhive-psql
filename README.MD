# EventHive – Event Management Database

## Project Overview

EventHive is an event management database system designed to manage users, events, and event bookings efficiently using PostgreSQL.

The database supports event organizers in creating and managing events, while attendees can book tickets for available events. It also maintains booking history, ticket availability, booking status, and event revenue information.

## Design Considerations

The database is designed with three main tables:

- **Users:** Stores user information, including names, email addresses, passwords, and roles.
- **Events:** Stores event details such as title, category, date, location, seat availability, price, and organizer information.
- **Bookings:** Stores booking records, including the attendee, event, number of tickets, total price, and booking status.

### Important Design Decisions

- Used primary keys to uniquely identify records in each table.
- Used foreign keys to maintain relationships between users, events, and bookings.
- Used constraints to maintain data integrity.
- Used `CHECK` constraints to validate roles, booking status, ticket quantities, prices, and seat availability.
- Used `DEFAULT CURRENT_TIMESTAMP` for automatic timestamp values.
- Used triggers to automatically update the `updated_at` field when a record is modified.
- Stored booking information separately to maintain booking history.
- Kept booking status to distinguish between confirmed and cancelled bookings.

## Database Tables

### 1. Users

The `users` table stores information about registered users.

| Column | Description |
|---|---|
| id | Primary key and unique user identifier |
| name | User's full name |
| email | User's email address |
| password | Password field |
| role | User role (attendee or organizer) |
| created_at | Record creation timestamp |
| updated_at | Last update timestamp |

### 2. Events

The `events` table stores information about events created by organizers.

| Column | Description |
|---|---|
| id | Primary key and unique event identifier |
| title | Event title |
| description | Event description |
| category | Event category |
| date | Event date and time |
| location | Event location |
| total_seats | Total available seats |
| available_seats | Currently available seats |
| price | Ticket price |
| organizer_id | Foreign key referencing users.id |
| created_at | Record creation timestamp |
| updated_at | Last update timestamp |

### 3. Bookings

The `bookings` table stores ticket booking information for events.

| Column | Description |
|---|---|
| id | Primary key and unique booking identifier |
| event_id | Foreign key referencing events.id |
| attendee_id | Foreign key referencing users.id |
| tickets_booked | Number of tickets booked |
| total_price | Total booking amount |
| status | Booking status (confirmed or cancelled) |
| created_at | Record creation timestamp |
| updated_at | Last update timestamp |

## Table Relationships

The database contains the following relationships:

| Relationship | Type | Explanation |
|---|---|---|
| Users → Events | One-to-Many (1:N) | One organizer can create multiple events. |
| Users → Bookings | One-to-Many (1:N) | One user can make multiple bookings. |
| Events → Bookings | One-to-Many (1:N) | One event can have multiple bookings. |
| Users ↔ Events | Many-to-Many (M:N) | Users can attend multiple events, and each event can have multiple attendees. The bookings table connects these relationships. |

## Entity Relationship Diagram (ERD)

The ERD illustrates the database tables, their attributes, primary keys, foreign keys, and relationships.

**View the EventHive ERD:**

[Open EventHive Database ERD on DrawSQL](https://drawsql.app/teams/najmul-hassan/diagrams/eventhive-erd-2)

## SQL Queries

The following SQL queries were implemented and tested using PostgreSQL.

### Query 1: Booking History

**Objective:** Retrieve all booking records with attendee names and event titles.

```sql
SELECT
    b.id AS booking_id,
    u.name AS attendee_name,
    e.id AS event_id,
    e.title AS event_title,
    b.tickets_booked,
    b.total_price,
    b.status
FROM bookings AS b
INNER JOIN users AS u
    ON b.attendee_id = u.id
INNER JOIN events AS e
    ON b.event_id = e.id
ORDER BY b.id ASC;
```

**Explanation:**

- Uses `INNER JOIN` to connect bookings with users and events.
- Retrieves attendee names and event titles along with booking details.
- Orders the results by booking ID in ascending order.

### Query 2: Events with No Booking History

**Objective:** Find events that have never received any bookings.

```sql
SELECT
    e.id AS event_id,
    e.title,
    e.category
FROM events AS e
WHERE NOT EXISTS (
    SELECT 1
    FROM bookings AS b
    WHERE b.event_id = e.id
)
ORDER BY e.id ASC;
```

**Explanation:**

- Uses `NOT EXISTS` with a subquery to check whether an event has any booking records.
- Returns only events without booking history.
- Orders the results by event ID.

### Query 3: Available Tech Events

**Objective:** Retrieve available tech events scheduled on or after February 1, 2027, at 9:00 AM (Bangladesh time).

```sql
SELECT
    e.id AS event_id,
    e.title,
    e.available_seats,
    e.price
FROM events AS e
WHERE e.category = 'tech'
  AND e.available_seats > 0
  AND e.date >= TIMESTAMPTZ '2027-02-01 09:00:00+06'
ORDER BY e.date ASC, e.id ASC;
```

**Explanation:**

- Filters events by the `tech` category.
- Checks that at least one seat is available.
- Includes events scheduled on or after the specified date and time.
- Sorts by event date in ascending order, then by event ID.

### Query 4: Ticket Sales and Revenue

**Objective:** Calculate confirmed bookings, tickets sold, and total revenue for each event that has more than two confirmed bookings.

```sql
SELECT
    e.id AS event_id,
    e.title,
    COUNT(b.id) AS confirmed_bookings,
    SUM(b.tickets_booked) AS tickets_sold,
    SUM(b.total_price) AS revenue
FROM events AS e
INNER JOIN bookings AS b
    ON b.event_id = e.id
WHERE b.status = 'confirmed'
GROUP BY e.id, e.title
HAVING COUNT(b.id) > 2
ORDER BY revenue DESC, e.id ASC;
```

**Explanation:**

- Uses `INNER JOIN` to connect events and bookings.
- Filters only confirmed bookings using `WHERE`.
- Uses `COUNT()` to calculate the number of confirmed bookings.
- Uses `SUM()` to calculate tickets sold and total revenue.
- Groups results by event.
- Uses `HAVING` to include events with more than two confirmed bookings.
- Sorts by revenue in descending order and event ID in ascending order.

## Key Features

- User and organizer management.
- Event creation and management.
- Ticket booking records.
- Booking status tracking.
- Event seat availability tracking.
- Revenue calculation from confirmed bookings.
- Relational data integrity using primary keys and foreign keys.
- Automatic timestamp management.

## Technologies Used

- **Database:** PostgreSQL
- **Database Management Tool:** Beekeeper Studio
- **ERD Design Tool:** DrawSQL
- **Query Language:** SQL

## Viva Video

**Viva Video Link:** [\[Add your recorded Viva video link here\]](https://drive.google.com/drive/folders/1PIDY0NV6chgfhn5Kx8Ob6rFzU3BYQJVS?usp=sharing)

## Conclusion

EventHive demonstrates the implementation of a relational database system using PostgreSQL. It includes table creation, primary and foreign key relationships, constraints, SQL joins, subqueries, aggregate functions, grouping, and filtering.

The project provides a structured database design for managing users, events, and bookings while maintaining data consistency and supporting essential event management operations.
