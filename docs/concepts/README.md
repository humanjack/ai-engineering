# Concepts — Fundamentals Behind the Agents

Explainers on the machinery every agent harness in this repo sits on top of. Where [`docs/agents/`](../agents/README.md) analyzes *how specific agents are built* and [`research/`](../../research/) analyzes *specific external repos and papers*, this section covers the underlying mechanisms — the things that explain **why** harnesses make the design choices they make.

## The Concepts

| # | Topic | One-line | Doc | Interactive |
|---|---|---|---|---|
| 1 | **Attention & the KV Cache** | Scaled dot-product attention from projections up, then why generation is memory-bound and what production systems do about it | [attention-and-kv-cache.md](attention-and-kv-cache.md) | [`site/attention-kv-cache.html`](../../site/attention-kv-cache.html) |

## Why These Matter Here

Agent-harness design decisions are downstream of transformer cost models. A few concrete links:

| Harness behaviour | Underlying mechanism |
|---|---|
| Context compaction / auto-summarization | KV cache grows linearly with context; prefill is quadratic in prompt length |
| System prompt and tools placed before history | Prefix caching is exact-prefix-match — stable content first, variable content last |
| Sub-agent spawning | Trades one long context for several short ones with shareable prefixes |
| Large-tool-result eviction | The cache-eviction problem, surfacing at the harness layer instead of the kernel layer |

## Format

Each concept ships as a pair:

- **Markdown** here in `docs/concepts/` — the linear read, with formulas, tables, and references.
- **Interactive HTML** in `site/` — the same material with live-computed visualizations, using the shared site theme (`site/_shared.css`).

Unlike the agent deep-dives, concept pages generate their visuals at runtime in the browser rather than from Mermaid sources, so there are no corresponding `diagrams/` or `site/screenshots/` entries.

---

→ **[Agent deep-dives](../agents/README.md)** · **[Repo & paper analyses](../../research/)**
