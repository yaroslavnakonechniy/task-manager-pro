### TC-01: Display existing comments list
- **Preconditions:**
  1. User is logged in and on `/tasks/:id/comments` for a task with comments 
  (e.g. `/tasks/46b3620b-d238-4d28-bc98-ce81f5ab0fb8/comments`).
- **Steps:**
  1. Inspect the comments area.
- **Expected Result:** Existing comments are rendered with readable text and without debug/placeholder strings.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** `BUG-06`

### TC-02: Navigate back from Comments page via "Back"
- **Preconditions:**
  1. User is logged in and on `/tasks/:id/comments` for a task with comments 
  (e.g. `/tasks/46b3620b-d238-4d28-bc98-ce81f5ab0fb8/comments`).
- **Steps:**
  1. Click `[Back]`.
- **Expected Result:** User returns to the tasks board (`/boards/:id/tasks`) or previous task view without errors.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -
