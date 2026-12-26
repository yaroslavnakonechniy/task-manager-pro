### TC-01: Open registration form
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Home Page (`/`).
- **Steps:**
  1. Click the `[Log in]` button in the header.
  2. Click the `"Sign Up"` link on the Login Page.
- **Expected Result:** User is redirected to `/register` and the Registration Form is displayed.
- **Priority:** `Critical`
- **Status:** `PASSED`
- **Bug:** -

### TC-02: Create user account with valid data
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with valid data (e.g., `"John"`).
  2. Fill in the `"Email"` field with a valid unique email (e.g., `"john@gmail.com"`).
  3. Fill in the `"Password"` field with valid data (e.g., `"John12345"`).
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** User account is created successfully with message `"Registration successful! Please log in"` and user is redirected to the Login Page.
- **Priority:** `Critical`
- **Status:** `PASSED`
- **Bug:** -

### TC-03: Registration with empty Name field
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Leave the `"Name"` field empty.
  2. Fill in the `"Email"` field with a valid unique email (e.g., `"john@gmail.com"`).
  3. Fill in the `"Password"` field with valid data (e.g., `"John12345"`).
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** Form submission is blocked and validation message `"Please enter your name!"` is displayed under the `"Name"` field.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-04: Registration with Name containing 1 character
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with 1 character (e.g., `"J"`).
  2. Fill in the `"Email"` field with a valid unique email (e.g., `"john@gmail.com"`).
  3. Fill in the `"Password"` field with valid data (e.g., `"John12345"`).
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** Form submission is blocked and validation message `"Name must be at least 2 characters!"` is displayed under the `"Name"` field.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-05: Registration with Name containing 2 characters
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with 2 characters (e.g., `"Jo"`).
  2. Fill in the `"Email"` field with a valid unique email (e.g., `"john@gmail.com"`).
  3. Fill in the `"Password"` field with valid data (e.g., `"John12345"`).
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** No validation error is shown for `"Name"`, form is submitted, and the user account is created successfully.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -

### TC-06: Registration with Name containing 10 characters
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with 10 characters (e.g., `"Alexanders"`).
  2. Fill in the `"Email"` field with a valid unique email (e.g., `"john@gmail.com"`).
  3. Fill in the `"Password"` field with valid data (e.g., `"John12345"`).
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** No validation error is shown for `"Name"`, form is submitted, and the user account is created successfully.
- **Priority:** `Low`
- **Status:** `PASSED`
- **Bug:** -

### TC-07: Registration with Name containing only spaces
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with spaces only (e.g., `"   "`).
  2. Fill in the `"Email"` field with a valid unique email (e.g., `"john@gmail.com"`).
  3. Fill in the `"Password"` field with valid data (e.g., `"John12345"`).
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** Validation rejects whitespace-only name and displays an error message `"Registration failed"`.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -

### TC-08: Registration with Name containing 50 characters (upper boundary)
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with exactly 50 characters `"MaximilianAlexanderChristopherMontgomerySmitheJrIv"`.
  2. Fill in the `"Email"` field with a valid unique email (e.g., `"john@gmail.com"`).
  3. Fill in the `"Password"` field with valid data (e.g., `"John12345"`).
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** No validation error is shown for `"Name"`, form is submitted, and the user account is created successfully.
- **Priority:** `Low`
- **Status:** `PASSED`
- **Bug:** -

### TC-09: Registration with Name containing 51 characters (upper boundary + 1)
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with exactly 51 characters `"MaximilianAlexanderChristopherMontgomerySmitheJrIve"`.
  2. Fill in the `"Email"` field with a valid unique email (e.g., `"john101@gmail.com"`).
  3. Fill in the `"Password"` field with valid data (e.g., `"John12345"`).
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** Validation rejects the input, displays an error message, and blocks account creation.
- **Priority:** `Low`
- **Status:** `FAILED`
- **Bug:** `BUG-01`

### TC-10: Registration with empty Email field
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with valid data (e.g., `"John"`).
  2. Leave `"Email"` empty.
  3. Fill in the `"Password"` field with valid data (e.g., `"John12345"`).
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** Form submission is blocked and `"Please enter your email!"` is displayed under `"Email"`.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-11: Registration with Email missing `@` symbol
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with valid data (e.g., `"John"`).
  2. Enter `"john22gmail.com"` into `"Email"`.
  3. Fill in the `"Password"` field with valid data (e.g., `"John12345"`).
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** Form submission is blocked and `"Invalid email format!"` is displayed under `"Email"`.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-12: Registration with Email missing domain name
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with valid data (e.g., `"John"`).
  2. Enter `"john22@"` into `"Email"`.
  3. Fill in the `"Password"` field with valid data (e.g., `"John12345"`).
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** Form submission is blocked and `"Invalid email format!"` is displayed under `"Email"`.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-13: Registration with Email missing local part
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with valid data (e.g., `"John"`).
  2. Enter `"@gmail.com"` into `"Email"`.
  3. Fill in the `"Password"` field with valid data (e.g., `"John12345"`).
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** Form submission is blocked and `"Invalid email format!"` is displayed under `"Email"`.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -

