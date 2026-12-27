# Week 3: Campus Library Task Scenarios

**System:** Campus Library Book Search & Reservation System

[Read the report (PDF)](./Library-Task-Examples.pdf) or [edit the Word version](./Library-Task-Examples.docx).

These three scenarios follow a student through the same library portal. The steps describe expected behaviour for the proposed design, not findings from user testing.

## 1. Reserve the correct textbook edition

**Task type:** Core Routine Task

Ayesha needs the third edition of Database Systems for a lab tomorrow. Both the second and third editions appear in the catalogue. She wants to collect the right one after class.

**Initial state:** Ayesha is signed in. She has no reservation for this title. One copy of the third edition is available at the Main Library.

**User goal:** Reserve the third edition and find out when and where to collect it.

**Success criteria:** My Reservations shows exactly one active request for the third edition, with the pickup desk and collection deadline. The second edition is not reserved.

### Step-by-step user expectation matrix

| Step | Student action | User expectation | Expected system response |
| :---: | --- | --- | --- |
| 1 | Open the catalogue. | I can search by title without knowing the shelf number. | The search box accepts a title, author or keyword. |
| 2 | Search for “Database Systems.” | I can tell the two editions apart before choosing one. | Each result shows its edition and availability beside the title. |
| 3 | Open the third edition. | I can check the details against my reading list. | The record shows the third edition, one available copy at the Main Library and a Reserve button. |
| 4 | Select Reserve. | I can review my choice before placing the request. | The review screen names the book, edition and pickup desk. It offers Confirm and Back. |
| 5 | Select Confirm once. | I know whether the library accepted my request. | The portal shows “Reserved” with the Main Library desk and pickup deadline. |
| 6 | Open My Reservations. | I can find the request again without repeating the search. | The third edition appears once with the same status, desk and deadline. |

**Alternative outcome:** If all copies of the third edition are on loan, Ayesha can join the waiting list. The portal should show “On waiting list” without promising a pickup time.

## 2. Cancel one reservation and keep the other

**Task type:** Rare/Occasional Task

Ayesha’s lecturer shares a digital copy of Database Systems. She no longer needs the printed book, but she still needs Computer Networks for a different class.

**Initial state:** Ayesha is signed in. My Reservations lists two active requests. She has not collected either book, and both requests can still be cancelled.

**User goal:** Cancel only the third edition of Database Systems so another student can use it.

**Success criteria:** Database Systems disappears from the active list. Computer Networks remains active with its original pickup details, even after a refresh.

### Step-by-step user expectation matrix

| Step | Student action | User expectation | Expected system response |
| :---: | --- | --- | --- |
| 1 | Open My Reservations. | I can see which books I have requested. | The portal lists both titles with their editions, statuses and pickup details. |
| 2 | Open the third edition of Database Systems. | I can check which request I am about to change. | The details show the title, edition and a Cancel reservation button for this book. |
| 3 | Select Cancel reservation. | I have a chance to stop if I picked the wrong title. | A prompt names the book and edition and offers Keep reservation or Confirm cancellation. |
| 4 | Select Confirm cancellation. | I know which request the library cancelled. | The portal confirms cancellation of Database Systems and removes it from the active list. |
| 5 | Refresh My Reservations. | I can check that I still have the other book reserved. | Computer Networks is the only active request. Its pickup desk and deadline have not changed. |

**Alternative outcome:** If Ayesha notices the wrong title in the prompt, she can select Keep reservation. Both requests should remain active, with no change to their pickup details.

## 3. Change the email for library alerts

**Task type:** Administrative/Setup Task

Ayesha now checks her campus inbox every day. She wants pickup notices there instead of in her old inbox, without changing the account she uses to sign in.

**Initial state:** Ayesha is signed in and can access the new inbox. Her old notification address is still active. She has an existing reservation for Computer Networks.

**User goal:** Send future library notices to the new address without changing the sign-in account or the current reservation.

**Success criteria:** After Ayesha reopens her profile, the new email is marked Verified. Her campus ID and Computer Networks reservation are unchanged.

### Step-by-step user expectation matrix

| Step | Student action | User expectation | Expected system response |
| :---: | --- | --- | --- |
| 1 | Open Profile and select Notification settings. | I can see where my pickup notices currently go. | The page shows the current notification email separately from the campus sign-in ID. |
| 2 | Select Edit beside the email address. | I can change the notification address without changing my login. | The email field becomes editable. The sign-in ID stays read-only. |
| 3 | Enter the new address and select Save. | I can tell whether the change is complete. | The portal sends a link to the new address and marks it Pending. The old address stays active. |
| 4 | Open the new inbox and select Verify email in the message. | I know which address will receive future notices. | The portal confirms the new address and marks it Verified. It no longer uses the old address for alerts. |
| 5 | Reopen the profile and check My Reservations. | My new setting is saved and my book is still reserved. | The new email remains verified. The campus ID and the reservation for Computer Networks are unchanged. |

**Alternative outcome:** If the link does not arrive, Ayesha can correct the address or select Resend verification. The old address stays active until she verifies the new one.
