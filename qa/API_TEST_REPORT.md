# QA Documentation — Task Manager Pro API

Automated and manual API testing for `Task Manager Pro` (Render environment).

## Structure
- `API_TEST_REPORT.md` — latest Newman run report (metrics, module status, findings).
- `BUG_REPORTS.md` — documented defects (`BUG-09`, `BUG-10`, and others).
- `postman/Task_Manager_Pro_API.postman_collection.json` — Postman collection (`Auth` → `Boards` → `Tasks` → `Comments`).
- `postman/Render.postman_environment.json` — environment file for Render.
- `reports/newman-report.json` — raw JSON artifact from the latest run.

## Prerequisites
- Node.js (to run `npx newman`)

## How to Run Tests
```bash
npx newman run qa/postman/Task_Manager_Pro_API.postman_collection.json \
  -e qa/postman/Render.postman_environment.json \
  --env-var "baseUrl=[https://tasks-manager-67mi.onrender.com](https://tasks-manager-67mi.onrender.com)" \
  --reporters cli,json \
  --reporter-json-export qa/reports/newman-report.json
  