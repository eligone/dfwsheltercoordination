# Test Cases and Results — DFW Shelter Capacity Coordination Network

Group 2 · CS/CE/SE 3354 · Fall 2026

This file lists every functional and non-functional test case written for the project. Each case gives its inputs, the expected result, the actual result and its status (Pass, Fail or Not Run), so graders can rerun it and check the result themselves. The same cases appear in Section 7 of the SE Document.

## Summary

| Suite | Cases | Pass | Fail | Not Run |
| --- | --- | --- | --- | --- |
| Functional (TC-…) | 70 | 70 | 0 | 0 |
| Non-functional (NTC-…) | 15 | 14 | 0 | 1 |

Automated suites on `main` (commit `488ca4a`, 27 November 2026): **155/155 Vitest tests passed** in 17 files, **16/16 Playwright tests passed** in Chromium, and the UI check and production build passed.

## Where the test scripts are

| Kind | Tool | Location in this repository |
| --- | --- | --- |
| Service / business-rule tests | Vitest + jsdom | [`frontend/src/services/`](frontend/src/services/) (test files next to each service) |
| Screen / component tests | Vitest + React Testing Library | [`frontend/src/features/`](frontend/src/features/) (one folder per team member, tests next to their screens) |
| Browser / end-to-end and timing tests | Playwright (Chromium) | [`frontend/e2e/`](frontend/e2e/) |
| Seeded test data | — | [`frontend/src/mock/`](frontend/src/mock/) |
| CI workflows (ui-check, unit-tests, e2e) | GitHub Actions | [`.github/workflows/`](.github/workflows/) |

Test code traces its assertions to the TC/NTC IDs below, so you can search the repository for an ID (for example `TC-5-03`) to find the script that checks it.

## How to run the tests

From the `frontend` folder (see the README for installing Node.js and the dependencies):

```powershell
cd dfwsheltercoordination\frontend
npm.cmd install

# Unit, service and component tests (Vitest)
npm.cmd test

# Coverage report
npm.cmd test -- --coverage

# Browser tests (Playwright, Chromium). First run only: download the browser
npx.cmd playwright install chromium
npx.cmd playwright test

# Production build check
npm.cmd run build
```

Manual cases can be repeated in the running app (`npm.cmd run dev`, then open `http://localhost:5173/app.html`) with the demo accounts in the README.

## How to read the tables

- **Scenario type:** S = success, A = alternative, I = invalid input, E = exceptional.
- **P0:** the test plan's standard starting state: seeded demo data, simulated sign-in, and a fixed clock (2026-11-04 10:00 UTC) where time matters.
- **†:** the exact message text specified in the test plan.
- **Level:** how the case was verified. *Service* means the business rule passed in a Vitest test; *component* means a React Testing Library test; *browser* or *Chromium* means Playwright in a real browser. A service-level pass does not by itself prove the browser behavior.
- All tests use seeded in-memory data and simulated external services (maps, email/SMS, sign-in). Timing results use simulated delays, not a production backend.

## Functional test cases


### UC-1 Update Shelter Capacity — Hoang Pham (6 cases)

| ID | Scenario | Preconditions | Input | Steps | Expected result | Actual result | Status | Level |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-1-01 | S: update available kennels by typing | P0. Richardson has 2 available (58/60). | New available kennels = 5. | 1. Dashboard → "Update Capacity". 2. Type 5. 3. Click "Save changes". 4. Confirm in the pop-up. | A confirmation pop-up shows before anything is saved. After confirming: available kennels 5, dogs housed 55, new date and time shown, message "Capacity updated."†. A record is stored with previous 2, new 5, staff name and time. | 5 available, 55 housed; history record stored; UI confirmation demonstrated. | **Pass** | service; selected UI evidence |
| TC-1-02 | S: update by dropdown | P0. | Dropdown value 10. | 1. "Update Capacity". 2. Pick 10 from the list. 3. "Save changes" → confirm. | Available kennels 10, dogs housed 50, record stored, same message as TC-1-01. | As expected: 10 available, 50 housed. | **Pass** | service; selected UI evidence |
| TC-1-03 | I: value out of range (FR-2) | P0. Total capacity 60. | Inputs −1 and 61 (run twice). | 1. "Update Capacity". 2. Type value. 3. "Save changes". | Message "Enter a whole number between 0 and 60."† No pop-up, nothing saved, capacity still 2 available. | Values -1 and 61 rejected; React invalid state photographed. | **Pass** | service; selected UI evidence |
| TC-1-04 | I: boundary values accepted | P0. | Inputs 0 and 60 (run twice). | Same as TC-1-01 for each value. | Both accepted. With 0 available the dashboard status is Full; with 60 available (0 dogs) it is Open. | As expected: 0 gives Full, 60 gives Open. | **Pass** | service; selected UI evidence |
| TC-1-05 | I: non-numeric, empty, decimal | P0. | Inputs "abc", empty, 2.5. | Enter value, click "Save changes". | Same message as TC-1-03 for all three. Nothing saved. | As expected for "abc", empty, spaces, 2.5, "2.5", null, undefined. | **Pass** | service; selected UI evidence |
| TC-1-06 | A: cancel at the pop-up and on the form | P0. | Value 5. | 1. Enter 5 → "Save changes" → pop-up → "Cancel". 2. Re-open, enter 5, click "Cancel" on the form. | Capacity stays 2 available both times, no record created, user returns to the dashboard. | As expected: preview saves nothing. The Cancel buttons are a screen check (Not Run). | **Pass** | service; selected UI evidence |

