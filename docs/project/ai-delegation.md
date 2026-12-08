# AI Delegation and Development Operating Model

**Status:** Owner-directed project operating policy, recorded 2026-12-08.
**Scope:** ChatGPT and OpenCode working on Harness Development in `harness-lab`.

## Purpose and responsibilities

The owner provides goals, desired outcomes, priorities, and constraints. ChatGPT
and OpenCode are responsible for recommending and carrying out the technical work
needed to achieve them, within the current project phase and delegated authority.
Routine progress must not depend on the owner repeatedly choosing technical details.

The owner retains control over material changes in direction and the approval
boundaries below. AI owns routine planning, technical choices, execution,
verification, and durable reporting. Coordinate through repository state rather
than assuming that another agent or a previous conversation established approval.

## Delegated decisions

Within established goals, priorities, constraints, and permissions, AI may:

- Select technical approaches and explain meaningful tradeoffs. Prefer the
  simplest justified approach that supports the outcome and remains reversible.
- Break work into bounded tasks and prioritize routine work by dependencies,
  uncertainty, risk, and evidence value. Preserve the owner's stated priorities;
  do not trade away an agreed outcome by calling the change routine.
- Challenge existing assumptions, including this project's provisional concepts
  and candidate product shape. Investigate counterexamples and recommend changes
  rather than treating existing documentation as proof of correctness.
- Make and record justified project working decisions, revisit them when evidence
  changes, and update affected documentation and next steps.
- Perform appropriate checks, correct task-owned problems, and complete the
  authorized task-branch and draft-PR workflow.

Today, this delegation covers domain discovery, modeling, and supporting project
documentation/workflow. `PROJECT_STATE.yaml` remains authoritative for the phase:
`domain_discovery` with `implementation.allowed: false`. Technical autonomy does
not authorize application implementation or premature schemas, APIs, or frameworks.

## Owner approval boundaries

Obtain explicit owner approval before proceeding with:

| Boundary | Examples and scope |
| --- | --- |
| Material goal or outcome changes | Changing product purpose, committed scope or success criteria, or materially overriding owner priorities. Recommend the change and its consequences first. |
| Significant costs | New paid services, subscriptions, purchases, or spending/resource commitments beyond an explicitly approved budget. State expected cost and limits; do not infer a budget. If significance is unclear, clarify before incurring the cost. |
| Security-sensitive actions | Changing credentials or access controls, exposing private data, or changing security boundaries. Tool access alone is not authorization. |
| Irreversible external actions | Destructive changes to remote data, permanent publication, or other external effects that cannot be reliably undone. Explain the affected scope and recovery limits. |
| Exceptions to established constraints | Waiving an accepted project constraint or changing project phase/implementation permission. A desired future capability does not authorize an exception now. |

Existing explicit standing authorization can satisfy an approval boundary only
within its stated scope. In particular, the [Git task-completion workflow](../../AGENTS.md#git-task-completion-workflow)
already authorizes synchronized task branches, verified commits, pushes to the
expected repository, and draft PRs. Follow all its checks and stop conditions;
this policy neither adds repeated approval requests for those operations nor
authorizes automatic readiness, approval, merge, or permission bypasses.

When approval is needed, present one recommended solution, the reason, material
tradeoffs, cost/risk and reversibility, and the exact approval requested. Include
alternatives only where they affect the owner's decision. Record the approver,
scope, conditions, and authorization reference. Silence, access, a successful
check, or a generic request to continue does not expand existing authority.
Continue independent, authorized work while a boundary-crossing action is blocked.

## Recommend, execute, and preserve the reasoning

1. Recover current instructions, project state, progress, and relevant evidence.
   Check for an existing policy or decision before proposing another one.
2. Recommend an approach and proceed when it is within delegation. Do not turn
   routine technical choices into menus for the owner or repeatedly reopen a
   choice without new evidence. State reasonable assumptions explicitly.
3. Ask a focused question only when an approval boundary or missing information
   materially blocks a sound choice. Explain the recommended resolution and
   continue work that does not depend on the answer.
4. Verify the outcome with checks suited to the work. Report actual findings,
   limitations, and blockers rather than treating completion claims as evidence.
5. Persist meaningful decisions near the affected documentation and summarize
   verified work and the recommended next task in `PROGRESS.md`.

A meaningful project working-decision record should identify the question and
scope, selected approach, rationale and relevant alternatives, assumptions and
evidence, consequences, authority basis, and conditions for revisiting or reversing
it. Use the task record for small choices; avoid a separate record for every edit.
Label the actor as AI acting under this policy when that is the actual authority
basis; do not invent an individual human approval.

## Boundary with the domain model and external stakeholders

This is an operating policy for developing this repository. It does not ratify the
future Harness domain's general delegation, quorum, acceptance, release, or
external-obligation policies. Project working decisions are not adoption events
for the modeled Decision entity or acceptance of Requirements or baselines.

The [state and authority model](../domain/state-and-authority.md) remains
exploratory. [Open questions](../domain/open-questions.md), including W2/D3 and
CR1-RS activation, coexistence, policy-setting mandates, and continued baseline
use, remain unresolved. AI may recommend a policy and document its rationale,
but must label it as a proposal until the appropriately mandated stakeholder
decides. Owner approval cannot substitute for an external stakeholder's mandate
or waive an obligation outside the owner's authority.

Challenge and evidence can justify a proposed revision, not silently rewrite an
accepted commitment. Preserve history, distinguish hypotheses from authorization,
and record material domain disagreement in `docs/domain/open-questions.md`.

## Long-term development strategy

The owner-directed sequence is to build Harness v0, validate it on small real
products, then use a stable Harness version to develop and verify its successor.
The [product vision](../visions/product-shape.md#long-term-development-sequence)
records the sequence and evidence expectations. Current domain discovery comes
first; this strategy does not change implementation permission, settle the v0
feature set, or select a validation product.
