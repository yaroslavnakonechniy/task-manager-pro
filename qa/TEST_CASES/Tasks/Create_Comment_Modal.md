### TC-01: Create comment with valid CommentMessage
- **Preconditions:**
  1. User is logged in and Create Comment modal is open.
- **Steps:**
  1. Enter `"Looks good, ready for QA"` into `"CommentMessage"`.
  2. Click `[Submit]`.
- **Expected Result:** Request succeeds, modal closes, and the new comment appears in the comments list and persists after page reload.
- **Priority:** Critical
- **Status:** Not Executed
- **Bug:** -

### TC-02: Create comment with empty CommentMessage
- **Preconditions:**
  1. User is logged in and Create Comment modal is open.
- **Steps:**
  1. Leave `"CommentMessage"` empty.
  2. Click `[Submit]`.
- **Expected Result:** Submission is blocked and a required validation error is shown for `"CommentMessage"`.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-03: Create comment with whitespace-only CommentMessage
- **Preconditions:**
  1. User is logged in and Create Comment modal is open.
- **Steps:**
  1. Enter `"   "` into `"CommentMessage"`.
  2. Click `[Submit]`.
- **Expected Result:** Whitespace-only `"CommentMessage"` is rejected and no comment is created.
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -

### TC-04: Close Create Comment modal via "×" button
- **Preconditions:**
  1. User is logged in and Create Comment modal is open.
- **Steps:**
  1. Enter partial text into `"CommentMessage"`.
  2. Click `×` in the top-right corner of the modal.
- **Expected Result:** Modal closes, no comment request is sent, and the comments list remains unchanged.
- **Priority:** Low
- **Status:** Not Executed
- **Bug:** -
