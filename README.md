# HostelBook

**Author:** Demkiv Nazar · **Group:** ІПЗ-31

HostelBook is a booking system for a small hostel. Guests use it to find a free bed for their dates, book it and pay online. Receptionists use it to check guests in and to take beds out of service for maintenance. Today bookings are made by phone and in a shared spreadsheet: the same bed is sometimes sold twice, and unpaid bookings block beds for days. HostelBook checks availability at the moment of booking and releases beds that are not paid for in time.

| Fact | Value |
|---|---|
| Human roles | Guest, Receptionist |
| Main use case | UC2 Book Bed |
| Thing with a life cycle | Reservation: Pending → Confirmed → CheckedIn → CheckedOut; also Cancelled and Expired |
| External system | Payment Provider (in Lab 5 it may be simulated) |

## Labs

| Lab | What is in it | Page |
|---|---|---|
| 1 — Requirements | use case diagram; specification of UC2 Book Bed | [docs/1-requirements](docs/1-requirements) |
| 2 — Structure and data | class diagram; ERD; mapping table | [docs/2-structure](docs/2-structure) |
| 3 — Behavior | sequence diagram; state machine; state-event table | [docs/3-behavior](docs/3-behavior) |
| 4 — Architecture | C4 model; one decision record | [docs/4-architecture](docs/4-architecture) |
| 5 — Build and check | code, tests, code against the models | [docs/5-build](docs/5-build) |

How AI was used: [docs/ai-log.md](docs/ai-log.md).

## Business rules

| # | Rule |
|---|---|
| BR-1 | A bed cannot belong to two active reservations on overlapping dates. An active reservation is one that is Pending, Confirmed or CheckedIn. |
| BR-2 | A Pending reservation that is not paid within 30 minutes expires and releases the bed. |
| BR-3 | A guest can cancel a reservation while it is Pending or Confirmed, that is, before check-in. |