### UC-2 View Capacity Change History — Hoang Pham (5 cases)

| ID | Scenario | Preconditions | Input | Steps | Expected result | Actual result | Status | Level |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-2-01 | S: past month | P0 + seed history. | Range "Past month". | 1. "View Capacity Change History". 2. Choose "Past month". | 2 records (3 and 20 days ago), each with previous and new capacity, date and time, and the person's name. | As expected: 2 records, newest first (4→2 J. Doe, 6→4 M. Lee). | **Pass** | service; selected UI evidence |
| TC-2-02 | S: six months and year | P0 + seed. | "Past six months", then "Past year". | Choose each range in turn. | Six months: 3 records. Year: 4 records. The 500-day record never appears. | As expected: 3 and 4 records; the 500-day record never appears. | **Pass** | service; selected UI evidence |
| TC-2-03 | A: no records | P0, shelter with no history. | Range "Past month". | Choose range. | Message "No changes were found." No rows. | As expected: "No changes were found." | **Pass** | service; selected UI evidence |
| TC-2-04 | S: download PDF | P0 + seed. | "Past year" selected. | Click "Download PDF". | A download starts. File is a valid PDF (begins with `%PDF`) containing exactly the 4 displayed records with the same values. | Valid PDF with displayed history; browser download shown. | **Pass** | service; selected UI evidence |
| TC-2-05 | E: range must be chosen first; PDF with no records | P0 + seed. | No range selected; then empty range. | Open the page. Then select an empty range. | No records before a range is chosen, with the prompt "Select a time range to view records."† "Download PDF" is disabled when there are no records. | As expected: both messages. The disabled button is a screen check (Not Run). | **Pass** | service; selected UI evidence |

### UC-3 Request Animal Transfer — Joshua Nakka (5 cases)

| ID | Scenario | Preconditions | Input | Steps | Expected result | Actual result | Status | Level |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-3-01 | S: create request, ranked matches, alerts | P0. Dog Biscuit D-1042 (large, Heartworm positive, high risk) has no active transfer. | Urgency "High". Mapping stub returns the seed distances. | 1. Open the transfer form. 2. Select Biscuit. 3. Choose urgency High. 4. Submit. | Request created with status Pending. Ranked list shows Irving, Carrollton, Collin, Dallas in that order (Plano and Richardson absent). The top three (Irving, Carrollton, Collin) each receive an unread high-priority alert. The requesting shelter also gets an alert. | As expected, after removing the seed transfer T-301 first (note 1): T-303 Pending; order Irving, Carrollton, Collin, Dallas; scores 0.549, 0.5375, 0.4525, 0.405; three High alerts; requester alerted. | **Pass** | service; selected UI evidence |
| TC-3-02 | I: required fields missing | P0. | Dog not selected; urgency blank. | Submit the empty form. | Empty fields are highlighted and the message "Please complete the highlighted fields."† appears. No request or alert is created. | As expected: fields named (dog, urgency); nothing created. | **Pass** | service; selected UI evidence |
| TC-3-03 | A: no shelter can take the dog | P0. All other shelters set to full (dogs housed = total). | Biscuit, urgency Normal. | Submit the form. | "No match found" is shown. Request is saved as Pending, no alert is sent. | As expected: "No match found"; request Pending; no alerts. | **Pass** | service; selected UI evidence |
| TC-3-04 | A: medical needs filter (FR-18) | P0. Biscuit's medical note "Needs daily meds". Test data: Collin has `medicalCapable: false`. | Urgency High. | Submit the form. | Collin is absent from the list. Irving, Carrollton and Dallas remain. | As expected: Collin excluded; Irving, Carrollton, Dallas remain. | **Pass** | service; selected UI evidence |
| TC-3-05 | E: Mapping API fails | P0. Mapping stub rejects with an error. | Biscuit, urgency High. | Submit the form. | Message "Could not calculate distances. Try again."† No request alerted; form data kept. | As expected: message shown, request, audit entry and alerts all rolled back; dog can be retried. | **Pass** | service; selected UI evidence |

