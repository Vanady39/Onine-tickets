# Online Tickets

**Final Software Architecture Document**

Software Architecture 2026, Project 3 at Innopolis University  
30 November 2026

This report presents a proposed design for Online Tickets. The published Project 3 brief is the source of the assignment requirements. Additional rules and numeric targets are design assumptions for review. The implementation, deployment and verification sections describe planned work.

## Contents

- 1 Business context
- 2 Requirements gathering and specification
- 3 Constraints
- 4 Methodology
- 5 Lifecycle
- 6 Architecture
- 7 Delivery schedule
- 8 Maintenance
- References
- Appendix A Original project brief
- Appendix B Planned verification

## 1 Business context

Online Tickets is a proposed web service for finding, reserving and buying tickets to concerts, films, theatre and exhibitions. Customers can see session dates, venues and prices, pay by card or at the box office, and retrieve tickets and booking codes from their order history. Venues can charge different prices by seat zone. Exhibitions can offer paid extras such as a lunch or masterclass.

### 1.1 Original brief and project scope

Appendix A reproduces the original Project 3 brief [1]. The design adds an exact booking cutoff, a ten-minute hold for immediate card payments, and rules for walk-up sales, late refunds and payment retries. Guests can browse. Customers sign in to start their own orders, and a cashier identifies a registered buyer for a walk-up sale. Venue admission scanning and native mobile apps sit outside the initial release.

### 1.2 Stakeholders and the pilot

*Table 1. Who uses the system and why*

| Stakeholder | Need and benefit |
| --- | --- |
| Guest and customer | Compare sessions and prices. Find available places, pay and retrieve tickets. |
| Loyal customer | Reserve tickets to several events after completing more than three paid orders. |
| Cashier | Redeem booking codes and record walk-up cash sales without creating a second payment. |
| Event manager | Publish sessions and manage seat prices and exhibition extras. |
| Payment provider and courier | Receive the information needed for hosted payment, refunds or a paid delivery request. |

The proposed pilot covers one city. The launch venues, supported addresses, programme time zone and language need organiser approval. The proposed load test uses 10 venues, 30 upcoming sessions and halls of up to 500 seats. The assumed workload is 2,000 active users and 200 catalogue reads per second.

### 1.3 Business goals

*Table 2. Goals and how to measure them*

| ID | Goal | Proposed target or criterion | Basis |
| --- | --- | --- | --- |
| BG-01 | Move sales online | ≥40% online ticket sales by count in the first year. Measure by sale channel across pilot venues. | Proposed business target |
| BG-02 | Reduce checkout time | Median ≤3 min from event page to order confirmation in a representative usability study. | Proposed usability target |
| BG-03 | Keep inventory consistent | Never assign the same seat to two active orders or sell more admissions or extras than are available. | Inventory consistency rule |
| BG-04 | Retain frequent customers | A fourth completed order unlocks a multi-event reservation. | Project brief |

## 2 Requirements gathering and specification

### 2.1 Sources and design assumptions

Start with the published Project 3 brief [1]. It specifies event schedules, seat-based prices, exhibition extras, cash and card payment, booking codes, loyalty and courier delivery. The design adds account checks, stock allocation rules and handling for retries and late payments.

Before implementation, confirm whether every order needs a registered customer, how the three-ticket cap applies to reservations, and how the cutoff and walk-up cash sales should work. The payment and courier contracts, including the handling of retries, and the proposed load and recovery targets also need confirmation.

*Table 3. Basis for the proposed requirements*

| Area | Basis | Requirement or proposal |
| --- | --- | --- |
| Programme | Project brief | Show session times, zone prices and the total before confirmation. FR-01, FR-04, FR-10. |
| Bookings | Brief and design | Apply the proposed per-event cap. Use T−24 h as the booking cutoff and handle walk-up cash against available stock. FR-08, FR-09, FR-12, FR-18, FR-23. |
| Loyalty | Brief and design | Use the fourth paid order for loyalty and track the capacity and price of each exhibition extra. FR-05, FR-06, FR-16, FR-20. |
| Providers | Proposed design | Use hosted card entry and signed results. Retry dispatch and refund by stable keys. FR-11, FR-14, FR-19, NFR-03, NFR-06. |
| Quality | Proposed targets | Set test targets for load, last-place allocation and recovery. NFR-01, NFR-02, NFR-04, NFR-05. |

### 2.2 Priorities

