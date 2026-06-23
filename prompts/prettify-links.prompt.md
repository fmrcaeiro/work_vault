---
description: "Prettify all links in the current note — convert raw URLs to named markdown links"
---

Look at the current file and prettify all links:

1. **Raw URLs** → convert to named markdown links `[Descriptive Name](url)`. Infer the name from the URL path, page title, or surrounding context.
2. **Confluence links** → use the page title from the URL as the display text (decode URL-encoded characters like `%2B` → `+`, `%20` → space).
3. **GitHub links** → use `repo/path` or PR/issue title as display text.
4. **Preserve wikilinks** — do NOT touch `[[wikilinks]]`, they are already correct.
5. **Preserve existing named links** — if a link already has display text `[name](url)`, leave it alone.
