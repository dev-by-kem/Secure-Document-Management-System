# SDMS presentation and live demo

ITEC 85 · Cavite State University · 2 December 2026

[Open the six-slide PowerPoint](SDMS-Presentation.pptx) or [print the presenter guide (PDF)](../output/pdf/SDMS-Presenter-Guide.pdf). Budget **15 minutes plus Q&A**. Use PowerPoint Presenter View for the speaking notes. Keep the projector on the browser after slide 6.

## The story

A campus office has prepared a lab schedule. A staff member can file it, an administrator decides when to release it, and a viewer wants a copy. Follow one memo throughout. The final speaker plays someone who has a viewer account and has received a link to the administrator’s review queue.

## Part 1. PowerPoint first

| Clock | Slide and speaker | What to say or show |
|---|---|---|
| 0:00–0:40 | 1. Secure Document Management System · Kim | “Suppose someone forwards you tomorrow’s lab schedule while it’s still a draft. You have the link. Should you be able to open it?” Give the room a moment to answer. |
| 0:40–1:20 | 2. Who should see a draft lab schedule? · Kim | A staff member needs to file a draft without releasing it to students. Approval changes who can read it. PHP applies the access rules, MySQL holds the record, and the file sits outside the public folder. |
| 1:20–2:20 | 3. What each account can do · Sofia | Walk through account and category management, submission and review, then search and download. Mention the staff upload history and admin reports here so the live demo can stay with the memo. |
| 2:20–3:40 | 4. How SDMS checks a request · Denise | “Signing in tells SDMS who I am. Trying to approve a document raises a second question. Does my role allow that?” Explain the session, role and form checks in those terms. |
| 3:40–5:00 | 5. How SDMS protects the file · Dyna | Describe the download decision. The server checks access, computes SHA-256 from the stored bytes and compares it to the value saved at upload. A mismatch stops delivery. Show how the audit trail answers who acted. |
| 5:00–5:30 | 6. Who can open the memo now? · Kim | “Watch Edcel’s account. He’ll search twice. Between those searches, Elijah will make exactly one decision.” Sofia switches the projector to the admin browser. |

## Part 2. Four live scenes

| Clock | Presenter and actions | What the room should see | Handoff |
|---|---|---|---|
| 5:30–7:00 | **Admin · Elijah.** Open the admin dashboard. In User Account Management point out the two demo accounts and their roles. Open Categories and find **Project Documents**. | The category requires admin approval. Leave the admin window ready at Approval Queue. | “Mycah can submit this memo. It’s my job to decide when Edcel can read it.” |
| 7:00–9:00 | **Staff · Mycah.** In the staff window, open Upload. Enter the agreed title, select **Project Documents (Requires Admin Approval)**, choose the prepared file and submit. Open My Upload History. | The new row shows the exact title and **Pending**. Pause on that row long enough for the audience to read it. | “I can see my submission. Edcel, can you find it?” |
| 9:00–12:00 | **Viewer · Edcel.** Search the exact title in the Institutional Document Directory with the other filters cleared. Pause. Elijah briefly takes the screen, refreshes Approval Queue, finds that title, selects **Approve** and confirms. Edcel reruns the identical search, opens the entry and downloads it. | First search has no matching memo. The second shows **Approved**. Open the downloaded file or show its original filename in the browser’s download list. | “I can read the schedule now. Could I also open the page that approved it?” |
| 12:00–13:30 | **Hacker character · Denise.** Stay in the viewer’s signed-in browser. Open the saved link to the demo administrator’s Approval Queue. | The server returns **403 Forbidden**. Holding a valid account and the exact page link still leaves the review queue restricted to admins. | “The server refused my request. Dyna, could the administrator see what just happened?” |
| 13:30–15:00 | **Evidence and close · Dyna, Elijah and Kim.** Elijah opens the admin logs while Dyna narrates. Under **System Activity Logs**, show the recent upload, approval, download and page denial. Switch to **Document Access & Gate Logs** and identify the viewer’s granted download. | The actor and time distinguish the admin approval from the viewer’s download and denied admin-page request. The page denial belongs in System Activity Logs. The document download appears in both views. | Kim closes while the evidence is visible. “The staff member submitted the memo. The administrator released it. The viewer could read it, and we can show who tried to go further.” Invite questions. |

## Security features explained

### Identity and accounts

#### Password hashing (SR-1)

On account creation or password reset, PHP hashes the password with `PASSWORD_DEFAULT`. At sign-in, `password_verify()` checks the submitted password against that hash.

**Where in the project** · `public/admin/users.php` (create and reset), `app/lib/auth.php` (attempt_login).

**Presenter line** · “The database holds a salted hash. If someone reads an account record, recovering the password still requires guessing it.”

#### Authentication and login throttling (SR-2)

SDMS checks the credentials and account status before starting a signed-in session. Five failed attempts for one username within 15 minutes cause further attempts for that username to be throttled while the count stays at five or more.

