### TC-01: Create board with valid BoardName and Description
- **Preconditions:**
  1. User is logged in and on `/boards`.
- **Steps:**
  1. Click on the `[Create]` button.
  2. Enter `"Sprint 1"` into `"BoardName"`.
  3. Enter `"Backend tasks"` into `"Description"`.
  4. Click `[Submit]`.
- **Expected Result:** Modal closes, request succeeds, and the new board card appears on `/boards`.
- **Priority:** `Critical`
- **Status:** `PASSED`
- **Bug:** -

### TC-02: Create board with empty BoardName
- **Preconditions:**
  1. User is logged in.
- **Steps:**
  1. Click on the `[Create]` button.
  2. Leave `"BoardName"` empty.
  3. Enter `"Backend tasks"` into `"Description"`.
  4. Click `[Submit]`.
- **Expected Result:** Form submission is blocked and a required validation error is shown for `"BoardName"`.
- **Priority:** `High`
- **Status:** `PAASED`
- **Bug:** -

### TC-03: Create board with whitespace-only BoardName
- **Preconditions:**
  1. User is logged in.
- **Steps:**
  1. Click on the `[Create]` button.
  2. Enter `"   "` into `"BoardName"`.
  3. Enter `"Backend tasks"` into `"Description"`.
  4. Click `[Submit]`.
- **Expected Result:** Whitespace-only `"BoardName"` is rejected and no board is created.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -

### TC-04: Create board with empty Description
- **Preconditions:**
  1. User is logged in.
- **Steps:**
  1. Click on the `[Create]` button.
  2. Enter `"Sprint 1"` into `"BoardName"`.
  3. Leave `"Description"` empty.
  4. Click `[Submit]`.
- **Expected Result:** Form submission is blocked and a required validation error is shown for `"Description"` (since the field is marked `*`).
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-05: Create board with whitespace-only Description
- **Preconditions:**
  1. User is logged in.
- **Steps:**
  1. Click on the `[Create]` button.
  2. Enter `"Sprint 1"` into `"BoardName"`.
  3. Enter `"   "` into `"Description"`.
  4. Click `[Submit]`.
- **Expected Result:** Whitespace-only `"Description"` is rejected and no board is created.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -

### TC-06: Close Create Board modal via "×" button
- **Preconditions:**
  1. User is logged in.
- **Steps:**
  1. Click on the `[Create]` button.
  2. Enter `"Sprint 1"` into `"BoardName"` and `"Backend tasks"` into `"Description"`.
  2. Click the `×` close button in the top-right corner of the modal.
- **Expected Result:** Modal closes, no API request is sent, and no board is added to `/boards`.
- **Priority:** `Low`
- **Status:** `PASSED`
- **Bug:** -