### UC-4 Respond to Transfer Match — Joshua Nakka (5 cases)

| ID | Scenario | Preconditions | Input | Steps | Expected result | Actual result | Status | Level |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-4-01 | S: accept | Signed in as Collin staff. Alert for T-301 unread. | Click Accept. | 1. Open the alert. 2. Check profile, sender, distance, score. 3. Click "Accept". | Profile, sending shelter, distance and match score are shown. T-301 becomes Accepted. Collin available kennels 40 → 39. Sending shelter is notified. Alerts sent to other shelters for this dog are cancelled. | As expected: Accepted; Collin 40 → 39; sender alerted; other shelters' alerts cancelled (extra test 4-01b). | **Pass** | service; selected UI evidence |
| TC-4-02 | S: mark completed | T-301 Accepted (after TC-4-01). | Click "Completed". | Mark the transfer Completed. | T-301 becomes Completed. Richardson available kennels 2 → 3. Both dashboards show the new numbers. | As expected: Completed; Richardson 2 → 3. | **Pass** | service; selected UI evidence |
| TC-4-03 | A: decline with reason | Collin staff, T-301 Pending. Next ranked shelter: Carrollton. | Reason "No medical staff on site". | Click "Decline", enter reason, confirm. | T-301 becomes Declined for Collin with the reason stored. An alert is created for Carrollton. No capacity numbers change. | As expected, with one clarification (note 2): reason stored, Carrollton alerted, no capacity change; the request stays Pending while other shelters remain. | **Pass** | service; selected UI evidence |
| TC-4-04 | E: accept when the shelter has filled | T-301 Pending. Collin set to 110/110 (0 available). | Click "Accept". | Accept. | Message "This shelter no longer has space."† T-301 stays Pending. Available kennels stay 0 (never negative). | As expected: message; still Pending; available stays 0. | **Pass** | service; selected UI evidence |
| TC-4-05 | E: illegal status changes | T-301 Pending; T-298 Completed. | Mark T-301 Completed; Accept T-298. | Try each action. | Both rejected: "This request is no longer pending."† for T-298 and "Accept the request first."† for T-301. Statuses unchanged. | As expected: both illegal changes rejected with the exact messages; statuses unchanged. | **Pass** | service; selected UI evidence |

### UC-5 Find Available Shelters — Anais Elizabeth Gonzalez (11 cases)

