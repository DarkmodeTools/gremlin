# Adaptive workflow selection

**Directional proposal · 2026-12-17.** M12 remains focused on declarative
client and agent profiles. This proposal leaves the locked v0.1 specification
and milestone order unchanged.

## Decision to explore

When does a second inference call improve the outcome enough to justify its
cost and latency? Borrow three execution patterns from
[GitHub's HydraFusion preview](https://github.com/orgs/community/discussions/206492).
Gremlin can evaluate them independently of Copilot or any particular provider.

[Mission scheduling](cost-aware-mission-scheduling.md) determines when work
runs. Workflow selection determines which steps to attempt. For each step,
[adaptive model routing](adaptive-model-routing.md) filters eligible providers
first, then selects a compatible model within that set. A workflow cannot
expand the set of permitted routes.

## Start with three bounded choices

| Strategy | When to try it | Execution and stopping rule |
| --- | --- | --- |
| Single | Default, fixed-model requests, or tasks without a reliable gate | Make one call and validate the result. Surface failure explicitly. |
| Cascade | An inexpensive attempt can be checked objectively | Validate the first draft. On a quality failure, allow one stronger attempt and apply the same checks again. |
| Critique | Independent review has measurable value | Ask a different model family to review a draft read-only. Allow the original model one revision, then validate. |

Use deterministic rules keyed by task type and explicit profile settings.
Keep Single when evidence is insufficient. If a required review cannot run,
return an incomplete result. Never label an unreviewed draft as reviewed.

## First experiment

Replay a fixed set of synthetic, labelled event summaries through Single
and Cascade. Ask for structured action items with supporting event IDs.
Check the schema, required fields and membership of every cited ID in the
authorized input. A fabricated ID triggers escalation. A valid ID can still
support a false claim, so score factual accuracy and omissions separately
against the labels. Keep those labels out of the prompts.

Compare both strategies with a stronger Single baseline on identical inputs.
For example, if a draft costs 1 unit and escalation costs 5, a 20% escalation
rate gives an average of 2 units per task before validation overhead. At 80%
the saving disappears. Count failed attempts in total spend.

## Boundaries and failure handling

- Gremlin Prime authenticates the principal and limits retrieval before any
  dispatch. Recheck residency, provider eligibility, tool permissions and
  context limits for every step, including review. Block dispatch when a
  mandatory constraint cannot be verified.
- Respect explicit user and mission overrides within policy. Before each
  call check remaining task and mission budgets, time and attempt limits.
  Include repeated context, retries and review in the totals.
- Distinguish transport errors from failed quality checks. A timeout gives
  no evidence about draft quality. Never replay a side effect on escalation.
  Keep the experiment read-only.
- Treat drafts and reviews as untrusted input. A critic cannot grant access,
  execute tools or write authoritative memory. Preserve source provenance.

## Evidence required before expansion

Follow [inference benchmarking](inference-benchmarking.md). Capture the policy
version, task class, intended and observed routes, gate outcomes, escalation
reasons, latency and cost per step. Mark unknown execution metadata explicitly.
Exclude prompts, private content and credentials from routing telemetry.

Divide total spend across all attempts by the number of tasks meeting the
predefined quality bar. Report zero successes as a failed experiment.
Compare completion rate, human corrections and p95 latency alongside cost
per success. Set acceptable quality and latency limits before running trials.

Only enable Cascade for task classes where it lowers cost per success within
those limits. Evaluate Critique separately by measuring verified defects
caught and regressions introduced during revision. Defer learned selection
until repeated outcomes justify it. No general workflow engine is required.
