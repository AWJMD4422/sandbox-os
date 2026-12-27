# Changelog

## 2026-12-26: Notion clean-up
- LifeOS 2.0 is now a top-level page; the old LifeOS v1 system (JARVIS, Reset, old Tasks/Projects/Goals, Habit Tracker, retired databases) went to Notion's trash
- Trashed unused LifeOS 2.0 extras: Daily Log, Notes, People, Finances databases and the six dashboard pages (removes Tasks.Log Day, Goals.Finance, Areas.Notes)
- Personal records (Journal, Therapy, Reading, Work, Nuvei Questions, Workout Program) moved to a top-level Misc page
- Copied Fixie Mark 1 and Loan Consolidation/Plan into LifeOS 2.0 Projects; removed the 2 TEST agent runs and a duplicate Needs You item

## 2026-12-26: v3.7
- JARVIS-style HUD for all of Sandbox OS: dark navy with cyan glow, an arc-reactor Brain core, rotating HUD rings, tick marks and a radar sweep, corner-bracket panels, monospace labels and a live clock
- Bigger text everywhere (about 17% larger; body text 16px)
- Phone layout: shorter header, bigger web labels, Brain button shortened so it doesn't cover the canvas setup buttons

## 2026-12-26: v3.5
- Added Image Studio (header button and Tools card): describe an image, Claude writes a detailed prompt, then Copy + open in Google Gemini (best quality), Bing Image Creator (high volume) or Perchance (unlimited, no login). Pages can't call outside image APIs or show remote images, so generation happens in those sites and you add the result to the canvas with Add → Image
- Declared the sample capability for prompt writing

## 2026-12-26: v3.4
- The Brain is now the home page and opens on load. The Sandbox canvas is a tool you open from the header switch or the Tools card, and Back to Brain (Alt+B) returns
- Renamed the artifact Sandbox OS. Added a Tools card: canvas, Notion Brain, guide, demo, GitHub

## 2026-12-26: v3.3 autopilot
- Agents may now plan LifeOS Tasks (create, restage, re-date), with every change tagged Auto. They never delete. Goals, projects and habits stay read-only. Approved by Mr. Duffy
- Morning Plate (6:10am) serves Frog + Top 3 straight into Today
- New Evening Shutdown (8:40pm) rolls unfinished work forward, captures action emails, and asks about tasks that slip 3 times
- Sunday Planner (Sun 5:40pm) turns goals and keystone habits into next week's tasks
- Brain: Today's plate card with Done and Swap, and agent labels renamed
- Added docs/GUIDE.md, docs/demo.html, the guide in Claude Docs and the demo artifact

## 2026-12-26: test runs
- Ran both agents on demand. Both finished OK and wrote to Agent Runs, Needs You and Memory Gate
- Found: when both run at the same moment, they can each add the same Needs You item (closed the duplicate). They won't overlap on their normal schedules
- Found: run-specific notes passed to a test run (such as a TEST title prefix) are ignored, so the test rows were renamed by hand

## 2026-12-26: v3.2
- Fixed the Brain's `tool_error`: Notion's plan caps SQL and rows-mode queries (shared by every app), and the panel's reads had used them up. The Brain now reads saved database views, which have no such cap, and filters the rows itself
- Auto-refresh now runs only while the Brain is open, every 15 minutes
- Both agents now read the Brain through views and fall back to views if a LifeOS query hits the cap
- The connection card now shows Notion's error message next to the status code

## 2026-12-26: v3.1.1
- Brain now spots when two Notion accounts are connected to Claude (selection_required) and explains how to pick the Outlook one, instead of showing "not connected"

## 2026-12-26: v3.1
- Brain opens as a full-screen web view: the Brain sits in the middle, your 5 pillars and Inbox form a ring around it with what-needs-you dots, and the agents orbit with live status rings
- Added Web and Focus layouts, filtering by pillar or agent, and capture into the selected pillar
- Added a Notion connection card that explains what the Brain is linked to, with a Connect Notion button and a status code

## 2026-12-26: v3.0 (Weeks 1 and 2)
- Added the Sandbox Brain to Notion: the Needs You, Memory Gate and Agent Runs databases
- Sandbox v2 became Sandbox v3, with a Brain panel reading and writing Notion through the Notion connector
- Added the Morning Brief scheduled task (daily, 6:10am MST)
- Added the Weekly Review scheduled task (Sundays, 5:40pm MST)
- Created this repo with the agent instructions, Notion schema and roadmap
