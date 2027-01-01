# Agent Harness roadmap

**Permitted today:** domain discovery and modeling, plus supporting project
documentation and workflow. [PROJECT_STATE.yaml](../../PROJECT_STATE.yaml)
controls the phase and permissions: `domain_discovery` with
`implementation.allowed: false`.

[PROGRESS.md](../../PROGRESS.md) records the immediate objective, next action
and history. The [next task](../../PROGRESS.md#next) is to document one ordinary
capability through interruption and recovery (Batch 2A).

This roadmap describes how discovery leads to Harness v0 and what each step
should demonstrate. The seven phase names and the 2A/2B labels are planning aids.
Neither completing a milestone nor merging this roadmap changes the phase,
authorizes implementation or settles stakeholder policy.

## Phase 1 · Domain discovery

### Recorded results

- **Batch 1 · Broad mapping.** The initial discussion identified the main
  responsibilities and candidate concepts. Batch 1.2 brought them together in
  the [domain map](../domain/HARNESS_DOMAIN_MAP.md).
- **Batch 1.2 · Coverage review.** Of the map's [eight checks](../domain/HARNESS_DOMAIN_MAP.md#coverage-checks),
  two draw on prior scenario findings and six remain hypotheses. The map received
  a self-review. A fresh-session test of the map remains outstanding.

### Proposed milestones

**Batch 2A · Ordinary work and recovery.** Trace one capability from priority,
readiness and scoped permission through an interruption, a changed base and
integrated verification. Using the repository alone, a fresh worker can explain
what may resume, what needs rechecking and which result covers the combined
revision.

**Batch 2B · Shared evidence and change.** Reuse
[CR1](../domain/scenarios/changed-requirement-after-implementation.md),
[CR1-RS](../domain/scenarios/refused-requirement-supersession.md) and
[FA1](../domain/scenarios/failed-architecture-assumption.md). In a variation,
retract one shared source. Trace which claims lose support, which have independent
grounds and which claims or downstream uses need review. Preserve earlier
findings and approvals. Loss of support alone does not disprove a claim.

After both walkthroughs, consolidate when the model explains the representative
cases without a blocking contradiction. Recommend another investigation only
for a named gap that could change the model or v0 scope.

**Batch 3 · Consolidation.** Distill the smallest coherent model of concepts,
relationships, lifecycles, invariants, authority and evidence. Separate essential
needs from deferred details and identify [unresolved policies](../domain/open-questions.md)
that could change v0.

### Discovery review

For each representative case, show what was required, what happened, what the
evidence supports and what was authorized. Identify any remaining blockers,
the decision needed for each and who can make it. Once no blocker prevents
design, recommend moving to Phase 2. Discovery ends only with
[explicit owner approval](ai-delegation.md#owner-approval-boundaries) and a
corresponding change to `PROJECT_STATE.yaml`.

## Proposed route after discovery

**Established direction:** the [product vision](../visions/product-shape.md#long-term-development-sequence)
calls for building Harness v0, validating it on small real products and using a
stable version to develop and verify its successor. The review points below
and the exact v0 scope remain proposals.

| Phase | Outcome and review point |
| --- | --- |
| **2 · Conceptual domain design** | Use the validated cases to explain responsibilities and boundaries. For each command, show the transition, its guards, who can authorize it and who provides and checks the evidence. |
| **3 · Define Harness v0** | Select a small scope with explicit exclusions and testable success criteria. The candidate is one authorized change from a durable requirement through independent verification and a handoff to a fresh agent. |
| **4 · Technical architecture** | Once authorized, compare options against those criteria. Record the design choices and tradeoffs needed for v0. |
| **5 · Implement Harness v0** | Begin only after explicit owner authorization and a change to `PROJECT_STATE.yaml` permitting implementation. Demonstrate each agreed acceptance criterion with reproducible evidence. |
| **6 · Validate on small real products** | Start with one bounded product, then test reuse on others. Record outcomes, failures, recovery quality, verification gaps and overhead before judging stability. |
| **7 · Develop a successor** | Identify the stable Harness version that governs successor development. Require independent evidence and authorization to replace that version before switching. |
