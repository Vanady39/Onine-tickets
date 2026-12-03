# Use Case Diagram

[Use Case Diagram, slide 20](../SA_labs/Lab%20Week%204%20%28Use%20Case%20Diagram%29-26.pdf#page=20) and [T8 – UML, Activity 2](../SA_labs/T8%20-%20UML.pptx.pdf#page=21).

![UML use case diagram for Online Tickets](../diagrams/use-case.svg)

[PlantUML source](../diagrams/use-case.puml).

The diagram shows seven actors and 18 use cases across Programme, Checkout and Booking, and Payment and Fulfilment. A plain line links an actor to a use case. «Include» marks a required step, «extend» marks a conditional one, and a hollow triangle points to the more general case. Card and box-office cash are both ways to pay for an order. Courier dispatch applies after payment if the customer chose it.

## Use cases and exceptions

| Use case and actor | Normal flow | If something changes or fails | Requirement |
|---|---|---|---|
| UC01 Browse programme · Guest/Customer | Open programme and see event descriptions and upcoming sessions. | Show the empty state when no sessions are upcoming. | FR-01 |
| UC02 Filter programme · Programme visitor | Choose an event type or date. The programme shows matching events. | Clear the filter or show zero results. | FR-03 |
| UC03 View session · Guest/Customer | Open a session and see time, venue, price and inventory. | An unavailable session remains visible with purchase disabled. | FR-02, FR-04, FR-05 |
| UC04 Sign in · Guest | Submit valid credentials and continue as a customer. | Reject invalid input without creating an order. | FR-07 |
| UC05 Prepare checkout · Customer | Select seats/admissions, payment/delivery methods and see the full summary. Confirm the request. | If the price or availability changes, show the new summary and ask the customer to confirm again. | FR-04, FR-05, FR-08, FR-10, FR-13 |
| UC06 Select exhibition extras · Customer | Choose eligible extras while preparing checkout. | Exhausted quantity is rejected and totals are recalculated after a changed selection. | FR-06 |
| UC07 Reserve and get code · Customer | Confirm checkout before `cutoff`. The system allocates tickets and supplies a code. | New bookings close at the cutoff. Existing codes are redeemable up to and including that time. | FR-08, FR-09, FR-18 |
| UC08 Reserve multiple events · Loyal customer | Confirm a reservation covering ≥2 distinct events. | Reject shoppers with ≤3 paid orders and orders exceeding the per-event cap. | FR-08, FR-16 |
| UC09 View history · Customer | Open owned orders and see status, booking code where relevant, total, paid ticket details and available courier status. | Deny access to other customers' orders. | FR-15, FR-21 |
| UC10 Cancel unpaid order · Customer | Cancel an owned Held or Booked order. Release its inventory. | Reject cancellation of a paid order. | FR-17 |
| UC11 Pay for order · Customer/Cashier | Use one eligible payment route. Completed sale makes tickets paid. | Unverified or ineligible payments cannot issue tickets. | FR-11, FR-12, FR-23 |
| UC12 Pay by card · Customer/Provider | Open hosted payment for an eligible hold from UC16 or an existing booking from UC07/UC08. Verify the result and commit the order. | A decline retains valid inventory. Refund a charge that arrives after cancellation, expiry or another successful payment. | FR-11, FR-18, FR-19 |
| UC13 Redeem booking for cash · Cashier | Find eligible code, check amount, record cash once. | Only one payment completes the order. A repeated cash confirmation shows the result already recorded. | FR-12, NFR-03 |
| UC14 Find code · Cashier | Enter code; receive status, total and deadline. | Unknown code returns no booking. An expired code cannot be redeemed. | FR-09, FR-12 |
| UC15 Request courier dispatch · Courier service | After payment, send the address and order reference to the courier with the order’s dispatch key. | Retry temporary failure with the same key. Electronic delivery creates no dispatch intent. | FR-13, FR-14 |
| UC16 Buy tickets now · Customer | Prepare and confirm checkout, allocate tickets for ten minutes, then pay by card. | An inventory conflict returns the customer to selection, with no payment started. | FR-04, FR-10, FR-11, FR-18 |
| UC17 Maintain sessions and prices · Event manager | Set schedule, zone/admission price and add-on capacity for future sales. | Reject an update that would violate existing allocations. Prior order totals remain fixed. | FR-20 |
| UC18 Sell walk-up tickets for cash · Cashier | Identify the registered customer, select free inventory for one future event, show the total and confirm received cash. Allocate and issue paid tickets in the same transaction. | Stop the sale if the seat is taken, the session has started, the amount is wrong or the ticket limit is exceeded. A repeated request returns the result already recorded. | FR-08, FR-23, NFR-02 |