MoSCoW defines the first release. Must items are release conditions. Should items have a workable fallback. Could items fit if there is time, and Won’t items are outside this release. The brief puts exhibition extras and courier dispatch in Must. Filters are Should, courier status is Could, and native apps are Won’t. A future product owner would document priority changes and identify the affected tests.

“Project brief” refers to the original assignment in Appendix A. T01–T10 and V01–V06 identify planned checks in Appendix B.

### 2.3 Functional requirements

*Table 4. Functional requirements FR-01 to FR-11*

| ID and priority | Required behaviour | Basis and planned test | Acceptance criteria |
| --- | --- | --- | --- |
| FR-01 / Must | Display upcoming events and information for each supported event type. | Project brief / T01 | Opening a listed concert, film, theatre show or exhibition shows its description. |
| FR-02 / Must | Display date, time, venue and applicable ticket prices for each session. | Project brief / T01 | A customer can distinguish two sessions with different times or prices. |
| FR-03 / Should | Filter upcoming events by type and date. | Design proposal / T01 | A dated filter returns only matching sessions and a clear empty state. |
| FR-04 / Must | Allow selection of available numbered seats and display the effective session price for each seat's zone. | Project brief / T01, T02, T05 | A free seat can be picked at its zone price. a held or sold seat is unavailable. |
| FR-05 / Must | Allow selection of exhibition admission quantity. | Project brief / T05, T06 | The requested quantity cannot exceed remaining admissions. |
| FR-06 / Must | Allow selection of available priced exhibition extras. | Project brief / T05, T06 | A selected lunch or masterclass changes the total. An exhausted extra is rejected. |
| FR-07 / Must | Authenticate customers for self-service orders and access to private history. A signed-in cashier identifies the registered customer for a walk-up cash sale. | Project brief / T08, T10 | A signed-in customer can create their own order. Guests can browse. A walk-up sale requires a signed-in cashier and a registered buyer. |
| FR-08 / Must | Enforce BR-01 at order confirmation. | Project brief / T06, T10 | Three tickets for one event succeed if available. Four are rejected, even across sessions of that event. |
| FR-09 / Must | Issue a unique booking code for an accepted reservation and show it to its customer. | Project brief / T03 | Each accepted booking returns its code in confirmation and history. Two distinct bookings have different codes. See FR-18 for validity and release. |
| FR-10 / Must | Show payment method and delivery choices, with a price breakdown, before customer confirmation. | Project brief / T02 | Selected sessions, seats, extras, fees and the total appear before confirmation. |
| FR-11 / Must | Accept payment by card through a hosted payment provider. | Project brief / T02–T04, T07 | A timely, verified success marks one order paid. A decline leaves a valid order unpaid and allows a new attempt before the applicable deadline. |

### 2.3 Functional requirements continued

*Table 5. Functional requirements FR-12 to FR-23*

| ID and priority | Required behaviour | Basis and planned test | Acceptance criteria |
| --- | --- | --- | --- |
| FR-12 / Must | Let a cashier look up an eligible booking by code and record cash against it. | Project brief / T03, T07–T08 | The cashier sees the amount due. Recording cash pays the order once. The system rejects unknown or expired codes. |
| FR-13 / Must | Let a customer choose an electronic ticket or courier delivery. | Project brief / T02, T07 | A courier order adds 300 RUB and requires an eligible address. Electronic tickets have no courier fee. |
| FR-14 / Must | Request courier dispatch for a paid order that selects courier delivery. | Project brief / T07 | Only paid courier orders create a dispatch request. Retries reuse its key, and a successful response saves the courier reference. |
| FR-15 / Must | Show the customer their purchases and reservations with current status. | Project brief / T08, T10 | A customer can see sessions, total, status, applicable booking code and electronic proof of purchase (one unique ticket code per paid admission). Another customer cannot open the order. |
| FR-16 / Must | Permit a multi-event reservation only for a loyal customer. | Project brief / T06 | A customer with four paid orders can add two distinct events. Three paid orders are insufficient. |
| FR-17 / Should | Allow a customer to cancel their own unpaid order. | Design proposal / T04 | Held or booked inventory is released after cancellation. A paid order cannot be cancelled via this operation. |
| FR-18 / Must | Release unpaid allocations when their applicable validity window ends. | Project brief / T03–T04 | A new booking is refused at T−24 h. An existing booking releases its tickets just after T−24 h. A card hold releases its tickets at ten minutes. Availability checks enforce both deadlines even before the cleanup job runs. |
| FR-19 / Must | Request a compensating refund for a verified charge that cannot be applied under BR-06. | Design proposal / T04, T07 | A late charge or a separate charge for an already paid order creates one refund request by charge ID. The order keeps its previous status. |
| FR-20 / Should | Allow an event manager to maintain session schedules, zone prices and exhibition extra inventory. | Design proposal / T09 | New sessions show the saved schedule and venue. New orders use the updated zone price and respect the updated extra capacity. Confirmed orders retain their price breakdown. |
| FR-21 / Could | Display courier request status. | Design proposal / T07 | A customer can distinguish pending dispatch, accepted dispatch and a retryable failure. |
| FR-22 / Won't | Exclude native mobile applications and admission scanning. | Design proposal / T09 | Release review finds responsive web only. Entry control is a venue responsibility. |
| FR-23 / Must | Let a cashier sell available tickets for cash without a prior booking. | Project brief / T10 | A cashier assigns a registered buyer, selects available tickets for one future event and confirms the total. Within 24 h of the session, a direct sale can still allocate stock and issue paid ticket codes. Reject a sold seat, started session, wrong amount or cap violation. |