| ID | Scenario | Preconditions | Input | Steps | Expected result | Actual result | Status | Level |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-5-01 | S: manual match, large dog | P0. | Dog Biscuit (large). | 1. "Find Match" for Biscuit. 2. Check the size field. 3. Confirm. | Size is filled in as large. Results list Irving (0.549), Carrollton (0.5375), Collin (0.4525), Dallas (0.405), each with name, distance, open spaces and contact information. Plano is absent. | Large dog: Irving 0.549, Carrollton 0.5375, Collin 0.4525, Dallas 0.405; Plano excluded; Irving contact shown. | **Pass** | service + component |
| TC-5-02 | S: small dog | P0. | Dog Pepper (small). | Same steps. | Order: Plano (0.6435), Irving, Carrollton, Collin, Dallas. | Pepper (small): Plano 0.6435 first, then Irving, Carrollton, Collin and Dallas. | **Pass** | service + component |
| TC-5-03 | S: automatic search when full (FR-12) | P0. | Update Richardson to 0 available kennels (UC-1). | Save and confirm the capacity change. | Status becomes Full and the system opens the size prompt "Select the dog's size"† without staff clicking "Find Match". | With Richardson full, screen opens Find Available Shelters; size prompt displayed, no Mapping calls. | **Pass** | service + component |
| TC-5-04 | A: no match, widen search | P0. All other shelters full. | Biscuit. | Run "Find Match". | "No match found" and a "Widen search" button. No ranked rows. | All other shelters full: “No match found,” Widen search available, one saved search. | **Pass** | service + component |
| TC-5-05 | A: saved search reruns | After TC-5-04. | Collin updates to 5 available kennels. | Collin staff save the new capacity. | The saved search reruns and Richardson staff receive a "match found" alert listing Collin. | After Collin updates to five available kennels, Richardson receives MATCH_FOUND alert; saved search removed. Inbox display not tested. | **Pass** | service only |
| TC-5-06 | A: cancel at size prompt; I: no size | P0. | Cancel; then confirm with no size. | Open the size prompt. Click Cancel. Re-open, confirm empty. | Cancel returns to the dashboard and no search runs (search function called 0 times). Empty size shows "Select the dog's size."† and no search runs. | Blank size rejected with highlighted prompt and zero Mapping calls; Cancel returns Home. | **Pass** | service + component |
| TC-5-07 | Scoring boundaries | Fixed mock scoring inputs; compare cases for distance, open spaces, and size fit. |  |  | Score is capped as specified; size fit adds 0.2. | 50 and 500 open spaces gave identical score; 20/25 miles with zero spaces scored 0.2; 0 miles scored 0.7; size fit added 0.2. | **Pass** | service |
| TC-5-08 | Exclude full shelters and requester | Set Irving full and search for a large dog. |  |  | Full shelter and requesting shelter excluded. | Carrollton, Collin and Dallas listed; Irving and Richardson excluded. | **Pass** | service + component |
| TC-5-09 | Widen search to 30 miles | Only Collin has space, positioned at 25 miles; search 20 miles then 30 miles. |  |  | 20-mile search no match; 30-mile search finds Collin. | 20 miles produced “No match found”; widening to 30 miles returned Collin, score 0.44. | **Pass** | service only |
| TC-5-09b | Widen search with no match | All five other shelters full; widen to 50 miles. |  |  | No match; saved search retained. | “No match found”; saved search retained at 50 miles; screen displays saved-search notice. | **Pass** | service + component |
| TC-5-10 | Clear saved search after success | Widened search finds Collin; change Dallas capacity afterward. |  |  | Successful match clears saved search; no later spurious alert. | Saved searches count 0; later Dallas update created no “Match found for Duke” alert. | **Pass** | service + component |

### UC-7 Request Dog Transfer — Anais Elizabeth Gonzalez (8 cases)

| ID | Scenario | Preconditions | Input | Steps | Expected result | Actual result | Status | Level |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-7-01 | S: send request | P0. Match results shown for Biscuit. | Shelter Collin; dog ID D-1042; size large; notes "Needs daily meds". | 1. Select Collin. 2. Fill the form. 3. Submit. | Shelter details and the form are shown side by side with the dog. Message "Transfer request sent."† Status "Pending". Request saved and Collin gets an alert. | Irving contact and 49/90 kennels shown; T-303 saved Pending for Duke D-1051, “Transfer request sent.” | **Pass** | service + browser |
| TC-7-02 | I: missing information | P0. | Dog ID empty. | Submit. | Empty fields highlighted, "Please complete the highlighted fields."† Nothing saved. | Missing dog ID and size highlighted; no additional transfer. | **Pass** | service + component |
| TC-7-03 | E: shelter filled meanwhile | P0. Collin changed to 0 available after results loaded. | As TC-7-01. | Submit. | Message "This shelter no longer has space."† User returns to an updated list without Collin. No request saved. | If Irving fills up before submit, rejected; updated choices shown; Duke retained; no request saved. | **Pass** | service + component |
| TC-7-04 | I: size not housed | P0. | Dog Biscuit (large) sent to Plano. | Submit. | Message "This shelter cannot house large dogs."† No request saved. | Large dog to Plano rejected: “This shelter cannot house large dogs”; no data changed. | **Pass** | service only |
| TC-7-05 | Required fields validation | Submit transfer form with empty dog ID and dog size. |  |  | Submission rejected, no transfer created. | Both required fields identified; total transfers stayed at 3. | **Pass** | service + component |
| TC-7-06 | Prevent duplicate active transfer | Try dog with Pending/Accepted transfer; repeat Duke request. |  |  | Only one active request per dog. | Active transfers refused with exact duplicate error; second Duke request rejected. | **Pass** | service + component |
| TC-7-07 | Audit successful new request | Send Duke D-1051 transfer to Irving with urgency High. |  |  | Pending request and audit record created. | T-303 Pending, audit Created/Pending with sender rich, recipient irving, staff ID 1. | **Pass** | service + component |
| TC-7-08 | Invalid dog identifier | Submit request with dog D-9999. |  |  | Reject unknown dog and preserve transfer count. | “Dog not found”; transfers remained at 3. | **Pass** | service only |

### UC-8 View Shared Dashboard — Saif Yusuff (4 cases)

