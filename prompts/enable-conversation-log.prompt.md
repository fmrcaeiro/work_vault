---
description: "Enable conversation-log mode for this chat and track decisions in a target note"
---

Enable conversation-log mode for this conversation.

If the user provided a target note (or path) in the command arguments, use it.
If no target note is provided, ask once before writing.

When enabled, apply this format:

1. Maintain `## Conversation Log / Important Conclusions` in the target note.
2. Group entries by date as `### YYYY-MM-DD`.
3. Under each date heading, add one source line: `Source: [[YYYY-MM-DD]]`.
4. Append concise bullets for decisions, constraints, assumptions, and confirmed next steps.
5. Do not add daily-note links per bullet.

Default target location: the most contextually relevant note open or referenced in the conversation (e.g. a ticket note, a project note, or a meeting note). If none is obvious, ask.
