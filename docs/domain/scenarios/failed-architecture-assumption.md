# Failed Architecture Assumption

## Status, question, and scope

FA1, investigated on 2026-12-08, is a hypothetical model test, not a product
incident, stakeholder Decision, or permission to implement. All system behavior,
records, and mandates below are stipulated example facts. No measurements were
performed in this repository.

Question: what follows when an accepted Architecture Baseline relies on an
assumption subsequently found to be false? Test preserved history, scoped impact,
authority, and an already-in-use system. Unlike CR1, no Requirement changes here;
[CR1-RS](refused-requirement-supersession.md) governing-force and continued-use
policies remain unresolved.

**Working recommendation:** distinguish the proposition disproved, the rationale
that relied on it, the architectural conflict established, and the behavior
observed. None is a new lifecycle state called "failed." Evidence can defeat a
claim without permission; changing an authorized commitment needs its own mandate
and guards. Retained acceptance is neither a truth verdict nor continued-use
permission.

## Concrete setup: payment retries

All named subjects below identify exact revisions; shorthand does not mean
"latest." These identifiers do not establish new entity types.

- C is the standard payment-service deployment. W specifies the provider account,
  API version, request/key handling, and replay conditions from zero to 24 hours.
  These conditions include a retry at 20 minutes. An external record says system
  revision S-pay/1 is implemented and already in use in C; deployment authorization
  is not inferred from baseline acceptance.
- Accepted Requirement R-once/1 governs C: replaying the same accepted payment
  operation within 24 hours under W must not create a second external charge.
  R-audit/1 separately requires a traceable internal record of every attempt.
  Neither obligation is qualified by the provider having a particular deduplication
  window. Their governing force is stipulated, with no successor or supersession.
- Adopted architecture Decision D-retry/1 selects provider-only deduplication and
  permits replay of the same key for 24 hours. Its explicit premise A-window is
  "the provider suppresses repeat charges for the same key for at least 24 hours
  under W." The architecture has no other duplicate-charge barrier. A-window is
  a proposition recorded in the Decision's premises, not a Requirement, separate
  adopted Decision, or newly proposed Assumption entity.
- Adopted D-audit/1 records every attempt independently of charge deduplication.
  Accepted B-pay/1 fixes description Pay/1, D-retry/1, D-audit/1, the two Requirement
  revisions, and their coverage claims. Pay/1 specifies the provider-only retry
  structure and permitted 24-hour replay; it does not merely suggest an option.
- Accepted B-summary/1 is a downstream reporting reference. Its adopted
  D-summary/1 uses B-pay/1's one-charge-per-operation claim to derive charge totals
  from operation counts. Accepted R-total/1 requires accurate external-charge
  totals. Its reporting implementation and satisfaction are not yet evaluated.
- Accepted B-short/1 serves a different, explicitly partitioned context C-short,
  with replays limited to five minutes. Its choice needs only a five-minute
  provider window, not A-window. It shares the provider but not the 24-hour premise.

### Evidence and earlier findings

| Record | Exact observation or claim | Limit to preserve |
| --- | --- | --- |
| E-statement/1 | A supplier statement claimed a 24-hour window for W at the time D-retry/1 was adopted. | Evidence that the statement was made, not an independent guarantee of its truth. |
| E-short/1 | A test of S-pay/1 suppressed duplicate charging on replay at five minutes under W. | Does not test the rest of the 24-hour interval. |
| E-analysis/1 | Analysis concludes the provider-only structure meets R-once/1 **if A-window holds**, identifying that dependency. | Conditional reasoning, not observation of all replay intervals. |
| F-short/1 | Finds the tested five-minute part of R-once/1 satisfied for S-pay/1. | Explicitly partial coverage; not a full-criterion satisfaction verdict. |
| F-structure/1 | Structural review finds S-pay/1 conforms to B-pay/1 for the boundaries and provider-only retry path checked. | Does not assess the provider's time-window guarantee or prove no duplicate charge. |
| External readiness report P/1 | Relies on E-analysis/1's feasibility account and B-pay/1's coverage, with A-window exposed. | A downstream assessment to revisit, not an authorization created by FA1. |

## Actors and stipulated mandates

