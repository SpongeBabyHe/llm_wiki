---
description: Health check on the wiki — report only, do not auto-fix
---

Run a lint pass on `wiki/`. **Report only.** Do not edit any files unless I confirm a specific fix in chat.

Check, in order:

1. **Broken links** — `[[...]]` references pointing to nonexistent pages. List each with the source page and the broken target.

2. **Orphan pages** — pages in `wiki/` not linked from any other page (excluding `index.md` and `log.md`).

3. **Index mismatch**:
   - Pages on disk but missing from `index.md`
   - Entries in `index.md` whose file doesn't exist

4. **Contradictions** — claims across pages that conflict. Cite both pages and quote the conflicting lines. Be specific; don't flag minor wording differences.

5. **Stale dates** — pages with `date_updated` or `date:` older than 6 months whose body mentions: prices, benchmark numbers, leaderboard positions, model availability, or context-window sizes. These are the fields most likely to be out of date.

6. **Structural issues**:
   - Concept/model/tool pages with no `## Sources` section or an empty one
   - Summary pages with no `## Related` section or with no outgoing links
   - Pages missing frontmatter or with `type:` mismatched to their folder

7. **Open questions** — list every `❓` marker and every line under an `## Open questions` section, with the page it came from. Group them so I can review in one pass.

8. **Append a `LINT:` line to `wiki/log.md`** with a one-line summary (e.g., `LINT: 3 broken links, 1 orphan, 5 stale, 8 open questions`).

Output a structured report with one section per check, numbered as above. Skip sections with no findings rather than printing "none found" — keep the report compact.
