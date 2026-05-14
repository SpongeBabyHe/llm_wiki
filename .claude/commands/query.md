---
description: Ask a question against the wiki
argument-hint: <question>
---

Answer this against the wiki: $ARGUMENTS

Follow the schema in `CLAUDE.md`. Steps:

1. **Read `wiki/index.md` first** to identify candidate pages.

2. **Read the relevant pages** — summaries, concepts, models, tools, notes. Don't read `raw/` files unless a wiki page is clearly insufficient; the wiki is supposed to be enough.

3. **Synthesize the answer.** Cite specific wiki pages with `[[...]]` links. If a claim ultimately comes from a source, the chain is wiki page → its summary → its `raw/` source.

4. **If the wiki is insufficient,** say so explicitly. Suggest which kinds of sources I should ingest to fill the gap. Do not make up an answer.

5. **File the answer as a note** at `wiki/notes/YYYY-MM-DD-<slug>.md` using the Note template, IF the answer meets at least one of:
   - Required synthesizing across 2+ pages
   - Surfaced a new insight not already captured anywhere
   - Is the kind of question I'm likely to ask again
   Otherwise skip — don't pollute `notes/` with one-liners.

6. **Update `wiki/index.md`** if a note was filed.

7. **Append a `QUERY:` line to `wiki/log.md`** under today's date. Use `"no note filed"` if step 5 was skipped.

8. **Reply with the answer** in chat, with the same citations as in the note (if filed).
