# Minga FlexTime

Optional, and separate from Classroom and StudentVUE. Raven can sign you up for FlexTime automatically, and you can register by hand from the FlexTime page.

## How it connects

Raven's server logs in to Minga with your Minga email and password. If you sign in to Minga with Google, create a password first using Minga's "Forgot password". See [Your school passwords](../data/credentials.md) for how it's kept.

## Auto-signup

- **Default:** a first choice and two backups, with an on/off switch. Used whenever registration opens.
- **Pre-registration:** for one date, a first choice and one backup. Tried before your default when that date opens. If your first choice isn't available, you get a notification.

Raven checks for you about once a day, timed for when registration usually opens, and right away when you log in or save a choice.

## What Raven never does

- **Replace a sign-up.** If you're already signed up for a period, auto-signup leaves it alone. The only way Raven changes an existing sign-up is when you switch by hand on the FlexTime page.
- **Retry a refused login.** If Minga rejects your password, Raven waits until you sign in to Minga through Raven again, so your account doesn't get locked.
- **Share your picks.** Who picked what never leaves Raven's server.

## Fairness

When many Raven users want the same class, pre-registrations go first, in the order they were made, and defaults go in random order. Raven warns you when more students default to a class than it has room for, and limits how many students can pre-register for the same class on the same date. Students who sign up in Minga themselves aren't affected.

## What's stored

Your choices, pre-registrations and their status are kept in the shared database so the background worker can act on them. The FlexTime class list (name, teacher, room, capacity) is shared by everyone at your school. See [What Raven stores](../data/what-raven-stores.md).

## Inactivity

After 15 days without using Raven, auto-signup turns off and you get a notification. Using Raven again turns it back on.
