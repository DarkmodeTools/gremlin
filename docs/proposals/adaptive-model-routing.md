# Adaptive model routing (directional M12 proposal)

**Status:** Proposal only; no implementation commitment. M12 remains a declarative client/agent profile milestone. Validate provider features, pricing, residency, and response metadata against current documentation before implementation.

## Problem and objective

Gremlin should choose an appropriate model/provider execution profile for a task without routinely defaulting to the cheapest or most capable model. Optimize **cost per successfully completed task**, not merely price per token. Preserve explicit user/mission overrides and predictable behavior for reproducible operations.

This proposal extends M12's model/provider policy. It is distinct from [cost-aware mission scheduling](cost-aware-mission-scheduling.md), which chooses *when* deferred work should execute; routing chooses *how and where* eligible work executes.

## Declarative policy

A client or agent profile may specify:

- Routing mode: explicit model, fixed profile, or automatic.
- Named profiles (initial candidates: Economy, Balanced, Advanced) with eligible providers/models, capability constraints, reasoning-effort options where supported, context/output limits, and fallback behavior.
- Maximum per-task and per-mission spend, latency expectations, privacy/data-residency requirements, and tool/permission constraints.
- Manual overrides at task and mission level, including a fixed model for deterministic evaluation or reconstruction.
- Escalation thresholds and maximum retries. A model change must never silently grant additional tool permissions.

Risk and complexity are separate. High-risk operations require safeguards such as approval, dry runs, and tests; they do not automatically require the most expensive model.

## First experiment: OpenRouter-managed routing

Evaluate OpenRouter's available automatic model-selection endpoint(s) as a **replaceable routing backend**, not a permanent architectural dependency. Confirm the exact API identifiers, availability, routing fees, model-selection semantics, region support, usage reporting, and actual selected-model metadata before implementation. Do not assume automatic routing is free or available in EU-only regions without verifying current terms.

Keep explicit provider/model routing for embeddings, memory reconstruction, acceptance tests, and other reproducible operations. Gremlin retains authorization, policy enforcement, spend limits, routing-event provenance, and manual override authority regardless of backend.

## Routing decision and feedback

Record, without prompt text or credentials:

- Task/mission identifier, policy revision, routing mode, selected profile, and permitted candidates.
- Chosen provider/model when reported, reasoning effort when supported, and any fallback or escalation.
- Decision rationale/available classification signals, confidence or uncertainty only when actually measured (do not fabricate probability scores).
- Estimated versus reported tokens and cost, latency, retry count, validation results, and task outcome; distinguish unknown from zero.
- Source and timestamp of pricing and model-capability metadata.

Reuse existing provider usage/history mechanisms where appropriate, but avoid treating partial Prime accounting as an account-wide bill. Respect canonical event provenance and principal-based access controls.

## Smallest useful vertical slice

1. Define and validate the routing policy schema with a manual override and explicit-model fallback; no execution orchestration in Prime.
2. Add one optional automatic routing adapter for a bounded, low-risk Gremlin Chat workload.
3. Observe the selected model, reported usage/cost, failure behavior, and residency constraints in real provider responses.
4. Compare against a fixed Balanced baseline on a representative, repeatable task set.
5. Expand to agent workloads only after outcome quality, spend ceilings, permissions, and escalation are demonstrably reliable.

**Acceptance evidence:** Show successful manual override, policy rejection of an ineligible model, safe fallback on routing failure, no paid retry caused by telemetry persistence failure, observable unknown-cost handling, and a measured comparison of successful-task cost and quality against fixed Balanced. Record the outcome even if auto-routing does not outperform the baseline.

## Future options, not prerequisites

A Gremlin-owned deterministic classifier or lightweight model-based classifier may replace or supplement external routing later. Evaluate complexity, risk, and uncertainty separately; use Balanced when classification is inconclusive. Avoid frequent model switching within an active task unless new evidence justifies escalation and its context/cache costs. Any self-optimizing router must be calibrated using real execution outcomes, not assumed classifier confidence.

## Boundaries and sequencing

M12 describes policy/contracts first. Actual dispatch belongs to the relevant client or external Agent Runner; Gremlin Prime does not orchestrate containers or access Docker. Persistent Mission policy integration follows M14's durable state foundation. Scheduling discounted provider windows remains a separate later slice. Do not let this proposal displace M11 closeout or the planned memory-fidelity investigation.

## Provider-first, sovereignty-aware routing (2026-12-07)

Directional investigation prompted by Hetzner's managed inference API. Hosting
Gremlin and hosting inference are independent decisions: a deployment at
Bahnhof, Hetzner or on local hardware should be able to use any configured
remote or local inference endpoint. Do not change the locked v0.1 specification.

Proposed logical flow:

    workload -> resolve policy -> filter eligible provider routes
             -> select model/route pair -> provider adapter -> inference

The provider router returns a set of eligible routes, not a prematurely
selected provider. The model router ranks compatible pairs by capability,
context, tool/structured-output support, availability, latency and effective
cost. Explicit overrides, retries, escalation and fallback remain subject to
the same policy. If no eligible route exists, fail visibly or defer eligible
background work; never silently weaken policy.

A route is more than an API brand. Distinguish the gateway (including an
aggregator), actual inference operator and underlying infrastructure operator.
European processing residency does not imply European ownership, jurisdiction
or independence from US hyperscalers. Investigate configurable, composable
constraints for processing regions, operator jurisdictions, infrastructure
dependencies, retention, training use, direct versus aggregated access and
optionally open-weight models. Treat unknown or stale metadata as unknown;
reject it where a strict policy requires verified properties. Record evidence
and verification dates for claims. An aggregator's downstream route must be
constrained as well as its gateway; if it cannot guarantee the required route,
it is ineligible. Zero retention is not confidential computing.

Keep a small configurable provider registry and reuse existing consolidation
and embedding abstractions where practical. Keep credentials server-side and
out of telemetry, prompts and canonical history. Policy is enforced by trusted
application code before any external dispatch, not by the model. Existing
principal/namespace authorization remains independent and unchanged.

Start with OpenRouter (aggregated access, consolidated billing) and Hetzner
(direct access) as candidate reference implementations, subject to verification
of current terms, API compatibility and capabilities. Other European providers
and local inference are future options, not required integrations. Support many
providers, operate few: each additional account should justify its billing,
credential and operational overhead with a concrete benefit.

Reuse existing provider history and cost accounting; investigate whether gateway,
actual operator, route and policy revision are already represented before
extending the schema. Preserve reported versus estimated/unknown cost and
provider-specific discounts, including the separate off-peak scheduling
proposal. Do not introduce a new billing subsystem or require account-balance
APIs. Record routing decisions and actual execution metadata without prompt
content or credentials; distinguish intended routes from verified execution.

Embedding routing must preserve model/vector-space compatibility. Changing
embedding models requires the existing staged regeneration and validation
process, not ordinary per-request fallback.

Before implementation, verify provider claims and benchmark a bounded workload
for quality, latency, structured output, tool calling and cost. Demonstrate
policy rejection before network dispatch, safe handling of unknown metadata,
and no policy bypass through overrides or fallback. This is a directional
extension of M12, not an implementation commitment or a change to current
milestone ordering. The existing OpenRouter experiment remains useful within
eligible routes; evaluate sequencing when the investigation becomes active.
