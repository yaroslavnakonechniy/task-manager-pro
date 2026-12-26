### TC-01: Auto-open create board modal for user with no boards
- **Preconditions:**
  1. User is logged in.
  2. User has 0 boards.
- **Steps:**
  1. Navigate to `/boards`.
- **Expected Result:** The Create Board modal opens automatically without manual clicks.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-02: Open Create Board modal via header "Create" button
- **Preconditions:**
  1. User is logged in and on `/boards`.
  2. Create Board modal is closed.
- **Steps:**
  1. Click the `[Create]` button in the top-right header.
- **Expected Result:** The Create Board modal opens and is ready for input.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-03: View board via card eye icon
- **Preconditions:**
  1. User is logged in and on `/boards` with at least one board card (e.g., `Board#1`).
- **Steps:**
  1. Click the blue eye (view) icon on the board card's action bar.
- **Expected Result:** The board view opens without errors and displays the selected board's details.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-04: Redirect to Edit Board page via card pencil icon
- **Preconditions:**
  1. User is logged in and on `/boards` with at least one board card.
- **Steps:**
  1. Click the pencil (edit) icon on the board card's action bar.
- **Expected Result:** User is redirected to the board edit page for the selected board.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-05: Redirect to Tasks page via card folder icon
- **Preconditions:**
  1. User is logged in and on `/boards` with at least one board card.
- **Steps:**
  1. Click the folder (tasks) icon on the board card's action bar.
- **Expected Result:** User is redirected to the tasks page for the selected board.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-06: Delete board via card trash icon (confirm with Yes)
- **Preconditions:**
  1. User is logged in and on `/boards` with at least one board card.
- **Steps:**
  1. Click the red trash (delete) icon on the board card's action bar.
  2. Click `Yes` in the confirmation popup.
- **Expected Result:** Confirmation popup with `No` / `Yes` options is displayed; after clicking `Yes`, the board card is removed from `/boards` and does not reappear after page reload.
- **Priority:** Critical
- **Status:** Not Executed
- **Bug:** -

### TC-07: Cancel board deletion via confirmation popup (No)
- **Preconditions:**
  1. User is logged in and on `/boards` with at least one board card.
- **Steps:**
  1. Click the red trash (delete) icon on the board card's action bar.
  2. Click `No` in the confirmation popup.
- **Expected Result:** Confirmation popup closes, no delete request is executed, and the board card remains on `/boards`.
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -

### TC-08: Verify loading spinner alignment on Boards page
- **Preconditions:**
  1. User is logged in.
  2. Network throttling is enabled (e.g., Slow 3G) or page is loading data from the server.
- **Steps:**
  1. Navigate to `/boards` (or reload the page).
  2. Observe the loading spinner while boards are being fetched.
- **Expected Result:** The loading spinner is horizontally and vertically centered within the main content area.
- **Priority:** Low
- **Status:** `FAIL`
- **Bug:** `BUG-XX`