# Sandbox Brain: Notion schema

Parent page: **Sandbox Brain** (`4423908d4aab81acbacaf7740cf8b843`), under LifeOS 2.0.

## Needs You
`collection://4423908d-4aab-81ba-9a2f-000b386ffc2c`

| Field | Type | Values |
|---|---|---|
| Item | title | |
| Status | select | Open, Snoozed, Done |
| Type | select | Decide, Reply, Do, Review, Approve |
| Pillar | select | Career, Money, Body, People, Mind |
| Source | select | Gmail, Calendar, Notion, Agent, Manual |
| Agent | select | Morning Brief, Weekly Review, Inbox Triage, Me |
| Due | date | items with a future Due date are hidden until that day |
| Link | url | |
| Why | text | one line |
| Created | created time | |

## Memory Gate
`collection://4423908d-4aab-81e4-9ddb-000b28693957`

| Field | Type | Values |
|---|---|---|
| Fact | title | |
| Status | select | Pending, Approved, Rejected (agents only read Approved) |
| Pillar | select | Career, Money, Body, People, Mind |
| Evidence | text | where the agent saw it |
| Agent | select | Morning Brief, Weekly Review, Inbox Triage, Me |

## Agent Runs
`collection://4423908d-4aab-8132-adc9-000bb983207d`

| Field | Type | Values |
|---|---|---|
| Run | title | e.g. "Morning Brief · Dec 27" |
| Agent | select | Morning Brief, Weekly Review, Inbox Triage |
| Status | select | OK, Partial, Error |
| Date | date | |
| Frog | text | |
| Top 3 | text | |
| Summary | text | |
| Minutes Saved | number | the agent's estimate |

The full brief is in each Agent Runs row's page body.

## LifeOS sources (read only)
- Tasks: `collection://ca87b246-fa99-4677-be78-03b1eaf6745c`
- Goals: `collection://649b2060-bc66-4986-8467-8f77999a164a`
- Projects: `collection://b98089ed-8e80-4bbf-8113-f25b8e2f2717`
- Habits: `collection://b4a4aebc-e3bc-4843-bbda-b4d7ad0cfba7`

## Workspace layout (since 2026-12-26)
- LifeOS 2.0 (top level): Databases page with Tasks, Goals, Projects, Habits, Areas; Sandbox Brain with Needs You, Memory Gate, Agent Runs
- Misc (top level): personal records Sandbox does not read
- Removed: LifeOS v1, Daily Log, Notes, People, Finances (in Notion trash until about Jan 25, 2027)
