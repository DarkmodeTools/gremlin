# Inference benchmarking — capture early, optimize later

Status: directional proposal, 2026-12-07. Prioritize measurement at the earliest practical post-M11 observability slice; no change to locked release scope or commitment to adaptive routing.

## Objective

Optimize quality, total cost and elapsed time per successfully completed task, not token price alone. A comprehensive Rust-mule review may be cheaper and faster with a higher-priced model that needs fewer calls. Measure actual outcomes rather than assume this.

## Passive measurement first

Extend existing provider usage/history and cost accounting rather than create a parallel telemetry system. Inventory current Prime coverage and missing Chat/agent coverage first. Capture observations from ordinary executions without extra inference calls.

Record at inference-attempt level:
- Stable attempt, task/run and optional mission correlation IDs; authenticated principal and applicable access boundary.
- Task category, requested and actual model/provider, model revision when reported, agent/configuration and policy versions, reasoning effort and relevant limits.
- Start/end timestamps, elapsed time, time to first token when available, outcome, retry/fallback relationship.
- Reported input, cached input, output and reasoning usage (respect provider semantics; do not double-count reasoning), cost/currency, pricing provenance and estimated versus reported values. Unknown is not zero.

Record at task level:
- Task category and versioned objective/evaluation reference; start/end, terminal outcome including failure, cancellation and timeout.
- Aggregate all attempts, retries, tool calls and attributable tool costs; distinguish inference spend from other costs and wall-clock time from summed call durations.
- Validation evidence, human acceptance/corrections and quality measurements when available. Completion alone does not establish correctness.

Use durable append-only observations and attributable corrections where appropriate, with rebuildable aggregates. Reuse existing operational history; do not inject routine telemetry into semantic memory consolidation. Avoid raw prompts, source code, credentials or sensitive tool payloads in benchmark telemetry. Enforce principal/workspace access server-side. Retention and export policy must be explicit before broad rollout.

## Active benchmarking later

Run opt-in, budget-bounded repeatable tasks across model/provider combinations. Pin repository commit, task prompt/rubric version, agent configuration, tool permissions, context and limits; record cache conditions and repeat runs to capture variance. Use isolated non-production environments and no unauthorized external disclosure. Compare Rust review findings against verified issues and false positives; code generation against compilation/tests; memory extraction against labeled facts. Use human review where objective validation is insufficient. Keep passive observations separate from controlled experiments; do not infer causality from unlike workloads.

## Derived profiles and routing

Group by task category, actual model/version, provider and execution configuration. Report sample size, completion and acceptance rates, cost per successful task (including failed attempts in the cohort), latency distributions and quality evidence. Do not rank models with insufficient or incomparable data. Preserve manual overrides and enforce budget, deadline, capability and privacy constraints before optimization. Feed measured profiles into the [adaptive model-routing proposal](adaptive-model-routing.md) only after validation; automatic routing is not a prerequisite for collection.

## Smallest useful slice

1. Inspect M11 usage/history and identify gaps; extend one existing inference path with durable correlated attempt and task outcomes.
2. Verify success, failure, retries, unknown usage, duplicate delivery and telemetry-write failure (no automatic paid retry solely due to recording failure).
3. Produce a rebuildable report by task category/model/provider showing total cost, elapsed time, calls and outcomes; clearly label incomplete coverage.
4. Extend to Chat and external agents/Runner incrementally. Add controlled benchmark suites and quality-aware routing later.

No new service, dashboard, benchmark runner or autonomous optimizer is required for the first slice. Prime retains authorized persistence; clients/Runner own execution. The early priority is to avoid losing useful historical measurements while the architecture evolves.
