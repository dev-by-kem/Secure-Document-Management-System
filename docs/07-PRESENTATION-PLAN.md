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
| 3:40–5:00 | 5. How SDMS protects the file · Dyna | “Before Edcel can download the memo, we check two things. Is he allowed to have it? And does the file still match the one Mycah uploaded?” Point to the activity log when you explain who approved it. |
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

#### How we store passwords (SR-1)

When someone sets a password, SDMS saves a one-way calculation called a password hash. At sign-in it uses that saved value to check the password the person typed.

**Where in the project** · `public/admin/users.php` (create and reset), `app/lib/auth.php` (attempt_login).

**Presenter line** · “If someone reads the account table, they see a password hash. We can check whether a password is correct without keeping a readable copy.”

#### Sign-in and repeated password guesses (SR-2)

The system checks the password and whether the account is active. It counts failed sign-ins for each username over the past 15 minutes. Once that count reaches five, it temporarily refuses further attempts for that username.

**Where in the project** · `app/lib/auth.php` (attempt_login, require_login), `public/login.php`.

**Presenter line** · “If someone keeps guessing Edcel’s password, the system makes them wait before they can try again.”

#### Keeping a sign-in secure (SR-7)

After a successful login, the browser gets a fresh sign-in ID. Cookie settings limit which requests carry it and prevent page scripts from reading it. Logout ends the session. The sample configuration also ends it after 30 minutes of inactivity.

**Where in the project** · `app/bootstrap.php` (cookie settings and idle check), `app/lib/auth.php` (attempt_login, do_logout), `app/config/config.sample.php`.

**Presenter line** · “If I leave the demo laptop idle long enough, the next page asks me to sign in again. That limits how long someone can use my unattended account.”

#### Account deactivation (SR-9)

Admins can change an account’s status. Sign-in checks that status, and the current-user lookup requires an active account on subsequent protected requests.

**Where in the project** · `public/admin/users.php` (toggle_status), `app/lib/auth.php` (current_user, attempt_login).

**Presenter line** · “If a staff member leaves, the administrator can revoke access even while that person still has a browser window open.”

### Who may open the memo?

#### Permissions by role (SR-3)

The approval page checks the role of the person who opens it. If a viewer follows the link, the server refuses access and records the attempt.

**Where in the project** · `app/lib/rbac.php` (require_role), `public/admin/approvals.php`.

**Presenter line** · “Denise has the right link and a valid login. She still can’t approve the memo because only an administrator can do that.”

#### Approval and document ownership (SR-3 / SR-4)

The selected category determines whether a new upload starts pending or approved. The directory filters by owner and status. Detail and download checks enforce the document policy separately. A staff owner can read rejection feedback, but only an admin can download a rejected file.

**Where in the project** · `public/documents/upload.php`, `public/documents/index.php`, `app/lib/rbac.php` (can_access_document, can_download_document).

**Presenter line** · “Watch Edcel search twice. He keeps the same account. Approval changes who may read this particular memo.”

#### Private file storage and download permissions (SR-4)

SDMS saves uploads under random names in a folder outside the public website. When someone clicks Download, the server checks permission before sending the file with its original name.

**Where in the project** · `public/documents/upload.php`, `public/documents/download.php`, `storage/uploads/.htaccess`.

**Presenter line** · “Edcel can have the exact download link while the memo is pending. The server still checks whether he’s allowed to receive the file.”

#### Keeping error details private (SR-4 / SR-6)

If an unexpected error occurs, the application saves the technical details in a server log and shows the visitor a short error message.

**Where in the project** · `app/bootstrap.php` (set_exception_handler).

**Presenter line** · “If the database fails, the visitor sees that something went wrong. Our team can look up the cause without exposing internal details on the page.”

### Forms, searches and uploads

#### Keeping search text separate from database commands (SR-5)

SDMS supplies the database instructions separately from the words someone types. The directory also offers a fixed set of sorting options.

**Where in the project** · `app/lib/db.php` (native prepares), `app/lib/auth.php` (login query), `public/documents/index.php` (search and sortMap). Technical term: SQL injection prevention.

**Presenter line** · “If I search for a memo, the database uses what I typed as the words to look for. Typing in the search box can’t change which documents I’m allowed to see.”

#### Protecting the approval form (SR-6)

SDMS puts a hidden code on the approval form and ties it to the administrator’s sign-in. Before changing a record, it checks that code. If the code is missing or wrong, it refuses the change and records the attempt.

