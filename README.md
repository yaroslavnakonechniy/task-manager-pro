# Task Manager Pro

A full-stack Task Management application built with React, TypeScript, Vite, and Ant Design on the frontend, paired with a backend API service and a Postman/Newman QA test suite.

- **Live Demo (Frontend):** [https://tasks-manager-frontend-iv2e.onrender.com](https://tasks-manager-frontend-iv2e.onrender.com)
- **API Base URL (Backend):** `https://tasks-manager-67mi.onrender.com`
- **QA Documentation:** [qa/README.md](qa/README.md) · [qa/API_TEST_REPORT.md](qa/API_TEST_REPORT.md) · [qa/BUG_REPORTS.md](qa/BUG_REPORTS.md)

---

## 🛠️ Tech Stack

- **Frontend:** React, TypeScript, Vite, Sass, Ant Design (`antd`, `@ant-design/icons`), Redux Toolkit, React Redux, React Router DOM
- **Backend:** Node.js API service (`server/`)
- **QA & API Testing:** Postman collections, Newman CLI runner, JSON run artifacts (`qa/`)

---

## 📂 Repository Structure

```text
.
├── client/               # Frontend application (FSD-inspired React + TypeScript)
│   └── src/
│       ├── app/          # API setup (baseApi) and Redux store
│       ├── features/     # auth, boards, comments, tasks modules
│       ├── hooks/        # Reusable custom React hooks
│       ├── interfaces/   # API model TypeScript interfaces
│       ├── layouts/      # Header, Footer, Main Layout
│       ├── router/       # Route definitions
│       └── types/        # Local component/prop types
├── server/               # Backend API service
├── qa/                   # QA docs, Postman collection, Render environment, Newman reports
│   ├── README.md
│   ├── API_TEST_REPORT.md
│   ├── BUG_REPORTS.md
│   ├── postman/
│   └── reports/
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone [https://github.com/yaroslavnakonechniy/task-manager-pro.git](https://github.com/yaroslavnakonechniy/task-manager-pro.git)
cd task-manager-pro
```

### 2. Install dependencies

Install dependencies inside the workspace(s) you plan to run:

```bash
cd client && npm install
cd ../server && npm install
```

### 3. Run the application

Start the backend and frontend in separate terminals (adjust script names if they differ in your `package.json`):

```bash
# Backend API
cd server && npm run dev

# Frontend dev server
cd client && npm run dev
```

### 4. Run API tests (Newman)

```bash
npx newman run qa/postman/Task_Manager_Pro_API.postman_collection.json \
  -e qa/postman/Render.postman_environment.json \
  --env-var "baseUrl=[https://tasks-manager-67mi.onrender.com](https://tasks-manager-67mi.onrender.com)" \
  --reporters cli,json \
  --reporter-json-export qa/reports/newman-report.json
```

---

## 💡 Key Features

- 🔐 **Auth:** Session-based authentication flows and protected routes.
- 📋 **Boards:** Create, read, update, and delete boards.
- ⚡ **Tasks:** Column/workflow progression tracking and task CRUD.
- 💬 **Comments:** Task comment endpoints and UI flows (see `qa/BUG_REPORTS.md` for known blockers).
- 🧪 **QA Suite:** Automated Newman regression run and documented API test report in `qa/`.
