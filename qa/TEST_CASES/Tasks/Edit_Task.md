### TC-01: Open Edit Task page with prefilled data
- **Preconditions:**
  1. User is logged in and has an existing task (e.g., `вава`).
- **Steps:**
  1. Click the pencil icon on a task card or `[Edit Task]` on `/tasks/:id`.
- **Expected Result:** User is redirected to `/tasks/:id/edit`, and `"TaskTitle"` and `"TaskDescription"` are prefilled with the current task values.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-02: Update task with valid TaskTitle and TaskDescription
- **Preconditions:**
  1. User is logged in and on `/tasks/:id/edit`.
- **Steps:**
  1. Update `"TaskTitle"` to `"Updated task title"`.
  2. Update `"TaskDescription"` to `"Updated task description"`.
  3. Click `[Save]`.
- **Expected Result:** Save request succeeds, confirmation message `"Task updated successfully"` is displayed, user is redirected (e.g., to `/tasks/:id` or `/boards/:id/tasks`), and updated values persist after page reload.
- **Priority:** Critical
- **Status:** Not Executed
- **Bug:** -

### TC-03: Update task with empty TaskTitle
- **Preconditions:**
  1. User is logged in and on `/tasks/:id/edit`.
- **Steps:**
  1. Clear `"TaskTitle"` so it is empty.
  2. Click `[Save]`.
- **Expected Result:** Submission is blocked and a required validation error is shown for `"TaskTitle"`.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-04: Update task with whitespace-only TaskTitle
- **Preconditions:**
  1. User is logged in and on `/tasks/:id/edit`.
- **Steps:**
  1. Replace `"TaskTitle"` with `"   "`.
  2. Click `[Save]`.
- **Expected Result:** Whitespace-only `"TaskTitle"` is rejected and existing task data is not overwritten.
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -

### TC-05: Update task with empty TaskDescription
- **Preconditions:**
  1. User is logged in and on `/tasks/:id/edit`.
- **Steps:**
  1. Clear `"TaskDescription"` so it is empty.
  2. Click `[Save]`.
- **Expected Result:** Submission is blocked and a required validation error is shown for `"TaskDescription"` (since the field is marked `*`).
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-06: Update task with whitespace-only TaskDescription
- **Preconditions:**
  1. User is logged in and on `/tasks/:id/edit`.
- **Steps:**
  1. Replace `"TaskDescription"` with `"   "`.
  2. Click `[Save]`.
- **Expected Result:** Whitespace-only `"TaskDescription"` is rejected and existing task data is not overwritten.
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -

