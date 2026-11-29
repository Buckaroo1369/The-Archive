# The Archive — NBSC Course Output Archiver (Prototype v0.1)

## What this is
A local, front-end demonstration of the proposed NBSC academic repository. It uses sample academic records and browser localStorage to demonstrate navigation, searching, filtering, output details, ratings, comments, simulated accounts, submission metadata, and an administrator approval queue.

## Important prototype limitations
- This is not an official NBSC service.
- All records are sample/demo data.
- Sign-in and user roles are simulated in the browser. They are NOT secure authentication.
- Submission metadata is stored in the current browser's localStorage.
- The selected upload file is NOT uploaded or stored. File preview/download is a placeholder.
- Ratings and comments are local demo interactions, not protected against duplicate accounts or manipulation.
- Google Classroom / Google Drive API integration is NOT implemented.
- No production backend, database, cloud storage, institutional domain, or deployment is included.
- The Google Fonts import requires internet; the interface otherwise has local CSS and JavaScript.

## Run locally
1. Extract the ZIP.
2. Open the `the-archive-prototype` folder in VS Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.
4. For the best local development workflow, run Live Server from `index.html`.

No package installation is required.

## Demo walkthrough
1. Browse the homepage and featured outputs.
2. Open **Browse Archive**, search for an output, and use the filters.
3. Open an output card to view details.
4. Click **Sign in** and choose a demo role.
5. To test submission, sign in as Student or Faculty, then choose **Contribute an output**.
6. To test approval, sign in as **Administrator**, open the Admin page, and approve a pending submission.
7. Return to Browse Archive to see the approved record.

## Reset demo data
Open the browser developer console and run:
```js
localStorage.removeItem("archivePrototypeOutputsV1");
localStorage.removeItem("archivePrototypeAccountV1");
location.reload();
```

## Suggested next development increments
1. Replace simulated accounts with backend authentication and role-based authorization.
2. Create a MySQL database and PHP backend.
3. Implement actual file uploads with validation, size limits, safe storage, and download authorization.
4. Add persistent ratings, comments, and moderation.
5. Implement Google OAuth and authorized Classroom/Drive API workflows.
6. Add audit logs, backups, retention rules, and production security controls.
