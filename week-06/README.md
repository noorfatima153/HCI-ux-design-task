# Week 6: Participatory Design and User Involvement

**Campus Library Book Search & Reservation System**

[Card sorting results and design requirements: simulated example](./Card-Sorting-Simulation.pdf)

**Scope:** This worked example uses two fictional student profiles, not a session with classmates. The groups and preferences illustrate how to analyse a card sort. They are not observed user feedback.

## Open card sort

Each profile groups ten library actions under its own menu labels. The card key is on page 1 of the report.

| Profile | Sample groups | Difficult choice | Preferred improvement |
| --- | --- | --- | --- |
| P1: regular borrower | Find a book (B, E, J); My reservations (G, H, A, D); Profile (I, C, F) | Does reserving a copy belong with book details or existing requests? | Show edition and availability in the search results. |
| P2: occasional borrower | Search and reserve (B, E, J, G); My books (H, D); Pickup and alerts (A, C, F); Account (I) | Pickup details fit both an active request and its email reminder. | Link each notice directly to current pickup details. |

## Proposed design

- **Find a book:** Display the correct edition and allow a student to reserve an available copy from its details.
- **My Reservations:** Show the pickup desk and deadline for each title. Cancelling *Database Systems* must leave *Computer Networks* unchanged.
- **Profile and alerts:** Keep the sign-in ID read-only and verify the new alert email before switching. Link each pickup notice to the corresponding reservation.

The next step is to compare these proposed labels with two independent student sorts. A real session is still required unless the instructor approves a simulation.