### 2.4 Quality attributes

The scenarios in Table 6 state the operating conditions and observable targets. QA records the environment, input data and result for each check in Appendix B.

*Table 6. Quality scenarios and verification*

| ID and priority | Stimulus and expected response | Planned verification |
| --- | --- | --- |
| NFR-01 / Should | Performance. At 2,000 active users and 200 catalogue reads/s, seat map rendering is ≤1 s p95. | Five-minute workload on representative staging data and concurrent browser samples. V01. |
| NFR-02 / Must | Correctness. Run separate tests for the last numbered seat, general admission and extra. Exactly one of 100 simultaneous requests succeeds each time. | Compare committed counts and responses after each race. T05, V02. |
| NFR-03 / Must | Reliability. Ten replays of a single accepted event produce one paid transition and at most one logical dispatch or refund for its purpose. | Replay both in series and concurrently. Check stable intent keys and provider fixture records. T07, V02. |
| NFR-04 / Should | Availability. Monthly customer-facing availability shall be ≥99.5%. | Measure successful external probes over one month. V03. |
| NFR-05 / Should | Recovery. Verify RPO ≤24 h and RTO ≤4 h with a representative backup and isolated service restore. | Time restore and check recovered order/inventory integrity. V03. |
| NFR-06 / Must | Confidentiality and access. Require HTTPS for public traffic, accept no card numbers, and deny private order access to all unauthorised role/owner combinations. | Inspect the data flow and logs. Run the full role/ownership matrix. T08, V04. |
| NFR-07 / Should | Usability. Core checkout and history controls remain usable at viewport widths 360–1920 px, with a median checkout time ≤3 min. | Exercise boundary and intermediate widths. Time 10 representative tasks. V05. |
| NFR-08 / Must | Cost and integration. The proposed validation uses payment and courier test doubles. | Review provider interfaces and planned fixtures. V06. |
| NFR-09 / Could | Accessibility. Test a keyboard-only purchase and provide readable status feedback. | Walk through browse, select, confirm and check status. V05. |
| NFR-10 / Won't | Capacity. The first release excludes multi-region active-active operation. | Review deployment and scope. V06. |

For the performance scenario, sample the browser seat map under the same five-minute workload used for the catalogue. Measure p95, the value that 95% of samples meet or beat. During restore drills, measure recovery point objective (RPO), the permissible age of lost data, and recovery time objective (RTO), the maximum recovery time.

## 3 Constraints

*Table 7. Architectural constraints and their sources*

| ID | Constraint | Basis and status |
| --- | --- | --- |
| AC-01 | Browser-based service for customers and staff, with signed-in role/ownership checks for private actions. | Proposed access rules. |
| AC-02 | Use hosted payment and signed results. Payment data crossing the boundary is limited to identifiers, amounts and status. | The project brief requires card payment. The hosted payment flow is proposed. |
| AC-03 | External courier partner is reached through a documented dispatch interface and accepts a stable dispatch key. | The project brief calls for courier delivery. The provider and contract still need confirmation. |
| AC-04 | Allocation and order transitions require transactional consistency across workers. Use the database as the common consistency boundary. | See ADR-002 for the transaction design. |
| AC-05 | The course calls for groups of 3–4 students. Staffing, provider costs and venues for a future launch need confirmation. | Course introduction, slide 6. |
| AC-06 | Pilot covers one city. The design uses one programme time zone for display. Timestamps are stored as instants and the launch time zone needs confirmation. | Proposed pilot scope and time convention. |

