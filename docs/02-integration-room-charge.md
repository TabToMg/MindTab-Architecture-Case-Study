# 2 · Integration and failure case: room service charged to the room

[← Architecture](01-architecture.md) · Next: [Decisions →](03-decisions.md)

[![A guest orders from the Guests app and asks for a room charge; the order is stored once per command id. Staff accept it in the POS app with one acceptance id, reused on any retry. Inside one database transaction in the backend: one POS order is created after the stay and price are checked, Charge to Room posts PMS folio lines and a payment with a charge id derived from the acceptance id, and the acceptance is recorded with a kitchen ticket if routing is ready. The charge then shows on the folio in PMS and Guests. If the charge fails, everything rolls back and the order stays pending. If the acceptance is replayed, the same linked POS order is returned, flagged, with no second order or charge.](../diagrams/room-charge-flow.png)](../diagrams/room-charge-flow.svg)

This one flow touches three products: **Guests** takes the order, **POS** accepts it and **PMS** owns the folio that is charged. It is where a split system would most easily charge a guest twice or charge for an order that was never accepted.

## Synthetic example

> A guest in room 12 orders two club sandwiches from the Guests app and asks to charge them to the room. A member of the restaurant staff taps **Accept** in the POS app. The network drops before the answer arrives, so the app sends the same acceptance again.

## What happens

1. **The guest submits the order** with a command id generated on the device. The guest's session is locked while the order is stored, and a repeated submission with the same command id stores nothing new.
2. **Staff accept it** with an acceptance id. The POS app reuses that id on every retry of the same acceptance.
3. **One database transaction** in the backend then does all of this, or none of it:
   - locks the guest order and checks whether this acceptance was already processed;
   - checks that the booking is in-house with a room, that the prices match the snapshot taken at ordering time, and that a shift and session are open;
   - creates **one** POS order and marks the guest order accepted; a kitchen ticket is created only if kitchen routing is ready;
   - because the guest asked for a room charge, calls **Charge to Room** in PMS, with a charge id derived from the acceptance id: PMS locks the stay and posts the folio lines, the payment and its allocations;
   - records the acceptance and its result.
4. **The result goes back to the POS app.** PMS and Guests show the same charge.

## When it goes wrong

| Situation | Outcome |
|---|---|
| The charge cannot be posted, or any step fails | The whole transaction rolls back: no POS order, no folio lines, no payment. The guest order stays **pending**. |
| The same acceptance arrives again (the retry in the example) | The original result is returned, flagged as a replay. **No second POS order and no second charge.** |
| Two staff accept the same order at the same moment | Exactly one POS order is created. |
| The same acceptance id is sent for a different order | Rejected as a conflict. |
| The order belongs to another Property | "Not found": the request reveals nothing about it. |

A variant that is not drawn: staff can switch an accepted, unpaid order to a room charge. It uses the same Charge to Room command, with its own derived id.

## What is tested and what is not claimed

| Statement | Status |
|---|---|
| Concurrent accepts create exactly one POS order | **Tested:** integration test on PostgreSQL |
| Replaying the same acceptance returns the same linked POS order and creates nothing new | **Tested:** integration test on PostgreSQL |
| A room charge requested by the guest is charged once at acceptance; a retried acceptance never charges again | **Tested:** integration test on PostgreSQL |
| A failure in the middle of acceptance leaves no partial state | **Tested:** integration test on PostgreSQL |
| The booking, price, shift and session checks run before the POS order is created | Designed and documented |
| Exactly-once processing across systems or devices | **Not claimed.** The guarantee is local to one database transaction. |
| Tenancy check in this flow | **Transitional:** this flow still uses the older hotel-scoped checks while the Business → Property migration proceeds in stages |

## Why it works this way

The products are modules in one backend with one database ([decision 1](03-decisions.md#decision-1--a-modular-monolith-with-one-database)), so the POS order and the folio charge commit together. Idempotency comes from ids that the client reuses on retry and from a record of each processed acceptance, not from timing.
