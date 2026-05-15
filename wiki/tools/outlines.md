---
type: tool
category: inference
homepage: https://github.com/normal-computing/outlines
date_created: 2026-05-14
date_updated: 2026-05-14
---

# Outlines

## What it is
Python library for [[concepts/guided-generation]] from local LLMs. Implements the FSM/PDA vocabulary-indexing approach (see [[concepts/fsm-decoding]]) for regex- and grammar-constrained sampling. Originally from Normal Computing; authors are Brandon T. Willard and Rémi Louf.

## When to use it
- You need structured output (regex, JSON schema, CFG) from a local model (HuggingFace transformers, vLLM, llama.cpp, …).
- You care about per-token latency; alternatives that scan the vocabulary each step (e.g. Guidance circa 2023) get expensive fast.
- You're generating long structured outputs where the per-token overhead compounds.

## API shape
From the paper's examples:
```python
import outlines.models as models
import outlines.text.generate as generate

model = models.transformers("gpt2-medium")
guided = generate.regex(model, r"\s*([Yy]es|[Nn]o|[Nn]ever|[Aa]lways)", max_tokens=30)
guided("Is 1+1=2? ")  # → "Always"
```

(API may have evolved since the paper — verify against current Outlines docs before relying on these exact calls.)

## Gotchas
- Index construction has a one-time cost per (regex, tokenizer) pair — not free for very large grammars.
- BPE token boundaries can interact awkwardly with character-level FSMs; check that the library handles your tokenizer correctly.

## Sources
- [[summaries/2026-05-14-efficient-guided-generation]] — the paper that introduced and benchmarked Outlines.

## Open questions
- ❓ Current state of Outlines vs. competitors (xgrammar, llguidance, lm-format-enforcer) in 2025–2026.