| Actor | Mandate in this example | Boundary |
| --- | --- | --- |
| Eva, evaluator | Record observations, check applicability, and record scoped satisfaction findings | Cannot end obligations or authorize continued use. |
| Arun, architect | Assess architecture consistency; adopt/revoke/supersede these architecture Decisions and accept/retire/supersede baselines for C | Cannot waive R-once/1, govern another context, or authorize operations by architecture authority alone. |
| Priya, scope owner | Accept or dispose of these internally chosen obligations for C | Cannot make duplicate charging satisfy R-once/1 or approve architecture through scope authority. |
| Omi, operator | Inspect in-use exposure and report operational findings | No emergency, release, or continued-use authorization is stipulated. |
| Assistant agent | Record Evidence, trace dependencies, flag impacts, and draft proposals | Cannot originate binding authorization. |

The reporting scope, C-short, and any operational policy require their own
appropriate mandates. No policy-setting holder, quorum, or general emergency
authority is supplied. These gaps cannot be filled by this project's AI delegation.

## Walkthrough: discovery before disposition

Existing command/event vocabulary is used below. Refused commands produce none
of their named success events; no new refusal-event or assumption lifecycle is
introduced.

| Step | Action and guard | Finding or successful event |
| --- | --- | --- |
| 1. Capture the report | Eva uses `RecordEvidence` for E-provider/2: an authoritative provider clarification says the window has been ten minutes throughout the relevant period, including adoption time. Keep the earlier statement. | `EvidenceRecorded`: a challenge to A-window, not `DecisionRevoked` or `ArchitectureBaselineRetired`. |
| 2. Check scope and reproduce | Eva verifies the account, API version, key semantics, historical period, and W. E-replay/1 records a second external charge when S-pay/1 replays the same operation/key at 20 minutes. A different provider or environment would not settle this claim. | `EvidenceRecorded` and `EvidenceLinkedToClaim`: in the stipulated comparable context, A-window is false and S-pay/1 violates R-once/1. No automatic retraction of E-statement/1 is inferred. |
| 3. Flag scoped impact | Agent uses `FlagDependencyImpact`, naming the exact premise in D-retry/1, B-pay/1's coverage, dependent reporting claims, and affected assessments. | `DependencyImpactFlagged`: those judgments need review. Accepted/adopted histories and fixed references remain intact. |
| 4. Assess actual behavior | Eva uses `RecordSatisfactionAssessment` for R-once/1, S-pay/1, and W. A counterexample within the required interval is sufficient to refute this no-second-charge criterion. | `RequirementSatisfactionAssessed`: `not_satisfied` for that evaluated subject/context. F-short/1 remains a valid partial finding; R-audit/1 is not thereby failed. |
| 5. Assess the architecture, separately | Arun uses `RecordConsistencyAssessment`. He checks Pay/1 permits the replay that produced two charges and fixes provider-only protection with no independent barrier. This is additional structural reasoning, not an inference from any failed test. | `ConsistencyAssessed`: D-retry/1's premise and B-pay/1's R-once/1 coverage are `inconsistent` with the established provider behavior and obligation in C/W. D-retry/1 stays adopted and B-pay/1 accepted pending disposition. |
| 6. Assess downstream reach | Review D-summary/1, B-summary/1, R-total/1's coverage, and P/1. Record the dependency path and missing reporting/operational checks. Review D-audit/1 and B-short/1 only far enough to justify the boundary. | Dependent charge-total claims need review; reporting satisfaction is not proven false without evaluation. No demonstrated A-window dependency for D-audit/1 or B-short/1 is found. Sharing a provider alone does not propagate the 24-hour failure to all claims. |
| 7. Expose present use | Omi identifies deployments, provider versions, replay ages, pending retries, and potentially duplicated charges. Separate observed duplicates from estimated exposure and unknown past cases. | Operational findings inform the appropriately mandated actor. Neither waiting for a successor baseline nor retained acceptance resolves permitted use. No containment or continued-use authorization is fabricated. |
| 8. Prepare repair | Agent may `ProposeDecision` for a new duplicate-charge barrier and `AssembleBaselineCandidate` for BC-pay/2, with fixed proposed content, Evidence needs, and scope. | `DecisionProposed` / `BaselineCandidateAssembled`: proposed/draft only. They neither replace D-retry/1/B-pay/1 nor authorize deployment. |

Steps 1–6 investigate truth, relevance, and compatibility. They are not an implicit
batch of lifecycle transitions. In step 5, a demonstrated contradiction warrants
`inconsistent`, rather than indefinite `needs_review` merely because no one has
revoked approval. Conversely, an unsupported premise alone would not establish
that every architectural alternative is impossible.

No disposition occurs in FA1, so D-retry/1 and B-pay/1 retain their recorded
governing roles for C. This identifies the commitments on record, not sound
present justification or permission for continued use. Their fixed premises must
not be silently exchanged for the proposed repair.

