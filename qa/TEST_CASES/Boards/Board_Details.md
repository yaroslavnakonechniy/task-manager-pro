### TC-01: Display Board Info on details page
- **Preconditions:**
  1. User is logged in.
  2. User opened a board details page via the card eye icon (`/boards/:id`).
- **Steps:**
  1. Verify the `Board Info` section.
- **Expected Result:** `BoardName`, `BoardId`, `BoardDescription`, and `AuthorId` match the selected board.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-02: Navigate back to Boards list via "Back" button
- **Preconditions:**
  1. User is logged in and on `/boards/:id`.
- **Steps:**
  1. Click `[Back]`.
- **Expected Result:** User returns to `/boards` without errors.
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -

### TC-03: Open tasks view via "Open Tasks" button
- **Preconditions:**
  1. User is logged in and on `/boards/:id`.
- **Steps:**
  1. Click `[Open Tasks]`.
- **Expected Result:** User is navigated to the tasks page/view for the selected board.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-04: Trigger Edit Board flow from details page
- **Preconditions:**
  1. User is logged in and on `/boards/:id`.
- **Steps:**
  1. Click `[Edit Board]`.
- **Expected Result:** Edit Board page opens for the current board.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-05: Delete board from details page (confirm with Yes)
- **Preconditions:**
  1. User is logged in and on `/boards/:id`.
- **Steps:**
  1. Click `[Delete Board]`.
  2. In the confirmation popup (`"Delete Board?"` / `"Are you sure you want to delete this Board?"`), click `[Yes]`.
- **Expected Result:** Board is deleted, user is redirected away from `/boards/:id` (e.g., to `/boards`), and the board does not reappear after page reload.
- **Priority:** Critical
- **Status:** Not Executed
- **Bug:** -

### TC-06: Cancel board deletion from details page (click No)
- **Preconditions:**
  1. User is logged in and on `/boards/:id`.
- **Steps:**
  1. Click `[Delete Board]`.
  2. In the confirmation popup (`"Delete Board?"` / `"Are you sure you want to delete this Board?"`), click `[No]`.
- **Expected Result:** Popup closes, no delete request is sent, user remains on `/boards/:id`, and the board stays intact.
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -

