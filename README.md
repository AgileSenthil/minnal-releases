<p align="center"><img src="assets/minnal-256.png" width="120" alt="The Minnal logo: a tick in motion"></p>

<h1 align="center">Minnal</h1>
<p align="center"><b>Your tasks, done in a flash.</b><br>A private task manager for Windows. Beta.</p>

<p align="center">💬 <b>Follow up on WhatsApp in one tap</b> · 🔒 <b>Private:</b> no account, your tasks stay on your PC · 🌅 <b>Plan my day</b> and 🗓 <b>Weekly review</b> built in · <b>Free</b></p>

<p align="center"><a href="https://github.com/AgileSenthil/minnal-releases/releases/latest"><b>⬇ Download the latest version</b></a> · <a href="#install">How to install</a> · <a href="PRIVACY.md">Privacy</a> · <a href="TERMS.md">Terms</a> · <a href="#help-and-feedback">Help</a></p>

---

*Minnal* (மின்னல்) means lightning in Tamil. Most of looking after tasks is three moves: **mark it done, move it to another day, or remind someone**. Minnal keeps each of them to one tap, on every list.

This page is the home of Minnal's downloads. It holds the installers, their checksums and the release notes. Minnal's source code is not published here.

## See it

*Screenshots from Minnal's built-in demo: the tasks and meetings are made-up samples.*

<p align="center"><img src="assets/screens/whatsapp.png" width="860" alt="Waiting for: a task waiting on Ravi for 4 days, with the reminder message written and an Open WhatsApp button"><br><b>Follow up on WhatsApp.</b> Minnal tracks who owes you what, writes the reminder and opens WhatsApp with it. You press Send.</p>

<p align="center"><img src="assets/screens/plan-my-day.png" width="860" alt="Plan my day: three steps, overdue tasks with one-tap buttons, and the morning digest"><br><b>Plan my day.</b> A few minutes each morning: carry over, pick today, block the time.</p>

<p align="center"><img src="assets/screens/weekly-review.png" width="860" alt="Weekly review: seven steps, one-tap buttons for each item, and a weekly reminder"><br><b>Weekly review.</b> Seven short steps once a week, so nothing slips.</p>

<p align="center"><img src="assets/screens/today.png" width="860" alt="Today: overdue and today's tasks with one-tap buttons, today's meetings, and Plan my day"><br><b>Today.</b> Everything due, with one tap to finish it, move it or send a reminder, and your meetings beside it.</p>

<p align="center"><img src="assets/screens/run-rate.png" width="860" alt="Run rate, marked Coming soon: a preview with sample data of what helpers finished each day"><br><b>Run rate (coming soon).</b> A preview with sample data: what your helpers got done, and a switch to pause them. Not in this beta.</p>

## Contents