### 3.1 Ticket and payment rules

*Table 8. Business rules and assumptions*

| ID | Rule | Basis and status |
| --- | --- | --- |
| BR-01 | A regular customer can buy up to three tickets for one event per order. Use the same cap for reservations and for each event chosen by a loyal customer. | The regular purchase cap is from the project brief. Applying it to reservations and loyal customers is a design decision. |
| BR-02 | Loyalty begins after more than three completed paid orders. A qualifying multi-event reservation contains at least two distinct events. | Threshold from the project brief. The design uses completed orders and distinct events. |
| BR-03 | cutoff = earliest selected session start − 24 h. Create bookings before the cutoff and redeem existing bookings up to and including it. Bookings expire immediately after the cutoff. Use server time when recording payment. | One-day guarantee from the project brief. Inclusive redemption and earliest-session calculation are design assumptions. |
| BR-04 | An immediate card purchase holds tickets for 10 minutes. The hold is valid while now < holdEnd. A card attempt for a booking uses the booking cutoff. | Proposed payment rule. |
| BR-05 | A cashier records cash against a booking code or creates a walk-up sale against available stock for one event before its selected session starts. Identify the registered customer for history. Courier dispatch follows a committed paid order and uses the delivery choice recorded at confirmation. | Cash and courier from the project brief. The two cash flows, customer lookup, delivery fee and one-city scope are proposed. |
| BR-06 | Refund a verified charge that arrives after expiry or cancellation, or a separate charge for an already paid order. Identify the refund by the provider’s charge ID. | Proposed refund rule for review with the payment provider. |

## 4 Methodology

The proposed development process uses two-week Scrum sprints. A product owner would prioritise the backlog, and a facilitator would organise reviews and retrospectives. Developers and reviewers would check requirements, diagrams and tests together.

A report is ready after peer review checks the brief, assumptions and links between requirements, diagrams and tests. A future build must pass the applicable acceptance checks and record evidence before release. Add review feedback to the backlog with the affected requirement IDs.

## 5 Lifecycle

Use an incremental lifecycle. Start with the programme and pricing, then add reservations and cash sales. Add card and courier integrations once the team can explain how one transaction protects the last ticket.

*Table 9. Lifecycle stages and review gates*

| Stage | What the team produces | Gate and reviewer |
| --- | --- | --- |
| Discovery | Reviewed brief, interview questions, MoSCoW priorities and acceptance rules. | Product Owner resolves open scope decisions and reviews Must items. |
| Design | Use cases, class model, sequence and state charts, architecture map and decisions. | Architecture owner and QA walk through the last seat, cutoff and late callback. |
| I1 to I3 plans | I1 programme and prices. I2 booking and cash. I3 card payment, history and delivery. | Development owners link tests to each increment and review prerequisites. |
| Verification and handover | Planned checks, runtime layout, rollback and maintenance plan. | QA and operations review test evidence before any future pilot. |

Log each change with its reason and requirement ID when it comes up. Decide it at the next backlog review and update the affected diagrams and checks before the next review gate.

## 6 Architecture

### 6.1 Context view

Figure 1 shows the proposed user roles and the two types of external provider. The programme is public. Accounts protect checkout and history, and staff rights restrict event maintenance and cash sales. The payment provider collects card details on its own page. The courier receives a paid order reference, recipient and address.

```mermaid
flowchart TB
    Guest["Guest"] -->|Browse| Tickets["Online Tickets - Programme, ordering and fulfilment"]
    Customer["Customer, including loyal customers"] -->|Book, buy and view order history| Tickets
    Cashier["Cashier"] -->|Record cash sales| Tickets
    Manager["Event manager"] -->|Manage schedules and prices| Tickets
    Tickets -->|Hosted payment sessions and refunds| Payment["Payment provider"]
    Payment -->|Signed payment result| Tickets
    Tickets -->|Dispatch requests for paid orders| Courier["Courier service"]
```

*Figure 1. Customer and staff roles, Online Tickets, the payment provider and the courier.*

### 6.2 Architecture decisions

ADR-001 selects one modular application with provider adapters. A small team can deploy related changes together and test both providers through fixed interfaces. Microservices would add cross-service coordination for inventory and payment. Modules share the same release and cannot scale independently.

