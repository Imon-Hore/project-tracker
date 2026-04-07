# ProjectTrack

A lightweight, real-time task tracking system built for transparent progress reporting between a project doer and their supervisor.

---
<img width="935" height="410" alt="screenshot" src="https://github.com/user-attachments/assets/fa47f1be-e71e-45c4-bc35-51e58ac1a63f" />

## Why I Built This

During my project work, I needed a way to keep my supervisor informed about task progress without having to manually send updates every time. The existing options were either too complex, cost money, or required both parties to have accounts on the same platform.

I wanted something where:
- I could log tasks as they were assigned to me
- My supervisor could check progress anytime, from anywhere, without needing an account
- The history of every task — including revisions — was preserved
- It cost nothing to build and run

This project is the result of that requirement.

---

## What It Does

ProjectTrack is a single-page web application with two access levels:

**Doer View** (me)
- Add tasks with a title, description, and assigned date
- Update task status over time as work progresses
- Log edited versions of tasks when the supervisor revises them after the fact
- Full version history preserved for every revised task

**Supervisor View** (read-only)
- See all tasks, their statuses, assigned dates, and completion dates live
- View version history of edited tasks
- Approve tasks that have been marked as completed

Both views are accessed from the same URL. A PIN system separates the two access levels.

---

## Task Statuses

| Status | When it applies |
|---|---|
| **Remaining** | Task has been assigned but not yet started |
| **Ongoing** | Currently being worked on |
| **Completed** | Work is done, shown to supervisor for review |
| **Approved** | Supervisor has confirmed the work is acceptable |
| **Edited** | Supervisor revised the original task after it was noted |
| **Cancelled** | Task was dropped and no longer required |

The distinction between **Completed** and **Approved** is intentional. Completing a task and getting it approved are two separate events that may not happen on the same day. This separation makes the workflow honest.

---

## The Edited Status and Version History

This is the most important feature from a workflow perspective.

A common situation during project work: a task is assigned, noted, worked on, and brought back to the supervisor. The supervisor then realizes something needs to be added or removed from the scope of that task. This is not a new task — it is a revision of an existing one.

When a task is marked **Edited**, the doer can add a new version describing what changed. The original version stays in place with its original assigned date and completion date. The new version is stacked below it with a timestamp.

This means the history of how a task evolved is fully preserved. No information is lost.

---

## Tech Stack

| Layer | Technology | Reason |
|---|---|---|
| Frontend | HTML, CSS, JavaScript | No build tools needed. Single file. Runs anywhere. |
| Database | Supabase (PostgreSQL) | Free, no credit card required, simple REST API |
| Hosting | GitHub Pages | Free static hosting with a permanent public URL |
| Fonts | Google Fonts (Syne + DM Mono) | Loaded via CDN, no installation |

The entire application is **one HTML file**. There is no framework, no bundler, no package manager, and no build step. This was a deliberate choice.

---

## Why Supabase

The core requirement of this project was that two people on different devices needed to see the same data. That is fundamentally impossible without some form of shared storage on the internet. Data stored only in the browser (localStorage, sessionStorage) is device-specific — the supervisor would see an empty screen.

Supabase was chosen over alternatives for these reasons:

**vs Firebase (Google)**
Firebase is the most common alternative. However, Firebase now requires a billing account to be linked before Firestore (their database) can be activated, even on the free tier. This creates a barrier for anyone unwilling to enter card details. Supabase requires no payment information at all.

**vs a custom backend**
Building a custom server (Node.js + Express + a database) would require a hosting platform. Free hosting platforms like Render put servers to sleep after inactivity, causing slow first loads. They also have more complex setup requirements. Supabase eliminates the need for a custom server entirely.

**vs Google Sheets as a database**
Google Sheets can serve as a makeshift database via its API, but it requires OAuth authentication, has rate limits that are harder to reason about, and the resulting interface feels like a spreadsheet rather than an application.

Supabase provides a hosted PostgreSQL database with a REST API that is accessible directly from the browser using an API key. No server needed. No card needed. The free tier allows 500MB of storage and 2GB of data transfer per month — far beyond what a two-person task tracker will ever consume.

---

## How Supabase Is Used

### The Database Table

A single table called `tasks` holds all data. The schema:

| Column | Type | Purpose |
|---|---|---|
| `id` | uuid | Auto-generated unique identifier for each task |
| `created_at` | timestamp | Auto-generated by Supabase when a row is inserted |
| `title` | text | The task name |
| `description` | text | Detailed description of what needs to be done |
| `assigned_date` | date | The date the supervisor assigned this task |
| `status` | text | Current status: remaining, ongoing, completed, approved, edited, cancelled |
| `completed_date` | date | Set automatically when status is changed to completed |
| `versions` | jsonb | An array of version objects for edited tasks |

### Why PostgreSQL and Not a NoSQL Database

Supabase runs on PostgreSQL, which is a relational database. For this project, the data is simple and flat enough that a NoSQL database like Firestore would have worked too. However, the `versions` column stores an array of JSON objects — this is handled in PostgreSQL using the `jsonb` type, which stores structured JSON natively while still being queryable. This gave the flexibility of a document store for the versions field while keeping the rest of the data structured.

### Why jsonb for Versions

