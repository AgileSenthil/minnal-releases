# Minnal privacy statement (beta)

Minnal is a task manager that runs on your own Windows PC. This page explains what it keeps, where, and what it ever sends.

## The short version

- **Your tasks stay on your PC.** There is no Minnal account and no Minnal server. We cannot see your tasks.
- **Nothing is sent unless you turn it on or press a button.** This page lists every case.
- **No advertising and no tracking.** Minnal never sells or shares your data.

## What Minnal keeps on your PC

Everything you put in Minnal, for example tasks, notes, projects, people's names and numbers, meeting notes, goals and settings. It is kept in one database file in your Windows profile (`%LOCALAPPDATA%\Minnal`), together with a daily copy of it (the last 14 days are kept) and a small log of what the program did (start-up, backups, errors; never your tasks' text).

Minnal works only on your PC: it answers only to programs on this computer, never to other computers on your network. Other Windows users on the same PC have their own separate Minnal, and they can't open yours. If you turn on Windows Hello protection, another program on your PC can read your tasks but can't change them or act as you.

Minnal also keeps a few **usage counts** on your PC, for example how many tasks you added or completed, how many days you used it, and which screens you opened. These are only numbers and dates, never what your tasks say. You can see all of them under ⚙ → **Your data**. They are not sent anywhere.

## When something leaves your PC

| When | What is sent | To whom |
|---|---|---|
| You add a calendar by its private link | A request to read that calendar, every 5 minutes while Minnal runs | The calendar's provider (e.g. Google, Outlook) |
| You sign in with Google | See "Google Calendar" below | Google |
| You press **WhatsApp** on a task | The message you see, when WhatsApp opens | WhatsApp (you press Send there yourself) |
| Once a day, if the update check is on (⚙ → About Minnal) | A request for the latest version number; nothing about you or your PC | The Minnal download page on GitHub |

Minnal never sends messages for you. It prepares them, and you send them yourself. If you write to us, you choose what to put in the e-mail.

## Google Calendar

If you choose **Connect Google**, Minnal asks Google for two permissions:
- **to see your calendars and events**, so your meetings show in Minnal and count as busy time;
- **to add and change events**, used only when you ask Minnal to put a task or a meeting copy into one of your calendars, or when you set an auto-send rule.

What Minnal does with them:
- It reads your events and keeps a copy on your PC, from 30 days back to 90 days ahead.
- An entry it writes holds only the task's title and a short reference ("Minnal task T-123"), never your notes.
- It changes or removes only the entries it made itself. Each one is marked, and Minnal checks the mark first.
- Your Google sign-in is locked with Windows' own protection for your user account, and it never leaves your PC.
- Choosing **Disconnect** removes the sign-in and tells Google to cancel Minnal's access. You can also remove it at any time from your Google account's third-party access page.

Minnal's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Data from Google is used only to show and update your own calendar inside Minnal on your PC. It is not transferred to anyone, not used for advertising, and not read by people.

## Your choices

- **Export** everything (⚙ → Your data) as a file you can keep, or as a readable list.
- **Delete** everything: uninstall Minnal and answer **Yes** when it asks whether to delete your tasks too. If you answer No, your data stays, in case you reinstall.
- **Turn off** the update check: ⚙ → About Minnal → untick "Check once a day".

## Children

Minnal is not designed for children under 13.

## Changes to this statement

A new version of Minnal may come with an updated statement. The date below shows when it last changed, and the release notes say what changed.

## Contact

Questions or worries: **MinnalZone@outlook.com**.

*Last updated: 23 December 2026.*
