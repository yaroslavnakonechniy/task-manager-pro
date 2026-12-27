### TC-01: Update task with valid TaskTitle and TaskDescription
- **Preconditions:**
  1. User is logged in.
  2. User on Edit Task Page `/tasks/:id/edit` (e.g. `/tasks/46b3620b-d238-4d28-bc98-ce81f5ab0fb8/edit`).
- **Steps:**
  1. Update `"TaskTitle"` to `"Updated task title"`.
  2. Update `"TaskDescription"` to `"Updated task description"`.
  3. Click `[Save]`.
- **Expected Result:** Save request succeeds, confirmation message `"Task updated successfully"` is displayed, user is redirected (e.g., to `/tasks/:id` or `/boards/:id/tasks`), and updated values persist after page reload.
- **Priority:** `Critical`
- **Status:** `PASSED`
- **Bug:** -

### TC-02: Update task with empty TaskTitle
- **Preconditions:**
  1. User is logged in.
  2. User on Edit Task Page `/tasks/:id/edit` (e.g. `/tasks/46b3620b-d238-4d28-bc98-ce81f5ab0fb8/edit`).
- **Steps:**
  1. Clear `"TaskTitle"` so it is empty.
  2. Stay the same `"TaskDescription"` value.
  3. Click `[Save]`.
- **Expected Result:** Submission is blocked and a required validation error is shown for `"TaskTitle"`.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-03: Update task with whitespace-only TaskTitle
- **Preconditions:**
  1. User is logged in.
  2. User on Edit Task Page `/tasks/:id/edit` (e.g. `/tasks/46b3620b-d238-4d28-bc98-ce81f5ab0fb8/edit`).
- **Steps:**
  1. Replace `"TaskTitle"` with `"      "`.
  2. Stay the same `"TaskDescription"` value.
  3. Click `[Save]`.
- **Expected Result:** Whitespace-only `"TaskTitle"` is rejected and existing task data is not overwritten.
- **Priority:** `Medium`
- **Status:** `FAILED`
- **Bug:** - `BUG-04`

### TC-04: Update task with empty TaskDescription
- **Preconditions:**
  1. User is logged in.
  2. User on Edit Task Page `/tasks/:id/edit` (e.g. `/tasks/46b3620b-d238-4d28-bc98-ce81f5ab0fb8/edit`).
- **Steps:**
  1. Clear `"TaskDescription"` so it is empty.
  2. Stay the same `"TaskTitle"` value.
  3. Click `[Save]`.
- **Expected Result:** Submission is blocked and a required validation error is shown for `"TaskDescription"` (since the field is marked `*`).
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-05: Update task with whitespace-only TaskDescription
- **Preconditions:**
  1. User is logged in.
  2. User on Edit Task Page `/tasks/:id/edit` (e.g. `/tasks/46b3620b-d238-4d28-bc98-ce81f5ab0fb8/edit`).
- **Steps:**
  1. Replace `"TaskDescription"` with `"      "`.
  2. Stay the same `"TaskTitle"` value.
  3. Click `[Save]`.
- **Expected Result:** Whitespace-only `"TaskDescription"` is rejected and existing task data is not overwritten.
- **Priority:** `Medium`
- **Status:** `FAILED`
- **Bug:** `BUG-05`

