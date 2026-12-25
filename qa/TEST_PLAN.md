# TEST_PLAN.md — Task Manager (`task-manager-pro`)

## 1. Objective & Audit Context
* **Objective:** Conduct a structured STLC-based QA audit of the Task Manager web application, separate documented expectations from actual behavior, verify core flows, and prepare portfolio artifacts (`qa/TEST_PLAN.md`, `qa/TEST_CASES.md`, `qa/BUG_REPORTS.md`, `qa/TEST_SUMMARY.md`).
* **Repository:** `git@github.com:yaroslavnakonechniy/task-manager-pro.git` (monorepo with `client/` and `server/`; legacy `lesson-48` references in older docs are tracked as mismatches).
* **Target URL:** `https://tasks-manager-frontend-iv2e.onrender.com` (also verify the `lesson-48-black.vercel.app` link in the GitHub About section).
* **Date:** December 25, 2026
* **Audit Note:** Performed by the project author without a formal SRS/BRD; requirements are treated as a *Reverse-Engineered Scope* with explicit separation between assumptions and observed facts.

## 2. Environment & Infrastructure Risks
* **Client & Tools:** Desktop browser, DevTools (`Network`, `Console`, `Application/Storage`), API client (e.g., Postman) if needed.
* **Backend & DB:** Render + MongoDB Atlas.
* **Environment Caveats:** Free-tier cold starts, temporary `503` responses, paused clusters, or access restrictions must be recorded separately from application bugs.

## 3. Reverse-Engineered Scope (Assumptions & Intended Behavior)
* **Authentication:** Sign up, sign in, sign out (`Log out`), `ProtectedRoute` enforcement, direct URL checks, and browser `Back` behavior.
* **Boards:** View board list (`/boards`), create board via header `Create` modal (`/boards/create`), open board tasks, edit/delete actions (subject to verification).
* **Tasks & Kanban:** Columns `Todos`, `In Progress`, `Done` (`/boards/:boardId/tasks`), create task modal (`/boards/:boardId/tasks/create`), task details (`/tasks/:taskId`), edit form (`/tasks/:taskId/edit`), drag-and-drop transitions across columns (plus arrow controls `←` / `→` where present), and deletion.
* **Board View Layout (Intended):** On `/boards/:boardId/tasks`, Kanban columns render at the top, the boards list renders below them, and the `Came Back` label is part of the current screen design.
* **Edit Task Layout (Intended):** On `/tasks/:taskId/edit`, rendering the `Task Info` block and action bar below the edit form is intentional.
* **Comments:** Adding comments to a task (`/tasks/:taskId/comments/create`) and displaying them inside task details (currently reported as broken/failing).

## 4. Documentation vs. Reality (Baseline Mismatches)
| Area | README / Claim | Observed Behavior | QA Action |
| :--- | :--- | :--- | :--- |
| Comments | Threaded comments inside task details | Adding comments does not work / fails to display or persist | Log as a functional defect (High/Medium) and verify via DevTools |
| Auth & state | Redux Toolkit / RTK Query + context auth notes | Needs verification for state desync after `Log out` and `F5` | Cover in high-risk checklist |
| Repo & links | `lesson-48`, local mock DB, `feachers/` folder | `task-manager-pro` (`client`/`server`), Render, Vercel link in About | Update QA docs and verify live URLs |

## 5. In Scope & Out of Scope
* **In Scope:**
  * Auth flows, `ProtectedRoute`, session persistence after `F5`, and `Log out`.
  * CRUD operations and reload (`F5`) persistence for boards, tasks, and comments.
  * Drag-and-drop column transitions (`Todos` ↔ `In Progress` ↔ `Done`) and default `Board` selection when creating tasks.
  * Routing, modal open/close/reload behavior (`×`, `Esc`, `F5`), and state sync after saving edits.
  * Required-field validation, API response status codes, and `Console`/`Network` errors.
* **Out of Scope:**
  * Load/stress testing and deep penetration testing.
  * Full source-code audit, database index reviews, and migration verification.
  * Exhaustive cross-device/cross-browser matrix (spot checks only).

## 6. Risk Matrix & Prioritization
* **High:** Broken comment creation/persistence; broken `ProtectedRoute` or cross-user data exposure; data loss on CRUD or `F5`.
* **Medium:** Default board mismatch in `Create Task`; reload/dismiss behavior on modal routes; stale `Task Info` values after saving edits.
* **Low:** Copy typos (`Create Coment`), debug/raw strings (`you on comments page`), raw field labels (`TaskTitle`, `TaskWorkflow`, `BoardName`), inconsistent card heights, and button label mismatches.

## 7. Decomposition & Test Design Techniques
* **Auth & Session:** Equivalence Partitioning (valid/invalid credentials), State Transition (`Guest` → `Authenticated` → `Logged Out`).
* **Boards (`/boards`, `/boards/create`):** CRUD + `F5`, Boundary Value Analysis (empty/long names), Negative Testing (cancel/confirm delete).
* **Tasks & Kanban (`/boards/:boardId/tasks`, `/tasks/:taskId`, `/tasks/:taskId/edit`):** State Transition (`Todos` ↔ `In Progress` ↔ `Done`) via drag-and-drop (and arrow controls), Cross-Board `boardId` check, Decision Table (required fields, save/cancel, `Task Info` sync).
* **Comments (`/tasks/:taskId/comments/create`):** Negative Testing (empty submit), Integration & Persistence (request status, visibility, counter after `Submit` and `F5`).
* **Navigation & UI:** Route/Reload matrix, Error Guessing (direct URLs, `×`, `Esc`, browser `Back`).

## 8. Entry, Exit & Closure Criteria
* **Entry:** Application reachable, database awake after cold start, test account ready, DevTools open.
* **Exit:** All high-risk smoke/CRUD checks executed; Blocker/High defects logged with steps, status codes, and evidence; limitations documented.
* **Closure:** Publish `qa/TEST_CASES.md`, `qa/BUG_REPORTS.md`, and `qa/TEST_SUMMARY.md` (`Passed`/`Failed`/`Blocked` counts, open risks, release recommendation).
