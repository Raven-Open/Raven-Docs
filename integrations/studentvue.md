# StudentVUE

StudentVUE (Synergy, by Edupoint) is your school's student information system. Raven uses it for grades, attendance and "what if" grades.

## Districts

You pick your district from a list of supported StudentVUE sites. Right now that's Pleasanton.

## Signing up

For now, a working StudentVUE login is how Raven verifies your account (email verification is [planned](../ROADMAP.md)). If your StudentVUE username is the email you sign up with, that login verifies you.

## How Raven connects

Browsers aren't allowed to talk to StudentVUE directly, so Raven's server logs in to your district's StudentVUE portal for you, using your StudentVUE password. See [Your school passwords](../data/credentials.md) for how that password is kept.

## What Raven fetches

- your classes, teachers, rooms and periods
- grades, assignment scores, grading categories and grading periods
- attendance
- basic student info

Everything except your class list is stored encrypted in your [vault](../data/what-raven-stores.md). Raven only **reads** from StudentVUE and never changes anything there.

## Syncing

- **In the background:** while you're logged in to Raven, the background worker keeps a StudentVUE session open and checks for changes. New data is sealed to your inbox, where only your key can open it.
- **On demand:** pressing the sync time syncs StudentVUE and Classroom together. It's rate-limited so Raven doesn't overload your district's portal.
- Background sync stops after **15 days** without using Raven, and when the worker has to forget your login (see [Your school passwords](../data/credentials.md#when-syncing-stops)).

## Hypothetical grades

"What if" grades are calculated for you and don't change anything in StudentVUE. See [Grade calculations](../decision-making/grade-calculations.md) for the exact formulas, rounding rules, and target-grade solver math.

## Matching with Classroom

Raven links your StudentVUE classes and assignments to the matching Classroom ones by comparing titles, numbers, due dates, points and any Classroom links StudentVUE shows. Matching only happens within your own classes. Confident matches are linked automatically, close calls ask you, and corrections are remembered. The links are server-readable in standard mode (see [What Raven stores](../data/what-raven-stores.md)).
