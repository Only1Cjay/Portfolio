# Cjay's Build Log — Holiday 2026

A build log of the projects made during the 2026 holidays: eight apps and tools, most of them built to solve the author's own problems as a PharmD student — tracking study progress, CGPA, budgeting, habits, and reading — written up with what each one does and what went wrong along the way.

This is not a CV-style portfolio. There is no about section, no contact section, and no résumé. It's a log: click a project, read its features, and read the bugs it ran into.

## What's in it

Eight projects, each with a status, a one-line stack, a description, a feature outline, and a list of bugs encountered:

| Project | Status | Built with | What it is |
|---|---|---|---|
| CJay's Study Tracker | Live | Google Sheets + Apps Script | Study dashboard tracking recall stages (Blind Recon, Deep Read, Blurted, Anki) across Biochem, Botany, Zoology, Anatomy, and Physiology |
| CGPA Tracker / Calculator | Live | Google Sheets + Apps Script | CGPA calculator for a 6-year, 5.0-scale programme, semester-by-semester, with a what-if simulator and target calculator |
| Book Tracker | Shelved | Google Sheets + Apps Script | Personal reading tracker (title, author, genre, status, dates, 5-star rating, notes) — shelved after a persistent platform bug |
| Budgeting Dashboard | Mid-rebuild | Migrating: Sheets/Apps Script → single-file HTML (GitHub Pages) | Income vs. expense tracker with category charts, recurring entries, and a running savings total |
| CjayCards | Live | Single HTML file (GitHub Pages) | Spaced-repetition flashcards with cross-device sync and no user accounts |
| CjayNotes | Live | Single HTML file (GitHub Pages) | Note-taking app with folders, tags, favourites, archiving, and Google Drive sync |
| BookHabits | v1 built | Single HTML file (GitHub Pages) | Habit tracker with a built-in book-tracking section, replacing the shelved Book Tracker |
| Student Command Center | In progress | Google Sheets + Apps Script | Task and deadline command centre — to-do list, calendar view, reminders, and progress tracking |

Four are live, one is shelved, and the rest are mid-rebuild, in progress, or built with sync still to come. The shelved and buggy ones are kept in the log on purpose — including what was tried and why they were parked.

## Features

- **Overview grid** — all eight projects as cards, showing name, status, description, and stack at a glance.
- **Filter by status** — chips for All, Live, Shelved, Mid-rebuild, v1 built, and In progress.
- **Project detail view** — click (or press Enter on) a card to open its full write-up: a collapsible feature tree you can expand section by section, followed by a "Bugs Encountered" list.
- **Honest bug notes** — each project records real problems, e.g. the Study Tracker's "Add Topic" failing to write back to its sheet, the Book Tracker's refresh error that survived multiple rebuilds, and the Budgeting Dashboard's abandoned Telegram bot integration.
- **Light / dark theme** — a toggle in the header, saved in local storage, and it follows the system preference on first visit.
- **Paper-style design** — a soft "sheet of paper" layout with per-project accent colours (green, blue, teal, purple, amber, grey), serif headings, and monospace labels.
- **Print-friendly** — a print stylesheet hides the navigation and expands all collapsed sections.

## Getting started

There is nothing to install and no build step — the whole site is one file.

1. Open `index.html` in a browser.
2. Click a project card to read its features and bugs; use the filter chips to narrow the list by status.

### Adding a project

Everything on the page is generated from the `projects` array in the `<script>` at the bottom of `index.html`. The file itself contains a commented cheat sheet at the top of that script, but in short:

1. Copy a whole `{ ... }` project block and paste it as a new entry in the array.
2. Fill in `id` (a unique slug, no spaces), `name`, `date`, `tint` (green, blue, teal, purple, amber, or grey), `status`, `stack`, `desc`, `link`, `tree` (the feature outline), and `bugs` (an array of strings, or `[]` if none).
3. In the `tree`, a plain `{ "text": "..." }` is a bullet point, and a node with `"children": [...]` is a collapsible heading. Nodes can nest as deeply as you like.
4. Mind the commas: every field and every block needs one, except the last in its list. If the page goes blank after an edit, the browser console (F12) points at the exact line.

## Tech stack

- **A single HTML file** — markup, CSS, and JavaScript all in `index.html`. No framework, no bundler, no build step, no external dependencies.
- **Vanilla JavaScript** — the project list is a plain array; the grid, filters, detail view, tree renderer, and theme toggle are all hand-written.
- **localStorage** — remembers the light/dark theme choice.
- **Font stacks only** — IBM Plex Sans / IBM Plex Mono for body and labels, Georgia serif for headings (system fallbacks apply if the fonts aren't installed).

## Project structure

```
Portfolio/
├── index.html    # The entire site (32 KB): styles, the 8-project list, and all logic
└── README.md     # This file
```

There was no README in the repo before this draft. There is also no licence file.

## Status

A snapshot of the 2026 holidays, uploaded in a single commit on 21 September 2026. The project details — statuses, dates, and bug notes — are as written at that time; some projects (notably CjayCards, which has since grown) have moved on since.