- [See it](#see-it)
- [What Minnal does](#what-minnal-does)
- [Your privacy in short](#your-privacy-in-short)
- [What you need](#what-you-need)
- [Install](#install)
- [Using Minnal](#using-minnal)
- [Updating](#updating)
- [Your data and backups](#your-data-and-backups)
- [Closing and stopping Minnal](#closing-and-stopping-minnal)
- [Uninstalling](#uninstalling)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)
- [Help and feedback](#help-and-feedback)

## What Minnal does

- **WhatsApp follow-ups.** **Waiting for** keeps what other people owe you and for how long. One tap writes the reminder and opens WhatsApp with it; you press Send. Minnal never sends anything by itself.
- **One tap, everywhere.** Every list has **Done**, **Reschedule** (today, tomorrow, next week, or a date) and **WhatsApp**: Minnal writes the reminder and opens WhatsApp with it; you press Send.
- **Plan my day.** Three short steps each morning: carry over what's overdue, pick what you'll really do today, and block time for it. A morning notification can open it for you.
- **Your calendar beside your tasks.** Sign in with Google, or add any calendar (Outlook, iCloud…) by its private link. Meetings appear on Today and in the Week, and count as busy time. Put a task into Google Calendar when you want to.
- **Reminders.** Windows notifications before a meeting, a task with a time, or a time block, even with the Minnal window closed.
- **Type it the way you say it.** `Pay electricity bill tomorrow 6pm` or `Call Ramesh every monday @Family`: Minnal reads the date, the repeat and the project.
- **Weekly review.** Seven short steps once a week (Inbox, overdue, waiting for, projects and goals, someday, next week, stale), with a reminder on the day you choose.
- **Focus and goals.** A focus timer that logs the time worked, goals linked to tasks, templates for lists you repeat, and repeating tasks.
- **People.** The people you remind, with their WhatsApp number or e-mail, so a reminder goes to the right person in one tap.
- **Safe with your data.** A copy saved every day, export at any time, and Windows Hello so only you can change your tasks.
- **Try it first.** A demo with sample tasks shows how everything works without touching your own list.

Screens marked **Coming soon** (working with AI assistants, the activity dashboard, Outlook sign-in) are previews with sample data. Nothing in them is real or saved.

## Your privacy in short

- Your tasks stay **on your PC**. There is no Minnal account and no Minnal server; we cannot see your tasks.
- Minnal answers only to programs on your own PC, never to other computers on your network.
- Nothing is sent unless you turn it on or press a button: a calendar you add, Google if you sign in, WhatsApp when you press it, and a once-a-day check for a new version (you can turn it off).
- No advertising, no tracking, no selling or sharing of data.

The full statement is in [PRIVACY.md](PRIVACY.md).

## What you need

| | |
|---|---|
| Windows | Windows 10 (version 1809 or later) or Windows 11, 64-bit |
| Browser | Microsoft Edge, which is already on every such PC. Minnal opens in its own Edge window. |
| Disk | About 150 MB, plus your data |
| Rights | No administrator rights needed. Minnal installs for your Windows user only. |
| Internet | Not needed to use Minnal. Needed only for calendars, Google sign-in, WhatsApp and the update check. |

## Install

### 1. Download

On the [latest release](https://github.com/AgileSenthil/minnal-releases/releases/latest), under **Assets**, download **`MinnalSetup-<version>.exe`**.

Ignore the two **Source code** files in the list. GitHub adds them to every release by itself and they can't be removed. They contain only the pages you're reading now, not Minnal.

Edge may say the file "isn't commonly downloaded". That is because the beta is new. Choose **⋯ → Keep → Keep anyway**, but only for a file from this page.

### 2. Check it's the real file (recommended, one minute)

Each release lists a **SHA-256** code for the installer, also in `SHA256SUMS.txt`. To compare:

1. Open the Start menu, type **PowerShell** and open it.
2. Type the line below (with the version you downloaded) and press Enter:
   ```powershell
   Get-FileHash "$HOME\Downloads\MinnalSetup-0.2.0.exe"
   ```
3. The **Hash** it shows must be exactly the code on the release page. If it isn't, don't run the file, and tell us.

### 3. "Windows protected your PC"

The beta is not yet signed with a paid certificate, so Windows shows a blue warning the first time. This is expected:

1. Click **More info**.
2. Check that the app is **MinnalSetup-…exe**.
3. Click **Run anyway**.

Only do this for a file you downloaded from this page and checked. Never for a file someone forwarded to you.

### 4. Run the installer

The installer asks two things:

- **Start Minnal when I sign in to Windows** (on by default). Keep this on if you want reminders while the Minnal window is closed.
- **Put a Minnal shortcut on the desktop** (off by default).

Minnal goes into `%LOCALAPPDATA%\Programs\Minnal`, with **Minnal** and **Stop Minnal** entries in the Start menu. At the end, leave **Open Minnal now** ticked.

### 5. First run

Minnal opens in its own window and walks you through five short steps, each of which you can skip:

1. **Welcome:** the name Minnal greets you by. Or press **Try the demo first** to look around with sample tasks; leave the demo and you come back here.
2. **Calendars:** paste a calendar's private iCal link (optional). Google sign-in is on the Calendars page later.
3. **Reminders:** on or off, and how many minutes before (10 by default).
4. **Protect your tasks:** turn on **Windows Hello** (your PIN, face or fingerprint), so only you can change your tasks. Recommended.
5. **Ready:** put a welcome task on Today to try it.

## Using Minnal

### The three moves

On any list, each task has:

- **✓** to mark it done (Undo appears for a moment);
- **Today / Tomorrow / a date** to move it;
- **WhatsApp** to remind the person it waits on. Minnal writes the message from the task, you can change it, and WhatsApp opens with it. You press Send in WhatsApp; Minnal never sends anything for you.

### Screens

| Screen | What it's for |
|---|---|
| **Today** | What's due today and overdue, with today's and tomorrow's meetings |
| **Plan my day** | Carry over, pick today, block the time; then mark the day planned |
| **Inbox** | Anything added without a date or project. Sort it later |
| **Upcoming** · **Anytime** · **Someday** | What's dated ahead, what has no date, and ideas for later |
| **Waiting for** | Tasks waiting on someone, with a reminder date |
| **Week** | Your calendar week. Drag a task onto a time to block time for it |
| **Weekly review** | Seven short steps once a week, to clear the backlog |
| **Goals** | Bigger aims, with progress from the tasks linked to them |
| **Templates** | Lists you repeat, such as "Trip" or "Month-end" |
| **Calendars** | Connect Google, or add any calendar by its private link |
| **People** | The people you remind, with their WhatsApp number or e-mail |
| **Outbox** | Reminders you prepared, until you mark them sent |
| **Logbook** | What you've finished |

The **⚙** at the bottom of the side bar holds **Your data** (export, restore, usage counts), **Try the demo**, **Help** (also the **?** key) and **About Minnal** (version, update check, Stop Minnal).

### Adding a task

Press **Q** (or **+ New task**) and type naturally. Minnal shows what it understood before you save:

| Part | Examples |
|---|---|
| When | today, tonight, tomorrow, mon…sun, next week, in 3 days, 15 dec, 23/11, 6pm, at 18:00, someday |
| Repeat | every day, every monday, every 2 weeks, every month, every last day of month |
| Project | `@Family` |
| Tag | `#home` |
| Priority | `!p1` (highest) to `!p4` |
| How long | for 30m, for 1h |

Anything it doesn't recognise stays in the title.

### Keyboard

| Key | Does |
|---|---|
| **Q** | Add a task |
| **Ctrl K** or **/** | Commands ("Plan my day", "New from a template"…) |
| **J / K** or **↓ / ↑** | Move through a list |
| **X** | Mark the selected task done (again to undo) |
| **E** or **Enter** | Open the selected task |
| **F** | Focus on the selected task |
| **Delete** | Delete it (Undo appears) |
| **?** | Help |
| **Esc** | Close what's open |

### Repeating tasks

When you finish a repeating task, the next one appears by itself, dated after both its due date and the day you did it. Doing a monthly task late doesn't make the next one start late.

### Calendars and reminders

- **Google:** Calendars → **Connect Google**. During the beta, Google sign-in works for testers who have been added to Minnal's Google test list, and Google asks you to sign in again about once a week. Ask the person who invited you to add the Gmail you use. Google's sign-in page warns that it **hasn't verified** Minnal, because Minnal is still in testing: choose **Continue**, tick calendar access, and continue.
- **Any calendar, including Google:** paste its *private iCal link*. The Calendars page shows where to find it in Google and Outlook. Minnal reads it every 5 minutes while it runs.
- **Reminders** come as Windows notifications from **Minnal**. Switch them on or off, and set how many minutes before, under **Calendars → Reminders**. The **bell** at the top counts the ones you haven't seen, including any you missed while the PC was off.

## Updating

Once a day Minnal checks this page for a newer version (⚙ → About Minnal shows the result, and **Check now** checks at once). When there is one, a notice appears with a link here. Download the new installer and run it: it closes Minnal, replaces the program and **keeps your tasks**. Minnal saves a copy of your data before it changes anything.

To turn the check off: ⚙ → About Minnal → untick **Check once a day**. Minnal never downloads or installs anything by itself.

## Your data and backups

- **Where:** `%LOCALAPPDATA%\Minnal` in your Windows profile. Each Windows user has their own.
- **Daily copies:** Minnal saves a copy every day and keeps the last 14 (in the `backups` folder there). ⚙ → **Your data** → **Restore** brings one back; a safety copy of what you have now is made first.
- **Export:** ⚙ → **Your data** → **Export everything (JSON)** saves a file you can restore here or on another PC. **Readable list (Markdown)** saves your open tasks as plain text.
- **Protection:** with Windows Hello on, other programs on your PC can read your tasks but can't change them. Minnal stays unlocked in your window for 30 days at a time.

## Closing and stopping Minnal

Closing the Minnal window doesn't stop Minnal: it keeps running quietly so reminders still come. Open it again from the Start menu.

To stop it completely (for example before a big Windows update), choose **Stop Minnal** in the Start menu, or ⚙ → **About Minnal** → **Stop Minnal**. Reminders pause until you open Minnal again, or until your next sign-in if it starts with Windows. Your data is safe.

If Minnal doesn't respond, **Task Manager** (Ctrl + Shift + Esc) → **Minnal** → **End task** also works; your data is safe then too.

## Uninstalling

Windows **Settings → Apps → Installed apps → Minnal → ⋯ → Uninstall**. At the end Minnal asks whether to delete your tasks and their daily copies too:

- **No** (the default) keeps them, so reinstalling Minnal finds everything again.
- **Yes** deletes `%LOCALAPPDATA%\Minnal`. This cannot be undone, so export first if you might want them.

## Troubleshooting

| Problem | Try |
|---|---|
| The window doesn't open | Open Minnal again from the Start menu. If nothing happens, end **Minnal** in Task Manager and open it again. |
| No reminders | Make sure Minnal is running (it starts at sign-in if you kept that option). In Windows Settings → System → Notifications, check that **Minnal** is allowed and **Do not disturb** is off. In Minnal, **Calendars → Reminders** must be ticked. |
| A calendar shows nothing | Check that you pasted the *private* (secret) iCal link, not the public one. The Calendars page shows the last error for each calendar. |
| "Windows protected your PC" or an antivirus warning | Expected for the unsigned beta. Compare the SHA-256 code first (step 2 above). If your antivirus removes Minnal, tell us. |
| Edge says "Your connection to this app isn't secure" | Expected, and safe. Edge says this about any app that runs on your own PC without an internet certificate. Minnal talks only to the Edge window on the same PC: nothing crosses your network or the internet. Minnal never asks for a password (protection uses Windows Hello), so there is nothing for Edge to save. |
| Something else | Write to us (below) and attach `%LOCALAPPDATA%\Minnal\server.log`, which records what the program did but never your tasks' text. |

## Known limitations

This is a beta. Today:

- Windows only, in English. No phone app yet.
- No tray icon yet: stop Minnal from the Start menu or ⚙ → About Minnal (see above).
- Not signed with a paid certificate, so Windows warns on install.
- Google sign-in only for testers added to the test list, and it asks you to sign in again weekly (Google's rule for apps in testing).
- Outlook sign-in, working with AI assistants and the activity dashboard are **Coming soon** previews.

## Help and feedback

- **E-mail:** [MinnalZone@outlook.com](mailto:MinnalZone@outlook.com) for questions, problems and ideas.
- **Report a problem here:** [open an issue](https://github.com/AgileSenthil/minnal-releases/issues/new/choose). Issues are **public**: never include task text, names, phone numbers, e-mail addresses or screenshots that show them.
- **A security problem?** Please don't open an issue; see [SECURITY.md](SECURITY.md).

## Release notes, terms and licences

- What changed in each version: [Releases](https://github.com/AgileSenthil/minnal-releases/releases).
- [Privacy statement](PRIVACY.md) · [Terms of use](TERMS.md).
- Minnal includes open-source software. Its licences are installed with Minnal (`THIRD-PARTY-NOTICES.md` and `THIRD-PARTY-NOTICES-node.txt` in its program folder).

© 2026 Accelerated Value Delivery Consulting. Minnal is free for personal use and comes with no warranty; see the [terms](TERMS.md).
