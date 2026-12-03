# State chart diagrams

[State Chart Diagrams, slide 21](../SA_labs/Lab%20Week%208%20-%20%28State%20Chart%20Diagram%20Diagrams%29.pdf#page=21).

These diagrams follow `Order`, `Ticket` and `PaymentAttempt` from the [class model](class-model.md). A dot marks the start, a diamond chooses a path, and a circled dot marks the end. The condition goes in brackets and the action follows the slash.

## Order

![Order state chart](../diagrams/state-order.svg)

[PlantUML source](../diagrams/state-order.puml)

A card checkout holds the order for ten minutes. The customer can create a booking before the cutoff and pay for it up to and including the cutoff. A decline leaves the hold or booking in place while there is still time to retry. An unpaid order releases its tickets when cancelled or expired. At the box office, a walk-up sale assigns the available tickets and marks the order paid in one transaction. Paid orders stay in history.

Requirements: FR-09, FR-11–FR-12, FR-15, FR-17–FR-19, FR-23.

## Ticket

![Ticket state chart](../diagrams/state-ticket.svg)

[PlantUML source](../diagrams/state-ticket.puml)

A ticket holds either a numbered seat or a place in the general admission pool. Any extras count against their own capacity. Payment issues the ticket and makes its code visible. A walk-up sale issues the ticket as soon as the cash sale commits. If a hold or booking ends unpaid, the ticket stays in the order history and the place goes back on sale.

Requirements: FR-04–FR-06, FR-15, FR-18, NFR-02.

## PaymentAttempt

![Payment attempt state chart](../diagrams/state-payment-attempt.svg)

[PlantUML source](../diagrams/state-payment-attempt.puml)

Each attempt keeps the expected amount and the payment provider’s reference. A timeout while opening the provider’s payment page can retry the same attempt. After a decline, the customer starts a new attempt if the order is still eligible. If the order expires before a payable session opens, close the attempt once the provider confirms there can be no charge.

A repeated result returns the recorded outcome. If a second charge arrives after the order has already been paid, or any charge arrives after expiry or cancellation, the worker uses the charge ID to refund it. Refund retries use the same key. A duplicate notification about the payment that completed the order leaves it paid.

Requirements: FR-11–FR-12, FR-19, NFR-03.