| ID | Scenario | Preconditions | Input | Steps | Expected result | Actual result | Status | Level |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-8-01 | S: dashboard shows every shelter with status | P0. Clock 2026-11-04 10:00. | Seed data. | Sign in and open Home. | Six shelters listed, each with dogs housed, available kennels, total capacity and status: Richardson 58/60, 2 available, Near Full. Dallas 310/320, 10, Near Full. Collin 70/110, 40, Open. Plano 84/100, 16, Open. Irving 41/90, 49, Outdated (last update 2026-11-02 10:00). Carrollton 55/75, 20, Open. | As expected: six shelters; statuses Near Full, Near Full, Open, Open, Outdated, Open with the stated numbers. | **Pass** | service/component; selected browser |
| TC-8-02 | I: status boundaries (unit) | Status function only. | Dogs housed / total: 50/60, 51/60, 59/60, 60/60, 0/60. | Call the status function for each pair. | Open, Near Full, Near Full, Full, Open (83.3% Open, 85% Near Full, 100% Full). | As expected: Open, Near Full, Near Full, Full, Open. | **Pass** | service/component; selected browser |
| TC-8-03 | A: no data | P0, store has no shelters. | Empty list. | Open Home. | Message "No shelter data available." | As expected: "No shelter data available." | **Pass** | service/component; selected browser |
| TC-8-04 | E: session expired | Session token cleared. | Expired session. | Open Home. | User is returned to the Sign In page. | The service rejects a signed-out user with code AUTH\_REQUIRED. The redirect to Sign In is a screen check (Not Run). | **Pass** | service/component; selected browser |

### UC-9 View Shelter Details — Saif Yusuff (1 cases)

| ID | Scenario | Preconditions | Input | Steps | Expected result | Actual result | Status | Level |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-9-01 | S: shelter details | P0. | Select Collin County Animal Services. | Click the shelter row. | Shows 4750 Community Ave, McKinney, TX; (972) 555-0103; staff@collin.example; last update 2026-11-03 17:05. | As expected: address, phone, email and 2026-11-03 17:05. | **Pass** | service only |

### UC-10 View My Dogs' Transfers — Saif Yusuff (4 cases)

| ID | Scenario | Preconditions | Input | Steps | Expected result | Actual result | Status | Level |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-10-01 | S: list own dogs with transfers | P0. Seed transfers T-301, T-302, T-298. | My Dogs tab. | Click "My Dogs". | Rows: Biscuit (Pending, Collin), Pepper (Accepted, Plano), Luna (Completed, Irving), each with breed, size, receiving shelter and date requested. | As expected: Biscuit Pending, Pepper Accepted, Luna Completed, with receiving shelters. | **Pass** | service/component; selected browser |
| TC-10-02 | S: transfer details | P0. | Select Biscuit. | Click the Biscuit row. | Shows requested 2026-11-03 14:20 and Collin's contact (972) 555-0103, staff@collin.example. | As expected: 2026-11-03 14:20 and Collin's contact. | **Pass** | service/component; selected browser |
| TC-10-03 | A: none; live status change | P0 / transfers removed; then T-301 accepted while page open. | Empty list; then accept T-301 (UC-4). | Open My Dogs. Accept the transfer from Collin's session. | Empty list shows "No active transfers." With data, Biscuit's status changes to Accepted on screen without reloading. | As expected: "No active transfers."; accepting T-301 raises a change event and the list shows Accepted. | **Pass** | service/component; selected browser |
| TC-10-04 | E: other shelter's dogs hidden (NFR-4) | Signed in as Dallas staff. | Seed transfers. | Open My Dogs. | Biscuit, Pepper and Luna are not shown. | As expected: no Richardson dogs for Dallas staff; opening T-301 is refused (note 5). | **Pass** | service/component; selected browser |

### UC-11 Search and Filter Shelters — Awais Afridi (5 cases)