ADR-002 keeps inventory and order changes in PostgreSQL. The system locks affected sessions in a stable order, releases expired reservations, checks capacity and saves the order and tickets together. A partial unique index protects numbered seats. A process-local lock would protect only one running instance, and a separate cache would need reconciliation with orders. Test waits on popular sessions.

### 6.3 Static view

Figure 2 shows the modules and their interfaces. PostgreSQL stores catalogue, customer and order data. Each module owns its records even though the application shares one database. The fulfilment worker reads saved requests and contacts the providers through adapters.

```mermaid
flowchart TB
    API["Web API"] --> Catalogue["Catalogue - Sessions and prices"]
    API --> Accounts["Accounts - Identity and roles"]
    API --> Orders["Orders and inventory - Availability and payment"]
    Catalogue --> DB[("PostgreSQL - Catalogue, accounts, orders and saved requests")]
    Accounts --> DB
    Orders -->|Order and inventory transaction| DB
    Orders -->|Open a hosted payment session| Adapters["Payment and courier adapters"]
    Worker["Fulfilment worker - Refunds and dispatch"] -->|Read pending requests and save results| DB
    Worker -->|Request refunds or courier dispatch| Adapters
```

*Figure 2. Modules, shared PostgreSQL storage and the provider adapter boundary.*

*Table 10. Data and interface ownership*

| Module or partner | What it owns and exchanges |
| --- | --- |
| Catalogue | Events, sessions, zone prices, seat layouts and extra definitions. Combines programme data with remaining stock from Orders and inventory. |
| Accounts | Customer and staff identities, roles and sign-in. Loyalty comes from paid order count. |
| Orders and inventory | Orders, tickets, booking codes, quoted prices, payment attempts and accepted event IDs. Stores cash or card result and any follow-up request in one transaction. |
| Fulfilment worker | Pending courier and refund requests and their outcomes. Reuses the stored key when a provider call is retried. |
| Providers | The card provider receives card data and sends event ID, attempt, amount and charge ID for a successful payment. Courier receives the dispatch key, order ID, recipient and address. |

### 6.4 Dynamic view

Figure 3 follows an immediate card checkout. Checkout reserves a ticket for ten minutes and opens the provider’s payment page. When a signed result arrives, it checks the amount, deadline and order status. A valid success issues tickets. A repeated event returns the saved result. A charge that cannot pay the order is refunded by charge ID. If the order becomes paid and includes delivery, the same transaction saves a dispatch request.

```mermaid
sequenceDiagram
    actor Customer
    participant Checkout
    participant DB as PostgreSQL
    participant Payment as Payment provider
    participant Worker as Fulfilment worker
    participant Courier as Courier service

    Customer->>Checkout: Confirm basket
    Checkout->>DB: Save ten-minute ticket hold and payment attempt
    Checkout->>Payment: Open hosted payment page
    Payment-->>Checkout: Return hosted payment URL
    Checkout-->>Customer: Redirect to payment page
    Customer->>Payment: Pay by card
    Payment->>Checkout: Send signed result
    Checkout->>DB: Check amount, deadline and order status
    alt Order can be paid
        DB-->>Checkout: Issue tickets and save any courier request
    else Verified late or extra charge
        DB-->>Checkout: Save one refund request by charge ID
    end
    Checkout-->>Payment: Acknowledge the result
    Worker->>DB: Read saved requests
    opt Refund request
        Worker->>Payment: Refund the charge and reuse its key on retry
    end
    opt Paid courier order
        Worker->>Courier: Dispatch and reuse the order key on retry
    end
```

*Figure 3. Card confirmation and the queued follow-up work.*

Bookings use a different deadline. A customer creates a booking before 24 hours prior to the earliest selected session and can redeem its code through the cutoff instant. A cashier can sell available tickets on the day of the session before it starts. Cancellation or expiry releases unpaid stock. When card and cash compete, the first valid result recorded pays the order. The worker uses one dispatch key per order and one refund key per charge.

### 6.5 Physical view

Figure 4 places the website, API, fulfilment worker and PostgreSQL behind a public TLS entry point. The browser reaches the hosted payment page directly. The provider sends signed results to the API. Keep encrypted backups separate from the primary database.