**Where in the project** · `app/lib/auth.php` (attempt_login, require_login), `public/login.php`.

**Presenter line** · “A guest who opens the document directory is sent to sign in. Repeated guesses against one account get slowed down.”

#### Session and cookie protection (SR-7)

Sign-in rotates the session ID. HttpOnly limits script access to the cookie and SameSite=Lax restricts its use on cross-site requests. Logout clears the session. The sample idle limit is 30 minutes, and the Secure cookie flag is configurable for HTTPS.

**Where in the project** · `app/bootstrap.php` (cookie settings and idle check), `app/lib/auth.php` (attempt_login, do_logout), `app/config/config.sample.php`.

**Presenter line** · “A session ID from before login cannot carry the new login forward. An idle session eventually sends the user back to sign in.”

#### Account deactivation (SR-9)

Admins can change an account’s status. Sign-in checks that status, and the current-user lookup requires an active account on subsequent protected requests.

**Where in the project** · `public/admin/users.php` (toggle_status), `app/lib/auth.php` (current_user, attempt_login).

**Presenter line** · “If a staff member leaves, the administrator can revoke access even while that person still has a browser window open.”

### Who may open the memo?

#### Role-based access control (SR-3)

The approval page asks the server to allow only admins. The shared role check records a denial and returns HTTP 403 when the signed-in user lacks that role.

**Where in the project** · `app/lib/rbac.php` (require_role), `public/admin/approvals.php`.

**Presenter line** · “Denise is already signed in. A forwarded review-queue link gives her the address, but her viewer role still cannot approve anything.”

#### Approval and document ownership (SR-3 / SR-4)

The selected category determines whether a new upload starts pending or approved. The directory filters by owner and status. Detail and download checks enforce the document policy separately. A staff owner can read rejection feedback, but only an admin can download a rejected file.

**Where in the project** · `public/documents/upload.php`, `public/documents/index.php`, `app/lib/rbac.php` (can_access_document, can_download_document).

**Presenter line** · “Watch Edcel search twice. He keeps the same account. Approval changes who may read this particular memo.”

#### Private file storage and gated downloads (SR-4)

Uploads receive random server filenames under `storage/uploads`, outside `public`. The download endpoint looks up the document, verifies the user’s access and serves the original filename. An Apache rule also denies direct access to the storage folder when enabled.

**Where in the project** · `public/documents/upload.php`, `public/documents/download.php`, `storage/uploads/.htaccess`.

**Presenter line** · “Even someone who knows the memo’s title still needs permission for the server to send its contents.”

#### Private error details (SR-4 / SR-6)

The application disables public PHP error output. Its exception handler writes diagnostic details to a server log and sends a generic error page to the browser.

**Where in the project** · `app/bootstrap.php` (set_exception_handler).

**Presenter line** · “If a database request fails unexpectedly, the team can investigate the error without showing the visitor a stack trace.”

### Forms, searches and uploads

#### SQL injection prevention (SR-5)

PDO sends user values as bound parameters. In directory searches, the application also selects the sort order from a fixed map of permitted SQL expressions.

**Where in the project** · `app/lib/db.php` (native prepares), `app/lib/auth.php` (login query), `public/documents/index.php` (search and sortMap).

**Presenter line** · “The database treats the search term as a value. It cannot rewrite the query that decides which records Edcel sees.”

#### Cross-site request forgery (CSRF) protection (SR-6)

Forms carry a random token tied to the session. Before changing a record, the handler compares the submitted token with the session token. A missing or invalid token produces a logged 403.

**Where in the project** · `app/lib/csrf.php` (csrf_field, csrf_check), `public/admin/approvals.php`.

**Presenter line** · “The admin’s browser may already be signed in. The approval form must also supply the matching token before SDMS changes the memo’s status.”

#### HTML output escaping (SR-6)

The `e()` helper uses `htmlspecialchars()` when placing user text into HTML. The document details page applies it to the title, description, original filename and review remarks.

**Where in the project** · `app/lib/helpers.php` (e), `public/documents/view.php`.

**Presenter line** · “A staff member’s title appears as text. Special characters in it cannot turn that title into HTML the viewer’s browser runs.”

#### Server-side upload validation (SR-6)

The server checks for an upload error, an empty file, the configured size limit, an allowed extension and a compatible detected MIME type. The sample limit is 10 MB. The upload handler also validates the selected category.

**Where in the project** · `app/lib/validate.php` (validate_upload, ALLOWED_UPLOADS), `public/documents/upload.php`, `app/config/config.sample.php`.

**Presenter line** · “Choosing a file in the browser is only the first step. The server checks what arrived before accepting it. These checks cover file format and size.”

### Integrity and accountability

#### File integrity with SHA-256 (SR-10)

SDMS records a checksum at upload and recalculates it before streaming a download. A mismatch blocks delivery and records a CHECKSUM_MISMATCH event.