### TC-14: Registration with Email containing only spaces
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with valid data (e.g., `"John"`).
  2. Enter `"   "` into `"Email"`.
  3. Fill in the `"Password"` field with valid data (e.g., `"John12345"`).
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** Form submission is blocked and `"Invalid email format!"` is displayed under `"Email"`.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -

### TC-15: Registration with already registered Email
- **Preconditions:**
  1. User is not logged in.
  2. An account with `"john@gmail.com"` already exists.
  3. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with valid data (e.g., `"John"`).
  2. Enter `"john@gmail.com"` into `"Email"`.
  3. Fill in the `"Password"` field with valid data (e.g., `"John12345"`).
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** Registration fails, duplicate email error is shown, and no second account is created.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-16: Registration with uppercase Email
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with valid data (e.g., `"John"`).
  2. Enter `"JOHN@GMAIL.COM"` into `"Email"`.
  3. Fill in the `"Password"` field with valid data (e.g., `"John12345"`).
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** Account is created once using normalized lowercase email (`john@gmail.com`). Duplicate registration with a different letter case (e.g., `JOHN@GMAIL.COM`) is rejected as already registered, and login works case-insensitively.
- **Priority:** `Low`
- **Status:** `FAILED`
- **Bug:** `BUG-02`

### TC-17: Registration with empty Password field
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with valid data (e.g., `"John"`).
  2. Enter `"john@gmail.com"` into `"Email"`.
  3. Leave `"Password"` empty.
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** Form submission is blocked and `"Please enter your password!"` is displayed under `"Password"`.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-18: Registration with Password shorter than 6 characters
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with valid data (e.g., `"John"`).
  2. Enter `"john@gmail.com"` into `"Email"`.
  3. Enter `"John1"` (5 characters) into `"Password"`.
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John1"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** Form submission is blocked and `"Password must be at least 6 characters!"` is displayed under `"Password"`.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-19: Registration with Password of 6 characters
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with valid data (e.g., `"John"`).
  2. Enter `"john@gmail.com"` into `"Email"`.
  3. Enter `"John12"` (6 characters) into `"Password"`.
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** No length error is shown under `"Password"`, form is submitted, and the account is created.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -

### TC-20: Registration with Password containing only spaces
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with valid data (e.g., `"John"`).
  2. Enter `"john@gmail.com"` into `"Email"`.
  3. Enter `"      "` into `"Password"`.
  4. Fill in the `"Confirm password!"` field with matching data (e.g., `"John12345"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** Whitespace-only password is rejected.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -

### TC-21: Registration with empty Confirm password field
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with valid data (e.g., `"John"`).
  2. Enter `"john@gmail.com"` into `"Email"`.
  3. Enter `"John12"` into `"Password"`.
  4. Leave `"Confirm password!"` empty.
  5. Click the `[Sign Up]` button.
- **Expected Result:** Form submission is blocked and `"Please confirm your password!"` is displayed under `"Confirm password!"`.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-22: Registration when Confirm password does not match Password
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Fill in the `"Name"` field with valid data (e.g., `"John"`).
  2. Enter `"john@gmail.com"` into `"Email"`.
  3. Enter `"John12"` into `"Password"`.
  4. Fill in the `"Confirm password!"` field with unmatching data (e.g., `"John54321"`).
  5. Click the `[Sign Up]` button.
- **Expected Result:** Form submission is blocked and `"Passwords do not match!"` is displayed under `"Confirm password!"`.
- **Priority:** `High`
- **Status:** `PASSED`
- **Bug:** -

### TC-23: Verify Password and Confirm password fields are masked
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Enter `"John1234"` into `"Password"`.
  2. Enter `"John1234"` into `"Confirm password!"`.
- **Expected Result:** Both fields mask entered characters by default (`Input.Password`).
- **Priority:** `Low`
- **Status:** `PASSED`
- **Bug:** -

### TC-24: Navigate to Login page via "Log in" link on Registration form
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps:**
  1. Click the `"Log in"` link under `"Already have an account?"`.
- **Expected Result:** User is redirected to the Login Page (`/login`) and the Login Form is displayed.
- **Priority:** `Medium`
- **Status:** `PASSED`
- **Bug:** -
