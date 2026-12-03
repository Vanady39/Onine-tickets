# Terms of Reference

Online Tickets, Project 3. Draft for course review. [List of Requirements, slide 39](../SA_labs/Lab%20Week%204%20%28List%20of%20Requirements%29.pdf#page=39).

**B** marks the [official brief](../PROJECT_BRIEF.md). **Q01–Q21** refer to [open questions](02-elicitation.md) linked to proposed requirements.

## Purpose, users and scope

Online Tickets lets guests discover upcoming events and registered customers reserve and purchase tickets. Cashiers sell walk-up tickets and redeem reservation codes, event managers maintain schedules and prices, and external providers handle card payment and courier dispatch. The system keeps ticket availability and order history and restricts access to private purchases. Venue admission control, the provider's internal processes and native mobile apps are outside the first release.

### Business objectives and measurement

| ID | Objective | Proposed success measure | Source |
|---|---|---|---|
| BG-01 | Move sales online | ≥40% online ticket sales by count in the first year. Measure by sale channel across pilot venues. | Q01 |
| BG-02 | Reduce checkout time | Median ≤3 min from event page to order confirmation in a representative usability study. | Q02 |
| BG-03 | Keep inventory consistent | Never assign the same seat to two active orders or sell more admissions or extras than are available. | Q16 |
| BG-04 | Retain frequent customers | A fourth completed order unlocks a multi-event reservation. | B, Q07 |

### Business rules and assumptions

| ID | Rule or assumption | Status and source |
|---|---|---|
| BR-01 | A regular customer can buy up to three tickets for one event per order. Use the same cap for reservations and for each event chosen by a loyal customer. | The regular purchase cap is from B. Applying it to reservations and loyal customers is a design decision (Q06). |
| BR-02 | Loyalty begins after more than three completed paid orders. A qualifying multi-event reservation contains at least two distinct events. | Threshold from B. The design uses completed orders and distinct events. See Q07. |
| BR-03 | `cutoff = earliest selected session start − 24 h`. Create bookings before the cutoff and redeem existing bookings up to and including it. Bookings expire immediately after the cutoff. Use server time when recording payment. | One-day guarantee from B. Inclusive redemption and earliest-session calculation are design assumptions (Q08). |
| BR-04 | An immediate card purchase holds tickets for 10 minutes. The hold is valid while `now < holdEnd`. A card attempt for a booking uses the booking cutoff. | Draft (Q11). |
| BR-05 | A cashier records cash against a booking code or creates a walk-up sale against available stock for one event before its selected session starts. Identify the registered customer for history. Courier dispatch follows a committed paid order and uses the delivery choice recorded at confirmation. | Cash and courier from B. The two cash flows, customer lookup, delivery fee and one-city scope are proposed (Q05, Q09, Q14, Q21). |
| BR-06 | Refund a verified charge that arrives after expiry or cancellation, or a separate charge for an already paid order. Identify the refund by the provider’s charge ID. | Draft for provider review (Q10, Q11, Q20). |

## Functional requirements

**MoSCoW priorities.** The first release needs every Must item. Should items have a workable fallback. Could items fit if there is time, and Won’t items are outside this release. The organiser, acting as Product Owner, uses Q03 to set priorities. Courier dispatch and exhibition extras are Must items in the project brief.

| ID | Requirement | Priority and reason | Brief or open questions | Acceptance check |
|---|---|---|---|---|
| FR-01 | The system shall display upcoming events and information for each supported event type. | Must · customer entry point | B, Q04 | Opening a listed concert, film, theatre show or exhibition shows its description. |
| FR-02 | The system shall display date, time, venue and applicable ticket prices for each session. | Must · programme detail | B, Q04 | A customer can distinguish two sessions with different times or prices. |
| FR-03 | The system shall filter upcoming events by type and date. | Should · browsing works without filters | Q04 | A dated filter returns only matching sessions and a clear empty state. |
| FR-04 | The system shall allow selection of available numbered seats and display the effective session price for each seat's zone. | Must · seated checkout | B, Q04 | A free seat can be picked at its zone price; a held or sold seat is unavailable. |
| FR-05 | The system shall allow selection of exhibition admission quantity. | Must · exhibition checkout | B, Q12 | The requested quantity cannot exceed remaining admissions. |
| FR-06 | The system shall allow selection of available priced exhibition extras. | Must · explicitly in brief | B, Q12 | A selected lunch or masterclass changes the total. An exhausted extra is rejected. |
| FR-07 | The system shall authenticate customers for self-service orders and access to private history. A signed-in cashier identifies the registered customer for a walk-up cash sale. | Must · private orders | B, Q05, Q18 | A signed-in customer can create their own order. Guests can browse. A walk-up sale requires a signed-in cashier and a registered buyer. |
| FR-08 | The system shall enforce BR-01 at order confirmation. | Must · ticket cap | B, Q06 | Three tickets for one event succeed if available. Four are rejected, even across sessions of that event. |
| FR-09 | The system shall issue a unique booking code for an accepted reservation and show it to its customer. | Must · booking guarantee | B, Q08, Q09 | Each accepted booking returns its code in confirmation and history. Two distinct bookings have different codes. See FR-18 for validity and release. |
| FR-10 | The system shall show payment method and delivery choices, with a price breakdown, before customer confirmation. | Must · informed order | B, Q21 | Selected sessions, seats, extras, fees and the total appear before confirmation. |
| FR-11 | The system shall accept payment by card through a hosted payment provider. | Must · online sale | B, Q10, Q11 | A timely, verified success marks one order paid. A decline leaves a valid order unpaid and allows a new attempt before the applicable deadline. |
| FR-12 | The system shall let a cashier look up an eligible booking by code and record cash against it. | Must · box-office sale | B, Q09 | The cashier sees the amount due. Recording cash pays the order once. The system rejects unknown or expired codes. |
| FR-13 | The system shall let a customer choose an electronic ticket or courier delivery. | Must · required choice | B, Q14, Q21 | A courier order adds 300 RUB and requires an eligible address. Electronic tickets have no courier fee. |
| FR-14 | The system shall request courier dispatch for a paid order that selects courier delivery. | Must · explicitly in brief | B, Q14, Q20 | Only paid courier orders create a dispatch request. Retries reuse its key, and a successful response saves the courier reference. |
| FR-15 | The system shall show the customer their purchases and reservations with current status. | Must · history | B, Q13, Q18 | A customer can see sessions, total, status, applicable booking code and electronic proof of purchase (one unique ticket code per paid admission). Another customer cannot open the order. |
| FR-16 | The system shall permit a multi-event reservation only for a loyal customer. | Must · required loyalty benefit | B, Q07 | A customer with four paid orders can add two distinct events. Three paid orders are insufficient. |
| FR-17 | The system shall allow a customer to cancel their own unpaid order. | Should · expiry provides fallback | Q13 | Held or booked inventory is released after cancellation. A paid order cannot be cancelled via this operation. |
| FR-18 | The system shall release unpaid allocations when their applicable validity window ends. | Must · availability and booking guarantee | B, Q08, Q11 | A new booking is refused at T−24 h. An existing booking releases its tickets just after T−24 h. A card hold releases its tickets at ten minutes. Availability checks enforce both deadlines even before the cleanup job runs. |
| FR-19 | The system shall request a compensating refund for a verified charge that cannot be applied under BR-06. | Must · financial consistency | Q10, Q11, Q20 | A late charge or a separate charge for an already paid order creates one refund request by charge ID. The order keeps its previous status. |
| FR-20 | The system shall allow an event manager to maintain session schedules, zone prices and exhibition extra inventory. | Should · initial catalogue can be loaded administratively | Q12 | New sessions show the saved schedule and venue. New orders use the updated zone price and respect the updated extra capacity. Confirmed orders retain their price breakdown. |
| FR-21 | The system shall display courier request status. | Could · support enhancement | Q14, Q18 | A customer can distinguish pending dispatch, accepted dispatch and a retryable failure. |
| FR-22 | The first release shall exclude native mobile applications and admission scanning. | Won't · website and purchase scope | Q18, Q19 | Release review finds responsive web only. Entry control is a venue responsibility. |
| FR-23 | The system shall let a cashier sell available tickets for cash without a prior booking. | Must · walk-up cash purchase | B, Q09 | A cashier assigns a registered buyer, selects available tickets for one future event and confirms the total. Within 24 h of the session, a direct sale can still allocate stock and issue paid ticket codes. Reject a sold seat, started session, wrong amount or cap violation. |

## Non-functional requirements

| ID | Attribute and measurable requirement | Priority and reason | Questions and planned verification |
|---|---|---|---|
| NFR-01 | Performance. At 2,000 active users and 200 catalogue reads/s, seat map rendering is ≤1 s p95. | Should · scale target with no pilot data | Q15. Five-minute workload on representative staging data and concurrent browser samples. |
| NFR-02 | Correctness. Run separate tests for the last numbered seat, general admission and extra. Exactly one of 100 simultaneous requests succeeds each time. | Must · prevents overselling | Q16. Compare committed counts and responses after each race. |
| NFR-03 | Reliability. Ten replays of a single accepted event produce one paid transition and at most one logical dispatch or refund for its purpose. | Must · protects money and delivery | Q20, Q11, Q14. Replay both in series and concurrently. Check stable intent keys and provider fixture records. |
| NFR-04 | Availability. Monthly customer-facing availability shall be ≥99.5%. | Should · pilot target awaiting agreement | Q17. Measure successful external probes over one month. |
| NFR-05 | Recovery. Verify RPO ≤24 h and RTO ≤4 h with a representative backup and isolated service restore. | Should · operating target | Q17. Time restore and check recovered order/inventory integrity. |
| NFR-06 | Confidentiality and access. Require HTTPS for public traffic, accept no card numbers, and deny private order access to all unauthorised role/owner combinations. | Must · protects personal/payment information | Q05, Q10, Q18. Inspect the data flow and logs; run the full role/ownership matrix. |
| NFR-07 | Usability. Core checkout and history controls remain usable at viewport widths 360–1920 px, with a median checkout time ≤3 min. | Should · responsive pilot target | Q02, Q18. Exercise boundary and intermediate widths; time 10 representative tasks. |
| NFR-08 | Cost and integration. The proposed validation uses payment and courier test doubles. | Must · course resource limit | Q19. Review provider interfaces and planned fixtures. |
| NFR-09 | Accessibility. Test a keyboard-only purchase and provide readable status feedback. | Could · added usability objective | Q18. Walk through browse, select, confirm and check status. |
| NFR-10 | Capacity. The first release excludes multi-region active-active operation. | Won't · one-city pilot boundary | Q14, Q15, Q19. Review deployment and scope. |

## Architectural constraints

| ID | Constraint | Basis and status |
|---|---|---|
| AC-01 | Browser-based service for customers and staff; signed-in role/ownership checks for private actions. | Q05/Q18, working design. |
| AC-02 | Use hosted payment and signed results. Payment data crossing the boundary is limited to identifiers, amounts and status. | B requires card payment. The hosted payment flow is proposed. See Q10. |
| AC-03 | External courier partner is reached through a documented dispatch interface and accepts a stable dispatch key. | B/Q14. Partner and exact contract pending. |
| AC-04 | Allocation and order transitions require transactional consistency across workers. Use the database as the common consistency boundary. | Q16/Q20; decision in [ADR-002](../architecture/adr/002-inventory-transactions.md). |
| AC-05 | The course calls for groups of 3–4 students. Staffing, provider costs and venues for a future launch need confirmation. | Introduction slide 6 and Q19. |
| AC-06 | Pilot covers one city. The design uses one programme time zone for display; timestamps are stored as instants and the launch time zone needs confirmation. | Q08/Q14; proposed time convention. |

## Traceability and first-release acceptance

| Open question | Requirements or decisions |
|---|---|
| Q01 | BG-01 |
| Q02 | BG-02, NFR-07 |
| Q03 | release priorities |
| Q04 | FR-01–FR-04 |
| Q05 | FR-07, FR-23, NFR-06 |
| Q06 | BR-01, FR-08 |
| Q07 | BR-02, BG-04, FR-16 |
| Q08 | BR-03, FR-09, FR-18 |
| Q09 | FR-09, FR-12, FR-23 |
| Q10 | FR-11, FR-19, NFR-06 |
| Q11 | BR-04, BR-06, FR-11, FR-18, FR-19 |
| Q12 | FR-05, FR-06, FR-20 |
| Q13 | FR-15, FR-17 |
| Q14 | FR-13, FR-14, FR-21, AC-03, AC-06 |
| Q15 | NFR-01 |
| Q16 | BG-03, NFR-02, AC-04 |
| Q17 | NFR-04, NFR-05 |
| Q18 | FR-15, FR-21, NFR-06, NFR-07, NFR-09 |
| Q19 | AC-05, NFR-08 |
| Q20 | FR-14, FR-19, NFR-03 |
| Q21 | FR-10, FR-13 |

Before the pilot, the organiser confirms the assumptions and QA records the result of every Must check. Use the [test plan](09-implementation-testing.md) for the scenarios. When a requirement changes, update the diagrams and checks that use its ID.
