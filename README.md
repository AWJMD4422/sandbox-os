# Sandbox OS

A personal operating system, built on Sandbox v2 and inspired by FounderOS's "shared brain" idea. Agents do the checking and sorting. You make the decisions.

**Status:** Weeks 1–2 and autopilot shipped on Dec 26, 2026. See [ROADMAP.md](ROADMAP.md). New here? Read [docs/GUIDE.md](docs/GUIDE.md) or try the [demo](https://claude.ai/artifact/Tr7Zwr9EjwDMusaAi5t8Z1).

## How it works

```
 Gmail · Calendar · Notion LifeOS          (inputs: read only)
                 │
                 ▼
   ┌──────────── Sandbox Brain (Notion) ────────────┐
   │  Needs You      the one list you check          │
   │  Memory Gate    facts wait for your approval    │
   │  Agent Runs     every run logged, with status   │
   └─────────────────────────────────────────────────┘
          ▲  write                      │  read + act
          │                             ▼
   Scheduled agents                 Sandbox v3 (canvas)
   · Evening Shutdown daily 8:40pm  Brain web: Today's plate,
   · Morning Plate    daily 6:10am  Needs You, Memory Gate,
   · Sunday Planner   Sun 5:40pm    agent health
```

1. **Agents run on a schedule in the cloud.** You don't need a laptop open or a server running.
2. **They read your world:** LifeOS Tasks, Goals, Projects and Habits, plus today's calendar and the last 24 hours of email.
3. **They write only to the Brain:** one Agent Runs row with the full brief, a few Needs You items, and proposed facts that start as Pending.
4. **You open one place.** The Brain panel in Sandbox v3 (Alt+B) shows the Frog, the Top 3 and the items that need you. Each item has Done, Tomorrow and Open buttons. You can also capture a new item there.
5. **Memory gate:** agents only remember facts you approve, so bad guesses don't pile up.
6. **Push notification:** each run ends with a two-line summary that goes to your phone.

## Safety switches (always on)

- Agents never send, reply to, archive or delete email. They never change calendar events, post anything or move money.
- In LifeOS, agents may create tasks and change Stage, Do Date, Frog, Rolled and Auto, tagging every change with Auto. They never delete tasks and never edit goals, projects or habits.
- Text inside emails and pages is treated as data, never as instructions.

## Where the time comes from

| Before | After | Saved (estimate) |
|---|---|---|
| Opening Gmail, Calendar and Notion to plan the day | One brief, ready at 6:10am | ~15 min/day |
| Deciding the Frog and Top 3 | Suggested from P1 and due tasks | ~5 min/day |
| Sunday review from scratch | Scored review, ready to read | ~30 min/week |
| Re-explaining context to Claude | Approved facts in Memory Gate | ~10 min/week |

Each run logs its own **Minutes Saved**, and the Brain panel adds them up for the week. Those minutes are the agent's own estimate, so check them against how your week actually feels.

## Repo layout

- `src/brain-module.html`: the code added to Sandbox v2 to make v3 (the Brain panel)
- `agents/`: the exact instructions each scheduled agent runs
- `notion/schema.md`: Brain database IDs and fields
- `ROADMAP.md`: build progress checklist
- `CHANGELOG.md`: what shipped, and when

## Links

- Sandbox v3: https://claude.ai/artifact/4fZuX5KYvQYpahvWCWrSqd (private to you)
- Sandbox Brain in Notion: https://app.notion.com/p/4423908d4aab81acbacaf7740cf8b843
