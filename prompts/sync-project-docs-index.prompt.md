---
description: "Sync the vault's project docs index with the current state of your project's docs folder"
mode: agent
---

# Sync Project Docs Index

Reconcile the vault's documentation index with the current state of your project's docs folder.

## Steps

1. **Scan** the current docs tree at `<YOUR_REPO_DOCS_PATH>` — list all `.md` files recursively.
   > Replace `<YOUR_REPO_DOCS_PATH>` with the absolute path to your project's docs directory, e.g. `/Users/yourname/Projects/my-app/docs/`

2. **Read** the current index at `<YOUR_VAULT_PATH>/knowledge/project-docs-index.md`.
   > Replace `<YOUR_VAULT_PATH>` with the absolute path to this vault, e.g. `/Users/yourname/Documents/Obsidian Vaults/Work Vault/`

3. **Diff** — identify:
   - **New docs**: files in the repo not yet listed in the index
   - **Removed docs**: entries in the index whose files no longer exist
   - **Renamed/moved docs**: files that changed path (match by filename similarity)

4. **Update the index note** (`knowledge/project-docs-index.md`):
   - Add new entries to the appropriate section table
   - Remove entries for deleted files
   - Fix paths for renamed/moved files
   - Keep the table sorted alphabetically within each section

5. **Update `.instructions.md`** — review the "When to Read Project Docs" table in the `## Project Awareness` section:
   - If a new doc covers a major topic not yet in the trigger table, add a row
   - If a listed doc was removed or renamed, update or remove the row
   - Do NOT add every new doc to the trigger table — only key architectural/standards docs belong there

6. **Report** — summarize what changed:
   - Files added to index
   - Files removed from index
   - Files with updated paths
   - Any new trigger rules added to `.instructions.md`
