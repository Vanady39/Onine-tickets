# System design

[Introduction to System Design, slide 37](../SA_labs/Lab%20Week%209%20-%20%28Introduction%20to%20System%20Design%29.pdf#page=37).

![Online Tickets architecture map](../diagrams/architecture-map.svg)

[PlantUML source](../diagrams/architecture-map.puml)

The catalogue serves event schedules and prices. The orders module checks availability, records bookings and sales, and reads order history. The payment provider takes card details on its own page and sends a signed result. The fulfilment worker picks up saved courier and refund requests from PostgreSQL.

| Decision | Why | How to check it |
|---|---|---|
| [ADR-001. One modular application with provider adapters](../architecture/adr/001-modular-monolith.md) | Keep the database and deployment manageable for a small team. Test payment and delivery through the same interfaces as the eventual providers. AC-02, AC-03, AC-05, NFR-01, NFR-08. | Review module responsibilities and run the provider contract tests against test doubles. |
| [ADR-002. Reserve tickets and record follow-up requests in PostgreSQL](../architecture/adr/002-inventory-transactions.md) | Prevent overselling and keep duplicate callbacks from starting duplicate dispatches or refunds. FR-09, FR-14, FR-18, FR-19, NFR-02, NFR-03. | Test two purchases competing for the last place, replay a callback and race cash against card payment on one booking. Check the rows and the saved request keys. |
