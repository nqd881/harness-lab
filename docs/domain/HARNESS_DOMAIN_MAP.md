# Harness domain map · Batch 1.2

## One-page overview

**[Accepted project direction](../visions/product-shape.md#6-established-direction-versus-open-design-choices).**
A fresh worker should be able to recover the next permitted action and its
basis from the repository alone. [Project state](../../PROJECT_STATE.yaml)
limits this work to domain discovery; implementation is prohibited.
[AI delegation](../project/ai-delegation.md) applies to this project only.
It grants no authority in a future managed project.

**Working hypothesis.** Ask four questions about the same action. Use the
[domain terms](glossary.md) to connect the answers.

1. **What is expected?** Goals, constraints and discovery explain priorities.
   An [Idea](entities/idea.md) can end without delivery or motivate a
   [Requirement](entities/requirement.md). An external obligation can enter
   directly. Requirements express scoped obligations and criteria. An adopted
   [Decision](entities/decision.md) resolves a consequential question and
   preserves its rationale and premises. An
   [ArchitectureBaseline](entities/architecture-baseline.md) fixes selected
   descriptions and adopted Decisions at exact revisions, with claims and
   gaps in coverage of specific Requirements for a context.
2. **What actually happened?** Planning identifies candidate work and its
   dependencies. **Bounded Work** names the objective, limits, starting revision,
   relevant commitments and expected evidence. An attempt may pause, fail or
   produce a proposed change. An investigation may yield only a finding.
   Integration identifies the **SystemRevision** actually assembled and its
   constituent changes. Track delivery progress, what was deployed where,
   observed operation and subsequent maintenance separately.
3. **What does the evidence support?** An observation names the exact subject
   revision, context, method and result. An **Assessment** interprets
   [Evidence](evidence.md) against specified criteria within its coverage.
   Distinguish satisfaction (behavior against a Requirement), conformance
   (structure against a baseline) and consistency (compatibility of claims,
   dependencies and premises). A local pass alone cannot establish a combined result.
4. **What is authorized?** Priority asks what matters most; readiness asks if
   prerequisites hold. Permission requires a mandate covering this actor, action,
   subject revision, scope, time and conditions. Separate an obligation's
   [lifecycle, scope match and governing force](state-and-authority.md#acceptance-and-governing-force):
   was it accepted, does this case fit, does it bind here now? Release approval
   can cover one revision while another runs. Check use and maintenance
   permissions independently. Evidence cannot grant authority.

**What could change the answer?** Lifecycles overlap: a Requirement may change
while a successor baseline is in draft and an older system runs. Operational
feedback, outside edits or corrected premises can reopen questions in any area.
Trace [dependencies](relationships.md) to claims that may rely on the changed
fact in the affected context and period. Include external uses. Say why review
continues or stops and where coverage is unknown. Preserve original actions,
findings and premises; append corrections with their reasons and reach.
Changing a finding cannot by itself revoke an approval.

## What a returning worker needs

**Essential — prevent unauthorized action, lost work and false completion.**
Preserve these facts in durable project knowledge, including explicit unknowns:

- **Basis:** objective and limits, exact commitments and criteria, what governs
  and why, dependencies, actor and mandate source, approvals or refusals with
  reasons, conditions and dates.
- **Work so far:** starting point for each attempt, who did what and when,
  stopping reason, remaining changes or effects, actual combined and deployed
  revisions where known. Keep the original basis when the current revision moves.
- **Checks and limits:** expected check, observed result, producer, time, method
  and conditions; which claim it supports or challenges, assessor, rationale,
  coverage, gaps and required endorsement. Distinguish when something happened
  from when it became known.
- **Next action:** what this worker may still do, what is blocked and why, who
  can resolve it, what would demonstrate success and which changes require a
  recheck. If authority is uncertain, distinguish a missing record from an
  explicit refusal. Continue only within independently established permissions.

**May reference externally:** Git revisions and differences, tracker history,
CI runs and logs, deployment records, operating observations and external
approvals. Preserve the exact reference, provenance, relevant facts and how
they were used. A moving link alone or an inaccessible source leaves a verification
gap. Record ownership remains open ([B1](open-questions.md#domain-boundary)).

**Control limits.** Under the [initial safety hypothesis](state-and-authority.md#human-authority),
only accountable humans with the relevant mandate can **authorize** binding
commitments and reversals. The harness can **prevent** an
action only on paths it controls, **detect** a change through observations or
reports, and help **reconcile** by comparing actual state with commitments,
tracing impact and seeking an authorized response. An unreported local edit
may escape both prevention and detection.

**Supporting — avoid repeating discarded work.** Keep alternatives considered,
priority comparisons and reasons to reconsider a suggestion. Where a claim or
approval relies on one of these, the exact premise becomes essential.

**Deferred scope — avoid assuming one policy fits every context.** Defer detailed
release, operations and maintenance workflows. Revisit partial replacement if
the model would otherwise lose track of retained obligations or references
([R4](open-questions.md#requirement), [A3](open-questions.md#architecture)).

**Does anything need its own identity?** Two attempts in one session can start
from different revisions; one attempt can span sessions. Distinguish attempts
within work. Describe planning through priorities and dependencies, assumptions
as contextual premises, and operational problems through observations, exposure
and responses. No check yet requires a separate Plan, Attempt, Assumption,
Session or Incident entity. Revisit [B2](open-questions.md#domain-boundary)
if a correction, mandate or history would otherwise be lost. Independent
identity and lifecycle remain open for work, revisions and assessments too.

## Coverage checks

**Hypothetical inputs:** all systems, mandates, edits and results below.
**Scenario findings** hold under the linked examples' assumptions. Other rows
are **working hypotheses**. IDs in the last column refer to
[open questions](open-questions.md), separate from scenario revision names.

| Check and responsible area | Minimum information | Consequence for the next action | Basis · open IDs |
| --- | --- | --- | --- |
| New capability · discovery and planning | Goal and priority, scoped criterion, dependencies, proposed change and actor's mandate | Check prerequisites even for the top priority. If work is ready but the mandate covers only exploration, investigate and seek permission to change the system. | Hypothesis · I2, W1/W2 |
| Existing code, missing intent · discovery | Behavior, observed revision and conditions, source, missing obligation history | With inspection permission, use observations to frame questions for stakeholders. Approval remains unknown. | Hypothesis · B1, R3 |
| Failed or interrupted work, base moved · recovery | Original base and premises, attempts, partial effects, stop reason, new base and grant limits | If inspection remains permitted, compare revisions. Recheck dependencies, criteria, evidence and authority before resuming. A grant confined to the old base cannot cover the new one. | Hypothesis · B2, S2, W2 |
| Two passes, combined failure · integration and verification | Both tested revisions, actual combination, criterion, conditions and three results | Keep the local passes scoped. Record the combined failure for its own revision; investigate the cause and reassess any revised combination. | Hypothesis · B1, E2 |
| Edit outside the harness · change review | Before/after revisions, effects, actor and authority where known, observable and controllable paths | Compare what changed even if prevention was impossible. A missing record leaves authority uncertain. Review affected claims and establish who may retain or reverse the change. | Hypothesis · B1, W2 |
| [CR1](scenarios/changed-requirement-after-implementation.md) and [CR1-RS](scenarios/refused-requirement-supersession.md) · obligations and satisfaction | S1 measured 420 ms under workload W; R1 limit 500 ms, R2 limit 300 ms; acceptances, transfer scope, mandate and outcome | After checking comparability, keep S1's R1 pass and record a separate R2 failure. CR1 transfers scope. In CR1-RS, refusal for lack of authority leaves R1 governing and R2 accepted with unresolved present force. Review coverage without presuming activation. | Finding · R2/S3, W1/W2 |
| [FA1](scenarios/failed-architecture-assumption.md) · architecture and use | S-pay/1 conforms to the provider-only design. The assumed 24-hour protection lasts ten minutes. Replay at 20 minutes charges twice. | The in-use system violates the 24-hour obligation. Separately, permitting replay beyond the sole protection makes the coverage claim inconsistent. Review exposure and dependencies; continued use needs its own authority basis. | Finding · S1/S2, A4, W2 |
| Shared source retracted · Evidence and impact | Exact source, retraction reason, scope and authority, dependent Decision claims and independent grounds | Review each claim and downstream reliance. Lost support alone cannot disprove a premise or revoke a Decision. Look for other grounds and comparable contrary observations. | Hypothesis awaiting validation · E2/E3 |

## Validation questions

- Can a worker tell which actions remain permitted after interruption and identify
  what was actually integrated, tested and used if outside records disagree
  ([B1/B2](open-questions.md#domain-boundary), [S2](open-questions.md#state-and-revision))?
- **Open policy:** Who can set acceptance, activation and coexistence rules,
  delegate authority or permit continued use during review
  ([R2/S3](open-questions.md#cr1-rs-findings-refused-supersession),
  [W1/W2](open-questions.md#workflow-and-authority), [D3](open-questions.md#decision))?
- **Open policy:** Which evidence thresholds, correction or retraction mandates
  and endorsements apply to each claim when a source is shared
  ([E2/E3](open-questions.md#evidence))?

**Recommendation:** All eight checks have a place. After merge and a successful
[preflight](../../AGENTS.md#before-starting-a-new-work-unit), begin
[Batch 2](../../PROGRESS.md#next) by documenting one ordinary capability through
interrupted work and integrated verification. Then reuse CR1/CR1-RS and FA1 with
a focused shared-source variation. The [earlier fresh-session experiment](../../notes/observations.md)
covered CR1 recovery. This map has been self-reviewed; a fresh-session test
remains outstanding.
