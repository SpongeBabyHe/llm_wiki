---
type: summary
source: raw/Efficient Guided Generation for Large Language Models.pdf
title: Efficient Guided Generation for Large Language Models
authors: [Brandon T. Willard, Rémi Louf]
date_published: 2023-07-14
date_ingested: 2026-05-14
arxiv: 2307.09702
tags: [llm, guided-generation, constrained-decoding, fsm, parsing, outlines]
---

# Efficient Guided Generation for Large Language Models

**Source:** [raw/Efficient Guided Generation for Large Language Models.pdf](../../raw/Efficient%20Guided%20Generation%20for%20Large%20Language%20Models.pdf)

## TL;DR
Reformulates regex- and CFG-guided LLM decoding as transitions over a finite-state machine (or pushdown automaton for CFGs). Pre-computes an index `σ: FSM_state → P(vocabulary)` so the per-token validity mask is an O(1) hash lookup instead of an O(N) scan over the vocabulary. Implemented in the Outlines library; achieves ~constant runtime vs. linear-or-worse growth in Microsoft's Guidance.

## Key claims
- Standard masked-logits guided generation has O(N) per-token cost, where N = |vocabulary| (commonly ≈ 50k). (§2.2)
- A regex's FSM, together with the vocabulary, can be pre-processed into an index `σ` mapping each FSM state to the set of vocabulary tokens that the FSM would accept starting from that state. Query cost is then O(1) average via hashmap. (§3, Alg. 4)
- The approach extends to CFGs via pushdown automata: build a combined FSM over each parse state's allowed terminal symbols, and index parser configurations (PDA state + FSM state + terminal set). REDUCE operations require a trie-indexed sub-stack lookup. (§4.1)
- Memory cost is modest: a naive index over a Python-like grammar fits in ~50 MB even with un-reduced DFAs. (§5)
- Empirical comparison: Outlines stays roughly flat as `max_tokens` grows from 5 → 100; Guidance grows steeply (>100s by 60 tokens) for the same regex task on GPT-2. (§3.2)

## Method
**Regex case (§3):**
1. Compile the guiding regex into an FSM `M = (Q, Σ, δ, q0, F)`.
2. For each vocabulary string `v`, run `find_sub_sequences(M, v)` (Alg. 3) — try every state `r ∈ δ⁻¹(·, v0)` as a start; walk the FSM through `v` and record the sequence; on dead-end, try the next start state.
3. For each sub-sequence found, add `v` to `σ(start_state)` (Alg. 4).
4. At decode time: track current FSM state; mask logits to tokens in `σ(state)`; sample; advance FSM to the state reached after consuming the sampled token. (Alg. 2)

**CFG case (§4):**
- For each PDA parse state, union the FSMs of every terminal symbol that state can read.
- Run Alg. 3 against this combined FSM for each vocabulary string to find parser configurations (PDA state, FSM state, candidate terminal set V).
- Use `δ⁻¹(q, V, ·)` over the PDA's transition map to find stack values compatible with each configuration.
- For LALR(1) REDUCE operations, index sub-stacks (not just top-of-stack) — a trie keyed on stack prefixes.

## Notable findings
- Most strings in V are not accepted by any state of a typical guiding FSM, and most FSM states map to no vocabulary tokens → index is sparse and the average-case memory is small.
- The approach is **model-agnostic**: only requires logits and vocabulary; no model architecture changes.
- Index construction happens once per (regex, vocabulary) pair, then is reusable.

## My takeaways
(empty — add notes here over time)

## Open questions
- ❓ How does this compare to more recent approaches like `xgrammar` or `llguidance` in 2024–2025?
- ❓ The paper's Guidance comparison uses `token_healing=False` and may not reflect Guidance's later optimizations — how fair is the headline comparison today?
- ❓ The §5 speculation about "lifting masks into the model" to skip computation — has anyone followed up on this?

## Related
- [[concepts/guided-generation]]
- [[concepts/logit-masking]]
- [[concepts/fsm-decoding]]
- [[tools/outlines]]
- [[tools/guidance]]
