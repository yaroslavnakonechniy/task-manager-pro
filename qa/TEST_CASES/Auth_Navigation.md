### TC-01: Logout from authenticated session
- **Preconditions:**
  1. User is logged in and on an authenticated page (e.g., `/boards`).
- **Steps:**
  1. Click the `[Logout]` button in the header.
- **Expected Result:** Session is cleared, user is redirected to `/login`.
- **Priority:** `Critical`
- **Status:** `PASS`
- **Bug:** -

### TC-02: Verify protected route access after Logout
- **Preconditions:**
  1. User has just logged out.
- **Steps:**
  1. Navigate directly to `/boards` (via URL or browser `Back` button).
- **Expected Result:** User is blocked from viewing private board data and redirected to `/login` (or `/`).
- **Priority:** `High`
- **Status:** `PASS`
- **Bug:** -
