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

### BUG-03: Loading spinner shifts to the left after reloading `/boards`
- **Severity:** `Minor`
- **Priority:** `Low`
- **Environment:** Web (Render), Chrome (Desktop), Ubuntu 20.04
- **Preconditions:**
  1. User is logged in and on `/boards` with at least one board card.
- **Steps to Reproduce:**
  1. Click the browser reload button on `/boards`.
  2. Observe the loading spinner position during the reload cycle.
- **Actual Result:** The loading spinner initially appears centered, then shifts/jumps to the left side of the content area during reload.
- **Expected Result:** The loading spinner remains horizontally and vertically centered throughout the entire loading state without shifting.
- **Attachments:** `https://www.loom.com/share/0cf270e5f1da447d892f78c482fc9a13`
- **Related TC:** `Boards/Boards.md` -> `TC-08`

### BUG-04: Edit Task allows updating `TaskTitle` with whitespace-only value
- **Severity:** `Major`
- **Priority:** `Medium`
- **Environment:** Web (Render), Chrome (Desktop), Ubuntu 20.04
- **Preconditions:**
  1. User is logged in.
  2. User is on the Edit Task Page (`/tasks/:id/edit`, e.g., `/tasks/46b3620b-d238-4d28-bc98-ce81f5ab0fb8/edit`).
- **Steps to Reproduce:**
  1. Replace `"TaskTitle"` with spaces only (e.g., `"      "`).
  2. Keep the existing `"TaskDescription"` value (e.g., `"fewrt"`).
  3. Click `[Save]`.
- **Actual Result:** The system accepts the whitespace-only title, shows `"Task updated successfully"`, and overwrites the existing `TaskTitle` with a blank value in `Task Info`.
- **Expected Result:** Validation rejects a whitespace-only `"TaskTitle"`, displays a validation error message, and keeps the existing task title unchanged.
- **Attachments:** `https://www.loom.com/share/17ce0991375a4258969a83958da3166a`
- **Related TC:** `Tasks/Edit_Task.md` -> `TC-04`

### BUG-05: Edit Task allows updating `TaskDescription` with whitespace-only value
- **Severity:** `Major`
- **Priority:** `Medium`
- **Environment:** Web (Render), Chrome (Desktop), Ubuntu 20.04
- **Preconditions:**
  1. User is logged in.
  2. User is on the Edit Task Page (`/tasks/:id/edit`, e.g., `/tasks/46b3620b-d238-4d28-bc98-ce81f5ab0fb8/edit`).
- **Steps to Reproduce:**
  1. Replace `"TaskDescription"` with spaces only (e.g., `"      "`).
  2. Keep the existing `"TaskTitle"` value.
  3. Click `[Save]`.
- **Actual Result:** The system accepts the whitespace-only description and overwrites the existing `TaskDescription` instead of rejecting it.
- **Expected Result:** Validation rejects a whitespace-only `"TaskDescription"`, displays a validation error message, and keeps the existing task description unchanged.
- **Attachments:** `https://www.loom.com/share/a08dddf97fa742b3a7a5af7d0f4677d4`
- **Related TC:** `Tasks/Edit_Task.md` -> `TC-06`

### BUG-06: Comments page displays debug/placeholder text and fails to render comments list
- **Severity:** `Major`
- **Priority:** `Medium`
- **Environment:** Web (Render), Chrome (Desktop), Ubuntu 20.04
- **Preconditions:**
  1. User is logged in.
  2. User navigates to `/tasks/:id/comments` (e.g., `/tasks/46b3620b-d238-4d28-bc98-ce81f5ab0fb8/comments`) for a task with comments.
- **Steps to Reproduce:**
  1. Open the comments page for the task.
  2. Inspect the comments area.
- **Actual Result:** Debug/placeholder strings (`"you on comments page"`, `"you on comments List"`) are displayed at the top of the page, and no comments are rendered in the list.
- **Expected Result:** Existing comments are rendered with readable text and without any debug or placeholder strings.
- **Attachments:** `https://drive.google.com/file/d/1_zO3-0Is7Qj-2k-az0YaEOTtKc043-u0/view?usp=sharing`
- **Related TC:** `Tasks/Comments.md` -> `TC-01`

### BUG-07: Creating a comment with valid data fails with "Operation failed"
- **Severity:** `Critical`
- **Priority:** `High`
- **Environment:** Web (Render), Chrome (Desktop), Ubuntu 20.04
- **Preconditions:**
  1. User is logged in.
  2. The Create Comment modal is open (e.g., `/tasks/803c2d6b-0c09-484b-bf62-bb8d20299e94/comments/create`).
- **Steps to Reproduce:**
  1. Enter `"Looks good, ready for QA"` into `"CommentMessage"`.
  2. Click `[Submit]`.
- **Actual Result:** Comment creation fails and an `"Operation failed"` error toast is displayed; the modal remains open and the comment is not added.
- **Expected Result:** Request succeeds, modal closes, and the new comment appears in the comments list and persists after page reload.
- **Attachments:** `https://www.loom.com/share/65f362b6fe5741c681b38e088b3ce5ee`
- **Related TC:** `Tasks/Create_Comment_Modal.md` -> `TC-01`

### BUG-08: Create Comment does not validate whitespace-only `CommentMessage` and returns "Operation failed"
- **Severity:** `Major`
- **Priority:** `Medium`
- **Environment:** Web (Render), Chrome (Desktop), Ubuntu 20.04
- **Preconditions:**
  1. User is logged in.
  2. The Create Comment modal is open (`/tasks/803c2d6b-0c09-484b-bf62-bb8d20299e94/comments/create`).
- **Steps to Reproduce:**
  1. Enter whitespace-only value (e.g., `"     "`) into `"CommentMessage"`.
  2. Click `[Submit]`.
- **Actual Result:** Client-side validation does not block the submission; the form submits and a generic `"Operation failed"` error toast is displayed instead of a validation message.
- **Expected Result:** Whitespace-only `"CommentMessage"` is rejected with a clear validation error message, and no request is sent / no comment is created.
- **Attachments:** `https://www.loom.com/share/6a5fcc9896394091900372235eb55ead`
- **Related TC:** `Tasks/Create_Comment_Modal.md` -> `TC-03`

### BUG-09: All Comments API endpoints return 404 Not Found on Render production
- **Severity:** `Blocker`
- **Priority:** `High`
- **Environment:** API / Render (`https://tasks-manager-67mi.onrender.com/api/v1`), Postman
- **Preconditions:**
  1. User is authenticated and a valid session cookie is set.
  2. A valid `taskId` exists in the system.
  3. Postman collection `Task-Manager-Pro-API.postman_collection.json` and environment `Render.postman_environment.json` are loaded.
- **Steps to Reproduce:**
  1. Execute requests from the `Comments` folder in sequence (or individually):
     - `POST /api/v1/comments`
     - `GET /api/v1/comments?taskId={{taskId}}`
     - `GET /api/v1/tasks/{{taskId}}/comments`
     - `PUT /api/v1/comments/{{commentId}}`
     - `DELETE /api/v1/comments/{{commentId}}`
- **Actual Result:** All 5 `Comments` endpoints fail with `404 Not Found` (`NOT_FOUND`). The current Render deployment is missing the `Comments` routes, blocking the entire module.
- **Expected Result:** All `Comments` endpoints are registered and return expected responses per the API contract (`201` on create, `200` on read/update/delete).
- **Related TC:** `API / Comments` (Postman collection), `Tasks/Comments.md` -> `TC-01`, `Tasks/Create_Comment_Modal.md` -> `TC-01`
- **Linked Bug:** `BUG-07` (UI manifestation on comment creation)
