# Design Decisions

This page documents key design decisions in Legal-RAG and the reasoning behind them.

The goal is not to justify every choice, but to clarify **why certain trade-offs were intentionally made**.

---

## Why Hybrid Retrieval (FAISS + BM25)?

Legal text exhibits both:
- semantic similarity
- strict lexical dependence (article numbers, defined terms)

Dense retrieval alone often misses:
- exact statutory matches
- short but critical clauses

Sparse retrieval alone struggles with:
- paraphrased questions
- indirect references

Hybrid retrieval provides a practical balance between recall and precision.

 

## Why Qwen2.5 Is the Default LLM

**Default:** `Qwen2.5-3B-Instruct`  
**Optional:** `Qwen3-4B`

Rationale:
- Legal RAG favors controlled, instruction-following behavior
- Qwen2.5 is more stable under strict prompts
- Lower resource requirements improve reproducibility

Qwen3 is supported as an optional profile for higher-quality reasoning,
at increased computational cost.



## Why No API Key Input in the UI?

Legal-RAG does **not** accept LLM API keys via the UI.

Reasons:
- Avoid accidental credential leakage
- Clarify cost responsibility
- Keep public demos safe and predictable

Keys are provided via environment variables by the deployer.

This design aligns with open-source demos and BYOK-style deployments.



## Why Conversation History Is Used Sparingly

- Retrieval may use recent user turns for query enrichment
- Generation may receive a short summary of the previous turn
- Full chat history is not injected into prompts

This avoids:
- token explosion
- unintended factual carryover
- hidden state complexity



## Explicit Non-goals

Legal-RAG intentionally does **not** aim to be:
- a legal advisory product
- a consumer-facing chatbot
- a fully autonomous reasoning agent

The system is designed to assist information access,
not to replace professional judgment.

---

## Summary

Design decisions in Legal-RAG prioritize:
- correctness over creativity
- inspectability over automation
- extensibility over premature optimization
