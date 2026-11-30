# DFW Shelter Capacity Coordination Network

Group 2 · CS/CE/SE 3354 · Fall 2026 · Instructor: Professor Srimathi Srinivasan

Team: Hoang Pham · Joshua Nakka · Anais Elizabeth Gonzalez · Avalon Austin · Saif Yusuff · Awais Afridi

A web app for animal shelters within a 20-mile DFW service area. Shelters post their kennel capacity, see every participating shelter on a shared dashboard, find a shelter with room for a specific dog, and send, accept or decline transfer requests, with alerts at each step.

> **Prototype scope:** this is a working front-end prototype. Business rules run as JavaScript services, and the data is seeded demo data held in memory. There is **no separate backend server or database to set up**. Maps distances, email/SMS delivery and sign-in are simulated. The Express API and Supabase/PostgreSQL database from the Phase 3 design are not implemented.

---

## Contents

1. [Software requirements and dependencies](#1-software-requirements-and-dependencies)
2. [Installation and configuration](#2-installation-and-configuration)
3. [Running the application](#3-running-the-application)
4. [Running the tests](#4-running-the-tests)
5. [Database setup and external services](#5-database-setup-and-external-services)
6. [Project structure](#6-project-structure)
7. [Features and owners](#7-features-and-owners)

---

## 1. Software requirements and dependencies

### Software to install

| Software | Version | Purpose |
| --- | --- | --- |
| [Node.js](https://nodejs.org/) | 24.x (includes npm) | Runs the Vite dev server, the build and the tests |
| [Git](https://git-scm.com/) | any recent version (Git for Windows on Windows) | Clones the repository |
| Web browser | Microsoft Edge or Google Chrome | Runs the app |
| Shell | Windows PowerShell (macOS/Linux: any terminal) | Runs the commands below |

### Project dependencies

`npm install` installs these automatically from `frontend/package.json`:

| Area | Packages |
| --- | --- |
| UI | React 19, Vite 8, Tailwind-based components |
| Unit and component tests | Vitest, jsdom, React Testing Library, V8 coverage |
| Browser tests | Playwright (Chromium) |

---

## 2. Installation and configuration

**1. Check the prerequisites.** Open a new PowerShell window and run these commands. Each one should print a version number.

```powershell
git --version
node --version
npm.cmd --version
```

> In PowerShell, use `npm.cmd` and `npx.cmd` instead of `npm` and `npx`, so the commands work even when script execution is restricted. On macOS or Linux, type `npm` and `npx`.

**2. Clone the repository and install the dependencies.**

```powershell
cd $HOME
git clone https://github.com/eligone/dfwsheltercoordination.git
cd dfwsheltercoordination\frontend
npm.cmd install
```

**3. Configuration: nothing to set up.** No `.env` file, API keys, database or cloud account is needed. The demo data is bundled with the code.

---

## 3. Running the application

Start the development server from the `frontend` folder:

```powershell
npm.cmd run dev
```

Keep this window open. In a **second** PowerShell window, open the app:

```powershell
Start-Process "http://localhost:5173/app.html"
```

If Vite prints a different port, use that port instead of 5173. To stop the server, press **Ctrl+C** in the first window.

### Demo accounts

| Shelter | Email | Password |
| --- | --- | --- |
| Richardson (requesting shelter) | `jdoe@richardson.example` | `pw-rich` |
| Collin County (receiving shelter) | `staff@collin.example` | `pw-collin` |

### Quick check: move Duke between two shelters

1. Sign in as **Richardson**. Go to **Home → Update Capacity**, change **Available kennels** and click **Save changes**. Open **Settings → Capacity History** to confirm the change was recorded.
2. Go to **Home → Find Match**, select **Duke** and send a transfer request to **Collin County Animal Services**.
3. Sign out, then sign in as **Collin County** in the same browser tab. Open Duke's alert from the bell icon and click **Accept**.
4. Sign back in as **Richardson** and open **My Dogs**. Duke's transfer shows as **Accepted**.

Keep the same browser tab open when you switch accounts. Refreshing the page resets everything to the original demo data.

### Production build (optional)

```powershell
npm.cmd run build
```

---

## 4. Running the tests

Run every command from the `frontend` folder. [**TEST_CASES.md**](TEST_CASES.md) lists every test case with its inputs, expected result, actual result and Pass/Fail status, and links to the test scripts.

```powershell
# Unit, service and component tests (Vitest + React Testing Library)
npm.cmd test

# The same tests with a coverage report
npm.cmd test -- --coverage

# Browser end-to-end and timing tests (Playwright, Chromium)
npx.cmd playwright install chromium   # first run only: downloads the browser
npx.cmd playwright test

# Build check
npm.cmd run build
```

**Latest results on `main`** (commit `488ca4a`, 27 November 2026): 155/155 Vitest tests passed, 16/16 Playwright tests passed, and the UI check and production build passed. Of the 70 documented functional test cases, all 70 passed. Of the 15 non-functional checks, 14 passed and one (NTC-13, a five-user usability study) was not run.

GitHub Actions runs three checks on every branch and pull request: **ui-check**, **unit-tests** and **e2e**.

---

## 5. Database setup and external services

**No database setup is required.** Shelters, dogs, accounts, capacity history, transfers and alerts are seeded records in `frontend/src/mock/`, held in the browser's memory.

| Planned in the Phase 3 design | Status in this prototype |
| --- | --- |
| Supabase / PostgreSQL database | Not used. Seeded in-memory data stands in for it; data resets on refresh. |
| Express / Node.js backend API | Not implemented. Business rules run as JavaScript services in `frontend/src/services/`. |
| Maps / location service (distances) | Simulated with fixed seed distances. No API key needed. |
| Email and SMS notifications | Simulated. Alerts appear in the in-app inbox; delivery attempts are logged by a stub. |
| Sign-in / authentication | Simulated with the demo accounts above. |
| Petfinder API | Not connected. |

---

## 6. Project structure

```
dfwsheltercoordination/
├── .github/workflows/          CI: ui-check, unit-tests, e2e
└── frontend/
    ├── package.json            Dependencies and npm scripts
    ├── e2e/                    Playwright browser tests
    └── src/
        ├── features/<owner>/   Each member's React screens and their tests
        ├── services/           Business rules (capacity, matching, transfers, alerts, dashboard) and tests
        └── mock/               Seeded demo data
```

---

## 7. Features and owners

| Feature | Use cases | Owner |
| --- | --- | --- |
| Shelter capacity intake | UC-1 Update Shelter Capacity, UC-2 View Capacity Change History | Hoang Pham |
| Capacity updates and transfer requests | UC-3 Request Animal Transfer, UC-4 Respond to Transfer Match | Joshua Nakka |
| Match logic | UC-5 Find Available Shelters, UC-7 Request Dog Transfer | Anais Elizabeth Gonzalez |
| Alerts and notifications | UC-14 View Alerts Inbox, UC-15 Notification Preferences | Avalon Austin |
| Shared dashboard | UC-8 View Shared Dashboard, UC-10 View My Dogs' Transfers | Saif Yusuff |
| Dashboard search and filtering | UC-11 Search and Filter Shelters, UC-13 Refresh Dashboard | Awais Afridi |

UC-6 (View Match Results), UC-9 (View Shelter Details) and UC-12 (Sort Shelter Results) are covered by service logic.