**Where in the project** · `app/lib/csrf.php` (csrf_field, csrf_check), `public/admin/approvals.php`. Technical term: cross-site request forgery (CSRF).

**Presenter line** · “Suppose Elijah is signed in and another website tries to submit an approval using his browser. Without the matching code from his SDMS form, the memo stays pending.”

#### Displaying document titles safely (SR-6)

A browser uses angle brackets to recognize parts of a web page. When SDMS displays text supplied by a user, it writes those special characters in a form the browser shows literally.

**Where in the project** · `app/lib/helpers.php` (`e()` calls `htmlspecialchars()`), `public/documents/view.php` (document title and other text).

**Presenter line** · “If Mycah types <Draft> in the title, Edcel sees the word and both brackets exactly as she typed them. The browser treats the title as text, so it can’t change the page or run code.”

#### Checking uploaded files (SR-6)

The server checks that a file arrived, contains data, fits the configured size limit and has an allowed filename ending that matches its detected type. It also checks the selected category. The sample limit is 10 MB.

**Where in the project** · `app/lib/validate.php` (validate_upload, ALLOWED_UPLOADS), `public/documents/upload.php`, `app/config/config.sample.php`.

**Presenter line** · “Calling a file a PDF doesn’t make it one. We check what actually arrived, along with its size, before we accept the upload.”

### Integrity and accountability

#### Checking whether a file has changed (SR-10)

At upload, SDMS calculates a digital fingerprint from the file’s contents and saves it. At download, it calculates the fingerprint again. If the two differ, the server stops the download and records the problem.

**Where in the project** · `public/documents/upload.php` and `public/documents/download.php` (SHA-256 file fingerprint, `CHECKSUM_MISMATCH` log entry).

**Presenter line** · “When Mycah uploads the memo, we save its digital fingerprint. Before Edcel downloads it, we check the fingerprint again. If it’s different, the file has changed, so we block the download and log what happened.”

#### Keeping the file and its record together (SR-10)

SDMS saves the document record only after it has stored the file successfully. If the file move fails, it undoes the new record. The database also checks that the category and people named in the record exist.

**Where in the project** · `public/documents/upload.php` (beginTransaction, commit, rollBack), `database/schema.sql` (documents foreign keys).

**Presenter line** · “If Mycah’s file fails to save, we undo the new entry. She won’t see a memo listed as successfully uploaded when there’s no file to open.”

#### Removing a document from circulation (SR-10)

The server checks that the person removing the file owns it or is an administrator. It marks the record as deleted and records the time. Only admins can access deleted items.

**Where in the project** · `public/documents/delete.php`, `app/lib/rbac.php` (can_access_document).

**Presenter line** · “When Mycah removes her memo, it disappears from the viewer’s directory. The administrator can still see the record.”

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
| Which security requirements did the demo cover? | We showed who could release the memo, when Edcel could read it, and how the administrator could trace what happened. Those are examples of access control, confidentiality and accountability. |
| Is the viewer’s empty search enough to prove confidentiality? | The empty search shows that the directory hides the draft. There’s a second check when Edcel asks for the file itself. Even with the download link, he can only get the memo after approval. |
| Can the uploader download a rejected file? | A staff owner can view the record and the administrator’s rejection remarks. Only an administrator can download the rejected file. Pending files remain available to their owner and admins. |
| What stops someone from guessing a password? | We count failures for each username over the last 15 minutes. Once there are five, the system makes anyone trying that username wait. This slows repeated guesses. |
| What happens after deactivation? | The account cannot sign in. If the person was already signed in, the system checks again the next time they open a protected page and refuses access. |
| Does SDMS encrypt the uploaded file? Who can change the logs? | SDMS stores the file in a private folder and checks who can download it. The fingerprint detects changes. It doesn’t encrypt the file. Admins can read the activity log in SDMS. Someone with direct database privileges has a different level of access. |
| What if someone types code into a title or the search box? | A title is displayed as text, even if it contains characters a browser normally uses for page instructions. In the search box, the database uses those words only as a search term. The person typing can’t use either field to give the system new instructions. |

**Implementation references.** [Role and document policy](../app/lib/rbac.php), [authentication](../app/lib/auth.php), [sessions](../app/bootstrap.php), [form tokens](../app/lib/csrf.php), [upload validation](../app/lib/validate.php), [upload](../public/documents/upload.php), [download and checksum](../public/documents/download.php), [approval decisions](../public/admin/approvals.php), [log viewer](../public/admin/logs.php), [security requirements](01-REQUIREMENTS.md).