**Where in the project** · `public/documents/upload.php` (hash_file), `public/documents/download.php` (comparison before readfile).

**Presenter line** · “Approval answers who may download. The checksum answers a different question: do these bytes still match what we received?”

#### Consistent document records (SR-10)

The upload handler wraps the database insert in a transaction, moves the file before commit and rolls back on failure. Foreign keys connect documents to real categories, uploaders and reviewers.

**Where in the project** · `public/documents/upload.php` (beginTransaction, commit, rollBack), `database/schema.sql` (documents foreign keys).

**Presenter line** · “If the file move fails during upload, the database can roll back the new entry. Staff should not see a successful upload for a missing file.”

#### Soft deletion and ownership checks (SR-10)

The delete handler verifies the form token and requires the owner or an admin. It marks the record deleted and records the time. The document policy then restricts deleted items to admins.

**Where in the project** · `public/documents/delete.php`, `app/lib/rbac.php` (can_access_document).

**Presenter line** · “Removing a memo takes it out of normal circulation while preserving its record for an administrator.”

#### Audit and document access logs (SR-8)

The system activity log records events such as approval and a denied admin-page request. A second log records document views and downloads with a granted or denied result. Admins can filter and read both in the log viewer.

**Where in the project** · `app/lib/logger.php` (log_activity, log_access), `public/admin/logs.php`, `public/documents/download.php`.

**Presenter line** · “The activity log tells us who approved the memo and who tried the review queue. The document access log shows whether Edcel’s download was allowed.”

## Prepare the demo laptop

- Use a small real file with harmless content. A one-line text file named `Lab-Schedule.txt` works. Include a recognizable line such as “Robotics lab, Thursday at 2 PM.” If needed, the repository also includes a valid [text upload fixture](../tests/fixtures/sample.txt).
- Give the document a unique **title** for each run, for example **Lab Schedule – Blue Room – Final Demo**. The directory searches the database title and description. The download keeps the original filename.
- Confirm the selected category displays **Requires Admin Approval** on the upload form. The seed enables this for Project Documents and Research Papers. A deployed administrator can change either setting.
- Sign in to three separate browser profiles or browsers and label the windows Admin, Staff and Viewer. Ordinary tabs in one profile share the session. Denise reuses the Viewer window. Save the Approval Queue link from the demo admin window ahead of time.
- Run one rehearsal on the presentation machine. Use a different document title for the actual talk. Confirm the pending search, approved download, 403 page and audit entries. Capture these four screens as an offline fallback. Use the slideshow and those captures if the web server goes down.
- If the session expires, sign back into the same role and repeat the last search. If the file appears immediately, check the category rule and repeat with a fresh title. If time is cut, skip the dashboard tour and staff history. Keep both viewer searches and the audit close.

## Answers for the panel

| Likely question | Answer grounded in this build |
|---|---|
| Which security requirements did the demo cover? | The live scenes show role-based access (SR-3), confidentiality (SR-4), and logging (SR-8). Slide 4 covers password hashing (SR-1), authentication (SR-2), parameterized SQL (SR-5), validation and CSRF protection (SR-6), sessions (SR-7), and account management (SR-9). Slide 5 also covers upload validation and file integrity (SR-10). |
| Is the viewer’s empty search enough to prove confidentiality? | It demonstrates directory filtering. The separate download endpoint also checks the session and document policy before reading bytes. If asked for a live comparison, use the same known demo download link in the viewer window before and after approval during rehearsal or a fresh run. |
| Can the uploader download a rejected file? | A staff owner can view the record and the administrator’s rejection remarks. Only an administrator can download the rejected file. Pending files remain available to their owner and admins. |
| What stops someone from guessing a password? | PHP checks the submitted password with `password_verify()`. After five recent failures for a username, further attempts for that username are throttled until the 15-minute window permits another attempt. |
| What happens after deactivation? | The account cannot sign in. On a later protected request, the current-user lookup also requires an active account, so an existing session loses access. |
| Are files encrypted? Are logs immutable? | The upload and download code uses private file storage, access checks and SHA-256 integrity verification. SHA-256 is a checksum. The app appends audit records and gives administrators a read-only log viewer. Database administrators have separate privileges. |
| What does the app do with hostile form input? | PDO binds user-supplied values. The output helper escapes user text for HTML. State-changing forms carry a token tied to the session. Upload checks cover type and size. Each mechanism addresses a different risk. |

**Implementation references.** [Role and document policy](../app/lib/rbac.php), [authentication](../app/lib/auth.php), [sessions](../app/bootstrap.php), [form tokens](../app/lib/csrf.php), [upload validation](../app/lib/validate.php), [upload](../public/documents/upload.php), [download and checksum](../public/documents/download.php), [approval decisions](../public/admin/approvals.php), [log viewer](../public/admin/logs.php), [security requirements](01-REQUIREMENTS.md).
