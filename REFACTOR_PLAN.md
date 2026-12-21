# TODO App Refactor Plan

Decisions made so far for refactoring the single-file `index.html` app into a full-fledged project with a backend and database.

---

## 1. Backend & Database: Supabase (Free Plan)

- **Choice:** Supabase (PostgreSQL + Auth + Row-Level Security).
- **Why:**
  - No credit card required.
  - No daily read/write count caps.
  - Relational SQL database makes per-user data isolation (`user_id`) and exporting/backing up only your own data straightforward.
- **Free-Tier Limits to Keep in Mind:**
  - **Database storage:** 500 MB (switches to read-only if exceeded; avoid storing large files/images in the DB).
  - **Bandwidth (egress):** 10 GB/month total (5 GB cached + 5 GB uncached).
  - **Auth:** 50,000 Monthly Active Users (counted per unique user per month, not per login).
  - **Inactivity pause:** Free projects pause after 7 days with no activity. Data is not deleted and can be resumed from the Supabase dashboard for up to 1 year.

---

## 2. Data Isolation & Backups

- **Per-user isolation:** Use Supabase Auth + Row-Level Security (RLS) so each user can only read/write their own tasks.
- **Personal data preservation:** Keep a one-click **"Export my tasks (JSON)"** feature (continuing the `task-tracker-backup.json` workflow) so your own data is always portable and backed up locally even if the backend pauses or hits a free-tier limit due to traffic.

---

## 3. Save & Sync Behavior

- **Markdown & text edits:**
  - Auto-save (debounced) **1–2 seconds after typing stops**.
  - Force an **immediate save when exiting edit mode** if there are unsaved changes.
  - Show a subtle `"Saving..."` / `"Saved"` status indicator.
- **Single-click actions:** Save immediately on click (toggling task completion, adding a task, deleting a task).
- **Offline/drop safety net:** Keep in-progress edits in `localStorage` as a draft/cache so work isn't lost if the connection drops or the tab closes mid-save.

---

## 4. Frontend Stack: React + Vite + TypeScript

- **Choice:** React + Vite with TypeScript.
- **Why:** Fast local dev server, clean component structure for refactoring the single-file `index.html`, type safety for task/database models, and produces a static bundle that can be hosted anywhere for free.
- **Open detail:** Styling approach (e.g., plain CSS, Tailwind).

---

## 5. Hosting: Cloudflare Pages (Free Plan)

- **Choice:** Cloudflare Pages connected to the GitHub repository.
- **Why:** Free with unlimited bandwidth, automatic builds/deploys on push (`npm run build` -> `dist`), and straightforward environment variable management for Supabase keys.

---

## 6. Authentication: Supabase Auth (OAuth 2.0)

- **Choice:** Supabase built-in OAuth 2.0 flow.
- **Why:** Handles user sessions and provides `user_id` directly to Postgres Row-Level Security without needing a separate auth server.
- **Open detail:** Which OAuth provider(s) to enable (e.g., Google, GitHub, or both).

---

## 7. Database Schema: Two-Table Design

- **Choice:** Split lightweight task metadata from markdown details:
  1. `tasks`: Lightweight list fields (`id`, `user_id`, `title`, `completed`, timestamps, etc.) so the main list loads fast.
  2. `task_details`: Markdown content referenced by `task_id`, fetched only when a user opens/edits a task.
- **Open detail:** Exact column list to be finalized by reviewing `task-tracker-backup.json` / `index.html`.

---

## 8. Data Migration & Pause Policy

- **Data migration:** Import existing `task-tracker-backup.json` into Supabase; missing fields can be defaulted or left empty.
- **7-day inactivity pause:** Ignored—manual resume from the Supabase dashboard is fine.

---

## 9. Still to Decide (Remaining Details)

- [x] **Frontend stack** — React + Vite + TypeScript *(styling approach TBD: keep existing CSS vs. Tailwind/CSS Modules)*
- [x] **Hosting** — Cloudflare Pages
- [x] **Auth flow** — Supabase OAuth 2.0 *(provider(s) TBD: Google, GitHub, etc.)*
- [x] **Database schema** — 2 tables (`tasks` + `task_details`) *(exact columns TBD from `task-tracker-backup.json`)*
- [x] **Data migration** — JSON import with defaults for missing fields
- [x] **7-day pause handling** — Manual resume
