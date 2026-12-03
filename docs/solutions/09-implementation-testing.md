# Implementation and test plan

[Implementation & Testing, slide 11](../SA_labs/Lab%20Week%2010%28Implementation%2CTesting%29-2.pdf#page=11).

Build the ticketing flow in stages. The tests below are the checks to run once each part is ready.

## Implementation plan

| Step and owner | Components and proposed tools | What to deliver and check |
|---|---|---|
| 1 · Architecture and persistence · Architecture owner | PostgreSQL, migrations; catalogue, session, price, order, ticket and intent schema | Use the [ToR](03-requirements.md), [class diagram](class-model.md) and ADR-002. Review the test data and how to apply or recover from a migration. Before moving on, check that one transaction saves the order and its tickets together. |
| 2 · Order and role rules · Application owner | Proposed Go service, REST/JSON; auth, catalogue, allocation, booking, cash and history | Build customer ownership checks and cashier role checks. Use an injectable clock for hold and booking cutoffs. Pass unit and transactional tests for T03, T04, T05, T08 and T10. |
| 3 · Payment and fulfilment · Integration owner | Hosted-payment and courier interfaces, signed webhooks, worker and test doubles | Keep a record of each attempt, provider event, refund and courier request. Test callbacks and retries using test doubles. Confirm the provider contracts before connecting them. |
| 4 · Customer and staff web views · Web owner | Proposed React/TypeScript, component tests and a browser runner | Build programme, seat/admission selection, price summary, delivery, checkout, history and cashier view. Check the layout at different screen widths and try the main flows as a guest, customer and staff member. |
| 5 · Staging and release · Operations owner | Proposed Docker, scripted CI, TLS ingress; database backup and restore | Package matching client, application and worker revisions. Deploy to staging with sample events, run the tests and rehearse rollback before the pilot. |

### Deployment steps

1. Provision private PostgreSQL and an isolated test environment with provider doubles, synthetic schedules and separate secrets. Confirm connectivity and database recovery permissions.
2. Tag the website, service and worker from the same build. Back up the database, check compatibility and apply the migrations. Start the modular application and fulfilment worker. Route traffic through TLS ingress.
3. Check health, open a seeded event and run a card purchase and a cash booking without real funds. Confirm that a paid courier order creates one dispatch request. QA records where and when the checks ran, which data they used and what happened.
4. If smoke tests or migration checks fail, pause release. Return to the previous compatible build. If a restore is needed, pause writes, record the recovery point and restore the tested backup. Re-enable requests after verifying catalogue, paid orders and allocation consistency.
5. After pilot approval, configure the real partner endpoints and credentials through the deployment secret store. Leave staging on test doubles and run agreed contract checks before any live traffic.

## Test plan

| Test type | Tool and environment | Purpose |
|---|---|---|
| Structural / unit | Go test and a fake clock in local CI | Check prices, ticket limits, loyalty and state changes. Test each deadline just before, at and just after it. |
| API and integration | HTTP harness and a disposable PostgreSQL database; payment and courier test doubles | Exercise transaction commits, isolation, callbacks and retry. Capture database and provider-side outcomes. |
| Black-box / system / acceptance | Browser runner such as Playwright in synthetic staging | Run normal and alternative customer/staff workflows, responsive layout and ownership checks. |
| Load and recovery | k6 or an equivalent load generator, metrics and timed PostgreSQL restore in staging | Measure seat-map latency, hot-session contention, monthly probe success and RPO/RTO. |
| Non-execution review | Pull-request and architecture walkthrough | Trace FRs/NFRs to tests. Inspect role checks, card data boundaries and migration compatibility. |

### Functional test cases

| ID | What to try | Expected result | Trace |
|---|---|---|---|
| T01 | Browse five sample events across all four categories. Filter by date/type, including an empty range. Open event details and two priced sessions. | Only matching events appear, with a clear empty state. Event detail shows the description. Each session shows its own time, venue and prices. Occupied seats are visibly unavailable. | FR-01–FR-04 |
| T02 | Select a free numbered seat, compare electronic vs courier totals, try an ineligible address, and confirm a valid card purchase. | Correct zone price. Electronic delivery has no fee, courier adds 300 RUB, and out-of-area or missing addresses cannot confirm. Immediate hold lasts ten minutes. A verified payment within the hold issues one ticket. A second checkout for the same seat fails. | FR-04, FR-07, FR-10–FR-11, FR-13 |
| T03 | Create two bookings before cutoff, try an unknown code, and redeem valid codes in separate before/exactly-at/after-deadline fixtures. Pay another eligible booking by card. | Each accepted booking has a different code visible in confirmation and history. Unknown code gives no booking. Code usable through cutoff, invalid after it, new booking at cutoff rejected. Cash changes status once and a repeated confirmation returns the result. Hosted card payment can complete a separate eligible booking. | FR-09, FR-11–FR-12, FR-18 |
| T04 | Decline a card payment and retry while the hold is open. In separate cases, cancel the order, let the hold expire and let a booking expire. Then send a verified late payment. | Decline issues no ticket. Retry can pay while eligible. Cancel or expiry releases stock. The immediate hold expires at ten minutes. A verified late charge creates a refund request and leaves the order unpaid. | FR-11, FR-17–FR-19 |
| T05 | Send 100 simultaneous confirmations for one free numbered seat, one remaining admission and one remaining extra in separate fixtures. | One order succeeds in each test. The other 99 are rejected for lack of stock and leave no order or reservation behind. | FR-04–FR-06, NFR-02 |
| T06 | Attempt three and four tickets for the same event across two sessions. Try reserving two distinct events as shoppers with three and four prior paid orders. Order an exhibition add-on. | Three tickets qualify if available; a fourth ticket for that event is rejected across sessions. Three prior paid orders leave the multi-event request ineligible. Four paid orders allow a valid reservation for both events. The selected add-on appears with its correct price. | FR-05–FR-06, FR-08, FR-16 |
| T07 | Send invalid signatures, signed results with mismatched amounts, replays, and late or competing charges. Race cash and card against one code. Simulate failed dispatch then retry. | Invalid signatures and amount mismatches leave the order and inventory unchanged. Ten replays yield one paid transition. A paid courier order creates exactly one dispatch request. Each late or losing provider charge uses one refund key based on its charge ID. Two distinct charges have distinct keys. For FR-21, verify history shows pending, accepted and retryable courier outcomes. | FR-11–FR-14, FR-19, FR-21, NFR-03, NFR-06 |
| T08 | Try guest checkout, customer retrieval of a different order, and a cash action as a customer. Check one invalid and one valid customer sign-in. Then open own held, booked, paid and expired orders. | Guest can browse. Private routes enforce role and ownership. Own history shows sessions, total, status, applicable booking code and unique electronic ticket codes after payment. | FR-07, FR-12, FR-15, NFR-06 |
| T09 | Publish a session, change its zone price and add-on capacity, and inspect the programme and orders. Review scope on mobile. | Programme shows saved time and venue. New purchases use the new price and enforce the new extra capacity. The old price snapshot remains fixed. Website renders on mobile; native app and admission scanning stay out of the release. | FR-20, FR-22 |
| T10 | Sell a same-day ticket for cash without a code. Try a sold seat, started session, incorrect amount, four tickets and a repeated request key. | An authorised cashier assigns a registered buyer, confirms available inventory for one future event and records valid cash once. The order and ticket codes appear paid in history. Invalid sales leave stock and history unchanged. | FR-07, FR-08, FR-15, FR-23, NFR-02 |

### Quality checks and acceptance gate

| ID | Fixture and criterion | Trace |
|---|---|---|
| V01 | Five-minute peak workload with 2,000 active users and 200 catalogue reads/s. Use 10 venues, 30 upcoming sessions and halls up to 500 seats and sample user rendering in browsers. Seat-map p95 ≤1 s. Record environment and DB lock waits. | NFR-01 |
| V02 | Run T05 and T07 with real transaction storage and provider doubles. Use serial and concurrent replays, including restart after external acceptance before local acknowledgment. Counts, durable outcomes and intent keys must satisfy NFR-02 and NFR-03. | NFR-02, NFR-03 |
| V03 | Probe the staging/pilot service each minute for a calendar month. Target ≥99.5%. Restore an isolated encrypted backup, verify valid purchase and inventory data, age ≤24 h and elapsed recovery ≤4 h. | NFR-04, NFR-05 |
| V04 | Inspect ingress configuration, provider requests, event data and logs. Exercise valid and invalid roles on protected routes. HTTPS is required, and no card number traverses or appears in the application. | NFR-06 |
| V05 | Open representative pages at 360, 768 and 1920 px, try a keyboard-only purchase, and time ten representative checkout attempts. Essential controls remain usable. Median checkout ≤3 min. | NFR-07, NFR-09 |
| V06 | Inspect the integration configuration and deployment design. Use provider doubles in staging, with no paid contract required for course scope. The first-release design uses one region. | NFR-08, NFR-10 |

Before a future release, QA records evidence for each **Must** requirement and reports any failed or deferred checks. The Product Owner confirms scope and providers; operations completes migration, backup and rollback rehearsals. At the design review, walk through the diagrams and check that the expected test results match them.
