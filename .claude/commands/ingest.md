---
description: Ingest a source into the wiki
argument-hint: <path-or-url>
---

Ingest this source into the wiki: $ARGUMENTS

Follow the schema in `CLAUDE.md` strictly. Steps:

1. **Get the raw content.**
   - If `$ARGUMENTS` is a URL: fetch with WebFetch, then save the cleaned content to `raw/<category>/<slug>.md`. Pick a category that fits (`papers/`, `blogs/`, `talks/`, `docs/`, …); create the subfolder if needed.
   - If `$ARGUMENTS` is a local path inside `raw/`: read it directly.
   - If it's a local path outside `raw/`: copy into `raw/<category>/<slug>.<ext>` first.

2. **Read the source carefully.** Identify: main topic, authors/source, key concepts, models, tools, people mentioned with substance (not just name-drops).

3. **Write the summary page** at `wiki/summaries/YYYY-MM-DD-<slug>.md` using the Summary template from `CLAUDE.md`. Today's date for `date_ingested`.

4. **Update or create related pages** in `wiki/concepts/`, `wiki/models/`, `wiki/tools/`, `wiki/people/`:
   - If the page exists: add this source under its `## Sources` section with a one-line note on what the source contributed. Edit the body only if the source genuinely refines or contradicts existing content.
   - If the page doesn't exist and the topic is substantive (a primary subject of the source, not a passing mention): create it using the relevant template.
   - Threshold for creating a `people/` page: 3+ sources reference them. Otherwise skip.

5. **Update `wiki/index.md`** with new entries under the correct category, one line each.

6. **Append to `wiki/log.md`** under today's date with an `INGEST:` line listing the summary page and which other pages were touched.

7. **Report back** in chat: what was ingested, what pages were created, what pages were updated, and any open questions you flagged with ❓ for me to resolve.

Be terse in wiki content — reference material, not prose. Always cite back. If anything is uncertain, mark `❓` and add to "Open questions" rather than guessing.
