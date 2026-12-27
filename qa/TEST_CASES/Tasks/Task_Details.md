### TC-01: Display Task Info on details page
- **Preconditions:**
  1. User is logged in.
  2. User on `/boards/:id/tasks` (e.g. `boards/9596ce3f-f5af-442d-9703-74a0c07438be/tasks/`).
- **Steps:**
  1. Click on the `eye` icon in task card.
  1. Inspect the `Task Info` section.
- **Expected Result:** The Task Details page is displayed with the `Task Info` section showing `TaskTitle`, `TaskWorkflow`, and `TaskDescription` matching the selected task, along with action buttons: `[Edit Task]`, `[Add Comment]`, `[Delete Task]`, and `[Back]`.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-02: Navigate to Edit Task from details page
- **Preconditions:**
  1. User is logged in .
  2. User on `/tasks/:id` (e.g. `/tasks/46b3620b-d238-4d28-bc98-ce81f5ab0fb8`).
- **Steps:**
  1. Click `[Edit Task]`.
- **Expected Result:** User is redirected to the Edit Task page/form for the selected task with prefilled fields.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-03: Open Add Comment flow from details page
- **Preconditions:**
  1. User is logged in .
  2. User on `/tasks/:id` (e.g. `/tasks/46b3620b-d238-4d28-bc98-ce81f5ab0fb8`).
- **Steps:**
  1. Click `[Add Comment]`.
- **Expected Result:** Create Comment modal/form opens without errors.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-04: Delete task from details page (confirm with Yes)
- **Preconditions:**
  1. User is logged in .
  2. User on `/tasks/:id` (e.g. `/tasks/46b3620b-d238-4d28-bc98-ce81f5ab0fb8`).
- **Steps:**
  1. Click `[Delete Task]`.
  2. Confirm deletion in the confirmation popup (`Yes`).
- **Expected Result:** Task is deleted, user is redirected away from `/tasks/:id`, and the task does not reappear after reload.
- **Priority:** `Critical`
- **Status:** `PASSED`
- **Bug:** -

### TC-05: Cancel task deletion from details page (click No)
- **Preconditions:**
  1. User is logged in .
  2. User on `/tasks/:id` (e.g. `/tasks/46b3620b-d238-4d28-bc98-ce81f5ab0fb8`).
- **Steps:**
  1. Click `[Delete Task]`.
  2. Cancel deletion in the confirmation popup (`No`).
- **Expected Result:** Popup closes, no delete request is sent, user stays on `/tasks/:id`, and the task remains intact.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -

### TC-06: Navigate back from Task Info via "Back" button
- **Preconditions:**
  1. User is logged in .
  2. User on `/tasks/:id` (e.g. `/tasks/46b3620b-d238-4d28-bc98-ce81f5ab0fb8`).
- **Steps:**
  1. Click `[Back]`.
- **Expected Result:** User returns to the board's tasks view (`/boards/:id/tasks`) without errors.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -
