# QA Documentation — Task Manager Pro API

Автоматизоване та ручне тестування API `Task Manager Pro` (середовище Render).

## Structure
- `API_TEST_REPORT.md` — звіт за останнім прогоном Newman (метрики, статус модулів, знайдені проблеми).
- `BUG_REPORTS.md` — опис відомих дефектів (`BUG-09`, `BUG-10` та інші).
- `postman/Task_Manager_Pro_API.postman_collection.json` — Postman-колекція (`Auth` → `Boards` → `Tasks` → `Comments`).
- `postman/Render.postman_environment.json` — environment для прогону проти Render.
- `reports/newman-report.json` — сирий JSON-артефакт останнього прогону.

## Prerequisites
- Node.js (для запуску `npx newman`)

## How to Run Tests
```bash
npx newman run qa/postman/Task_Manager_Pro_API.postman_collection.json \
  -e qa/postman/Render.postman_environment.json \
  --env-var "baseUrl=[https://tasks-manager-67mi.onrender.com](https://tasks-manager-67mi.onrender.com)" \
  --reporters cli,json \
  --reporter-json-export qa/reports/newman-report.json
  