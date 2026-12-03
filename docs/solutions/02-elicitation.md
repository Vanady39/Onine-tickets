# Questions for the customer

[Requirements Gathering, slide 17](../SA_labs/Lab%20Week%202%20%28Requirements%20Gathering.%20Questions%20to%20the%20customer%29.pdf#page=17).

The following questions identify the choices that need confirmation if the design moves to implementation. The roles indicate suggested contacts.

| ID | Suggested contact | Type | Open question |
|---|---|---|---|
| Q01 | Goals · organiser | Open | What share of ticket sales should be online by the end of the first year? |
| Q02 | Goals · customer | Open | Recall your last purchase. Which step took the most time, and how long should it take? |
| Q03 | Goals · organiser | Open | If we can build only a few features for launch, which ones come first? |
| Q04 | Functions · customer | Open | Which session details and filters let you decide what to buy? |
| Q05 | Boundary · customer | Closed | Do order-creating actions require a registered account? |
| Q06 | Boundary · organiser | Closed | Should the three-ticket cap also apply to each event in a loyal customer’s order? |
| Q07 | Functions · organiser | Open | What counts towards loyalty, and what does loyalty unlock? |
| Q08 | Boundary · cashier | Closed | Can a code issued earlier still be redeemed exactly 24 hours before the earliest session in the order? |
| Q09 | Functions · cashier | Open | How should cash purchases work with and without a reservation code? |
| Q10 | Boundaries · payment provider representative | Open | How should customers enter card details, and how is the outcome verified? |
| Q11 | Functions · customer/organiser | Open | How long should a card hold remain active, and what happens on decline or a late charge? |
| Q12 | Functions · venue manager | Open | How are session prices and exhibition extras set? |
| Q13 | Functions · customer | Open | What should the order history show before and after payment? |
| Q14 | Functions · courier representative | Open | Where can you deliver, and what information do you need to accept a request? |
| Q15 | Quality · organiser | Open | What traffic and delays should the system handle at an on-sale peak? |
| Q16 | Quality · operations | Closed | Must only one of 100 concurrent requests succeed when one allocation remains? |
| Q17 | Quality · operations | Open | What downtime and recovery limits should the team design for? |
| Q18 | Quality · customer/support | Open | Which devices and customer support cases must the first release cover? |
| Q19 | Boundary · sponsor | Open | How many people are available, and what can the team spend on outside services? |
| Q20 | Quality · operations | Closed | Must a replayed provider event produce the same recorded result without duplicate charges or dispatch? |
| Q21 | Boundary · organiser | Open | What delivery choices and fee must the customer see before confirmation? |

Confirm the ticket limit and booking cutoff with the organiser (Q06, Q08), the two cash flows with a cashier (Q09), and callbacks, retries and refunds with the providers (Q10, Q11, Q14, Q20). If the launch priorities change, the Product Owner records the decision and updates the affected requirements. The [Terms of Reference](03-requirements.md) links open questions to the relevant requirements.
