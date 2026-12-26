### TC-01: Open Login form
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Home Page (`/`).
- **Steps:**
  1. Click the `[Log in]` button in the header.
- **Expected Result:** User is redirected to `/login` and the Login Form is displayed.
- **Priority:** Critical
- **Status:** Not Executed
- **Bug:** -

### TC-02: Login with valid credentials
- **Preconditions:**
  1. User is not logged in.
  2. A valid user account exists (`john@gmail.com`).
  3. User is on the Login Page (`/login`).
- **Steps:**
  1. Fill in `"Email"` with `"john@gmail.com"`.
  2. Fill in `"Password"` with a valid password.
  3. Click `[Login]`.
- **Expected Result:** Success message is shown and user is redirected to `/boards`.
- **Priority:** Critical
- **Status:** Not Executed
- **Bug:** -

### TC-03: Login with empty Email field
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Login Page (`/login`).
- **Steps:**
  1. Leave `"Email"` empty.
  2. Fill in `"Password"` with a valid password.
  3. Click `[Login]`.
- **Expected Result:** Form submission is blocked and a required validation error is displayed under `"Email"`.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-04: Login with empty Password field
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Login Page (`/login`).
- **Steps:**
  1. Fill in `"Email"` with `"john@gmail.com"`.
  2. Leave `"Password"` empty.
  3. Click `[Login]`.
- **Expected Result:** Form submission is blocked and a required validation error is displayed under `"Password"`.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-05: Login with invalid Email format
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Login Page (`/login`).
- **Steps:**
  1. Fill in `"Email"` with `"john.gmail.com"`.
  2. Fill in `"Password"` with any non-empty value.
  3. Click `[Login]`.
- **Expected Result:** Login fails without redirecting to `/boards` (note: `LoginPages.tsx` currently has no `type: 'email'` rule, so verify server response and log a bug if missing client validation should be added).
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -

### TC-06: Login with non-existent Email
- **Preconditions:**
  1. User is not logged in.
  2. No account exists for `"unknown@gmail.com"`.
  3. User is on the Login Page (`/login`).
- **Steps:**
  1. Fill in `"Email"` with `"unknown@gmail.com"`.
  2. Fill in `"Password"` with any non-empty value.
  3. Click `[Login]`.
- **Expected Result:** Error message is displayed, user stays on `/login`, and no redirect to `/boards` occurs.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-07: Login with incorrect Password
- **Preconditions:**
  1. User is not logged in.
  2. An account exists for `"john@gmail.com"`.
  3. User is on the Login Page (`/login`).
- **Steps:**
  1. Fill in `"Email"` with `"john@gmail.com"`.
  2. Fill in `"Password"` with an incorrect password.
  3. Click `[Login]`.
- **Expected Result:** Error message is displayed and user stays on `/login`.
- **Priority:** High
- **Status:** Not Executed
- **Bug:** -

### TC-08: Verify Password field is masked on Login form
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Login Page (`/login`).
- **Steps:**
  1. Enter `"Secret123"` into `"Password"`.
- **Expected Result:** Entered characters are masked by default.
- **Priority:** Low
- **Status:** Not Executed
- **Bug:** -

### TC-09: Navigate to Registration page via "Sign Up" link
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Login Page (`/login`).
- **Steps:**
  1. Click the `"Sign Up"` link directly under the `[Login]` button.
- **Expected Result:** User is redirected to `/register` and the Registration Form is displayed.
- **Priority:** Medium
- **Status:** Not Executed
- **Bug:** -

### TC-10: Toggle Password visibility on Login form
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Login Page (`/login`).
- **Steps:**
  1. Enter `"Secret123"` into `"Password"`.
  2. Click the eye icon inside the `"Password"` field.
  3. Click the eye icon again.
- **Expected Result:** After the first click, the password is shown in plain text (`"Secret123"`). After the second click, the password is masked again.
- **Priority:** Low
- **Status:** Not Executed
- **Bug:** -
