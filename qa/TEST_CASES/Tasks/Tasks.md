### TC-01: Auto-open Create Task modal when board has no tasks
- **Preconditions:**
  1. User is logged in.
  2. Selected board has 0 tasks.
- **Steps:**
  1. Navigate to `/boards/:id/tasks` (via folder icon or `[Open Tasks]`).
- **Expected Result:** The Create Task modal opens automatically without manual clicks.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-02: Open Create Task modal via header "Create" button on Tasks page
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks`.
  2. Create Task modal is closed.
- **Steps:**
  1. Click the `[Create]` button in the top-right header.
- **Expected Result:** The Create Task modal opens (redirecting to `/boards/:id/tasks/create` if applicable) and is ready for task input.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-03: Display Kanban columns on Tasks page
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks`.
- **Steps:**
  1. Inspect the board task area.
- **Expected Result:** `Todos`, `In Progress`, and `Done` columns are visible and existing tasks render in their respective columns.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-04: Open Task Info page via eye icon
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks` with at least one task card.
- **Steps:**
  1. Click the blue eye (view) icon on the task card's action bar.
- **Expected Result:** Redirects to the `Task Info` page displaying the selected task's details without errors.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-05: Open Edit Task page via pencil icon
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks` with at least one task card.
- **Steps:**
  1. Click the pencil (edit) icon on the task card's action bar.
- **Expected Result:** Redirects to the Edit Task page with the prefilled form for the selected task.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-06: Open Task Info comments section via bubble icon
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks` with at least one task card.
- **Steps:**
  1. Click the speech-bubble icon on the task card's action bar.
- **Expected Result:** Redirects to the `Task Info` page showing existing comments.
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -

### TC-07: Delete task via trash icon (confirm with Yes)
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks` with at least one task card.
- **Steps:**
  1. Click the red trash (delete) icon on the task card's action bar.
  2. Confirm deletion in the confirmation popup (same pattern as board deletion).
- **Expected Result:** Task is removed from its column and does not reappear after page reload.
- **Priority:** Critical
- **Status:** Not Executed
- **Bug:** -

### TC-08: Move task from Todos to In Progress via arrow icon
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks` with a task in `Todos`.
- **Steps:**
  1. Click the `→` icon on the task card's action bar.
- **Expected Result:** Task moves to `In Progress`.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-09: Move task from In Progress to Todos via left arrow icon
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks` with a task in `In Progress`.
- **Steps:**
  1. Click the `←` icon on the task card's action bar.
- **Expected Result:** Task moves to `Todos`.
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -

### TC-10: Move task from In Progress to Done via right arrow icon
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks` with a task in `In Progress`.
- **Steps:**
  1. Click the `→` icon on the task card's action bar.
- **Expected Result:** Task moves to `Done`.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-11: Move task from Done to In Progress via left arrow icon
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks` with a task in `Done`.
- **Steps:**
  1. Click the `←` icon on the task card's action bar.
- **Expected Result:** Task moves to `In Progress`.
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -

### TC-12: Navigate back from Tasks page via "Came Back"
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks`.
- **Steps:**
  1. Click `Came Back`.
- **Expected Result:** User returns to `/boards` (or previous board view) without errors.
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -
