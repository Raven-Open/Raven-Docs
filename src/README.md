# Raven

Raven is a student companion app for high school students (14 and up). It brings together:

- **Google Classroom:** your classes, classwork and announcements.
- **StudentVUE:** grades, attendance and "what if" grades.
- **Minga FlexTime:** automatic FlexTime sign-up.

Each of these is optional. Raven is a web app you can install on your phone or computer (PWA), at [raven.chronosirius.xyz](https://raven.chronosirius.xyz).

These docs are for anyone who wants to know exactly what Raven keeps about them, who can read it, and how each connection works before signing up.

## In short

- **Grades, attendance and other school records are always encrypted** with a key that only your login can unlock.
- **Your school passwords are always encrypted** when stored. They're only readable in memory while Raven is syncing for you.
- **Raven never changes anything in Google Classroom.** Your Classroom connection is a script in *your* Google account, and it's read-only.
- **Raven isn't run by your school,** and your school can't see your Raven account.

## Where to start

- [What Raven stores](data/what-raven-stores.md) lists every kind of data, where it lives and whether it's encrypted.
- [Encryption](data/encryption.md) explains how your key works.
- The **Integrations** pages say what Raven reads from each service and what it never does.
- The [Roadmap](ROADMAP.md) lists what isn't built yet.
