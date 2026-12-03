# Online Tickets architecture

Project 3 for Software Architecture at Innopolis University. This is the proposed design. The [lab reports](../solutions/README.md) contain the individual models and the test plan.

## Contents

1. [Business context](#1-business-context)
2. [Requirements gathering and specification](#2-requirements-gathering-and-specification)
3. [Constraints](#3-constraints)
4. [Methodology](#4-methodology)
5. [Lifecycle](#5-lifecycle)
6. [Architecture](#6-architecture)
7. [Delivery schedule](#7-delivery-schedule)
8. [Maintenance](#8-maintenance)
9. [References](#references)
10. [Appendix A · Original project brief](#appendix-a--original-project-brief)

## 1. Business context

Customers use Online Tickets to find and buy tickets for concerts, films, theatre and exhibitions. A venue can publish several sessions and set a price for each seating zone. Exhibitions can also sell items such as a lunch or a masterclass. Customers can pay by card or at the box office and ask for courier delivery.

| Stakeholder | Need and expected value |
|---|---|
| Guest and customer | See availability and prices early, complete the purchase online or at the venue, and find tickets in order history. |
| Loyal customer | Reserve places at multiple events in a single order after more than three completed purchases. |
| Cashier | Redeem a valid code or sell available walk-up tickets for cash against a known total. |
| Event manager | Publish a consistent schedule, price zones and available add-ons. |
| Payment and courier partners | Use stable references and transfer only the information needed for each operation. |

**Table 1.** Stakeholders and the proposed value of the system.

Start with one city and let registered customers buy or book. Specific venues and the programme time zone require approval. Use 10 venues, 30 upcoming sessions and halls of up to 500 seats for the load test. The peak design target is 2,000 active users and 200 read requests per second. Guests access only public information. Purchase and cash recording require the appropriate customer or staff role.

Business targets are 40% of ticket sales online in the first year (BG-01), a median checkout time of at most three minutes (BG-02), zero oversold allocations (BG-03), and eligibility for a multi-event booking after the fourth paid order (BG-04). The design applies the per-event ticket cap to loyal customers too, allows an existing code to be used at the cutoff itself, and defines how walk-up cash, cancellation and late refunds work. These are assumptions to confirm against the brief in Appendix A.

## 2. Requirements gathering and specification

Start with the published Project 3 brief [1]. It specifies event schedules, seat-based prices, exhibition extras, cash and card payment, booking codes, loyalty and courier delivery. The design adds account checks, stock allocation rules and handling for retries and late payments. The [open questions](../solutions/02-elicitation.md) identify what to confirm before implementation.

We use MoSCoW to set release priorities. Courier dispatch is a Must. Filters by type or date are Should, showing courier status is Could, and a native app is Won’t. The Product Owner records priority changes and updates the affected tests.

| Requirement and priority | Brief, open questions and observable outcome | Design and planned verification |
|---|---|---|
| FR-01–FR-02, FR-04–FR-06 · Must | Brief. Open questions Q04/Q12. Guests see session details and availability. Numbered seats have zone prices and extras consume available capacity. | Catalogue and inventory, Figure 1. T01, T05, T06. |
| FR-08–FR-09, FR-12, FR-16, FR-18, FR-23 · Must | Brief. Open questions Q06–Q09. A valid code can be redeemed by a cashier, and a walk-up sale can proceed for a future session without a code. The fourth paid order enables multi-event reservation. | Order and Ticket, Figures 2–3. [T03, T04, T06, T10](../solutions/09-implementation-testing.md#functional-test-cases). |
| FR-10–FR-11, FR-13–FR-15, FR-19 · Must | Brief. Open questions Q10/Q11/Q13/Q14/Q20/Q21. The customer sees payment and delivery options and can open their own order history. Timely signed card payment issues tickets. A paid courier order dispatches regardless of payment route. A card charge that cannot pay the order produces one refund request. | PaymentAttempt, worker, ADR-002. T02, T04, T07–T08. |
| NFR-01 · Should | Q15. During a five-minute peak with 2,000 active users and 200 catalogue requests/s, browser seat-map p95 ≤1 s. | Representative staging fixture, V01. |
| NFR-02, NFR-03 · Must | Q16/Q20. Only one of 100 concurrent allocations wins in each last-place fixture. Ten copies of the same accepted event leave one recorded result. | PostgreSQL transaction and outbox, ADR-002. T05, T07, V02. |
| NFR-04, NFR-05 · Should | Q17. One calendar month shows ≥99.5% availability. An isolated restore recovers data ≤24 h old within four hours. | Deployment Figure 4 and maintenance. V03. |
| NFR-06 · Must | Q05/Q10/Q18. Public traffic uses HTTPS, the application receives no card numbers and private routes enforce role and ownership. | Access boundary and hosted payment. T08, V04. |
| NFR-07 · Should | Q02/Q18. Core controls remain usable at 360–1920 px and median checkout takes ≤3 min. | Browser interface. V05 using representative tasks in staging. |
| FR-07 · Must | Q05/Q18. Customers sign in to order or open private history. A signed-in cashier identifies the buyer for walk-up sales. | Accounts and access boundary. [T08, V04](../solutions/09-implementation-testing.md#functional-test-cases). |
| NFR-08 · Must | Q19. No paid partner contract is required for course scope. | ADR-001 provider interfaces and staging doubles. [V06](../solutions/09-implementation-testing.md#quality-checks-and-acceptance-gate). |

**Table 2.** Selected acceptance checks. Complete scope, priorities, sources and criteria appear in the [ToR](../solutions/03-requirements.md) and the [test plan](../solutions/09-implementation-testing.md).

## 3. Constraints

| ID | Constraint and status |
|---|---|
| AC-01 | Public programme and protected staff/customer workflows share a browser-based system. Q05 and Q18 propose checking the user’s identity and order ownership. |
| AC-02–AC-03 | The brief requires card payment and courier dispatch. The design proposes hosted card entry, signed results and idempotent provider contracts. See open questions Q10 and Q14. |
| AC-04 | Allocation and state transitions require a shared transaction boundary. PostgreSQL is the documented choice in ADR-002. |
| AC-05 | The course group size is 3–4. Staffing, provider costs and live infrastructure decisions require confirmation. |
| AC-06 | One-city pilot with an agreed programme time zone. Store timestamps as instants. The city, serviceable addresses and time zone require confirmation. |

**Table 3.** Course, business and architecture constraints. The load fixture and schedule are planning assumptions.

## 4. Methodology

The proposed development process uses two-week Scrum sprints. A product owner would prioritise the backlog, and a facilitator would organise reviews and retrospectives. Developers and reviewers would check requirements, diagrams and tests together.

A report is ready when a teammate checks it against the assignment and confirms that the requirements, diagrams and tests agree. Record any assumptions. A future build must also pass the acceptance tests before deployment. The [methodology lab](../solutions/04-methodology.md) compares the lifecycle and methodology candidates in detail.

## 5. Lifecycle

| Stage | What to review | Reviewer |
|---|---|---|
| Discover and specify | Reviewed brief, prototype scenarios, elicitation and requirements baseline. Each Must item has an ID and measurable acceptance. | Product Owner |
| Model | Use cases, detailed classes, sequence and state models. Walk through a booking at the cutoff, two buyers for the last seat and a card result that arrives after cancellation. | Architecture owner and QA |
| Plan implementation by increment | I1 discovery and session data, I2 checkout and booking, I3 payment and fulfilment. Plan tests for each increment. | Development owners |
| Plan verification and handover | Test plan with fixtures and acceptance evidence requirements, deployment design and maintenance plan. Address review feedback. | QA and operations |

**Table 4.** Work and reviewers at each stage.

At review, log each change with the requirement ID and reason. Discuss it when the team next refines the backlog. Recheck the affected diagrams and tests before signing off.

## 6. Architecture

### Context and stakeholders

![Architecture map](../diagrams/architecture-map.svg)

**Figure 1.** Who uses the system and how the application talks to providers. The [use case view](../solutions/05-use-cases.md) details goals, optional behaviour and alternatives.

### Static structure and ownership

![Detailed class model](../diagrams/class-diagram.svg)

**Figure 2.** Main domain classes, their multiplicities and application contracts. [OOAD notes](../solutions/class-model.md) explain ownership and boundaries.

| Module | Owned data and interface |
|---|---|
| Catalogue | Events, sessions, zone prices, layouts and add-on definitions with configured capacity. Programme reads combine catalogue data with remaining availability from Ordering and Inventory. Authorised staff updates affect future purchases. |
| Accounts | Customer and staff identity, roles and sign-in. Loyalty derives from the customer's paid orders. |
| Ordering and Inventory | Orders, tickets, per-order price snapshots, booking codes, attempts, accepted result IDs and inventory allocations. Confirm order or record payment in a shared DB transaction. |
| Fulfilment | Courier and refund requests, plus the references returned by each provider. The worker reads saved requests and reuses their keys on retries. |
| External partners | Hosted page receives card data. Signed result identifies the event, attempt and amount, with the provider charge ID on success. Courier data is limited to dispatch key, order, recipient and address. |

**Table 5.** Responsibilities, data ownership and provider boundaries.

[ADR-001](adr/001-modular-monolith.md) explains why a small team should deploy one application. [ADR-002](adr/002-inventory-transactions.md) explains how PostgreSQL prevents overselling and saves each courier or refund request. Test popular sessions for lock waits and check what happens if a provider’s response is lost.

### Dynamic behaviour

![Order state chart](../diagrams/state-order.svg)

**Figure 3.** An order moves from held or booked to paid, cancelled or expired. A walk-up sale starts as paid. The [sequence](../solutions/06-sequence.md) and [state charts](../solutions/07-state-charts.md) cover repository calls, provider events, ticket states and refunds.

A new immediate card checkout is held for ten minutes. Bookings created before the cutoff may be paid through exactly 24 hours before the earliest selected session. The transaction checks the relevant deadline. The first valid card payment or cash confirmation pays a booking. A walk-up sale can record cash before the session starts if tickets are available. Refund any separate card charge that arrives too late or after another payment, using the provider’s charge ID. When the customer chose courier delivery, save the request in the same transaction as payment.

### Physical deployment and operation

![Proposed deployment](../diagrams/deployment.svg)

**Figure 4.** A client reaches the application through TLS ingress. The application and worker access a private transactional database. Off-host encrypted backups reduce the effect of a database failure.

Use sample data and disposable databases locally and in CI. In staging, use a realistic catalogue and test doubles for payment and delivery. For a future pilot, tag the website, service and worker from the same build and load credentials from the environment’s secret store. Check compatibility, back up the database, deploy and try the main purchase paths. If a release fails, pause and return to a compatible build. If the database needs a restore, stop writes and use a tested backup. Operations records the decision and checks past orders before reopening. The [deployment plan](../solutions/09-implementation-testing.md#deployment-steps) defines the full sequence.

## 7. Delivery schedule

Table 6 is an indicative implementation schedule. Weeks are relative to the start of future development. The roles identify proposed responsibilities.

| Relative timing | Proposed deliverable | Dependency | Owner |
|---|---|---|---|
| Start | D1 · Confirm scope, open decisions and provider assumptions | Official project list | Product Owner |
| Week 1 | D2 · Prepare the requirements baseline and acceptance criteria | D1 | Requirements owner |
| Week 2 | D3 · Build the event programme and account access | D2 | Architecture owner |
| Week 3 | D4 · Build stock allocation, booking and cash sales | D3 | Architecture owner |
| Week 4 | D5 · Connect card payment and courier flows in staging | D4 | QA owner |
| Week 5 | D6 · Run acceptance checks and review readiness for a pilot | D5 | Product Owner |

**Table 6.** Schedule, dependencies and accountable roles.

## 8. Maintenance

Review these risks at the end of each sprint and before deployment. Likelihood (L) runs from 1 for rare to 3 for expected under the listed conditions. Impact (I) runs from 1 for routine work to 3 for financial loss, data loss or incorrect orders. A score of 2 is the middle level.

| Risk and affected asset | L / I | Owner | Prevention, monitoring trigger and response |
|---|---|---|---|
| R-01 Seat contention slows checkout during popular sales | 2 / 3 | Database owner | Load-test before pilot. During on-sale windows review waits and p95. If p95 exceeds 1 s or lock waits exceed the agreed baseline, inspect the hot session and rerun V01 before increasing traffic. |
| R-02 Late or duplicate event misrecords payment | 2 / 3 | Payment owner | Review event/attempt IDs and replay before partner integration. Check pending refunds every business day in the pilot. A paid order mismatch or an unresolved refund after one business day triggers provider reconciliation and follow-up with affected customers. |
| R-03 Provider retry or worker crash delays dispatch | 2 / 2 | Fulfilment owner | Test restart after external acceptance before rollout. Alert when a paid courier order has an intent outstanding over ten minutes. Reconcile using the dispatch key and retry under the same key. |
| R-04 Failed migration or storage loss affects purchase history | 1 / 3 | Operations owner | Before release, test restore from separate backup. If migrations or order-integrity checks fail, pause writes, restore or forward-fix and verify recent purchases. |
| R-05 Stakeholder rejects booking/cap interpretation | 2 / 2 | Product Owner | Validate proposed rules at review. If assumptions change, update requirement IDs, diagrams and acceptance cases before approving the next increment. |

**Table 7.** Risk register and response strategy. Record when the issue started, what it affected, how it was fixed and how the team checked the fix.

| Operations task | Owner and cadence | Completion evidence |
|---|---|---|
| Probe and incident response | Operations on-call checks service every minute. | Three consecutive probe failures or >1% server errors for five minutes create an incident. Inspect recent changes and database health, open an incident record with an owner, and escalate customer impact to the Product Owner. Record the cause, recovery checks and closeout. |
| Dependencies and security updates | Application owner reviews weekly and patches urgent issues through the release process. | Reviewed update record with regression suite and staging outcome. |
| Credential and capacity review | Operations rotates credentials every 90 days or after exposure; architecture owner reviews capacity monthly and before peak events. | Rotation record with sign-in and provider check; documented capacity assumptions and saturation result. |
| Backup and recovery | Operations takes a protected backup daily and rehearses restore quarterly and before first pilot. | Record backup timestamp, tested restore age ≤24 h, recovery ≤4 h and reconciled orders/inventory in the operations log. |

**Table 8.** Proposed maintenance plan. RPO is how much time’s worth of data the team can afford to lose. RTO is how long the service can stay down during recovery. ADR means architecture decision record, and p95 is the 95th-percentile measurement.

## References

1. Innopolis University, *High-level requirements for software systems for the Software Systems Architecture course*, Project 3, 2026. [Source brief](../PROJECT_BRIEF.md).
2. Innopolis University, *Software Architecture lab presentations*, 2026. [Presentations](../SA_labs/) and [task-to-solution index](../solutions/README.md).
3. Gerald B. Imbugwa, Ahmed Nouralla and Yaroslav Kim, *Building the Final Software Architecture Document*, 26 November 2026. [Course presentation](../SA_labs/Building%20the%20Final%20Software%20Architecture%20Document.pdf).
4. Online Tickets, *Architecture decisions and project verification plan*. [ADR-001](adr/001-modular-monolith.md), [ADR-002](adr/002-inventory-transactions.md), [test plan](../solutions/09-implementation-testing.md).

## Appendix A · Original project brief

Project 3 in the [course brief](../PROJECT_BRIEF.md).

> An online ticket booking and sales system. Sale of tickets for concerts, cinema, theatre and
> exhibitions. The system allows users to view the programme of events and information about each
> one. For each event, the system provides a schedule specifying the date, time, venue and ticket
> prices. Consequently, tickets for the cinema, theatre and concerts may vary in price, depending on
> the seat in the auditorium. Additional services may be added to exhibition tickets for example, a
> business lunch or attendance at masterclasses/presentations.
>
> The system must track customers' ticket purchase history and their various statuses. For regular
> customers, it is possible to purchase up to three tickets at a time for a single event, paying in
> cash at the box office or by bank card. Loyal customers (those who have made a purchase more than
> three times) can book tickets for several events, similar to a season ticket for a concert hall.
>
> The ticket-purchasing process involves selecting an event, choosing a seat in the auditorium (if
> applicable), selecting a payment method, choosing a delivery option and confirming the purchase.
> Once confirmed, the system processes the ticket purchase transaction and, if delivery has been
> selected, sends a delivery request to the courier service.
>
> When booking a ticket, the customer is issued with a booking code, which guarantees they can
> purchase the tickets one day before the event.