```mermaid
flowchart TB
    Device["Customer and staff devices"] -->|HTTPS| Ingress["Public TLS ingress"]
    subgraph Private["Private application network"]
        App["Web app and API"]
        Worker["Fulfilment worker"]
        DB[("PostgreSQL")]
        App -->|SQL| DB
        Worker -->|Saved requests and results| DB
    end
    Ingress --> App
    DB -->|Daily encrypted backup| Backup["Separate backup storage"]
    App -->|Create a payment session| Payment["Payment provider"]
    Device -->|Open the hosted payment page| Payment
    Payment -->|Signed result| Ingress
    Worker -->|Refund request| Payment
    Worker -->|Dispatch request| Courier["Courier service"]
```

*Figure 4. Pilot runtime, external provider connections and backup storage.*

Use sample data and disposable databases locally and in CI. Staging uses a representative catalogue and test doubles. Before deploying a pilot, tag matching builds, check migration compatibility, back up PostgreSQL and load credentials from a secret store. After deployment, try card, cash and courier flows with appropriate test settings.

If a release fails, pause rollout and return to compatible builds. For a database restore, stop writes, restore a tested backup and reconcile orders and inventory before reopening. Monitor health probes, server errors, lock waits and overdue refunds or dispatches. The on-call operations owner coordinates alerts and recovery.

## 7 Delivery schedule

Table 11 is an indicative implementation schedule. Weeks are relative to the start of future development. The roles identify proposed responsibilities.

*Table 11. Delivery milestones*

| ID and target | Deliverable | Needs | Owner |
| --- | --- | --- | --- |
| D1 / Start | Confirm scope, open decisions and provider assumptions | Project list | Product Owner |
| D2 / Week 1 | Prepare the requirements baseline and acceptance criteria | D1 | Requirements owner |
| D3 / Week 2 | Build the event programme and account access | D2 | Architecture owner |
| D4 / Week 3 | Build stock allocation, booking and cash sales | D3 | Architecture owner |
| D5 / Week 4 | Connect card payment and courier flows in staging | D4 | QA owner |
| D6 / Week 5 | Run acceptance checks and review readiness for a pilot | D5 | Product Owner |

### 7.1 Release checks

QA records pass, fail or deferred against the Must requirements in Tables 4–6. Before a pilot, the Product Owner confirms the launch city, rules and providers. Operations rehearses backup, rollback and recovery. Appendix B lists the scenarios and criteria used for that decision.

### 7.2 Requirements, design and verification

*Table 12. Design and verification links for critical requirements*

| Requirement | Design | Planned check |
| --- | --- | --- |
| FR-01–FR-02 | Catalogue owns sessions and prices, Figures 1–2. | T01 |
| FR-08, FR-16 | Ticket cap and loyalty rule, Accounts and Ordering, Table 8. | T06, T10 |
| FR-09, FR-12, FR-18, FR-23 | Booking and cash rules, Orders and inventory, Figures 2–3. | T03, T04, T10 |
| FR-10, FR-13 | Checkout collects payment and delivery choices before confirmation. | T02 |
| FR-11, FR-14, FR-19, NFR-03 | Signed result, saved request and stable keys, ADR-002. | T02, T04, T07, V02 |
| FR-07, FR-15, NFR-06 | Accounts, owner checks and hosted payment, Figures 1–2. | T08, V04 |
| FR-04–FR-06, NFR-02 | PostgreSQL locks and unique active-seat index, ADR-002. | T05, V02 |
| NFR-01, NFR-04, NFR-05 | Pilot runtime, monitoring and backups, Figure 4. | V01, V03 |
| NFR-08 | Provider interfaces and staging test doubles, ADR-001. | V06 |

## 8 Maintenance

### 8.1 Risks and responses

Review the risks at the end of each sprint and before deployment. Likelihood runs from 1 for rare to 3 for expected under the stated conditions. Impact runs from 1 for routine work to 3 for financial loss, data loss or incorrect orders. A score of 2 is the middle level. Record triggers, fixes and retest results in the issue tracker.

*Table 13. Risk register*

| Risk and impact | L / I | Owner | Prevention, trigger and response |
| --- | --- | --- | --- |
| R-01  A popular session queues on locks and slows checkout. | 2 / 3 | Database | Run V01 before launch. If seat-map p95 exceeds 1 s or lock waits exceed the baseline, inspect the session and repeat the load test. |
| R-02  A duplicate or late result records the wrong payment. | 2 / 3 | Payments | Test callback replay. Reconcile any paid order mismatch or refund pending for more than one business day. |
| R-03  A worker restart delays delivery. | 2 / 2 | Fulfilment | Test restart after provider acceptance. Recheck and retry courier requests pending over ten minutes with the same key. |
| R-04  A failed migration or storage loss threatens order history. | 1 / 3 | Operations | Rehearse restore. If checks fail, stop writes, restore or forward-fix, and verify purchases and inventory. |
| R-05  The organiser rejects a booking or ticket-cap assumption. | 2 / 2 | Product Owner | Review the rules each sprint. If a decision changes, update requirements, diagrams and tests before approval. |

