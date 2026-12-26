### TC-01: Open Edit Board page with prefilled data
- **Preconditions:**
  1. User is logged in and on `/boards` with at least one board (e.g., `Board#1`).
- **Steps:**
  1. Click the pencil (edit) icon on the board card or `[Edit Board]` on `/boards/:id`.
- **Expected Result:** User is redirected to `/boards/:id/edit`, and `"BoardName"` and `"Description"` are prefilled with the current board values.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-02: Update board with valid BoardName and Description
- **Preconditions:**
  1. User is logged in and on `/boards/:id/edit`.
- **Steps:**
  1. Update `"BoardName"` to `"Board#1 Updated"`.
  2. Update `"Description"` to `"Updated tasks description"`.
  3. Click `[Submit]`.
- **Expected Result:** Update request succeeds, user is redirected (e.g., to  `/boards/:id`), and updated values persist after page reload.
- **Priority:** Critical
- **Status:** Not Executed
- **Bug:** -

### TC-03: Update board with empty BoardName
- **Preconditions:**
  1. User is logged in and on `/boards/:id/edit`.
- **Steps:**
  1. Clear `"BoardName"` so it is empty.
  2. Click `[Submit]`.
- **Expected Result:** Submission is blocked and a required validation error is shown for `"BoardName"`.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-04: Update board with whitespace-only BoardName
- **Preconditions:**
  1. User is logged in and on `/boards/:id/edit`.
- **Steps:**
  1. Replace `"BoardName"` with `"   "`.
  2. Click `[Submit]`.
- **Expected Result:** Whitespace-only `"BoardName"` is rejected and existing board data is not overwritten.
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -

### TC-05: Update board with empty Description
- **Preconditions:**
  1. User is logged in and on `/boards/:id/edit`.
- **Steps:**
  1. Clear `"Description"` so it is empty.
  2. Click `[Submit]`.
- **Expected Result:** Submission is blocked and a required validation error is shown for `"Description"` (since the field is marked `*`).
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-06: Update board with whitespace-only Description
- **Preconditions:**
  1. User is logged in and on `/boards/:id/edit`.
- **Steps:**
  1. Replace `"Description"` with `"   "`.
  2. Click `[Submit]`.
- **Expected Result:** Whitespace-only `"Description"` is rejected and existing board data is not overwritten.
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -

### TC-07: Discard edits on browser Back / reload
- **Preconditions:**
  1. User is logged in and on `/boards/:id/edit`.
- **Steps:**
  1. Modify `"BoardName"` and `"Description"` without clicking `[Submit]`.
  2. Reload the page or navigate back.
- **Expected Result:** Unsaved changes are not persisted and the board retains its previous values.
- **Priority:** Low
- **Status:** Not Executed
- **Bug:** -
