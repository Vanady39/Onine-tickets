# Choosing a Model and Methodology

[Choosing a model and methodology, slide 22](../SA_labs/Lab%20Week%205%20%28Choosing%20a%20model%20and%20methodology%29.pdf#page=22).

## Lifecycle choice

We chose an **incremental lifecycle**. Start with the programme and prices, then work through booking and cash sales to settle how we reserve a seat. Card payments and delivery can build on those order rules. Each stage gives the team something concrete to review.

| Increment | Planned scope | What to check before moving on |
|---|---|---|
| I1 · Discover | Browse events and sessions, pricing, authentication, and inventory views. FR-01–FR-04, FR-07, FR-20. | Reviewed scope and role matrix. Confirm that session, seat and price examples are unambiguous. |
| I2 · Allocate and book | Admissions/extras, caps, checkout options, codes, both cash flows, loyalty, cancellation and allocation expiry. FR-05–FR-06, FR-08–FR-10, FR-12–FR-13, FR-16–FR-18, FR-23. | Walk through the last-seat race and boundary examples at and after cutoffs. Review inventory consistency with QA. |
| I3 · Pay and fulfil | Hosted card results, compensating refunds, history and courier dispatch. FR-11, FR-14–FR-15, FR-19, FR-21. | Review signed-result and replay scenarios, ticket visibility, cash-versus-card races and stable dispatch keys. Close all Must design gaps. |

Waterfall would make hand-offs clear, but we still need to settle the booking cutoff and how providers report payment. A prototype would help us test the seat map. We also need to review what happens when the last seat is sold or a payment is late, which fits the incremental plan.

## Methodology choice

The development plan proposes **Scrum** with two-week sprints. The Product Owner keeps the [prioritised backlog](03-requirements.md). The Scrum Master runs planning and reviews, and the developers update the design and test cases. A student can cover more than one role. The plan includes a review at the end of each proposed sprint.

| Aspect | Why the choice fits |
|---|---|
| Product and project type | Online ticketing has recognisable customer and staff journeys and provider feedback. Sprint reviews can show checkout, code redemption and exception flows as separate slices. |
| Project scale | One city and two partner integrations fit in one backlog. Short reviews give us time to fix issues with booking or card payments before we add delivery. |
| Team size | A team of three or four can share a task board and have someone else review each diagram and planned test. |
| Competence | Confirm the actual skills at planning. Pair one teammate familiar with UML or transactional storage with another who can test the scenario against the brief; rotate reviews. |
| Business factors | Student time and a zero-budget test scope favour short reviews and few hand-offs. Booking policy and real integration terms still require decision records. |
| Documents and diagrams | Each sprint updates requirements, relevant UML and ADRs together. Update the test case when a decision changes what the customer sees. |
| Technology | Hosted payments and concurrency have testable failure modes. Agree interface contracts and use test doubles before a provider is available. |

Use XP’s pairing and testing practices within Scrum’s review schedule. RUP’s formal hand-offs would add work for a small team. Plan at the start of the sprint, keep progress updates short, and end with a review and retrospective. Add feedback to the backlog with the affected requirement IDs.

A document is ready when it names the assignment and any assumptions, agrees with the linked requirements and diagrams, covers the main and failure cases, and passes peer review. A future build also needs to pass the planned acceptance tests.
