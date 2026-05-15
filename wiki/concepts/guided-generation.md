---
type: concept
aliases: [constrained decoding, structured generation, constrained generation]
date_created: 2026-05-14
date_updated: 2026-05-14
---

# Guided Generation

## Definition
Constraining an LLM's token-by-token output to obey a formal specification — a regex, a grammar (CFG), a JSON schema, or a typed value. The model still produces a distribution over the vocabulary; guidance restricts the *support* of that distribution at each step.

## Why it matters
- Reliable structured output (JSON, SQL, function calls) without fine-tuning or post-hoc retries.
- Lets small/local models hit interfaces that would otherwise require frontier-model instruction-following.
- Forms the basis of tool-use, agent function-calling, and DSL generation.

## How it works
Standard recipe:
1. Compute logits `α = LLM(s, θ)` for the next token.
2. Compute a boolean mask `m(s) ∈ {0,1}^N` over the vocabulary, where `m_i = 1` iff token `i` would keep the generated sequence within the constraint.
3. Multiply: `α̃ = m ⊙ α`. Sample from `Categorical(α̃)`.
4. Advance any internal state (FSM position, parser stack, …) using the sampled token.

The naive way to compute `m` is to scan all N vocabulary entries — O(N) per token. The interesting engineering work is making `m` cheap to compute. See [[concepts/fsm-decoding]] for the FSM-indexing approach.

## Variants / related
- **Regex-guided** — constraint is a regular expression; FSM-based.
- **CFG/grammar-guided** — constraint is a context-free grammar; pushdown-automaton based.
- **JSON-schema-guided** — schema compiled to a regex or grammar.
- **Type-constrained** — values constrained to a specific type (number, enum, ...).
- See [[concepts/logit-masking]] for the underlying primitive.

## Sources
- [[summaries/2026-05-14-efficient-guided-generation]] — FSM/PDA framing, vocabulary indexing, O(1) average mask lookup; implemented in Outlines.

## Open questions
- ❓ Empirically, how much does guided generation degrade output quality vs. unconstrained + retry? The Willard & Louf paper notes the speculation about discrepancy between masked and raw logits as an evaluation signal.