### 8.2 Maintenance schedule

*Table 14. Recurring maintenance*

| Task and owner | Cadence | Completion evidence or escalation |
| --- | --- | --- |
| Health and incidents, operations | Probe each minute. | Three missed probes or over 1% server errors for five minutes start an incident. Escalate customer impact to the Product Owner. |
| Dependencies and patches, application owner | Weekly, with urgent patches as needed. | Record reviewed changes, staging checks and regression results. |
| Credentials and capacity, operations and architecture | Rotate every 90 days or after exposure. Review capacity monthly and before peak events. | Record sign-in and provider checks, capacity assumptions and test results. |
| Backups, operations | Back up daily. Rehearse restore quarterly and before the first pilot. | Log backup age ≤24 h, recovery ≤4 h and reconciled orders and inventory. |

## References

[1] Innopolis University. High-level requirements for Software Systems Architecture, Project 3 Online Tickets. 2026.[Official project brief](https://docs.google.com/document/d/1dPjN_LI-rvlcVMF48XGxjlYIhWf5UjDMu5JDAo6cgiA/edit?tab=t.0#heading=h.glk14e85xnwp)

[2] Gerald B. Imbugwa, Ahmed Nouralla and Yaroslav Kim. Building the Final Software Architecture Document. 26 November 2026. Course handout.[Course submission page](https://moodle.innopolis.university/mod/assign/view.php?id=152626)

[3] Innopolis University. Software Architecture laboratory materials. 2026. Requirements gathering, MoSCoW, UML modelling, system design and implementation planning.[Moodle course](https://moodle.innopolis.university/course/view.php?id=3704)

[4] Online Tickets project design records. ADR-001 Modular application with provider adapters and ADR-002 Transactional inventory and saved fulfilment requests. Their decisions appear in Section 6.

## Appendix A Original project brief

> An online ticket booking and sales system. Sale of tickets for concerts, cinema, theatre and exhibitions. The system allows users to view the programme of events and information about each one. For each event, the system provides a schedule specifying the date, time, venue and ticket prices. Consequently, tickets for the cinema, theatre and concerts may vary in price, depending on the seat in the auditorium. Additional services may be added to exhibition tickets for example, a business lunch or attendance at masterclasses/presentations.

> The system must track customers' ticket purchase history and their various statuses. For regular customers, it is possible to purchase up to three tickets at a time for a single event, paying in cash at the box office or by bank card. Loyal customers (those who have made a purchase more than three times) can book tickets for several events, similar to a season ticket for a concert hall.

> The ticket-purchasing process involves selecting an event, choosing a seat in the auditorium (if applicable), selecting a payment method, choosing a delivery option and confirming the purchase. Once confirmed, the system processes the ticket purchase transaction and, if delivery has been selected, sends a delivery request to the courier service.

> When booking a ticket, the customer is issued with a booking code, which guarantees they can purchase the tickets one day before the event.

## Appendix B Planned verification

Run deadline, price and state checks with a fake clock. Use a disposable PostgreSQL database and test doubles for integration checks. In staging, run browser journeys, access checks and workload tests. QA records the environment, fixtures, expected result and actual outcome for each run.

*Table 15. Planned acceptance tests*

| ID | What to try | Expected result |
| --- | --- | --- |
| T01 | Browse five sample events across all four categories. Filter by date/type, including an empty range. Open event details and two priced sessions. | Only matching events appear, with a clear empty state. Event detail shows the description. Each session shows its own time, venue and prices. Occupied seats are visibly unavailable. |
| T02 | Select a free numbered seat, compare electronic vs courier totals, try an ineligible address, and confirm a valid card purchase. | Correct zone price. Electronic delivery has no fee, courier adds 300 RUB, and out-of-area or missing addresses cannot confirm. Immediate hold lasts ten minutes. A verified payment within the hold issues one ticket. A second checkout for the same seat fails. |
| T03 | Create two bookings before cutoff, try an unknown code, and redeem valid codes in separate before/exactly-at/after-deadline fixtures. Pay another eligible booking by card. | Each accepted booking has a different code visible in confirmation and history. Unknown code gives no booking. Code usable through cutoff, invalid after it, new booking at cutoff rejected. Cash changes status once and a repeated confirmation returns the result. Hosted card payment can complete a separate eligible booking. |
| T04 | Decline a card payment and retry while the hold is open. In separate cases, cancel the order, let the hold expire and let a booking expire. Then send a verified late payment. | Decline issues no ticket. Retry can pay while eligible. Cancel or expiry releases stock. The immediate hold expires at ten minutes. A verified late charge creates a refund request and leaves the order unpaid. |
| T05 | Send 100 simultaneous confirmations for one free numbered seat, one remaining admission and one remaining extra in separate fixtures. | One order succeeds in each test. The other 99 are rejected for lack of stock and leave no order or reservation behind. |
| T06 | Attempt three and four tickets for the same event across two sessions. Try reserving two distinct events as shoppers with three and four prior paid orders. Order an exhibition add-on. | Three tickets qualify if available. a fourth ticket for that event is rejected across sessions. Three prior paid orders leave the multi-event request ineligible. Four paid orders allow a valid reservation for both events. The selected add-on appears with its correct price. |
| T07 | Send invalid signatures, signed results with mismatched amounts, replays, and late or competing charges. Race cash and card against one code. Simulate failed dispatch then retry. | Invalid signatures and amount mismatches leave the order and inventory unchanged. Ten replays yield one paid transition. A paid courier order creates exactly one dispatch request. Each late or losing provider charge uses one refund key based on its charge ID. Two distinct charges have distinct keys. For FR-21, verify history shows pending, accepted and retryable courier outcomes. |
| T08 | Try guest checkout, customer retrieval of a different order, and a cash action as a customer. Check one invalid and one valid customer sign-in. Then open own held, booked, paid and expired orders. | Guest can browse. Private routes enforce role and ownership. Own history shows sessions, total, status, applicable booking code and unique electronic ticket codes after payment. |
| T09 | Publish a session, change its zone price and add-on capacity, and inspect the programme and orders. Review scope on mobile. | Programme shows saved time and venue. New purchases use the new price and enforce the new extra capacity. The old price snapshot remains fixed. Website renders on mobile. native app and admission scanning stay out of the release. |
| T10 | Sell a same-day ticket for cash without a code. Try a sold seat, started session, incorrect amount, four tickets and a repeated request key. | An authorised cashier assigns a registered buyer, confirms available inventory for one future event and records valid cash once. The order and ticket codes appear paid in history. Invalid sales leave stock and history unchanged. |

### Quality checks

*Table 16. Planned quality checks*

| ID | Stimulus, environment and acceptance criteria | Trace |
| --- | --- | --- |
| V01 | Five-minute peak workload with 2,000 active users and 200 catalogue reads/s. Use 10 venues, 30 upcoming sessions and halls up to 500 seats and sample user rendering in browsers. Seat-map p95 ≤1 s. Record environment and DB lock waits. | NFR-01 |
| V02 | Run T05 and T07 with real transaction storage and provider doubles. Use serial and concurrent replays, including restart after external acceptance before local acknowledgment. Counts, durable outcomes and intent keys must satisfy NFR-02 and NFR-03. | NFR-02, NFR-03 |
| V03 | Probe the staging/pilot service each minute for a calendar month. Target ≥99.5%. Restore an isolated encrypted backup, verify valid purchase and inventory data, age ≤24 h and elapsed recovery ≤4 h. | NFR-04, NFR-05 |
| V04 | Inspect ingress configuration, provider requests, event data and logs. Exercise valid and invalid roles on protected routes. HTTPS is required, and no card number traverses or appears in the application. | NFR-06 |
| V05 | Open representative pages at 360, 768 and 1920 px, try a keyboard-only purchase, and time ten representative checkout attempts. Essential controls remain usable. Median checkout ≤3 min. | NFR-07, NFR-09 |
| V06 | Inspect the integration configuration and deployment design. Use provider doubles in staging, with no paid contract required for course scope. The first-release design uses one region. | NFR-08, NFR-10 |

QA reviews all Must requirements before any pilot release. The organiser confirms the operating assumptions, and operations completes the migration, restore and rollback drills. The design review walks through each critical scenario and checks that its expected outcome matches the diagrams.
