# Sessions and deleting your account

## Keep me logged in

- **Off:** your session ends when you close the browser.
- **On:** your session stays on that device until it expires. This also lets notifications load fresh data when they arrive.

## Your devices

Settings lists every active session with its device, login time and when it was last used. You can sign out any of them, or **log out everywhere**, which ends every session at once and drops your school logins from the background worker.

Logging out of a browser also:

- turns off notifications for that browser
- clears the Classroom data cached on that device

## Login protection

- Signup is protected by reCAPTCHA and by limits on attempts.
- Login limits only count **failed** attempts, so someone else guessing at your email can't lock you out from another place. A successful login resets your count.
- Abuse limits store keyed fingerprints of emails and IP addresses, never the plain values.

## Deleting your account

**Settings → Delete account** asks for your Raven password. Then Raven:

1. drops your logins from the background worker
2. deletes your account from the shared database, including every encrypted copy of your key, your sessions, class list, links, edits, FlexTime choices and push subscriptions
3. deletes your vault and inbox files

This can't be undone. Copies already in [backups](what-raven-stores.md#backups) stay there until those backups are deleted on schedule.

Your Classroom Apps Script stays in your Google account. You can delete it from [script.google.com](https://script.google.com).
