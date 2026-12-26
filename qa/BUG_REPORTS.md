### BUG-01: Registration allows "Name" field longer than 50 characters (51 chars accepted)
- **Severity:** `Minor`
- **Priority:** `Low`
- **Environment:** Web (Render), Chrome (Desktop), Ubuntu 20.04
- **Preconditions:**
  1. User is not logged in.
  2. User is on the Registration Page (`/register`).
- **Steps to Reproduce:**
  1. Fill in `"Name"` with 51 characters: `"MaximilianAlexanderChristopherMontgomerySmitheJrIve"`.
  2. Fill in `"Email"` with a valid unique email (e.g., `"john101@gmail.com"`).
  3. Fill in `"Password"` and `"Confirm password!"` with matching valid values (e.g., `"John12345"`).
  4. Click `[Sign Up]`.
- **Actual Result:** Registration succeeds and a new user account is created with a 51-character name. No validation error is shown.
- **Expected Result:** Validation rejects `"Name"` values exceeding the 50-character limit, displays an error message, and blocks account creation.
- **Attachments:** `https://www.loom.com/share/750de9004e894bdaa09dc30b238c41e4`
- **Related TC:** `Registration.md` -> `TC-09`

### BUG-02: Case-sensitive email handling allows duplicate accounts (`john12@gmail.com` and `JOHN12@GMAIL.COM`)
- **Severity:** `Major`
- **Priority:** `High`
- **Environment:** Web (Render), Chrome (Desktop), Ubuntu 20.04
- **Preconditions:**
  1. A user account with email `"john12@gmail.com"` already exists.
  2. User is logged out and on the Registration Page (`/register`).
- **Steps to Reproduce:**
  1. Fill in `"Name"` with valid data (e.g., `"John"`).
  2. Enter `"JOHN12@GMAIL.COM"` into the `"Email"` field.
  3. Fill in `"Password"` and `"Confirm password!"` with matching valid data (e.g., `"John12345"`).
  4. Click `[Sign Up]`.
- **Actual Result:** The system accepts the registration and creates a second, separate user account with `"JOHN12@GMAIL.COM"` instead of normalizing the email to lowercase or rejecting it as a duplicate.
- **Expected Result:** Emails should be handled case-insensitively (normalized to lowercase before validation and storage). Registering `"JOHN12@GMAIL.COM"` when `"john12@gmail.com"` already exists should be blocked with an error message indicating that the email is already registered.
- **Attachments:** `https://www.loom.com/share/651bdab145f845ca916dd48e8942a09a`
- **Related TC:** `Registration.md` -> `TC-16`

