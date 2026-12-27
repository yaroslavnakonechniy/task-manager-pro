### TC-01: Create task with valid data
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks/create` (e.g. `/boards/9596ce3f-f5af-442d-9703-74a0c07438be/tasks/create`).
  2. `Create Task` modal is open.
- **Steps:**
  1. Enter `"Implement auth"` into `"TaskTitle"`.
  2. Enter `"Add login and register forms"` into `"TaskDescription"`.
  3. Keep `"Board"` selected (`Board#1`) or select the target board.
  4. Select a valid workflow status in `"TaskWorkflow"` (e.g., `Todos`).
  5. Click `[Create Task]`.
- **Expected Result:** Modal closes, request succeeds, and the new task appears in the selected column on `/boards/:id/tasks`.
- **Priority:** `Critical`
- **Status:** `PASSED`
- **Bug:** -

### TC-02: Verify default Board selection in Create Task modal
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks/create` (e.g. `/boards/9596ce3f-f5af-442d-9703-74a0c07438be/tasks/create`).
  2. `Create Task` modal is open.
- **Steps:**
  1. Inspect `"Board"` select field.
- **Expected Result:** `"Board"` is preselected with `Board#2`.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -

### TC-03: Create task with empty TaskTitle
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks/create` (e.g. `/boards/9596ce3f-f5af-442d-9703-74a0c07438be/tasks/create`).
  2. `Create Task` modal is open.
- **Steps:**
  1. Leave `"TaskTitle"` empty.
  2. Enter `"Test description"` into `"TaskDescription"`.
  3. Select a valid `"TaskWorkflow"`.
  4. Click `[Create Task]`.
- **Expected Result:** Submission is blocked and a required validation error is shown for `"TaskTitle"`.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-04: Create task with whitespace-only TaskTitle
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks/create` (e.g. `/boards/9596ce3f-f5af-442d-9703-74a0c07438be/tasks/create`).
  2. `Create Task` modal is open.
- **Steps:**
  1. Enter `"     "` into `"TaskTitle"`.
  2. Enter `"Test description"` into `"TaskDescription"`.
  3. Select a valid `"TaskWorkflow"`.
  4. Click `[Create Task]`.
- **Expected Result:** Whitespace-only `"TaskTitle"` is rejected and no task is created.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -

### TC-05: Create task with empty TaskDescription
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks/create` (e.g. `/boards/9596ce3f-f5af-442d-9703-74a0c07438be/tasks/create`).
  2. `Create Task` modal is open.
- **Steps:**
  1. Enter `"Implement auth"` into `"TaskTitle"`.
  2. Leave `"TaskDescription"` empty.
  3. Select a valid `"TaskWorkflow"`.
  4. Click `[Create Task]`.
- **Expected Result:** Submission is blocked and a required validation error is shown for `"TaskDescription"` (since the field is marked `*`).
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-06: Create task with whitespace-only TaskDescription
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks/create` (e.g. `/boards/9596ce3f-f5af-442d-9703-74a0c07438be/tasks/create`).
  2. `Create Task` modal is open.
- **Steps:**
  1. Enter `"Implement auth"` into `"TaskTitle"`.
  2. Enter `"   "` into `"TaskDescription"`.
  3. Select a valid `"TaskWorkflow"`.
  4. Click `[Create Task]`.
- **Expected Result:** Whitespace-only `"TaskDescription"` is rejected and no task is created.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -

### TC-07: Create task without selecting TaskWorkflow
- **Preconditions:**
  1. User is logged in and on `/boards/:id/tasks/create` (e.g. `/boards/9596ce3f-f5af-442d-9703-74a0c07438be/tasks/create`).
  2. `Create Task` modal is open.
- **Steps:**
  1. Enter `"Implement auth"` into `"TaskTitle"`.
  2. Enter `"Test description"` into `"TaskDescription"`.
  3. Leave `"TaskWorkflow"` unselected.
  4. Click `[Create Task]`.
- **Expected Result:** Submission is blocked and a required validation error is shown for `"TaskWorkflow"`.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-08: Close Create Task modal via "×" button
- **Preconditions:**
  1. User is logged in and `Create Task` modal is open.
- **Steps:**
  1. Enter partial values into `"TaskTitle"` and `"TaskDescription"`.
  2. Click the `×` close button in the top-right corner of the modal.
- **Expected Result:** Modal closes, no API request is sent, and no task is added to the board.
- **Priority:** `Low`
- **Status:** `PASSED`
- **Bug:** -
