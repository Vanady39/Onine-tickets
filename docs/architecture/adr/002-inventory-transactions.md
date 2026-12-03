# ADR-002. Reserve tickets and save follow-up requests in PostgreSQL

**Status** · Accepted for the course design

## Context

When there is one seat, admission or extra left, only one order can take it (NFR-02). Both card holds and bookings expire (FR-09, FR-18). Payment providers can send the same event twice, or a card charge can arrive after expiry or after a cashier has already recorded cash (FR-14, FR-19, NFR-03).

## Decision

Reserve tickets in one PostgreSQL transaction. Lock the affected sessions in ascending ID order, then lock any affected orders. Use the same order wherever both locks are needed. Release expired reservations before checking capacity, then save the order and its tickets together. A partial unique index prevents two active reservations for the same numbered seat in the same session. A walk-up cash sale checks the same availability and saves paid tickets in that transaction.

When a payment result arrives, lock the order, verify the attempt and amount, and record payment only if the order is still eligible. Save any courier or refund request in the same commit. Store each accepted provider event ID once. Use one dispatch key per order and one refund key per provider charge ID. The worker reuses the key when it retries. The provider needs to support these keys and tell us what happened if a response is lost.

## Alternatives

Reading availability before writing an order leaves a gap for two buyers to take the same seat. A process lock only protects one running copy of the application. A separate cache would have to stay in sync with orders and refunds. Calling the provider inside the transaction would hold database locks while waiting for a network response and leave the outcome unclear if the transaction fails.

## Consequences

The database chooses one payment when cash and card compete. A cashier who retries sees the existing result. Requests for a popular session may queue on its locks. The worker can retry after a failure, so operations needs to monitor pending requests and check unusual cases with the provider.

## Links

[Card purchase sequence](../../diagrams/sequence-card-purchase.svg) · [State charts](../../solutions/07-state-charts.md) · [Concurrency and replay tests](../../solutions/09-implementation-testing.md#functional-test-cases)
