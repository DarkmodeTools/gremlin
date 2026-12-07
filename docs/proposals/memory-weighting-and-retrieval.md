# Memory weighting and retrieval quality

Status: directional proposal, 2026-12-07. Extends existing M9 background consolidation and M10 lifecycle/reconstruction capabilities; does not reopen completed milestones or modify the locked v0.1 specification.

## Motivation

Preserve long-term recall while keeping ordinary retrieval fast. Old information may be less useful for current-state questions but highly relevant to a historical question. Consolidation must not erase canonical evidence.

## Persistent attributes versus query-time relevance

Evaluate rebuildable attributes for importance, confidence (already part of the memory model), stability, last verification, and bounded usage signals. Distinguish source event time, generation time and validity time. Do not equate confidence with freshness or frequency.

The existing background consolidator is the natural place to evaluate and refresh these attributes, reconcile evidence and identify duplicate or superseded interpretations. Use bounded, retryable maintenance batches, explicit failures, and atomic activation of replacement projections. Do not add a separate service or scheduler without demonstrated need.

## Retrieval

Start from the current authorized semantic-search baseline. Evaluate hybrid candidate generation (vector similarity and exact/lexical matches), followed by deterministic ranking in Prime. Apply principal/namespace and active lifecycle filters before candidates enter ranking; historical retrieval must remain explicitly authorized. REST and MCP should share policy.

An illustrative normalized score is 0.50 semantic relevance + 0.20 importance + 0.10 freshness + 0.15 confidence + 0.05 bounded usage. These coefficients are hypotheses, not defaults or acceptance targets. Strong exact matches and historical intent may require separate ranking paths; avoid letting popularity or age suppress a uniquely relevant candidate. No extra LLM call in the ordinary ranking path unless measurements justify it; existing query embedding cost remains.

Freshness can use category-specific half-lives (e.g. exponential decay), with stable preferences and decisions treated differently from temporary project status. Evaluate freshness against evidence/validity rather than regeneration time. Decay affects ranking, not deletion, truth, confidence or authorization. Preserve explicit administrative privacy/security deletion semantics.

## Feedback and rebuildability

Distinguish retrieved, used, confirmed, corrected and contradicted. Retrieval alone is not reinforcement. Only validated evidence should change confidence; untrusted agents cannot directly assert authoritative memory. Consider bounded, deduplicated feedback events with authenticated provenance and stable evidence references so reconstruction can survive changing derived memory IDs. Avoid turning canonical semantic history into a high-volume telemetry stream; decide which feedback warrants durable source events versus disposable operational metrics.

Version weighting policies, record evaluation time and relevant input versions, and make projections rebuildable from retained evidence. Ranking diagnostics should expose component scores and policy version to authorized operators without logging private content or leaking forbidden namespaces. Consolidation must preserve source evidence and existing supersession semantics. Respect existing cost budgets and retention controls.

## Benchmark before changing ranking

Build a synthetic, reproducible multi-year corpus with rare old facts, changing facts, corrections, conflicting evidence, near-duplicates, unrelated popular memories and forbidden namespaces. Include exact names and paraphrases, current-state and historical queries, and cases where no answer is supported. Separate tuning and held-out evaluation sets. Use real PostgreSQL/pgvector for database behavior.

Record baseline and candidate policy results with corpus version, embedding model, policy version, candidate limits and context budget:

- Recall@K, precision@K and reciprocal rank; report old-memory and current-state slices separately.
- Temporal accuracy, evidence fidelity, false recall and consolidation drift across repeated maintenance runs.
- Retrieval p50/p95/p99, separating query embedding, database candidate generation, ranking and context assembly.
- Context token efficiency and downstream answer correctness.
- Consolidation duration, token/provider cost, backlog, failures and rebuild reproducibility.
- Authorization regressions (zero forbidden results), including feedback and diagnostics.

Use existing operations/cost observability where practical. Avoid committing numerical targets before measuring baseline. Keep benchmark fixtures synthetic and free of secrets.

## Smallest useful delivery sequence

1. Establish baseline retrieval and fidelity benchmarks before changing behavior.
2. Evaluate deterministic hybrid retrieval and a versioned weighting policy offline.
3. Introduce only the persistent attributes shown to improve held-out retrieval; integrate maintenance into the existing consolidation workflow.
4. Evaluate validated feedback, freshness policies and historical fallback separately; retain baseline rollback.
5. Promote to production only after demonstrating quality improvement without unacceptable latency/cost or authorization regressions.

No new milestone, schema migration, model dependency or production change is committed by this proposal. Exact policy coefficients, feedback persistence, maintenance cadence and acceptance thresholds remain open until baseline evidence exists.
