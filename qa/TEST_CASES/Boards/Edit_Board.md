### TC-01: Update board with valid BoardName and Description
- **Preconditions:**
  1. User is logged in.
  2. User on `/boards` with at least one board (e.g., `Board#1`)
- **Steps:**
  1. Click the pencil (edit) icon on the board card.
  2. Update `"BoardName"` to `"Board#1 Updated"`.
  3. Update `"Description"` to `"Updated tasks description"`.
  4. Click `[Submit]`.
- **Expected Result:** Update request succeeds with massage `"Board updated successfully"`, user is redirected (e.g., to  `/boards/:id`), and updated values persist after page reload.
- **Priority:** `Critical`
- **Status:** `PASSED`
- **Bug:** -

### TC-02: Update board with empty BoardName
- **Preconditions:**
  1. User is logged in.
  2. User on `/boards` with at least one board (e.g., `Board#1`).
- **Steps:**
  1. Click the pencil (edit) icon on the board card.
  2. Clear `"BoardName"` so it is empty.
  3. Satay the same `"Description"` value.
  4. Click `[Submit]`.
- **Expected Result:** Submission is blocked and a required validation error is shown for `"BoardName"`.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-03: Update board with whitespace-only BoardName
- **Preconditions:**
  1. User is logged in.
  2. User on `/boards` with at least one board (e.g., `Board#1`).
- **Steps:**
  1. Click the pencil (edit) icon on the board card.
  2. Replace `"BoardName"` with `"   "`.
  3. Satay the same `"Description"` value.
  4. Click `[Submit]`.
- **Expected Result:** Whitespace-only `"BoardName"` is rejected and existing board data is not overwritten.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -

### TC-04: Update board with empty Description
- **Preconditions:**
  1. User is logged in.
  2. User on `/boards` with at least one board (e.g., `Board#1`).
- **Steps:**
  1. Click the pencil (edit) icon on the board card.
  2. Satay the same `"BoardName"` value.
  3. Clear `"Description"` so it is empty.
  4. Click `[Submit]`.
- **Expected Result:** Submission is blocked and a required validation error is shown for `"Description"` (since the field is marked `*`).
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-05: Update board with whitespace-only Description
- **Preconditions:**
  1. User is logged in.
  2. User on `/boards` with at least one board (e.g., `Board#1`).
- **Steps:**
  1. Click the pencil (edit) icon on the board card.
  2. Satay the same `"BoardName"` value.
  3. Replace `"Description"` with `"   "`.
  4. Click `[Submit]`.
- **Expected Result:** Whitespace-only `"Description"` is rejected and existing board data is not overwritten.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -

### TC-06: Discard edits on browser Back / reload
- **Preconditions:**
  1. User is logged in.
  2. User on `/boards` with at least one board (e.g., `Board#1`).
- **Steps:**
  1. Click the pencil (edit) icon on the board card.
  2. Update `"BoardName"` to `"Board#1 Updated"`.
  3. Update `"Description"` to `"Updated tasks description"`.
  4. Reload the page or navigate back.
- **Expected Result:** Unsaved changes are not persisted and the board retains its previous values.
- **Priority:** `Low`
- **Status:** `PASSED`
- **Bug:** -
