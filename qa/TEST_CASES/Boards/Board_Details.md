### TC-01: Display Board Info on details page
- **Preconditions:**
  1. User is logged in and on `/boards`.
- **Steps:**
  1. Find a Board Card.
  2. Click on the 'eye' button.
  3. Verify the `Board Info` section.
- **Expected Result:** `BoardName`, `BoardId`, `BoardDescription`, and `AuthorId` match the selected board. Action buttons (`Edit Board`, `Delete Board`, `Back`, `Open Tasks`) are displayed below `Board Info`, and the list of board cards (with view, edit, open/folder, and delete action icons) is rendered below them.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-02: Navigate back to Boards list via "Back" button
- **Preconditions:**
  1. User is logged in and on `/boards`.
- **Steps:**
  1. Find a Board Card.
  2. Click on the `[eye]` button.
  3. Click `[Back]`.
- **Expected Result:** User returns to `/boards` without errors, and the boards list is displayed.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -

### TC-03: Open tasks view via "Open Tasks" button
- **Preconditions:**
  1. User is logged in and on `/boards/:id`.
- **Steps:**
  1. Find a Board Card.
  2. Click on the `[eye]` button.
  3. Click on the `[Open Tasks]` button.
- **Expected Result:** User is navigated to the tasks page/view for the selected board.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-04: Trigger Edit Board flow from details page
- **Preconditions:**
  1. User is logged in and on `/boards/:id`.
- **Steps:**
  1. Find a Board Card.
  2. Click on the `[eye]` button.
  3. Click on the `[Edit Board]` button.
- **Expected Result:** Edit Board page opens for the current board.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-05: Delete board from details page (confirm with Yes)
- **Preconditions:**
  1. User is logged in and on `/boards/:id`.
- **Steps:**
  1. Find a Board Card.
  2. Click on the `[eye]` button.
  3. Click on the `[trash]` button.
  4. In the confirmation popup (`"Delete Board?"` / `"Are you sure you want to delete this Board?"`), click `[Yes]`.
- **Expected Result:** Board is deleted.
- **Priority:** `Critical`
- **Status:** `PASSED`
- **Bug:** -

### TC-06: Cancel board deletion from details page (click No)
- **Preconditions:**
  1. User is logged in and on `/boards/:id`.
- **Steps:**
  1. Find a Board Card.
  2. Click on the `[eye]` button.
  3. Click on the `[trash]` button.
  4. In the confirmation popup (`"Delete Board?"` / `"Are you sure you want to delete this Board?"`), click `[No]`.
- **Expected Result:** Popup closes, no delete request is sent.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -
