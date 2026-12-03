# ADR-001. One modular application with provider adapters

**Status** · Accepted for the course design

## Context

The design is scoped for a small course team and proposes test doubles for future provider verification (AC-05, NFR-08). Catalogue, booking and payment share data. We need to replace payment and courier test doubles with real providers later (AC-02, AC-03). The planned load test uses 2,000 active users (NFR-01).

## Decision

Use one web application with separate modules for catalogue, accounts, orders and inventory, and fulfilment. Keep the order rules separate from the web API and the provider adapters. Define interfaces for opening a payment page, checking signed results, refunding charges and requesting delivery. A worker processes requests saved after a payment or refund decision.

## Alternatives

Microservices let each part scale on its own, but our team would also have to coordinate seat reservations and order updates across services. An application with no module boundaries would be quick to start, but changes to a provider could reach checkout logic and tests.

## Consequences

The team can deploy related order and inventory changes together and test both providers through fixed interfaces. Modules share a release and cannot scale independently. Use the planned load test to see whether that matters for this project.

## Links

[Architecture map](../../diagrams/architecture-map.svg) · [Constraints](../../solutions/03-requirements.md#architectural-constraints) · [Implementation and testing plan](../../solutions/09-implementation-testing.md)
