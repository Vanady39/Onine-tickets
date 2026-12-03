# Detailed class model

The [course timetable](../SA_labs/Lab%20Week%201%20%28Introduction%20to%20SA%29.pdf#page=3) lists detailed class modelling. The classes and operations below appear in the [sequence assignment](../SA_labs/Lab%20Week%207%20-%20%28UML%20Sequence%20Diagrams%29.pdf#page=30) and the state charts.

![Detailed class model](../diagrams/class-diagram.svg)

[PlantUML source](../diagrams/class-diagram.puml).

| Element | What it represents |
|---|---|
| Event, Session, Seat, AddOn | Each event has one or more sessions. A numbered seat is reserved for a particular session. General admission draws from the session’s capacity, and an extra belongs to one exhibition session. |
| Customer | Loyalty is derived from the count of completed paid orders. Three paid orders remain regular; four qualify. |
| Order, Ticket | The order keeps its tickets and their quoted prices. Held and Booked orders reserve tickets while their deadlines are open. Paid orders keep their tickets. A numbered ticket references one seat; admission tickets have no seat reference. |
| TicketExtra | Snapshots the selected quantity and unit price for each extra when an order is confirmed, preserving its breakdown if catalogue prices change. |
| PaymentAttempt | Each attempt has its own identity, provider reference and amount. An order can have multiple attempts, with at most one selected for its paid transition. A separate charge that cannot pay the order is refunded by its provider charge ID. |
| Delivery | Holds the chosen mode and address where applicable. For courier delivery, the order has one stable dispatch key. |
| CheckoutController, CheckoutService | Translate browser or provider requests, check the order flow and call storage/provider contracts. |
| OrderRepository, PaymentGateway, CourierGateway, FulfilmentWorker | The repository saves ticket reservations and order changes. The gateways call the providers, and the worker retries saved courier and refund requests. |

Filled diamonds show ownership, solid lines show associations and dashed arrows show dependencies. Multiplicities show how many instances can be linked. A seat can be sold for different sessions, so a ticket refers to it and records which session it is for.

The [architecture decisions](../architecture/adr/001-modular-monolith.md) explain why the modules share one application. See [ADR-002](../architecture/adr/002-inventory-transactions.md) for how orders reserve tickets, the [sequence](06-sequence.md) for the calls between classes and the [state charts](07-state-charts.md) for what can change.