| ID | Scenario | Preconditions | Input | Steps | Expected result | Actual result | Status | Level |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-11-01 | S: search by name and location | P0, dashboard open. | "plano" (lower case); "McKinney". | Type each term in the search field. | "plano" shows Plano Animal Services only. "McKinney" shows Collin County Animal Services. | Expected result observed in the integrated dashboard. Chromium, main (488ca4a), November 27, 2026. | **Pass** | service + Chromium |
| TC-11-02 | S: status filter with search | P0, clock fixed. | Filter "Near Full"; then search "Animal" with filter "Open". | Choose the filter. Then add the search term. | Near Full: Richardson, Dallas. "Animal" + Open: Collin, Plano, Carrollton (Irving is Outdated). | Near Full: Richardson/Dallas; Animal + Open: Carrollton/Collin/Plano (local smoke pass). | **Pass** | local smoke |
| TC-11-03 | A: clear search | After TC-11-01. | Clear the field. | Delete the text. | Full list for the current filter returns. | Expected result observed in the integrated dashboard. Chromium, main (488ca4a), November 27, 2026. | **Pass** | service + Chromium |
| TC-11-04 | A: no match | P0. | Search "zzz"; filter "Full" (no shelter is Full). | Enter each. | Message "No matching shelters found." Staff can change or clear the filter. | Expected result observed in the integrated dashboard. Chromium, main (488ca4a), November 27, 2026. | **Pass** | service + Chromium |
| TC-11-05 | I: odd input | P0. | Two spaces; "%%"; 300 characters. | Enter each. | Spaces act as empty search (full list). "%%" and the long string give "No matching shelters found." No error or crash. | Expected result observed in the integrated dashboard. Chromium, main (488ca4a), November 27, 2026. | **Pass** | service + Chromium |

### UC-12 Sort Shelter Results — Awais Afridi (1 cases)

| ID | Scenario | Preconditions | Input | Steps | Expected result | Actual result | Status | Level |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-12-01 | S: sort by available kennels | P0. | Sort "Available Kennels", then reverse direction. | Pick the sort option, then toggle direction. | Descending: Irving 49, Collin 40, Carrollton 20, Plano 16, Dallas 10, Richardson 2. Reverse order on toggle. Capacity data unchanged. | As expected: 49, 40, 20, 16, 10, 2 and reversed; distance sort also checked. | **Pass** | service only |

### UC-13 Refresh Dashboard — Awais Afridi (3 cases)

| ID | Scenario | Preconditions | Input | Steps | Expected result | Actual result | Status | Level |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-13-01 | S: refresh shows latest saved data | P0, dashboard open. After opening, Plano's saved capacity changes to 90/100. | Click Refresh. | Click "Refresh". | Plano shows 90 housed, 10 available, a newer last-updated time, and the message "Dashboard refreshed."† | Plano updated to 90/100, 10 available, timestamp 10:01 (local smoke pass). | **Pass** | local smoke |
| TC-13-02 | S: last-updated display | P0. A shelter with no timestamp. | Seed data; one record without `lastUpdated`. | Open Home. | Every shelter shows its date and time; the record without one shows "Not available"† (FR-41 "when available"). | As expected: "Not available" for the shelter with no timestamp. | **Pass** | service only |
| TC-13-03 | E: refresh fails; double click | P0. Service rejects. | Rejected request; two quick clicks. | Click Refresh twice. | Only one request is sent while one is running. Message "Could not refresh. Showing last saved data."† Existing rows stay on screen. | As expected: one request for a double click; failure message; rows kept. | **Pass** | service only |

### UC-14 View Alerts Inbox — Avalon Austin (6 cases)

| ID | Scenario | Preconditions | Input | Steps | Expected result | Actual result | Status | Level |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-14-01 | S: inbox list, labels, count | P0. | Seed alerts. | Click the bell. | Three alerts with High, Medium, Low badges. A-90 and A-89 shown as unread, A-88 read. Unread count 2. | As expected: A-90 High, A-89 Medium, A-88 Low; count 2. | **Pass** | service; selected component/browser |
| TC-14-02 | S: open an alert | P0. | A-90 "Match found for Biscuit (D-1042)". | Click "View" on A-90. | Alert marked read, unread count 1. Shows the dog's information, Collin's contact details and past outcomes. | As expected: read, count 1, dog, Collin's contact, outcome Pending. | **Pass** | service; selected component/browser |
| TC-14-03 | S: filter by priority and unread | P0. | Priority "High"; then tab "Unread". | Choose each. | High shows A-90 only. Unread shows A-90 and A-89. "Mark all as read" sets the count to 0. | As expected: High gives A-90; Unread gives A-90, A-89; mark all read gives 0. | **Pass** | service; selected component/browser |
| TC-14-04 | A: empty inbox | P0, no alerts. | Empty list. | Open the inbox. | "No notifications" and "You're all caught up. New alerts will appear here." "Mark all as read" disabled. | As expected: both empty-state texts. | **Pass** | service; selected component/browser |
| TC-14-05 | S: status-change notice (FR-21) | P0. | Collin accepts T-301. | Accept T-301 in Collin's session; open Richardson's inbox. | New unread alert "Transfer T-301 accepted by Collin County Animal Services" with medium priority. Same for Declined and Cancelled. | As expected after fix B4: accepted and declined notices (medium) and a cancelled notice to the receiving shelter (High, asking it to release the reserved kennel). The first version of this test passed without checking cancellation; it was rewritten. | **Pass** | service; selected component/browser |
| TC-14-06 | S: high-risk dog priority (FR-31) | P0. | Duke D-1051 (high risk) and Pepper D-1043 (not high risk), normal urgency. | Create a match alert for each. | Duke's alert is High and appears first. Pepper's alert is Medium. | As expected: Duke High and first; Pepper Medium. | **Pass** | service; selected component/browser |

