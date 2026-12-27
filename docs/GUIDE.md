# Sandbox OS: new user guide

The editable guide lives in Claude Docs: https://claude.ai/artifact/8Ur4HqtrCe2Sg16KnhXi9U
The interactive demo: https://claude.ai/artifact/Tr7Zwr9EjwDMusaAi5t8Z1 (source: `docs/demo.html`)

## Daily rhythm
| When | Agent | What happens |
|---|---|---|
| 8:40pm daily | Evening Shutdown | Rolls unfinished Today tasks to tomorrow, captures action emails as Inbox tasks, asks "keep, re-date or drop?" after 3 roll-overs |
| 6:10am daily | Morning Plate | Picks Frog + Top 3, moves them to Today in LifeOS, sends the plate to your phone |
| During the day | You | Tick Done or Swap on the Today's plate card in the Brain (Alt+B) |
| Sun 5:40pm | Sunday Planner | Scores the week, creates next week's tasks from goals, projects and keystone habits |

## One-time setup
1. Connect Notion (Outlook account only), Gmail and Google Calendar in Claude's connector settings.
2. Open Sandbox v3 in the normal viewer, click Brain, then Connect Notion and Allow.
3. Turn on Claude app notifications on your phone.
4. Approve or reject the facts in Memory Gate.
5. Reset LifeOS once: re-date or retire old tasks, set current goals.

## Guardrails
Agents create tasks and change only Stage, Do Date, Frog, Rolled and Auto, tagging every change with Auto. They never delete tasks, never edit goals, projects or habits, never send email, post or pay. Calendar focus blocks only when the Settings list on the Sandbox Brain page says On.