The alternative to storing versions as a `jsonb` array in the same row would have been to create a separate `versions` table with a foreign key linking back to `tasks`. This is the more traditional relational approach. However, for this use case — where versions are always fetched alongside their parent task and never queried independently — storing them in the same row as a JSON array is simpler, faster, and requires one fewer database query. The trade-off is that individual version records cannot be easily queried or indexed, which is acceptable here.

### How the API Works

Supabase exposes a REST API for every table automatically. The app communicates with it using the browser's native `fetch` API. No Supabase SDK or library is imported — only the raw HTTP calls are used.

Every request includes two headers:
- `apikey` — the public anonymous key from Supabase
- `Authorization: Bearer <anon_key>` — required by Supabase for authentication

The anonymous key is safe to expose in frontend code. It only grants the permissions defined by Row Level Security rules. In this project, RLS is turned off and access is controlled at the application level via PINs instead.

The four database operations used:

**Fetching all tasks (GET)**
```
GET /rest/v1/tasks?order=assigned_date.desc,created_at.desc
```
Returns all rows from the tasks table, sorted by assigned date descending. The `order` parameter is a Supabase query modifier passed directly in the URL.

**Creating a task (POST)**
```
POST /rest/v1/tasks
Body: { title, description, assigned_date, status, completed_date, versions }
```
Inserts a new row. The `id` and `created_at` are generated server-side by Supabase automatically.

**Updating a task (PATCH)**
```
PATCH /rest/v1/tasks?id=eq.<task_id>
Body: { status, completed_date } or { versions, status }
```
Updates only the specified columns of the row where `id` matches. The `eq.` prefix is Supabase's filter syntax meaning "equals". Only the fields included in the body are changed — other fields are untouched.

**Why PATCH and not PUT**
PUT replaces the entire row with the provided data, meaning any fields not included in the body would be set to null. PATCH only updates the fields provided. Since updates here are always partial (changing status but not title, or adding a version but not changing the date), PATCH is the correct method.

### Row Level Security — Why It Is Off

Row Level Security (RLS) in Supabase allows rules to be defined at the database level — for example, "a user can only read their own rows." This requires Supabase Auth (user accounts and JWT tokens).

In this project, authentication is handled at the application level with PINs rather than at the database level with user accounts. This means RLS is turned off, and the anonymous API key can read and write all rows. The trade-off is that someone who finds the Supabase URL and anon key in the source code could technically access the raw API. For a private two-person project tracking academic work, this risk is acceptable and the simplicity is worth it.

If this were a production system handling sensitive data, the right approach would be to enable Supabase Auth, enable RLS, and write policies restricting access per user.

---

## How Authentication Works

There is no backend authentication. The PIN check happens entirely in the browser's JavaScript before any UI is shown.

```javascript
if (currentRole === 'doer' && pin === DOER_PIN) {
    showApp('doer');
} else if (currentRole === 'supervisor' && pin === SUPERVISOR_PIN) {
    showApp('supervisor');
}
```

The PINs are stored as plain strings in the source code. This means anyone who views the page source can find them.

This is a known limitation and an intentional trade-off. The alternatives were:

1. **Store PINs in the database and hash them** — requires a server-side check, which would need a backend
2. **Use Supabase Auth** — adds significant complexity (email verification, sessions, JWT handling)
3. **Use environment variables** — not possible for a static HTML file served from GitHub Pages

For a two-person system where the threat model is "someone randomly guessing the URL and PIN," plain PIN authentication is sufficient. The URL is not publicly advertised, and the data is not sensitive enough to require cryptographic protection.

---

## How Live Updates Work

True real-time sync (like WebSockets) requires either Supabase's Realtime feature or a persistent server connection. Supabase Realtime works over WebSockets and pushes changes to connected clients instantly.

This project uses **polling** instead — the app fetches fresh data from Supabase every 10 seconds using `setInterval`. This was chosen for simplicity. The difference in practice: with WebSockets, a supervisor would see an update within milliseconds. With 10-second polling, they see it within 10 seconds. For a project tracker that is not a live chat application, 10 seconds is perfectly acceptable.

```javascript
pollInterval = setInterval(() => fetchTasks(role), 10000);
```

The interval is cleared on logout to avoid memory leaks and unnecessary API calls.

---

## Hosting — Why GitHub Pages

GitHub Pages serves static files (HTML, CSS, JavaScript) from a GitHub repository over HTTPS for free. Since the entire application is a single HTML file with no server-side logic, it is a perfect fit.

The alternative would be Netlify or Vercel, which also offer free static hosting. GitHub Pages was chosen because it requires no separate account beyond GitHub, which is already needed for version control.

---

## File Structure

```
project-tracker/
└── index.html    ← The entire application
```

One file. The HTML, CSS, and JavaScript are all in the same file. In a production project this would be split into separate files and bundled. For a single-page personal tool, keeping everything in one file makes deployment trivial — upload one file, done.

---

## Known Limitations

- PINs are visible in the page source. Anyone with the URL and source access can find them.
- Updates are not instant — there is up to a 10-second delay before the supervisor sees a change.
- No file attachments — text only.
- Tasks cannot be permanently deleted from the UI. This is intentional to preserve history.
- No email or push notifications. The supervisor must open the URL to see updates.

---

## What I Learned

Building this required understanding how REST APIs work at the HTTP level — constructing requests manually using `fetch` without relying on an SDK. It also required reasoning about data modeling decisions (when to use a separate table vs a JSON column), trade-offs in authentication approaches, and why certain "wrong" approaches are sometimes the pragmatic right choice for a given context and scale.
