# Your school passwords

Raven needs your **StudentVUE** password to fetch grades and your **Minga** password for FlexTime auto-signup. Here is how they're handled.

## When they're stored

- **Only passwords that work are stored.** Raven tests each one with a login first.
- **They're kept in your [vault](what-raven-stores.md),** encrypted with your key, and separately from your Raven password. Changing one doesn't affect the others.
- **At signup** you can say that your StudentVUE password is the same as your Raven password. Raven tries it once, and if it fails, asks for the StudentVUE password separately. Even when they're the same, it's stored as its own encrypted entry.

## When they're readable

**Only in memory, and only while syncing for you.**

1. When you log in to Raven, the server opens your vault and hands your StudentVUE and Minga logins to the background worker.
2. The worker keeps them in memory only. That memory is never written to disk: no swap, no crash dumps, and the worker is a separate process, so updates to the website don't restart it.
3. Passwords are wiped from memory as soon as they're no longer needed.

If the worker restarts, it forgets everything. Background sync stops, and you get a notification asking you to log in to Raven again.

## When syncing stops

- **15 days without using Raven:** background sync and FlexTime auto-signup stop, and the worker drops your logins. Using Raven again starts them back up.
- **A refused login:** if StudentVUE logs Raven out, it tries again once. If Minga refuses a login, Raven doesn't try again until you sign in to Minga through Raven, so your Minga account can't get locked.
- **Logging out everywhere** or **deleting your account** drops your logins from the worker.

## Changing a password

If you change your StudentVUE password, update it in **Settings**. Raven checks the new password with one login before saving it. Your Minga connection is also managed in Settings.

## Signing in with Google

If you sign in to StudentVUE or Minga with a Google button, you don't have a password for Raven to use. Use that service's "Forgot password" flow to create one first. Raven has a help page for each.
