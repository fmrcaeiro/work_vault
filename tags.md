---
type: meta
status: active
tags:
  - meta
aliases:
  - "Tag Registry"
  - "Tags"
---

# Tag Registry

> [!important] This is the single source of truth for all tags in this vault.
> The agent MUST consult this file when processing daily notes to apply correct tags.
> Add new tags here — they will be automatically picked up during processing.

---

## How Tags Work

- **Frontmatter tags:** added to the `tags:` array (no `#` prefix)
- **Inline tags:** used in note body with `#` prefix
- **Nested tags:** use `/` for hierarchy — e.g. `#project/your-project`
- Tags are lowercase kebab-case

---

## Project Tags

| Tag | Use When |
|-----|----------|
| `project/your-project` | Replace with your project name — e.g. `project/my-app` |
| `project/your-project/sub-area` | For sub-areas of your project — e.g. `project/my-app/backend` |

> [!tip] How to extend
> Add a row for each project or workstream you want to track. Use nested tags (`project/name/area`) to group related topics.

---

## Note Type Tags

| Tag | Use When |
|-----|----------|
| `meeting` | Meeting notes |
| `idea` | Ideas and concepts |
| `todo` | Tasks and action items |
| `knowledge` | Learning or reference material |
| `project` | Project status or overview notes |
| `daily` | Daily dump notes AND recurring daily meetings (use instead of `meeting` for dailies) |
| `meta` | System/reference files (tag registry, recurring meetings registry) |

---

## Topic Tags

| Tag | Use When |
|-----|----------|
| `architecture` | System or data architecture |
| `documentation` | Documentation tasks |
| `testing` | Unit tests, integration tests |
| `ci-cd` | CI/CD pipelines, deployments |
| `workflows` | Automation or orchestration |

> [!tip] How to extend
> Add topic tags that match your domain. Keep them lowercase kebab-case and document the "Use When" so the agent applies them consistently.

---

## Status Tags

| Tag | Use When |
|-----|----------|
| `status/active` | Currently being worked on |
| `status/blocked` | Blocked by something |
| `status/done` | Completed |
| `status/parked` | Paused, revisit later |

---

## Priority Tags

| Tag | Use When |
|-----|----------|
| `priority/high` | Urgent or important |
| `priority/medium` | Normal priority |
| `priority/low` | Nice to have, no rush |

---

## Context Tags

| Tag | Use When |
|-----|----------|
| `pi-planning` | Related to PI planning events |
| `refinement` | Backlog refinement sessions |
| `retro` | Retrospective meetings |
| `daily` | Daily sync meetings |
| `workshop` | Workshop sessions |
| `recruiting` | Hiring and interview related |
| `legal` | Legal or compliance topics |

---

## Adding New Tags

To add a new tag:
1. Add a row to the appropriate table above
2. Include the tag name and a short "Use When" description
3. The agent will automatically apply it during future processing
