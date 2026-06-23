---
type: meta
status: active
tags:
  - meta
  - meeting
aliases:
  - "Recurring Meetings"
---

# Recurring Meetings

> [!important] This is the registry of recurring meetings.
> The agent checks this file when processing meetings from daily notes.
> - **If a meeting matches an entry here** → append to the existing file (under a new `## YYYY-MM-DD` header)
> - **If a meeting does NOT match** → create a new standalone meeting note

---

## How Recurring Meeting Files Work

Each recurring meeting has ONE file in `meetings/recurring/`. The file accumulates entries over time with a dated header for each occurrence:

```markdown
## 2025-05-23

**Attendees:** [[Person A]], [[Person B]]

Notes from this session...

---

## 2025-05-16

**Attendees:** [[Person A]], [[Person C]]

Notes from this session...
```

This makes it easy to scroll through history or search within a single meeting series.

---

## Registry

| Meeting Name  | Aliases                               | File                                        | Frequency     | Notes                              |
| ------------- | ------------------------------------- | ------------------------------------------- | ------------- | ---------------------------------- |
| Team Daily    | daily standup, morning sync           | `meetings/recurring/team_daily.md`          | Daily         | Daily team sync                    |
| Weekly 1:1    | manager 1:1, one-on-one, 1:1          | `meetings/recurring/weekly_1on1.md`         | Weekly        | Regular 1:1 with your manager      |
| Sprint Review | demo, sprint showcase, sprint review  | `meetings/recurring/sprint_review.md`       | End of sprint | Sprint showcase and retrospective  |

> [!tip] Replace these examples with your real recurring meetings. Add as many rows as needed.

---

## Adding a New Recurring Meeting

1. Add a row to the table above
2. Create the file in `meetings/recurring/` with proper frontmatter (or let the agent create it automatically)
3. The agent will automatically append to it going forward
