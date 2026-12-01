# SDMS presentation and live demo

ITEC 85 · Cavite State University · 2 December 2026

[Open the six-slide PowerPoint](SDMS-Presentation.pptx). Budget **15 minutes plus Q&A**. Use PowerPoint Presenter View for the speaking notes. Keep the projector on the browser after slide 6.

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
