---
description: "Process all unprocessed daily notes in the Obsidian vault inbox"
---

Process all files in `inbox/` of the MB Work Vault. For each file:

1. Read the file content
2. Consult `tags.md` for valid tags
3. Follow the processing rules in `.instructions.md` — extract each section into properly formatted individual notes in the correct folders
4. Apply full Obsidian-native formatting (wikilinks, tags, callouts, mermaid diagrams where helpful)
5. After processing each file, move it to `inbox/processed/YYYY-MM/` **first** (via terminal `mv`), then update its frontmatter (`status: done`, `related:`) at the new path. Never edit the file before moving — see the VS Code buffer conflict warning in `.instructions.md`.

Skip any files already in `inbox/processed/`.
