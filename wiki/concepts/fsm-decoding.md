---
type: concept
aliases: [FSM-guided decoding, vocabulary indexing, indexed constrained decoding]
date_created: 2026-05-14
date_updated: 2026-05-14
---

# FSM-Indexed Decoding

## Definition
A technique for [[concepts/guided-generation]] that pre-computes an index `σ: Q → P(V)` mapping each state `q` of the constraint's finite-state machine to the set of vocabulary tokens accepted starting from `q`. At decode time, the valid-token mask is a single hashmap lookup — O(1) average — instead of an O(N) scan over the vocabulary.

## Why it matters
- Removes the per-token O(N) cost that bottlenecks regex- and grammar-guided generation.
- Index is built once per (constraint, vocabulary) pair and reused across all generations.
- Extends to CFGs via pushdown automata (PDAs), so the same technique handles JSON, SQL, Python, etc.

## How it works
**Regex/FSM case:**
1. Compile the regex to an FSM `M = (Q, Σ, δ, q0, F)`.
2. For each vocab token `v`, run `find_sub_sequences(M, v)`: try every state `r ∈ δ⁻¹(·, v[0])` as a starting state and walk the FSM through `v`; record successful traversals.
3. For each successful sub-sequence, register `v` under `σ(start_state)`.

At decode time: track the current FSM state. Mask = `σ(state)`. After sampling, advance the FSM to the state reached by consuming the sampled token.

**CFG/PDA case:**
- For each parser state, union the FSMs for each terminal it can read.
- Run the same indexing against the combined FSM; entries are parser configurations `(PDA state, FSM state, candidate terminals)`.
- LALR(1) REDUCE operations need stack-prefix lookups, so the index is a trie keyed on PDA stack values.

## Memory cost
- Sparse in practice: most vocabulary tokens aren't accepted by most FSM states.
- Willard & Louf report a naive Python-grammar index at ~50 MB, with room to shrink via DFA minimization or NFA encoding.

## Variants / related
- **Transducer-based indexing** (Kuchnik et al., 2023, ReLM) — predecessor; uses full FST formulation.
- [[concepts/guided-generation]] — umbrella concept.
- [[concepts/logit-masking]] — the primitive this technique accelerates.

## Sources
- [[summaries/2026-05-14-efficient-guided-generation]] — introduced the FSM/PDA indexing approach; implemented in Outlines.

## Open questions
- ❓ Tokenizers with merges (BPE) can cause "token healing" issues where the FSM state mid-token is ambiguous — how do production systems handle this?
- ❓ How does index size scale with grammar complexity in practice (e.g. full Python vs. JSON)?
