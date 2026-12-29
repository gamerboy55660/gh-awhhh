# VCE Command Centre

A personal Year 12 VCE organiser. No account in the installable version, no server of its own. Your data stays in your browser (IndexedDB) unless you turn on sync or use AI sorting in the online copy.

## AI Inbox
Paste rough notes, or add a PDF, .docx, .pptx or (online copy) a photo or screenshot. Review each suggestion, fix dates, untick
what you don't want, then press Add. Nothing is saved before that, and Undo removes the batch.
- Online copy: one button. It sends your text, photos and subject names to Claude and counts towards your Claude usage.
  Your list of existing tasks is not sent; duplicate checking happens on your device and only catches matching titles.
- Installable version: copy the sorting request into a Claude chat and paste the reply back (add photos in the chat itself).
- AI can misread things. Check dates against your school's schedule.

## Phone and sync
Open the online copy in your phone's browser or the Claude app, signed in to the same account. To sync, go to
Settings > *Turn on sync* on your main device first. On the other device, turn it on and choose *Use the synced data here*.
Sync is off by default. Records and text read from documents sync; uploaded files and the running timer don't.
Sync checks while the app is open. Editing the same record on two devices before syncing keeps only one version.
Restoring or erasing turns sync off on that device so it can't overwrite the others.

## What's inside
Dashboard with a ranked "Needs your attention" list - Subjects (units, AOS, key knowledge and skills, confidence) -
SAC and assessment tracker - Tasks (views, subtasks, Kanban, reordering) - Study planner (timetable, suggestions, Pomodoro,
targets, streaks) - Library (notes, files, links, tags, favourites) - Exam prep (checklists, practice exams, mistake log) -
Performance charts and ATAR goal - Calendar (month, week, day, .ics) - Daily checklist, weekly review, goals, school info -
Quick capture (press Q) - Search (Ctrl/Cmd+K) - Dark and light mode - Backup and restore.

## Ways to run it
1. **Quickest, on a computer:** double-click `VCE-Command-Centre.html`. It can't be installed and its notifications may not work.
2. **Local server (needs Node.js):** in this folder run `node serve.mjs`, then open http://localhost:4173. No `npm install` needed.
   It can be installed from Chrome or Edge. Keep the server running when opening it, at least until it has cached for offline use.
3. **For phone and computer (recommended for installing):** upload the contents of `dist/` to a static https host
   (for example GitHub Pages, Netlify or Cloudflare Pages; check their current free terms). The app code will be at a web
   address others could open, but they get their own empty copy. Your data is never uploaded.

Always use the same method and address. Each one (file, localhost, hosted site, claude.ai copy) keeps **separate data**.

## Installing (hosted https or localhost copy)
- Windows, Mac, Android (Chrome or Edge): install icon in the address bar, or browser menu > Install app / Add to Home screen.
- iPhone and iPad (Safari): Share > Add to Home Screen. Do this first, then enter your data in the installed app.
- Mac (Safari): File > Add to Dock.

## First steps
1. Look around with the example data, then press **Remove example data** on the Dashboard.
2. Check your six subjects. Rate difficulty, confidence and priority (the planner uses these).
3. Paste key knowledge and key skills from the current VCAA study designs into each subject.
4. Enter SAC dates and weightings from your teachers, and your exam times when VCAA publishes the timetable.

## Backup and restore
- **Back up:** Settings & backup > *Download full backup (JSON)*. This includes uploaded files. Do it weekly.
  Keep a copy somewhere other than that device. Backups are not encrypted.
- **Restore or move devices:** Settings & backup > *Restore from backup*, check the summary, confirm. It **replaces**
  everything there (it does not merge). A safety copy of what was there is made first.
- The automatic safety copies live in the same browser, so they don't protect you if browser data is cleared.

## Limitations
- **Sync** is only in the online copy. The installable version doesn't sync; move data with backup and restore.
- Clearing site data or using private browsing loses data. Browsers can also remove storage (Safari is stricter).
- **Reminders only work while the app is open.** Phones often pause background apps. For reliable alerts, export .ics
  into your phone calendar. It is a one-off copy and some calendar apps ignore reminders in imported files, so test one.
- .ics import handles single events and simple weekly repeats. Other repeat patterns import the first date only.
  Times with a named time zone are read as local time.
- Search reads the first part of PDF, .docx and .pptx text, not scans, photos or old .doc/.ppt. Files added before this update
  are read when you first open them. Word and PowerPoint show text only. PDF preview shows 15 pages. Files: 100 MB each.
- The suggested timetable is a simple scoring rule (not the AI Inbox), and doesn't know your commitments unless they're on the calendar.
- No official study design content or weightings are included. No study score or ATAR is calculated.
- Built-in 2027 VCAA, term and holiday dates were checked on 28 Nov 2026. Confirm them, and your own exam times.
  Non-government schools may have different term dates.

### Online (claude.ai) copy only
No install, offline use or notifications. Calendar export saves as `.ics.txt` (remove `.txt`).
Some uploaded file types can't be saved back out.

## Development
React 19, TypeScript, Tailwind CSS 4, IndexedDB, built with esbuild. No component or chart library: the few components and
charts are in `src/ui/`. `npm install`, then `npm run build` and `npm test`.
Code: `src/lib/` (data, storage, planner, calendar, backup), `src/pages/`, `src/ui/`.

## Testing so far
Browser tests (desktop Chromium, plus phone and tablet widths) and calculation tests passed on 28 Nov 2026. `tests/online.mjs`
uses a **simulated** Claude and database: live AI sorting and live sync have not been tested.
Not tested on a real iPhone or Android device, in Safari or Firefox, with live notifications, or with a fresh `npm install`.
TypeScript was checked with stand-in React types, because the official type packages weren't available.
