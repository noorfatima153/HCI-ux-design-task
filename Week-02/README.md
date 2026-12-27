# Week 2: Task-Centered Process & Task Analysis

**System:** Campus Library Book Search & Reservation System

[View the full report (PDF)](./Library-HTA-Report.pdf) · [Open the HTA diagram (PNG)](./HTA-Diagram.png)

## Student scenario

A student needs the third edition of a textbook. The library has the second edition on the shelf, but all copies of the third edition are on loan. The student needs to identify the correct edition, check whether it can be reserved and verify the outcome of the request.

## Hierarchical Task Analysis (HTA)

![Goal 0: Find and reserve the required book. The four tasks are accessing the portal, searching, checking the book and reserving a copy.](./HTA-Diagram.png)

**Plan 0:** Complete tasks 1–4 in order. If a result does not match the reading list, return to the results before reserving anything.

| Task | Student actions | Decision rule |
| --- | --- | --- |
| 1. Access the portal | **1.1** Open the library website. **1.2** Sign in. **1.3** Open the catalogue. | Skip 1.2 if already signed in. |
| 2. Search for a book | **2.1** Enter a title, author or keyword. **2.2** Run the search. **2.3** Review the results. | If nothing matches, shorten the query and search again. If too many titles appear, filter by author or edition. |
| 3. Check the book | **3.1** Open a record. **3.2** Verify the author and edition. **3.3** Check availability and loan rules. | If the edition is wrong, return to 2.3. If the book is for reference only, choose another suitable title or stop. |
| 4. Reserve a copy | **4.1** Select Reserve. **4.2** Review and confirm the request. **4.3** Check the status and pickup details. | If all copies are on loan, select Join Waiting List instead. Check My Reservations before resubmitting an unconfirmed request. |

## Assumptions and prerequisite skills

- **Student:** Has an active campus library account, permission to reserve books, internet access and a phone or computer. The student knows part of the title or the author’s name.
- **Skills:** Can sign in, enter search terms, apply filters, compare editions and interpret a confirmation or error message.
- **Portal:** This exercise assumes available copies can be reserved, books on loan have a waiting list and reference-only books cannot be reserved.

## Expected outcome

In this example, the student should see the **third edition** on the waiting list under **My Reservations**. This confirms a place in the queue, not a copy ready for pickup. Showing each edition beside its availability in the results helps the student avoid reserving the wrong book.
