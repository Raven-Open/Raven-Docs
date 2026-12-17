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

## Contents

**Your data**

- [What Raven stores](data/what-raven-stores.md): every kind of data, where it lives and whether it's encrypted
- [Encryption](data/encryption.md): how your key works
- [Privacy modes](data/privacy-modes.md)
- [Your school passwords](data/credentials.md)
- [Sessions and deleting your account](data/sessions.md)
- [Other services involved](data/third-parties.md)

**Integrations**

- [Google Classroom](integrations/google-classroom.md)
- [StudentVUE](integrations/studentvue.md)
- [Minga FlexTime](integrations/minga.md)

**How Raven decides**

- [Decision-making & estimates](decision-making/README.md): every automatic rule, weight, cutoff, and readable Python snippet
  - [Course matching](decision-making/course-matching.md)
  - [Assignment matching](decision-making/assignment-matching.md)
  - [Test detection](decision-making/test-detection.md)
  - [Grade calculations](decision-making/grade-calculations.md)

[Roadmap](ROADMAP.md): what isn't built yet.
