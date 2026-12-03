# Sequence diagram: card purchase

[UML Sequence Diagrams, slide 30](../SA_labs/Lab%20Week%207%20-%20%28UML%20Sequence%20Diagrams%29.pdf#page=30).

![Sequence of a card purchase and optional courier delivery](../diagrams/sequence-card-purchase.svg)

[PlantUML source](../diagrams/sequence-card-purchase.puml) · [Class model](class-model.md)

A signed-in customer confirms a basket and chooses electronic tickets or courier delivery. Checkout holds the selected tickets for ten minutes, saves a payment attempt and opens the provider’s payment page. When a signed result arrives, it checks whether the amount matches the attempt and whether the order can still be paid. A timely payment issues the tickets. If the customer chose a courier, the same transaction saves a dispatch request for the worker.

A seat conflict stops checkout before payment starts. If the provider times out while creating the payment page, checkout can retry with the same attempt key while the hold is valid. A decline keeps a valid hold open for another attempt. An invalid result leaves the order alone, and a duplicate returns the result already recorded. A charge that arrives after cancellation, expiry or another successful payment is refunded by charge ID. The customer can check the order while the worker processes dispatches and refunds.

| Participant | Operations from the class model |
|---|---|
| CheckoutPage and CheckoutController | `showOrderStatus`, `confirm`, `paymentResult`, `getOrder` |
| CheckoutService | `confirmCardPurchase`, `handleProviderResult`, `getOrder` |
| OrderRepository | `placeHeldOrder`, `createAttempt`, `recordHostedSession`, `applyCardResult`, `getOwnedOrder`, `pendingIntents`, `markIntentCompleted` |
| PaymentGateway and CourierGateway | `createHostedSession`, `verify`, `refund`, `dispatch` |

This flow covers UC05, UC12, UC15 and UC16. See FR-04, FR-08, FR-10–FR-11, FR-13–FR-15, FR-18–FR-19 and NFR-02–NFR-03 in the [requirements](03-requirements.md). The [test plan](09-implementation-testing.md#functional-test-cases) covers these paths in T02, T04, T05 and T07.