### UC-15 Notification Preferences — Avalon Austin (6 cases)

| ID | Scenario | Preconditions | Input | Steps | Expected result | Actual result | Status | Level |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-15-01 | S: add a contact | P0, Settings › Notification Preferences. | Email intake2@richardson.example. | 1. "Add phone number or email". 2. Type Email, enter address. 3. "Add contact". 4. "Save changes". | Contact appears in the list; message "Preferences saved." | As expected: contact saved, "Preferences saved." | **Pass** | service; selected component/browser |
| TC-15-02 | I: invalid email and phone | P0. | Email intake@richardson; phone 12345. | Try to add each. | "Enter a valid email address" for the email; "Enter a valid phone number"† for the phone. Neither added. | As expected: both exact messages; nothing added. | **Pass** | service; selected component/browser |
| TC-15-03 | S/A: save and cancel preferences | P0. | Reminder "2 hours"; send to "High and medium priority". | Change both, "Save changes". Repeat with "Cancel". | After save: "Preferences saved." and values kept after reopening. After cancel: old values (1 hour, High priority only). | As expected: save keeps 120 minutes and High and medium; not saving keeps 60 and High only. | **Pass** | service; selected component/browser |
| TC-15-04 | S: reminder (FR-24) | Reminder set to 1 hour. T-297 unviewed. Fake timers. | Advance clock 61 minutes; second run: request viewed at 30 minutes. | Advance time. | Unviewed: one reminder alert in the inbox and sent to all saved contacts. Viewed: no reminder. | As expected: one reminder after 61 minutes, sent to the inbox and contact; none when viewed in time. Request ID is T-303 here (note 3). | **Pass** | service; selected component/browser |
| TC-15-05 | E: delivery failure (NFR-7) | Email sender stub always fails for intake@richardson.example. | Send a high-priority alert. | Trigger the alert. | Sender called 3 times, failure logged once, contact shows "Delivery failed" and "Retried 3 times. Failure logged." Inbox alert still arrives. | As expected: 3 attempts, 1 log entry, "Delivery failed" / "Retried 3 times. Failure logged.", inbox alert delivered. | **Pass** | service; selected component/browser |
| TC-15-06 | A: duplicate and remove | P0. | Add staff@richardson.example again; then Remove it. | Add the duplicate. Click "Remove". | "This contact has already been added."† Remove deletes the contact from the list. | As expected: duplicate refused; remove works. | **Pass** | service; selected component/browser |

## Non-functional test cases

