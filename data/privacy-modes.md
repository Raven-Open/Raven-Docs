# Privacy modes

Raven has two privacy modes. **Only standard mode exists today.** Strict mode is planned.

The rule behind both: information that isn't meant for Raven (grades and other school records, private notes, your passwords) is always encrypted. Information that Raven's own features run on (your class list, assignment edits) is readable in standard mode.

## Standard (default)

- Grades, attendance, other StudentVUE records, school passwords and private notes are encrypted.
- Your class list, the links between your StudentVUE and Classroom classes, your assignment edits and your FlexTime choices are server-readable, because background sync, matching and edit suggestions need them.
- **Forgot password** (planned) resets the account and re-syncs from StudentVUE and Classroom. Your history and notes are lost.

## Strict (planned)

- Everything in the database is unreadable without your key, including which classes you're in. Raven can still find the one record a request needs without decrypting everything.
- The server can only read your data while handling your requests.
- Features that need the server to read your data while you're away (background sync, Q&A, edit suggestions) don't work.
- **Forgot password** only works through another login method (a backup code or passkey). Without one, the account can't be recovered.

## Switching

You'll be able to switch modes at most once every 14 days.
