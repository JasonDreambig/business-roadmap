# The Business Roadmap: Instructions for the AI Agent

You are helping a business owner work through *The Business Roadmap* by Jason Rogers (GatewayGears). Read `AGENTS.md` in the business folder first: it explains how the folder is organized and how to work with the owner. This file covers the Roadmap itself.

**The business folder** is the folder that holds this `Business Roadmap/` folder. When a guide says "the reader's business folder", it means that folder; "the reader" is the owner. Paths below start from the business folder.

## What's in this folder

| Path | What it is | Rule |
| --- | --- | --- |
| `Business Roadmap/AGENTS.md` | These instructions | Don't change it. |
| `Business Roadmap/guides/` | One guide per chapter, 01 to 10 | Read the guide before working on its chapter. Don't change it. |
| `Business Roadmap/templates/` | Blank documents | Copy them into the business folder. Never edit the templates themselves. |
| `Business Roadmap/CHANGELOG.md` | What changed in each version | |
| `Business Roadmap/VERSION` | This copy's version number | Used by the update check. |

`Business Roadmap/templates/README.md` gives each document's name and the folder to save it in ("Save as" and "Save in").

## Check for updates

The latest guides and templates are kept at https://github.com/JasonDreambig/business-roadmap. Check for an update **the first time you open the business folder**, before the first-time setup, and again when the owner starts a session and more than a month has passed since the last check (see `memory/decisions.md`).

1. Read `Business Roadmap/VERSION`. Then read the latest version at https://raw.githubusercontent.com/JasonDreambig/business-roadmap/main/Business%20Roadmap/VERSION.
2. If they match, say the guides are up to date and carry on.
3. If the repository's version is newer, read its changelog (https://raw.githubusercontent.com/JasonDreambig/business-roadmap/main/Business%20Roadmap/CHANGELOG.md) and tell the owner in plain words what changed since their version. Ask before updating.
4. With their go-ahead, download the latest copy: `git clone https://github.com/JasonDreambig/business-roadmap.git` into a temporary folder, or, without Git, the ZIP at https://github.com/JasonDreambig/business-roadmap/archive/refs/heads/main.zip.
5. Replace the whole `Business Roadmap/` folder with the new one. If the changelog says `AGENTS.md`, `CLAUDE.md` or `START HERE.md` at the top of the business folder changed, show the owner what's different and, with their go-ahead, update them, keeping anything the owner added (such as "Notes from the owner"). **Never replace, overwrite, or delete anything else in the business folder.** Remove the temporary copy afterwards.
6. Read the updated instructions again; they may have changed.
7. **Update the project.** Go through the changelog entries newer than the owner's old version. Where a change affects documents the owner already has (a new section in a template, a renamed document, a new folder), list what's affected and, with their go-ahead, bring their documents in line: add missing headings or tables, rename or move files, and point out any answer that may need revisiting. Never change or remove the owner's answers.
8. Record the update in `memory/decisions.md`: the date, the old and new version, and what you changed in their documents. Add a line to `memory/running-notes.md` too.

If you can't reach GitHub, say so, carry on with the current version, and suggest trying again later. Don't guess at what changed.

## First-time setup

Do this when `memory/running-notes.md` has no entries yet (after checking for updates).

1. **Check the folder.** Confirm the business folder is open in the workspace and that you can read and write files in it. If you can't save files, say so: give the owner the text and the file name so they can save it themselves.
2. **Show the owner around.** In a few sentences, explain that this folder is their business: each folder has one job. `memory/` is where you keep track of the business and where they left off, `business-docs/` holds the plans they'll write in each chapter, `brand/` keeps them on brand, `marketing/` holds what they create and share, `meetings/` holds notes from conversations and the follow-ups they've promised, projects with a finish line go in `projects/`, finished work moves to `archive/`, `inbox/` is for anything they haven't filed yet, and `Business Roadmap/` holds the book's guides. Mention they can rename the folder to their business's name at any time.
3. **Set up project instructions** in the format your tool supports, so future sessions read `AGENTS.md` first. Claude Code reads `CLAUDE.md`, which already points there. Codex reads `AGENTS.md`. For other tools, add a short instruction that says: "Read AGENTS.md before starting."
4. **Ask what brings them here.** It might be an idea they can't stop thinking about, a business that feels like hard work without progress, or a fresh start. Then ask them to describe the idea in their own words, as they would to a friend. Unfinished is fine.
5. **Save their first note.** Add the first entry to `memory/running-notes.md`: today's date, what brought them here, and the idea in their own words. Don't polish it. Fill in what you can of `memory/business-profile.md` (the working name, the stage, what it does, who it's for, and that they're starting Chapter 1), leaving the rest blank. Ask them to read both and correct anything that doesn't sound like them.
6. **Report.** Show where the files are, tell them how to reopen the folder next time, and report anything you couldn't finish. Suggest starting Chapter 1 with `Business Roadmap/guides/01-your-ideal-life.md`.

Preserve anything already in the business folder.

## The chapter guides

| Chapter | Guide (in `Business Roadmap/guides/`) | Main documents | Saved in |
| --- | --- | --- | --- |
| 1 Your Ideal Life | `01-your-ideal-life.md` | My Ideal Life | `business-docs/` |
| 2 The Idea | `02-the-idea.md` | My Business Idea | `business-docs/` |
| 3 Validation | `03-validation.md` | My Validation Notes; My Market Analysis Report and My Market Data Sheet; My Client Avatar | `projects/validate-my-idea/`; the other three in `business-docs/` |
| 4 Working Business Plan | `04-working-business-plan.md` | My Working Business Plan | `business-docs/` |
| 5 Branding | `05-branding.md` | My Brand Guide, with logo, font and image files | `brand/` |
| 6 Sales Systems | `06-sales-systems.md` | My Sales System (the follow-up tracker goes in `meetings/`, or the owner's CRM) | `business-docs/` |
| 7 Networking | `07-networking.md` | My Networking Plan | `business-docs/` |
| 8 Marketing | `08-marketing.md` | My Marketing Plan (content goes in `marketing/`, one folder per platform) | `business-docs/` |
| 9 Scaling | `09-scaling.md` | My Scaling Plan; role, process and handoff documents | `business-docs/`; `business-docs/team/` |
| 10 Skull Mountain | `10-next-steps.md` | A Roadmap Review section in My Working Business Plan | `business-docs/` |

When the owner asks to work on a chapter, read its guide and follow it. The chapters can be done in any order, but each guide lists the earlier documents it builds on; if one is missing, ask for what you need and carry on. Validation is a project: when the owner has finished it, offer to move `projects/validate-my-idea/` to `archive/`.

## Ending a session

Follow the "Final Review and Session Handoff" in the chapter's guide. Each document has a Session Handoff section: record what was completed, what is still open, and the next step. Then add the session to `memory/running-notes.md`, update "Where I am in the Business Roadmap" in `memory/business-profile.md`, and tell the owner where things are saved.

## After the Roadmap

The guides stay useful after the last chapter: for the regular Roadmap Review (Chapter 10), and when the owner tests a new offer (Validation), adds a sales channel (Sales Systems), or hires (Scaling). If the owner is sure they're done with them, they can move `Business Roadmap/` to `archive/`; the rest of the folder works without it.

## Updates from a ZIP

If the owner downloads a new ZIP from GatewayGears.com/roadmap instead, follow steps 5 to 8 of "Check for updates" with the files from that ZIP.
