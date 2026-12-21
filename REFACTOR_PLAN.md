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

## 4. Still to Decide (Next Discussions)

- [ ] **Frontend stack** (e.g., modular vanilla JS vs. Vite + React/TypeScript)
- [ ] **Hosting** (e.g., GitHub Pages, Vercel, Cloudflare Pages, Netlify)
- [ ] **Auth flow** (email/password, magic link, OAuth)
- [ ] **Database schema** (tables for tasks, markdown details, tags/categories, etc.)
- [ ] **Data migration** (importing existing `task-tracker-backup.json` into Supabase)
- [ ] **7-day pause handling** (accept manual resume vs. scheduled keep-alive)
