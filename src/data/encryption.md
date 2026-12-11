# Encryption

## Your key

When you sign up, Raven makes one random key just for you. It encrypts your [vault](what-raven-stores.md), so whoever has this key can read your grades, attendance and stored school passwords.

Raven never stores this key as-is. It stores one **encrypted copy per way of logging in**:

- **Your password:** turned into an unlocking key by a deliberately slow process, so guessing passwords is expensive.
- **Each backup code:** works the same way.
- **Passkeys** (planned).

Logging in with any of them unlocks the same key. Changing or losing one login method doesn't affect the others, and being logged out everywhere loses nothing.

## While you're logged in

Your browser holds a session cookie. The cookie is **encrypted** (not just signed) with a secret only the server has, and it carries your key so the server can open your vault while handling your requests. Code running on the page can't read it.

Every request is also checked against a list of your active sessions. Removing a session from that list makes its cookie useless right away, even before it expires.

**What this means:** while you're using Raven, the server can read your vault in order to answer you. When you aren't, the server has no readable copy of your key.

## Background sync without your key

The background sync process (the "worker") fetches new grades while you're away, but it never has your key. Instead it seals new data to your account's **public key**. Sealed data can only be opened with your key, so the worker can write to your [inbox](what-raven-stores.md) but can't read it, or your vault. The server merges your inbox into your vault the next time you use Raven.

## What's encrypted in each mode

| | Standard mode (current) | Strict mode (planned) |
|---|---|---|
| Grades, attendance, other StudentVUE records | Encrypted | Encrypted |
| School passwords and Apps Script secret | Encrypted | Encrypted |
| Private notes | Encrypted | Encrypted |
| Your class list, links between classes, assignment edits | Server-readable | Encrypted |
| Email address | Server-readable | Server-readable |

See [Privacy modes](privacy-modes.md).

## In transit

All connections to Raven use HTTPS. Your browser talks to Raven's server directly. The website's host (Vercel) only serves the app's files and never sees your data. See [Other services involved](third-parties.md) for the network provider in between.

## Who does the encrypting

Raven's server does all encryption and decryption. Your browser sends ordinary data over HTTPS, and the server checks it before encrypting. Raven is not end-to-end encrypted: the server can read your vault while handling your requests.
