# Google Classroom

Optional. Without it, Raven works with StudentVUE only.

## How it connects

Raven has no "Sign in with Google" access to your account. Instead, **you create a small Google Apps Script in your own Google account**, and Raven's server talks to that script.

1. On a computer, open [script.new](https://script.new). Apps Script doesn't work on phones, so setup is desktop-only.
2. Share the script with Raven's service account as an Editor and paste its link into Raven.
3. Raven shows the script's name and owner so you can confirm it's yours, then writes the code into it.
4. You deploy it with the settings Raven prefills and accept Google's permission prompt. Raven finds the deployment itself.

You can read every line of the script in the Apps Script editor at any time.

## What the script can access

All of it is **read-only**:

| Permission | Used for |
|---|---|
| Your Classroom courses, topics and announcements | Your class list and stream |
| Classwork and materials, plus **your own** work and submissions | Assignments |
| Google Docs and Sheets (read-only) | The planned calendar page. Nothing reads them yet |
| Connecting to external services and managing its own triggers | Telling Raven when a class has updates |

Google lets you untick individual permissions. Raven checks which ones were granted, names any that are missing, and tells you how to grant them.

## What Raven never does

- **Change anything in Classroom.** It can't turn in or edit your work. To submit, Raven links you to the assignment in Classroom.
- **Store Classroom coursework.** It stays on Google's servers. Raven only stores your own edits (see below), and your browser caches classwork until you log out.
- **Let your browser reach the script.** Only Raven's server calls it, with a secret only Raven has. The script keeps a fingerprint of that secret, never the secret itself.

## Keeping the script honest

Raven's service account checks, through Google's Apps Script API, that your deployment is running the exact code Raven wrote and hasn't changed since. If it has, Classroom pauses until it's fixed.

When Raven updates the script's code, the app tells you. Raven writes the new code into your existing script and you only need to redeploy it.

## Background updates

Every so often the script tells Raven *which class* has something new, never what changed. Raven then fetches the details itself. If someone got hold of that notice key, the worst they could do is trigger extra refreshes, which are rate-limited.

## Your edits (partials)

You can edit an assignment's title, due date and instructions in Raven. Raven saves only your changes, stored as differences from Classroom's text. In standard mode they're server-readable and are shared by default for planned [edit suggestions](../ROADMAP.md). You can stop sharing any assignment at any time.

## Disconnecting

Delete the script or its deployment in [script.google.com](https://script.google.com), or stop sharing it with Raven's service account. Deleting your Raven account doesn't delete the script.
