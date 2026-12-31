# Lab 2 — Structure and data

## Class diagram (domain model)

```mermaid
classDiagram
    direction LR
    class Guest {
        name
        email
        phone
    }
    class Room {
        name
        pricePerNight
    }
    class Bed {
        label
    }
    class Reservation {
        arrivalDate
        departureDate
        createdAt
        status : ReservationStatus
        /totalPrice
    }
    class ReservationStatus {
        <<enumeration>>
        Pending
        Confirmed
        CheckedIn
        CheckedOut
        Cancelled
        Expired
    }
    class Payment {
        amount
        paidAt
        refundedAt
        providerReference
    }
    class MaintenanceBlock {
        startDate
        endDate
        reason
    }
    Guest "1" -- "0..*" Reservation : makes
    Reservation "0..*" -- "1" Bed : is for
    Reservation "1" -- "0..*" Payment : is paid by
    Room "1" -- "1..*" Bed : contains
    Bed "1" -- "0..*" MaintenanceBlock : is blocked by
    Reservation ..> ReservationStatus
```

Every association, read in both directions:

- **makes.** One guest makes 0 or more reservations; one reservation is made by exactly 1 guest.
- **is for.** One reservation is for exactly 1 bed; one bed has 0 or more reservations (over time).
- **is paid by.** One reservation is paid by 0 or more payments (none while it is Pending, and more than one if a guest pays again after a refund); one payment belongs to exactly 1 reservation.
- **contains.** One room contains 1 or more beds; one bed is in exactly 1 room.
- **is blocked by.** One bed is blocked by 0 or more maintenance blocks; one maintenance block is for exactly 1 bed.

Notes:

- There is no composition and no generalization on purpose. A reservation is not a part of a bed or of a guest: it must stay in the history when the guest leaves or the bed is removed from use.
- `/totalPrice` is derived: the number of nights between `arrivalDate` and `departureDate` times the `pricePerNight` of the room of the bed. It is not stored.
- The Receptionist and the Payment Provider are not classes: the system stores nothing about the receptionist in this model, and the Payment Provider is an external system.
- The five states of the Lab 1 life cycle plus Expired are in `ReservationStatus`. Lab 3 draws the arrows between them.

A rule that the diagram cannot show: a bed has no two active reservations (Pending, Confirmed, CheckedIn) on overlapping dates (BR-1). Also, a reservation's `departureDate` is later than its `arrivalDate`.

## ERD

```mermaid
erDiagram
    rooms ||--|{ beds : contains
    guests ||--o{ reservations : makes
    reservations }o--|| beds : "is for"
    reservations ||--o{ payments : "is paid by"
    beds ||--o{ maintenance_blocks : "is blocked by"
    guests {
        integer id PK
        text name
        text email UK
        text phone
    }
    rooms {
        integer id PK
        text name UK
        integer price_per_night
    }
    beds {
        integer id PK
        integer room_id FK
        text label
    }
    reservations {
        integer id PK
        integer guest_id FK
        integer bed_id FK
        date arrival_date
        date departure_date
        timestamp created_at
        text status
    }
    payments {
        integer id PK
        integer reservation_id FK
        integer amount
        timestamp paid_at
        timestamp refunded_at
        text provider_reference
    }
    maintenance_blocks {
        integer id PK
        integer bed_id FK
        date start_date
        date end_date
        text reason
    }
```

Money (`price_per_night`, `amount`) is stored as a whole number in the smallest unit of the currency, so that no rounding errors appear.

## From the class diagram to the ERD

| In the class diagram | In the ERD | Rule used |
|---|---|---|
| Class `Reservation` and its attributes | table `reservations` with `id` PK and columns `arrival_date`, `departure_date`, `created_at` | a class becomes a table with a primary key; an attribute becomes a column |
| `Guest "1" -- "0..*" Reservation` | `reservations.guest_id` FK | one-to-many: the foreign key is on the "many" side |
| `Reservation "0..*" -- "1" Bed` | `reservations.bed_id` FK | one-to-many: the foreign key is on the "many" side |
| `Reservation "1" -- "0..*" Payment` | `payments.reservation_id` FK | one-to-many: the foreign key is on the "many" side |
| `Room "1" -- "1..*" Bed` | `beds.room_id` FK | one-to-many: the foreign key is on the "many" side |
| `Bed "1" -- "0..*" MaintenanceBlock` | `maintenance_blocks.bed_id` FK | one-to-many: the foreign key is on the "many" side |
| `status : ReservationStatus` | column `reservations.status` of type text | an enumeration becomes a text column with a fixed list of values |
| `/totalPrice` | nothing | a derived attribute is computed by a query, not stored |
| `pricePerNight` in `Room` | `rooms.price_per_night` | an attribute becomes a column |
| class names (`MaintenanceBlock`) | table names (`maintenance_blocks`) | classes are singular and CamelCase, tables are plural and snake_case |

## A rule that the keys cannot enforce

- **No two active reservations of one bed on overlapping dates (BR-1)**: enforced in the code of the use case Book Bed, in step 4, inside one database transaction together with the insert of the Pending reservation. A primary, unique or foreign key cannot compare two date ranges.
- **A room has at least one bed (`1..*`)**: enforced in the code that creates a room, which creates its first bed in the same transaction. A foreign key cannot say "at least one".
- **`departure_date` is later than `arrival_date`**: enforced in the database by a CHECK constraint on the table `reservations`.
- **A Pending reservation expires after 30 minutes (BR-2)**: enforced in the code: a periodic task sets the status to Expired, and the availability check ignores Pending reservations that are older than 30 minutes.