| ID | Requirement | Conditions and input | Procedure | Acceptance criterion (expected) | Actual result | Status | Level |
| --- | --- | --- | --- | --- | --- | --- | --- |
| NTC-01 | NFR-1 | Dallas staff and an anonymous visitor try to update Richardson's capacity (value 5). | Call the update from each identity (4 attempts: 2 per identity). | 4 of 4 rejected with "You can only update your own shelter."† Richardson stays at 2 available. | 4/4 unauthorized attempts rejected; capacity remained 2. | **Pass** | service / simulated |
| NTC-02 | NFR-2 | Richardson staff save a capacity update (TC-1-01) with a simulated 500 ms service delay. | Playwright, 20 runs, timing from the confirm click to the new capacity on screen. | Maximum of 20 runs at most 2000 ms. | 20/20 Chromium runs < 2,000 ms; avg 891.62 ms, max 917.04 ms, 500 ms simulated delay. | **Pass** | Chromium, simulated |
| NTC-03 | NFR-3 | Dashboard open, fake timers. Richardson's data changes at t = 1 s. | Advance clock 30 s and count refresh calls. | Change visible by t = 5.5 s at the latest. 6 refresh calls (±1) in 30 s. | 6 refreshes in 30 s using fake timers. | **Pass** | service / simulated |
| NTC-04 | NFR-3 | 20 different searches on the dashboard with a 500 ms simulated delay. | Type each term, measure until rows render. | All 20 at most 4000 ms. | 20 simulated searches; latest reported max 501 ms (< 4,000 ms). | **Pass** | service / simulated |
| NTC-05 | NFR-4 | (a) anonymous opens the dashboard; (b) Dallas staff edit Richardson; (c) Richardson staff edit Richardson. | Try each. | (a) 0 rows shown and Sign In page; (b) rejected; (c) accepted. 3 of 3 as stated. | Anonymous and cross-shelter edit refused; own-shelter edit permitted (service checks). | **Pass** | service / simulated |
| NTC-06 | NFR-5 | Match search for Biscuit with a 300 ms Mapping stub delay per shelter. | 30 runs, measure request to ranked list. | Maximum at most 5000 ms (target: median under 1000 ms). | 15 Nov: service 30/30 passed; max 305 ms, median 301 ms. Browser 2/2 passed; recorded result 823 ms. Stub Mapping delay 300 ms; real API/server not tested. | **Pass** | service + Chromium (mock environment |
| NTC-07 | NFR-6 | Account with `verified: false` opens match results and a shelter's contact information. | Open both pages. | Both denied; 0 phone numbers or email addresses appear in the page. | 15 Nov: 4/4 checks passed; 6/6 unauthorized service calls denied, 0 Mapping calls; contact data hidden; unverified screen refused search. Real backend authorization not tested. | **Pass** | service + component (mock auth |
| NTC-08 | NFR-7 | Email sender stub always fails (see TC-15-05). | Send one alert. | Exactly 3 attempts and exactly 1 log entry with alert ID, contact and time. | 3 send attempts; 1 failure log with contact, alert, time. | **Pass** | service / simulated |
| NTC-09 | NFR-8 | Two transfer requests for Biscuit D-1042 submitted at the same moment (`Promise.all`), repeated 100 times. | Submit both, then count Pending transfers for the dog. | In all 100 runs exactly 1 request succeeds, the other shows "This dog already has an active transfer."† and active transfers for the dog never exceed 1. | 100/100 concurrent trials: exactly 1 active request for same dog. | **Pass** | service / simulated |
| NTC-10 | NFR-9 | Complete the flow request → accept; set the clock +364 days, then +366 days (retention 365 days†). | Read the audit log each time. | Record has request ID, sender, recipient, outcome and times. Present at 364 days, removed at 366 days. | Created and Accepted audit entries retained at day 364; purged by day 366. | **Pass** | service / simulated |
| NTC-11 | NFR-10 | Dallas staff open the inbox and request Richardson's alert A-90 by ID. | Open inbox; request the alert. | 0 of Richardson's 3 alerts visible; request denied. | Dallas cannot see Richardson alerts or open A-90 by ID. | **Pass** | service / simulated |
| NTC-12 | NFR-11 | Open Home, My Dogs, Settings, Alerts, Shelter Details. | Count main navigation tabs on each page. | Exactly 3 tabs (Home, My Dogs, Settings) on all 5 pages. | All five screens showed exactly Home, My Dogs, and Settings. Playwright Chromium on main (488ca4a), November 27, 2026. | **Pass** | Chromium |
| NTC-13 | NFR-12 | 5 first-time users, no training, signed in as Richardson staff. Task: "Find the number of available kennels at Collin County." | Time each user with a stopwatch. | At least 4 of 5 users finish in 60 s or less. (Manual test.) | No five-person usability study recorded. | **Not Run** |  |
| NTC-14 | NFR-13 | 500 generated shelter records. 100 mixed searches and filters. | Run through the search function with timing. | 95th percentile at most 4000 ms (target: under 200 ms in Vitest). | 500 mock shelters, 100 searches/filters; latest p95 0.30 ms (< 4,000 ms). | **Pass** | service / simulated |
| NTC-15 | NFR-14 | (a) open the dashboard URL signed out; (b) sign in with a wrong password; (c) sign in correctly. | Try each. | (a) Sign In page; (b) "Incorrect email or password."; (c) dashboard. 3 of 3. | Anonymous/sign-in error/valid sign-in tested at service level; browser login coverage varies. | **Pass** | service / simulated |

**NTC-13** (five first-time users find a shelter's kennels within 60 seconds) is a manual usability study and was not run because no five-person study was held.

## Known defects and remaining work

- A fault-injection audit added 27 deliberate faults; the tests caught 9 and missed 18, so the suite needs stronger assertions.
- Fixed: B1 (dog ownership after a completed transfer), B3 (unverified accounts could act), B4 (cancel-notification behavior).
- Open for targeted retests on the integrated app: B2 (a no-match request blocks a retry) and B5–B12.
- Open for case-specific verification: the UC-5 saved-search workflow and the UC-7 unverified-account screen.
