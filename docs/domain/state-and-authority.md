# State and Authority

## Status of this model

Working recommendations from the first concept investigation. These are proposed
domain rules to test with scenarios, not policies already approved by stakeholders.
See [open questions](open-questions.md#state-and-revision).

## Separate dimensions

One status cannot distinguish authorization, compatibility, and fulfillment.

| Dimension | Question answered | Example |
| --- | --- | --- |
| Lifecycle/disposition | What has been proposed, authorized, or ended? | Requirement revision accepted |
| Consistency | Do the relevant dependencies and premises still agree in this context? | Accepted baseline needs review after a Requirement change |
| Satisfaction | Does this evaluated system meet this Requirement's criteria? | Requirement satisfied in one release, not satisfied in another |
| Conformance | Does actual structure match this accepted reference? | Deployed system differs from baseline |

Consistency findings are scoped assessments, not necessarily one permanent field
on each concept. Candidate outcomes:

- `unassessed`: no applicable assessment has been made.
- `consistent`: specified checks found no unresolved contradiction, within their
  stated coverage. This is not proof of universal correctness.
- `needs_review`: a premise changed, Evidence was challenged, or coverage is
  uncertain; no final conflict finding is implied.
- `inconsistent`: an identified contradiction exists for the stated context.

A change detection may move the applicable judgment to `needs_review`. A recorded
review can establish `consistent` or `inconsistent`; a further change reopens
review. Findings retain subject revisions, context, checks, rationale, actor,
time, and Evidence. How freshness and multiple conflicting findings are handled
remains open. Consistency does not decide whether a Question's answer is true.

In [FA1](scenarios/failed-architecture-assumption.md), Evidence establishes a
false premise; a separate structural/obligation comparison establishes inconsistency.
Neither requires first revoking an adoption. `needs_review` is not a permanent
substitute for reporting a demonstrated contradiction. Conversely, loss of one
justification does not necessarily contradict the selected architecture.

## Revision and lifecycle

Requirements, Decisions, and baseline candidates have revision-specific review
and approval. Concept identity persists where the meaning remains continuous;
the boundary between a new revision and a new concept is not yet settled.

- Substantive edits to a draft create an identifiable revision. Reviewed content
  returns to draft/proposed before changes so reviewers know what changed.
- Acceptance/adoption binds exact content and premises. Creating a successor draft
  leaves the existing commitment in force until explicit replacement or ending.
- Accepted content is preserved; subsequent dispositions and assessments append
  history rather than rewriting what was accepted.
- Supersession requires an accepted/adopted successor, appropriate scope transfer,
  and authorized disposition of the predecessor. Rejection is not withdrawal.
- Known uncertainty can be an explicit reservation only where approval policy
  permits it. Blocking contradictions or unknown obligation meaning must not be
  relabeled as minor reservations to pass a guard.

These rules do not require synchronous acceptance of all related concepts or a
global project phase. Review is an activity; `in_review` is a state; the resulting
review report is an artifact and may supply Evidence.

The [CR1 walkthrough](scenarios/changed-requirement-after-implementation.md)
distinguishes acceptance of a successor obligation from completed replacement of
its predecessor. Do not infer scope transfer from acceptance alone. Their activation
and any intermediate overlap remain S3/W1 questions, not an atomicity specification.
Likewise preservation of an accepted baseline pending review is not authorization
for continued use or release; those permissions remain S2/W1 questions.

## Acceptance and governing force

The [CR1-RS walkthrough](scenarios/refused-requirement-supersession.md) tests an
accepted R2 followed by an unauthorized, refused request to supersede R1. R1
remains governing in the example; R2 remains accepted. The refusal does not decide
R2's present force, reject it, or undo its acceptance.

The model needs to distinguish exact-content authorization, scope/condition match,
and present governing force when explaining this case. It does not yet require
independent lifecycles for those questions. One possible policy leaves R2 accepted
but non-governing pending authorized activation; another makes R2 immediately bind
alongside R1. Both branches preserve R1 until an authorized ending. Neither is an
approved policy, and the lifecycle vocabulary alone cannot choose between them.

Explain the governing set with its scope, policy/authorization basis, and any
unknown effect. Unknown is not the same as non-governing. Do not infer exclusive
force from the latest acceptance, treat an accepted successor as proof of transfer,
or import baseline uniqueness rules into Requirement coexistence. This is a
domain distinction, not a new applicability entity or activation command.

## Human authority

The initial safety hypothesis reserves binding commitments and reversals for an
accountable human with a mandate covering the subject, scope, and transition:

| Subject | Human-authorized transitions | Relevant mandate |
| --- | --- | --- |
| Idea | pursue, defer, reject, reopen | Product/opportunity disposition |
| Requirement | accept, reject, withdraw, supersede | Obligation/scope authority |
| Decision | adopt, reject, revoke, supersede | Decision-kind and scope authority |
| Architecture Baseline | accept, reject candidate, retire, supersede | Architecture authority for the context |

An authorized human transition records actor, mandate, exact subject revision,
scope, rationale, time, and Evidence where required. Permission to edit is not
authority to approve. An agent can record an explicit human authorization without
being its source. Drafting, investigation, review requests, and review findings
may be delegated; returning content for revision follows the review mandate.

Automated checks can detect changes and publish observations. They cannot turn
an uncertain finding into human approval. Whether human endorsement is required
for a consistency or satisfaction judgment depends on consequences and risk;
release/compliance authorization is distinct from reporting a test result.
Exact delegation, quorum, external mandates, and escalation rules remain open.

Authority governs binding consequences, not the truth of a proposition. Preserving
an authorization records what occurred; it does not certify every premise or
protect an unsound earlier assessment. Retrospective defects need explicit review,
not deletion or a claim that approval made the conclusion true. An assessment's
review or correction does not itself rescind a separate authorization that used it.

For an already-in-use system, architecture disposition, obligation disposition,
and operational containment/continued use need their respective mandates. A new
reference does not modify running systems or remedy past effects. Automatic pauses,
expiry, or emergency powers would need an established authorized policy and scoped
trigger; neither retained acceptance nor urgency supplies that policy (S2/W1/W2).

Authority to accept a successor does not implicitly authorize a separate request
to end its predecessor. An explicit disposition authorization must cover that
transition and scope. Choosing the policy for acceptance's effect also needs an
appropriate stakeholder mandate; do not assume a scoped acceptance mandate grants
general policy-setting authority. CR1-RS leaves that mandate unresolved.

## Transition guards and events

A command expresses requested intent. A successful lifecycle transition checks
source state, revision, scope, authority, required rationale, and Evidence policy.
Only then can its domain event assert that the change occurred. Denied requests
are not acceptance events. The command/event names in entity documents are
candidate vocabulary, not APIs, storage designs, or messaging requirements.

Shared consistency vocabulary: `FlagDependencyImpact` may produce
`DependencyImpactFlagged`; `RecordConsistencyAssessment` may produce
`ConsistencyAssessed`. These concern assessments, not automatic lifecycle changes.
