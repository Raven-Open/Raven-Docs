# What Raven stores

Raven keeps data in three places:

- **Your vault:** a private, encrypted database file for each student. Only your login can unlock it (see [Encryption](encryption.md)).
- **Your inbox:** a drop box where the background sync process leaves new data for you. Everything in it is sealed so that only your vault's key can open it, and it's emptied into your vault the next time you use Raven.
- **The shared database:** information Raven's own features need, which the server can read.

Your browser also keeps a copy of some data so pages open quickly.

## In your vault (encrypted)

| Data | Notes |
|---|---|
| Grades, assignment scores, grading categories and grading periods | From StudentVUE |
| Attendance | From StudentVUE |
| Student info from StudentVUE | |
| History of changes to the above | So Raven can tell you what changed |
| StudentVUE and Minga passwords | See [Your school passwords](credentials.md) |
| Your Apps Script's address and secret | See [Google Classroom](../integrations/google-classroom.md) |
| Private notes | |

## In the shared database (server-readable)

| Data | Why Raven needs it |
|---|---|
| Your email address | Logging in |
| Your account's public key | So background sync can seal data to your inbox without being able to read your vault |
| Encrypted copies of your key (one per login method) | Logging in; unreadable without that login (see [Encryption](encryption.md)) |
| Privacy mode, storage used, account creation and last login times | Account settings and quotas |
| Sessions: device name, login time, last seen, expiry | Lets you see and sign out your devices |
| Classes you're in: class name, period, teacher, room, Classroom link | Building your class list and linking StudentVUE classes to Classroom classes |
| Which StudentVUE classes and assignments are linked to which Classroom ones, and links you rejected | [Assignment matching](../integrations/studentvue.md#matching-with-classroom) |
| Classes you've hidden | |
| Your edits to Classroom assignments, and whether each one is shared | Edits and planned suggestions. Classroom's own text is never stored |
| FlexTime choices: on/off, your picks, pre-registrations and their status | [Auto-signup](../integrations/minga.md) |
| FlexTime class list (name, teacher, room, capacity) | Shared by everyone at the school. It never says who picked what |
| Push notification subscriptions | Sending notifications to your devices |
| A fingerprint of your Apps Script, and of its push key | Recognizing your script. Neither can be turned back into the original |

Your grades never go in the shared database, not even in standard mode.

## On your device

- **Classroom classwork, announcements and assignments,** so they show right away and refresh in the background. Logging out clears them.
- **Small preferences** such as theme and the last tab you opened in each class.

## What Raven doesn't keep

- **Classroom coursework.** It stays on Google's servers. Raven fetches it when needed and keeps only your own edits.
- **Your Raven password.** It's only used to unlock your key and is never stored.
- **Request contents in logs.** Server logs record the kind of request and the page address only, never what you sent, your cookies or your passwords.
- **Plain IP addresses or emails in abuse limits.** Login and signup limits only keep a scrambled, keyed fingerprint, and only for a short window.

## Backups

The server is backed up regularly. Vaults are copied as they are, still encrypted, and are never opened for backups. Backups are deleted after a set number of days. Data from a deleted account can remain in older backups until they're deleted.
