# Lab 1 — Requirements

## Use case diagram

![Use case diagram of HostelBook](use-case-diagram.svg)

Source: [use-case-diagram.puml](use-case-diagram.puml)

| Actor | Kind | What they want from the system |
|---|---|---|
| Guest | primary, a person | find a free bed, book it and pay, or cancel the reservation |
| Receptionist | primary, a person | check arriving guests in and keep the list of usable beds correct |
| Payment Provider | supporting, an external system | the system uses it to charge guests and to refund them |

## Use case specification: UC2 Book Bed

| Field | Content |
|---|---|
| Primary actor | Guest |
| Level | user goal |
| Precondition | The guest is signed in. |
| Success guarantee | A reservation with the status Confirmed is stored for this guest and this bed for the chosen dates. The payment is recorded. |

### Main success scenario

1. Guest chooses a bed and the dates of the stay from the list of available beds.
2. System shows the bed, the total price and the cancellation terms.
3. Guest confirms the booking and chooses to pay.
4. System checks that the bed is still free for all chosen dates and that the guest has no other active reservation on overlapping dates.
5. System stores the reservation with the status Pending and holds the bed for 30 minutes.
6. System asks the Payment Provider to charge the guest.
7. Payment Provider confirms the payment.
8. System sets the status of the reservation to Confirmed and shows the reservation to the guest.

### Extensions

- **4a.** The bed has been booked by someone else in the meantime: System says so and offers other available beds. The use case continues at step 1.
- **4b.** The guest already has an active reservation on overlapping dates: System refuses the new booking and shows the existing reservation. The use case ends.
- **7a.** The payment is declined: System keeps the reservation Pending and offers a retry. The use case continues at step 6. If 30 minutes pass without a successful payment, the reservation becomes Expired and the use case ends.
- **7b.** The Payment Provider does not answer: System keeps the reservation Pending for the rest of its 30 minutes and tells the guest that the payment is being checked. The use case ends.

### Terms used above

**Available bed** — a bed with no active reservation on any of the chosen dates. **Active reservation** — a reservation that is Pending, Confirmed or CheckedIn.
