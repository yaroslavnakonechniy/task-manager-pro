### TC-01: Open Comments view for a task
- **Preconditions:**
  1. User is logged in and has an existing task.
- **Steps:**
  1. Click the speech-bubble icon on a task card.
- **Expected Result:** User is redirected to `/tasks/:id/comments` and `Task Info` is displayed without errors.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-02: Display existing comments list
- **Preconditions:**
  1. User is logged in and on `/tasks/:id/comments` for a task with comments.
- **Steps:**
  1. Inspect the comments area.
- **Expected Result:** Existing comments are rendered with readable text and without debug/placeholder strings.
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -

### TC-03: Open Create Comment modal via "Add Comment"
- **Preconditions:**
  1. User is logged in and on `/tasks/:id/comments`.
- **Steps:**
  1. Click `[Add Comment]`.
- **Expected Result:** Create Comment modal opens (route `/tasks/:id/comments/create` if applicable) with `"CommentMessage"` ready for input.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-04: Navigate back from Comments page via "Back"
- **Preconditions:**
  1. User is logged in and on `/tasks/:id/comments`.
- **Steps:**
  1. Click `[Back]`.
- **Expected Result:** User returns to the tasks board (`/boards/:id/tasks`) or previous task view without errors.
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -
