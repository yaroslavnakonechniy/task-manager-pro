# API Test Report — Task Manager Pro

- **Date:** 2026-12-28
- **Environment:** Render (`https://tasks-manager-67mi.onrender.com`)
- **Collection:** `qa/postman/Task-Manager-Pro-API.postman_collection.json`
- **Environment file:** `qa/postman/Render.postman_environment.json`
- **Raw run artifact:** `qa/reports/newman-report.json`

## Executive Summary (Latest Newman Run)
- **Iterations:** 1 executed, 0 failed
- **Requests:** 21 executed, 1 failed (`Comments / Update Comment` — empty URL)
- **Test scripts:** 19 executed, 4 failed
- **Pre-request scripts:** 5 executed, 0 failed
- **Assertions:** 32 total (27 passed, 5 failed; 10 failure entries in Newman summary)
- **Total duration:** 11.2s
- **Average response time:** 523ms (min: 221ms, max: 853ms, s.d.: 185ms)
- **Total data received:** ~4.51kB

## Scope & Module Results
- **Auth (3/3 passed):** `Sign In`, `Sign Up`, `Me` — session cookie verification and sensitive field exclusion passed.
- **Boards (5/5 passed):** `Create Board`, `Get Board`, `Get Boards By Id`, `Update Board`, `Delete Board` — full CRUD passed in order after `Auth`.
- **Tasks (6/6 passed):** `Create Task`, `Get Tasks by Board`, `Get Task by ID`, `Update Task`, `Update Task Workflow`, `Delete Task` — stabilized with fallback temporary board creation in `Create Task` pre-request (`201`) and teardown cleanup after `Delete Task` (`boardId` dependency issue resolved; OpenAPI workflow contract check passed).
- **Comments (0/5 passed — blocked):** `Create Comment`, `Get Comments by Task`, `Get Comments by Query`, `Update Comment`, `Delete Comment` — all steps failed due to known blockers.

## Summary of Findings
- **Auth / Boards / Tasks (core CRUD & workflow):** All end-to-end checks and contract assertions now pass consistently.
- **Comments — missing routes (`BUG-09`):** Production endpoints returned `404 Not Found` (and the exported collection still hits unprefixed `/comments` and `/tasks/{taskId}/comments` paths rather than `/api/v1/...`), preventing `commentId` from being saved.
- **Comments — broken request config (`BUG-10`):** `Update Comment` errored with `request url is empty`, causing a downstream `JSONError` in its test script.
- **Backend code risk:** `POST /api/v1/comments` still carries a `ReferenceError` risk (`STATUS_CODES.CREATED` instead of `Status.CREATED`) that will trigger `500` once routes are synced.

## How to Reproduce
```bash
npx newman run qa/postman/Task_Manager_Pro_API.postman_collection.json   
-e qa/postman/Render.postman_environment.json   
--env-var "baseUrl=https://tasks-manager-67mi.onrender.com"   
--reporters cli,json   
--reporter-json-export qa/reports/newman-report.json