## What has failed, and what remains historically valid?

| Subject | What FA1 establishes | What remains preserved or undecided |
| --- | --- | --- |
| A-window | False in C/W, including at adoption time by stipulated E-provider/2. | Discovery time differs from when the proposition was false. It is not a revoked commitment. |
| D-retry/1 | Its necessary premise is false; the chosen provider-only structure conflicts with R-once/1 in this context. | The recorded authorized adoption, options, rationale, and cited Evidence remain history. The choice is not thereby revoked, and its old rationale is not a sound current justification. |
| D-audit/1 | No dependency of its attempt-recording rationale on A-window is demonstrated. | Its adoption and independent rationale remain; FA1 supplies no new proof of audit satisfaction. |
| B-pay/1 | Its fixed structure cannot supply the claimed R-once/1 coverage under W. | Historical acceptance and exact references remain. It is not silently edited, retired, or replaced; present-use permission is unresolved. |
| S-pay/1 | Demonstrated behavior violates R-once/1 while matching the specified provider-only design. | Conformance to B-pay/1 can still hold. Implementation completion and use are separate facts, not satisfaction. |
| E-short/1 and F-short/1 | Still support the limited five-minute observation/finding. | They never proved the full interval; no verdict transfers to a later system or context. |
| E-statement/1 | Preserves the supplier's actual assertion and its provenance. | Its 24-hour content is false here. Historical retention does not certify the assertion or require a retraction action to stop relying on it. |
| E-analysis/1 | The conditional inference can remain sound as conditional reasoning. | With A-window false it no longer establishes feasibility. Do not rewrite the condition or its original use. |
| F-structure/1 | Its structural finding need not be overturned by this behavior failure. | Freshness for changed deployments remains a separate check. A later correction to the review itself would be appended. |

"Historically valid" must name the sense: an action recorded as having occurred,
an authentic observation, a conclusion warranted within limited conditions, or a
still-adequate basis for present reliance. These are different. FA1 preserves
authorization history without claiming the earlier process met every applicable
Evidence threshold. Whether the original acceptance was defective, reasonably
based on available information, or requires additional remedy is E2/D3/S2 policy
and review, not answered by hindsight alone.

If an earlier assessment had declared the **entire** 24-hour criterion satisfied
solely from E-short/1, preserve that assessment as an action but challenge its
overclaim. Because A-window was false from the outset here, do not protect an
unsound historical conclusion by saying it was true "at the time." Add the new
finding and its retrospective reach; do not backdate discovery or erase history.

## Scoped impact: boundaries and stopping rules

Recommended impact account, not a new entity or exhaustive graph algorithm:

1. Identify the exact proposition, source premise, subject revisions, provider and
   system versions, observation/discovery times, and period/context contradicted.
   Distinguish false-from-start, later environmental change, and uncertain report.
2. Trace claim-level reliance: A-window → D-retry/1 → Pay/1/B-pay/1 coverage;
   then the dependent one-charge claim → D-summary/1/B-summary/1 and P/1. A source
   citation or origin link alone is not enough. Ask whether the premise is necessary,
   one of several grounds, or merely background.
3. Include affected Requirements' feasibility/coverage and satisfaction judgments.
   R-once/1 and R-total/1 need the relevant reviews, not automatic withdrawal or
   weakened criteria. Their desired outcomes do not become false because a solution
   failed. R-audit/1's independent claim is outside the demonstrated impact.
4. Consult actual deployments, evaluations, and external records as well as links.
   Missing traceability is a coverage gap, not proof of no exposure. A new deployment
   using the same flawed structure may matter even if no link was recorded.
5. For each candidate, record affected, unaffected with reasons, or unresolved
   with missing checks/owner. A defensible stop at the five-minute context needs
   its real replay bound and provider behavior checked; do not assume total freedom
   from other provider failures. Summaries cannot claim complete clearance while
   relevant dependency or exposure coverage remains unknown.

This separates baseline/reference review, satisfaction reassessment, consistency
findings, and operational exposure. Revisiting a release/readiness assessment
does not by itself rescind the distinct authorization that may have used it;
any consequences follow the applicable mandate and policy.

## Authorized consequences and already-in-use architecture

Evidence does not wait for permission to contradict A-window. Recording that
contradiction must follow the review mandate and applicable endorsement policy;
neither an architect nor an approver can make a false proposition true. Binding
dispositions are separate:

