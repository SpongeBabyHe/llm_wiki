---
type: concept
aliases: [logit bias, token masking]
date_created: 2026-05-14
date_updated: 2026-05-14
---

# Logit Masking

## Definition
Modifying an LLM's next-token logit vector before sampling to zero out (or down-weight) tokens that are disallowed by some constraint. The fundamental primitive underneath most [[concepts/guided-generation]] approaches.

## Why it matters
- Implementation-agnostic: works with any model that exposes logits.
- No fine-tuning required.
- Composable: multiple masks can be intersected (AND) for multiple constraints.

## How it works
Given logits `α ∈ R^N` and a boolean mask `m ∈ {0,1}^N`:
```
α̃ = m ⊙ α                       # elementwise multiply
s ∼ Categorical(softmax(α̃))    # or set masked entries to -inf before softmax
```
Implementations typically set masked logits to `-inf` (so they get zero probability after softmax) rather than zero (which would still leave a positive probability after softmax of zero).

The expensive part is **constructing `m`**, not applying it. Constructing the mask naively requires checking every one of N ≈ 10^4–10^5 vocabulary entries against the constraint. Indexing approaches (see [[concepts/fsm-decoding]]) bring this to O(1) average.

## Gotchas
- "Mask via zero" vs. "mask via -inf" — only the latter is correct under softmax.
- Token healing / tokenization mismatches: a multi-character token may straddle a constraint boundary, so the valid-token set depends on tokenization, not just the underlying string-level constraint.

## Sources
- [[summaries/2026-05-14-efficient-guided-generation]] — defines the standard masked-sampling formulation (Alg. 2) and the O(N) cost problem it implies.

## Open questions
- ❓ How do top-k / top-p / temperature interact with masking? Apply mask before or after?
