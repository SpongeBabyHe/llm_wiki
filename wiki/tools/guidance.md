---
type: tool
category: inference
homepage: https://github.com/microsoft/guidance
date_created: 2026-05-14
date_updated: 2026-05-14
---

# Guidance

## What it is
Microsoft's library for templated / constrained LLM generation, mixing interleaved prompting and generation with regex- and pattern-based constraints.

## When to use it
- (Out of date — verify before using.) Template-style prompting where you want generations interleaved into a Handlebars-like document.

## Gotchas
- As of the Willard & Louf benchmark (mid-2023), Guidance used partial regex matching applied from the start of the sampled sequence on every step, with an O(N) vocabulary scan — runtime grew steeply with `max_tokens`. The library has been rewritten since; **this characterization may no longer be current**.

## Sources
- [[summaries/2026-05-14-efficient-guided-generation]] — used as the comparison baseline; ~100× slower than Outlines at 60 generated tokens in the paper's benchmark (GPT-2, single sample).

## Open questions
- ❓ Current Guidance performance after its rewrite — is the gap with Outlines still meaningful?