- **Architecture choice/reference:** Arun may request `RevokeDecision`, or adopt a
  successor and request `SupersedeDecision`, within his mandate and all guards.
  B-pay/1 separately needs authorized retirement or supersession with an accepted
  successor and explicit scope disposition. Revoking D-retry/1 triggers baseline
  review; it does not replace that Decision inside fixed B-pay/1. A successor cannot
  pass acceptance by relabeling the known R-once/1 contradiction a reservation.
- **Obligations:** Priya may consider a proposed obligation change under her mandate,
  not declare current duplicate charging satisfactory. No Requirement is changed
  in FA1. External contractual/regulatory obligations would require their own
  authority; the internal example supplies no waiver of them.
- **Use, exposure, and recovery:** the appropriate operational/release/risk authority
  must determine permitted containment, further use, incident handling, and recovery
  under existing policy. Architecture approval alone grants none of these. A
  bounded action such as pausing aged retries may be appropriate if explicitly
  authorized; refunds, reconciliation, and customer consequences need their own
  scope and mandate. FA1 grants none of these permissions.
- **Policy:** who can establish review deadlines, blocking thresholds, emergency
  powers, or limited continued-use conditions remains W2/D3/S2/W1. Any automatic
  pause or expiry needs an already authorized policy with a defined trigger,
  scope, and consequence. No such policy is supplied here; do not invent either
  a universal freeze or unrestricted continued use.

A claimed consequence must pass authority **and** substantive guards. An agent's
request to retire B-pay/1 based only on the failing test is unauthorized; Arun's
request to supersede it with draft BC-pay/2 would fail the accepted-successor
guard even with architecture authority. Neither request emits its success event.

When a repair is eventually authorized, distinguish accepting the new reference,
changing the implementation, verifying new conformance and satisfaction, and
authorizing operational rollout. A new baseline does not retrofit running systems
or undo existing charges. Retirement does not erase the reference used to explain
an old deployment. Urgent containment need not await redesign if an existing
operational mandate permits it, but urgency itself does not create that mandate.

## Counterexamples that limit the result

| Variation | Consequence for the model |
| --- | --- |
| Provider reduced the window only yesterday | Prior 24-hour claims may remain warranted for the earlier provider version/period. Bound impact by time and deployment; do not import FA1's false-from-start conclusion. |
| Ten-minute report concerns a different account/API | It challenges comparability, not yet A-window. Keep `needs_review` until scope is established; do not assert the negative as fact. |
| A-window affected only cost estimates; a separate durable barrier prevents duplicates | The premise is false and cost rationale needs review, but R-once/1 coverage may survive. Failed premise does not necessarily mean failed choice or structure. |
| An optional alternative uses the provider, but B-pay/1 selected a different barrier | An explored association is not an operative dependency. Record why propagation stops. |
| Provider really supplies 24 hours, but implementation changes the retry key | The observed duplicate may establish nonconformance/implementation error. It does not disprove that provider guarantee or B-pay/1's intended approach. |
| R-once/1 explicitly governs only while a stated provider condition holds | Investigate that exact obligation and its authorized governing-condition policy. FA1's unqualified Requirement must not be silently rewritten into this branch. |
| Same structural choice is justified by new, independent grounds | New analysis may justify retention for a specified scope; preserve old premises and make the new basis explicit. How reaffirmation relates to Decision identity remains open. |
| No implementation exists yet | Premise/consistency and feasibility reviews still apply; there is no observed system failure or live exposure to assert. Acceptance does not imply construction. |

## Findings, challenged shortcuts, and follow-up

FA1 supports the existing separate lifecycle, consistency, satisfaction, and
conformance dimensions. It sharpens the model in three places: an assumption is
not automatically a new entity or commitment; preserved history is not guaranteed
historical truth; and demonstrated inconsistency need not await authorized
revocation to be reported. It challenges interpreting "no automatic invalidation"
as either continued trust in a disproved claim or permission for continued use.

Working recommendations above do not settle assumption identity/reaffirmation
(B2/S3), Evidence sufficiency and endorsement (E2/W2), retrospective approval
defects and conflicting findings (S1/D3), or policy for in-use consequences
(A3/A4/S2/W1/W2). See [FA1 open questions](../open-questions.md#fa1-findings-failed-architecture-assumption).

Recommended next scenario: shared/retracted Evidence used by multiple Decisions.
Unlike FA1's comparable counterevidence, loss of a source may remove support
without proving a premise false. Test per-claim reuse, independent justification,
and producer/reviewer authority. CR1-RS stakeholder determinations stay separate.
