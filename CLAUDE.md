# LLM Wiki — Schema

Personal wiki about LLM research, tooling, and self-study, maintained by Claude on behalf of the user.

## Layers

- `raw/` — source material (papers, blog posts, transcripts, lecture notes). Treat as immutable; never edit.
- `wiki/` — LLM-maintained markdown. Pages must cite back to `raw/` for any non-obvious claim.
- `schema/` — additional schema notes if needed. Empty by default; this file is the primary schema.

## Wiki structure

- `wiki/index.md` — catalog of every page, grouped by category, one line each
- `wiki/log.md` — append-only chronological log of ingests, queries, lint passes
- `wiki/summaries/` — one page per ingested source
- `wiki/concepts/` — concept pages (attention, RLHF, scaling laws, …)
- `wiki/models/` — model family pages (GPT-4, Claude, Llama, …)
- `wiki/tools/` — framework/library pages (HuggingFace, vLLM, PyTorch, …)
- `wiki/people/` — researcher pages. Only create for figures referenced in 3+ sources.
- `wiki/notes/` — the user's own questions with non-trivial answers, observations, hypotheses

## Naming

- All filenames: lowercase kebab-case
- Summaries: `YYYY-MM-DD-<slug>.md` (date = ingest date)
- Notes: `YYYY-MM-DD-<slug>.md`
- Concepts / models / tools / people: `<topic>.md` (no date)

## Linking

Use Obsidian-style wiki links: `[[summaries/2026-05-14-attention-is-all-you-need]]` (no `.md`). They render in Obsidian and stay readable as plain text.

When creating a new page, link it from at least one existing page (and from `index.md`). Otherwise the page is an orphan.

## Page templates

### Summary (`wiki/summaries/`)

```markdown
---
type: summary
source: raw/<path>
title: <original title>
authors: [Name, Name]
date_published: YYYY-MM-DD
date_ingested: YYYY-MM-DD
tags: [llm, rlhf, ...]
---

# <Title>

**Source:** [raw/<path>](../../raw/<path>)

## TL;DR
One paragraph.

## Key claims
- Claim, with the page/section it comes from if a long source.
- ...

## Method
(skip for non-empirical sources)

## Notable findings / results
- ...

## My takeaways
(user adds here over time; leave empty section if nothing yet)

## Open questions
- ❓ ...

## Related
- [[concepts/<thing>]]
- [[models/<thing>]]
```

### Concept (`wiki/concepts/`)

```markdown
---
type: concept
aliases: [alt name, abbreviation]
date_created: YYYY-MM-DD
date_updated: YYYY-MM-DD
---

# <Concept>

## Definition
1–3 sentences.

## Why it matters
Short — when/why this concept is load-bearing.

## How it works
Mechanism, math, or intuition. Keep tight; link out for depth.

## Variants / related
- [[concepts/<related>]]

## Sources
- [[summaries/<...>]] — what this source contributed
- [[summaries/<...>]] — ...

## Open questions
- ❓ ...
```

### Model (`wiki/models/`)

```markdown
---
type: model
family: <e.g. Llama, GPT, Claude>
provider: <org>
date_created: YYYY-MM-DD
date_updated: YYYY-MM-DD
---

# <Model>

## At a glance
- Released:
- Parameters / variants:
- Context window:
- Modality:
- License / availability:

## Architecture notes
Brief, novel elements only.

## Training
Data, RLHF/DPO, notable techniques.

## Benchmarks
Date-stamped. Cite the source.

## Sources
- [[summaries/<...>]]
```

### Tool (`wiki/tools/`)

```markdown
---
type: tool
category: <framework | inference | training | eval | data>
date_created: YYYY-MM-DD
date_updated: YYYY-MM-DD
---

# <Tool>

## What it is
One paragraph.

## When to use it
Specific use cases. Be opinionated.

## Gotchas
Things that bit people in the sources.

## Sources
- [[summaries/<...>]]
```

### Note (`wiki/notes/`)

```markdown
---
type: note
date: YYYY-MM-DD
question: "<original question>"
tags: [...]
---

# <Title>

## Question
...

## Answer
With citations to the wiki pages and `raw/` sources used.

## Sources used
- [[summaries/<...>]]
- [[concepts/<...>]]
```

## index.md

Single markdown file, organized by category. One line per page:

```
- [[summaries/2026-05-14-attention-is-all-you-need]] — Original transformer paper (Vaswani et al., 2017)
```

Whenever a page is created, it MUST be added to `index.md` under the right category. Whenever a page is deleted or renamed, update `index.md`.

## log.md

Append-only. Format:

```
## YYYY-MM-DD
- INGEST: raw/<path> → [[summaries/<...>]]; touched [[concepts/<a>]], [[models/<b>]]
- QUERY: "<question>" → [[notes/<...>]] (or "no note filed")
- LINT: <one-line summary>
```

## Workflows

Three slash commands defined in `.claude/commands/`:

- `/ingest <path-or-url>` — add a source
- `/query <question>` — answer a question against the wiki
- `/lint` — health check, report-only

## Style rules

- **Terse.** Wiki pages are reference material, not prose. Bullets > paragraphs.
- **Cite.** Every non-obvious claim links to a `summaries/` page. No floating assertions.
- **Don't invent.** If unsure, mark with `❓` and add to "Open questions" rather than guessing.
- **Link, don't duplicate.** If a fact lives in a concept page, link to it; don't re-explain.
- **Date-stamp anything that may go stale** (model availability, prices, benchmarks, leaderboard positions).
- **Update, don't append blindly.** When a new source confirms or refines an existing page, edit the page; don't tack on a "new section from source X".
- **Respect the user's notes.** Anything in a `## My takeaways` or `## Open questions` section authored by the user is preserved verbatim; do not rewrite their voice.
