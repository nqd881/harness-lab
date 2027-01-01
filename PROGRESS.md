# Progress

## Current stage

Harness domain discovery. See the [Agent Harness roadmap](docs/project/roadmap.md)
for milestones and the conditions for moving beyond discovery.

## Current objective

Test whether the [Batch 1.2 domain map](docs/domain/HARNESS_DOMAIN_MAP.md)
lets a fresh worker explain which action is permitted, on what basis, how to
demonstrate its outcome and what would change that answer. Start with
[one ordinary capability](#next) in domain documentation only.

The broader [project objective](PROJECT_STATE.yaml) remains to model:

- Idea
- Requirement
- Decision
- Architecture Baseline

For each concept, understand:

- meaning;
- information content;
- lifecycle;
- invariants;
- relationships;
- authority;
- transition requirements.

## Working hypotheses

The first concept investigation proposes:

- Idea represents an opportunity worth investigating, not delivery scope.
- Requirement represents a scoped expected outcome or constraint; acceptance
  authorizes an obligation at a particular revision.
- Decision represents a scoped, authorized resolution with rationale. A common
  concept with kinds is preferred provisionally over separate decision entities.
- Architecture Baseline represents an accepted reference configuration, not the
  live architecture. A candidate and a baseline may not share the same identity.
- Evidence merits first-class consideration where provenance, reuse, challenges,
  and corrections need continuity; its exact identity boundary remains open.

These are hypotheses and may change.

## Important discoveries so far

- Discussion may be an activity rather than a core entity.
- Draft is probably a lifecycle state rather than an entity.
- Lifecycle, consistency, Requirement satisfaction, and architectural conformance
  answer different questions and should not be represented by a single status.
- Requirement implementation progress is not an intrinsic obligation lifecycle.
  Contextual satisfaction assessments refer to exact Requirement/system revisions.
- Upstream changes trigger scoped impact review, not automatic invalidation or
  cascading withdrawal of all downstream commitments.
- Accepted/adopted content and premises are preserved. A new draft does not inherit
  approval or replace the governing revision without an authorized transition.
- Architecture coverage is not satisfaction proof, and Evidence is not authority.
- Human authority must cover the transition's scope; edit permission or authorship
  does not imply approval power. Exact delegation and joint approval remain open.

## Session record: 2026-10-02

Completed the initial investigation of Idea, Requirement, Decision, and
Architecture Baseline. Each entity document now covers definition, purpose,
information, proposed lifecycle, transition invariants, command/event vocabulary,
relationships, human authority, and uncertainties.

The original entity documents were placeholders. The new model is exploratory,
not ratified domain policy. In particular, the five requested challenges now have
explicit working recommendations and unresolved counter-cases: Requirement
implementation status, baseline abstraction, Decision kinds, separate state
dimensions, and first-class Evidence.

Updated the glossary and relationships to align with those recommendations.
Added `docs/domain/state-and-authority.md` for shared revision/approval rules and
`docs/domain/evidence.md` for the supporting Evidence investigation. Expanded
`docs/domain/open-questions.md` with stable question IDs and scenario-based next
steps. No aggregate boundaries, schemas, APIs, or application source were defined.

Verification: a separate read-only review found no actionable internal
contradictions or missing investigation areas; `git diff --check` passed. Changes
are limited to domain documentation and this progress record. `PROJECT_STATE.yaml`
remains unchanged in `domain_discovery`, with implementation prohibited.

## Next

**Recommended: Batch 2, domain discovery only.** After the previous task PR
merges into `main` and [new-task preflight](AGENTS.md#before-starting-a-new-work-unit)
succeeds:

1. Document one ordinary capability from priority, readiness and scoped
   permission through interrupted work, a changed starting revision and
   integrated verification. Test whether a returning worker can identify what
   remains permitted, what to recheck and which result covers the combination.
2. Reuse [CR1](docs/domain/scenarios/changed-requirement-after-implementation.md),
   [CR1-RS](docs/domain/scenarios/refused-requirement-supersession.md) and
   [FA1](docs/domain/scenarios/failed-architecture-assumption.md). Vary one
   shared source: test loss of support across Decisions without assuming
   disproof. Check independent grounds, producer/reviewer mandates and
   downstream reliance while preserving earlier findings and authorizations.

This ordering tests gaps in ordinary work and recovery before another detailed
exception. Keep partial replacement available if retained scope would change
the model (R4/A3). The [map](docs/domain/HARNESS_DOMAIN_MAP.md#coverage-checks)
identifies the checks and their limits.

The [CR1-RS policy questions](docs/domain/open-questions.md#cr1-rs-findings-refused-supersession)
remain for appropriately mandated stakeholders: acceptance versus activation,
coexistence, who can set those rules, and use of the old baseline while its
successor is in draft. Keep recommendations separate from authorized answers.
Examples and this project's AI delegation cannot settle those choices.
Assessment identity and evidence/endorsement thresholds also remain open.
Implementation remains prohibited.

## Session record: 2026-10-08

Documented CR1, a hypothetical changed Requirement after implementation, in
`docs/domain/scenarios/changed-requirement-after-implementation.md`. The walkthrough
specifies example scope, actors and mandates, commands, refusal conditions, events,
and impact findings. Its counter-cases cover implemented-but-failing behavior,
different releases and regression, non-comparable Evidence, wrong authority, and
rejection of the proposed change. No stakeholder Decisions were made.

The scenario supports separate lifecycle, consistency, satisfaction, and conformance
dimensions, revision-specific history, scoped review, and scoped authority. It
contradicts shortcuts rather than existing working recommendations: completion is
not satisfaction, old verdicts do not transfer, and build failure alone does not
prove architectural inconsistency. Existing observations can support a new finding
after applicability review without rewriting earlier Evidence or assessments.

Clarified these findings in Requirement invariants and relationships. Updated
state/authority guidance to distinguish accepted successor content from completed
scope transfer, and retained acceptance from continued-use permission. Recorded
focused follow-ups under existing question IDs in `open-questions.md`; all remain
unresolved. The scenario does not settle assessment or candidate entity identity,
atomic replacement semantics, general Decision kinds, or approval thresholds.

Changes are domain documentation only. `PROJECT_STATE.yaml` is unchanged in
`domain_discovery`, with implementation prohibited.

Verification: a separate read-only review found no actionable contradictions,
scope expansion, or accidental policy resolutions. `git diff --check` passed.
No application build or tests apply to this documentation-only investigation.

## Session record: 2026-10-23

Investigated only CR1's accepted-successor/refused-supersession case in
`docs/domain/scenarios/refused-requirement-supersession.md` (CR1-RS). Arun's request
has an accepted successor and complete scope mapping, but lacks obligation-
disposition authority. Refusal leaves R1 governing and both revisions accepted;
it neither rejects R2 nor undoes its acceptance. A separate guard check distinguishes
an invalid scope/revision account from this unauthorized request.

Compared two unselected policy possibilities: R2 is an authorized future obligation
that remains non-governing until authorized activation, or acceptance makes R2
immediately govern alongside R1 until R1 is ended. The compatible 500/300 ms
criteria do not establish universal precedence. Per-revision lifecycles can
describe the two acceptances but cannot determine the governing set without the
missing policy. Clarified authorization, scope/condition match, and present force
as separate questions without deciding independent lifecycles or adding entities.
Also exposed whether undefined governing effect should have blocked acceptance;
missing policy information alone does not establish a defect in the earlier action.

Documented downstream D1/B1 review, preserved Evidence/verdicts, an explicit agent
briefing that exposes unresolved force, and the different mandates needed for
policy, obligation disposition, and architecture actions. Updated the Requirement,
glossary, relationships, state/authority guidance, CR1 cross-reference, and existing
open-question IDs. No stakeholder Decisions were made; activation, coexistence,
continued-use permissions, and policy-setting authority remain unresolved.

Changes are domain/scenario/progress documentation only. `PROJECT_STATE.yaml`
remains unchanged in `domain_discovery`, with implementation prohibited.

Verification: reviewed consistency with the related Requirement, Decision,
baseline, relationship, and authority guidance, plus cross-references and change
scope. `git diff --check` and a separate whitespace check of the new scenario
passed. No application build or tests apply to this documentation-only work.

## Workflow setup: 2026-11-03

Configured agent-directed automatic Git task completion in `AGENTS.md`, with
`.opencode/commands/finish-task.md` as an explicit entry point to the same
workflow. Successful work units are verified, reviewed for scope and secrets,
committed with explicit path staging, and pushed only to dedicated `task/*`
branches. Conflicts, unrelated changes, authentication/permission failures, and
unclear task ownership stop the workflow. Required approvals remain in force.

Setup branch: `task/configure-git-completion`, starting at
`b728d5fe0c67c3629283bed5c770e7a5f99e12f5` on clean `main`, matching remote
`main`. Scope: agent instructions, the completion command, and this workflow
record. Expected origin: `https://github.com/nqd881/harness-lab.git`.

OpenCode 1.19.4 successfully loaded the command through `opencode debug config`;
checked command discovery, the `build` agent, workflow reference, and argument
placeholder. GitHub authentication and remote read access were verified before
changes. Final diff/scope review and commit/push confirmation are reported in
the setup task's completion report. No new permission overrides, plugins, or
edit/idle hooks were added. Restart OpenCode to load the new command.

This is a persistent agent instruction, not a guaranteed task-completion event
hook. Future execution still depends on agent adherence and required permissions;
loading the command does not establish reliability across future sessions.
The setup task itself exercises the automatic completion workflow.

No domain policies or application source changed. `PROJECT_STATE.yaml` remains
unchanged in `domain_discovery`, with `implementation.allowed: false`.

## Workflow update: 2026-11-03

Scope: extend the Git instructions in `AGENTS.md` and the existing
`.opencode/commands/finish-task.md` entry point with automatic draft PR creation
and safe local `main` synchronization. Start branch:
`task/automate-pr-and-main-sync`, based on synchronized `main` at
`86d3a4850382b60556c6d35b3e5621c25c5cd885`. Before branching, confirmed a clean
worktree, the expected origin, authenticated GitHub access, and previous task
PR #1 merged into `main`; fetch and `--ff-only` synchronization succeeded.

New work requires a clean tree and a confirmed merged previous-task PR. Open,
closed-unmerged, missing/ambiguous PRs and failed lookups stop it. Local `main`
must fast-forward to and equal `origin/main` before a fresh task branch is made.
Completion checks for an existing PR, reuses an open PR targeting `main`, or
creates a draft with summary, changed paths, checks, and unresolved questions.
Failures preserve local commits/pushed branches; no automatic readiness, approval,
merge, permission bypass, or duplicate PR creation is authorized.

Validation: OpenCode 1.19.4 loaded the revised command through
`opencode debug config`; checked the `build` agent, argument placeholder, workflow
reference, draft-PR instructions, and PR-URL reporting. Reviewed dirty/unmerged/
ambiguous/failing-lookup stop paths, ahead/diverged `main`, existing-PR reuse, and
creation-timeout re-query handling. Confirmed `main` equals `origin/main`, checked
`gh pr create --help` flags, and passed `git diff --check`. These failure paths
were reviewed without injecting failures into the real repository. The actual
task exercises commit, push/hash confirmation, and PR creation; final results
belong in its PR and completion report, with no separate test PRs.

Restart OpenCode to load the revised command. Execution remains agent-directed
and subject to agent adherence, GitHub availability, and required permissions.
No domain policy or application source changes are in scope; `PROJECT_STATE.yaml`
is unchanged, retaining `domain_discovery` and `implementation.allowed: false`.

## Project operating model: 2026-12-08

Assessed the existing instructions, domain authority guidance, and product vision.
No dedicated AI delegation policy existed. Existing guidance encouraged challenging
assumptions but did not delegate routine technical decisions or define project
approval boundaries. The product vision already proposed v0 and validation on a
real application; it did not record stable-version development of a successor.

Task branch: `task/ai-first-delegation`, starting from synchronized `main` at
`0a1c11975733e59c1481094c9efc50ad98d0c5d4`. Scope: `AGENTS.md`,
`docs/project/ai-delegation.md`, `docs/visions/product-shape.md`, and this progress
record. Preflight confirmed a clean tree, expected origin, working GitHub
authentication, and previous task PR #2 merged into `main`. Fetch and fast-forward
synchronization succeeded; local `main` equaled `origin/main` before branching.

Established the owner-requested operating policy in `docs/project/ai-delegation.md`
and linked it concisely from `AGENTS.md`. AI may select approaches, order routine
tasks within owner priorities, challenge assumptions, and record justified working
decisions. It should recommend and execute within delegation, escalating material
goal changes, significant costs, security-sensitive or irreversible external
actions, and constraint exceptions. Existing Git standing authorization and every
safety/approval check remain in force.

Extended the existing product vision with the owner-directed sequence: build v0
after authorized phase transition, validate on small real products, then use a
stable version to develop and verify its successor. This is strategic direction,
not a selected validation product, settled v0 scope, or permission to implement.

Project working choices are distinct from modeled domain adoption/acceptance.
No external stakeholder policy was ratified. W2/D3, CR1-RS governing force,
coexistence, policy-setting authority, continued-use permissions, assessment
identity, and evidence thresholds remain open. Prioritized the failed architecture
assumption walkthrough as an AI working decision under this policy for the reason
recorded above; revisit that ordering when stakeholder answers or owner priorities
change. `PROJECT_STATE.yaml` is unchanged in `domain_discovery` with
`implementation.allowed: false`.

Verification: reviewed all changed/new documentation for scope, credentials,
consistency with the domain authority model, and local link targets/headings;
no issues found. `git diff --check` passed. Confirmed no diff from the task's
starting commit in project state, domain documents, or the existing completion
command; the Git workflow section in `AGENTS.md` is unchanged. No application
build or tests apply to this documentation-only work. Staged review, commit,
remote hash confirmation, and draft-PR results belong in the PR/completion report.

## Session record: 2026-12-08 — failed architecture assumption

Investigated FA1 in `docs/domain/scenarios/failed-architecture-assumption.md`.
The hypothetical payment provider deduplicates for ten minutes, not the assumed
24 hours. A conforming, already-in-use implementation can therefore violate its
unchanged no-second-charge Requirement. The walkthrough traces the false premise,
Decision rationale, baseline coverage, dependent reporting/readiness claims, and
actual use separately. It supplies commands, guards, refusal cases, actors and
mandate limits, scoped stopping reasons, and counterexamples; no real product was
evaluated and no stakeholder Decision or operational authorization was made.

Task branch: `task/failed-architecture-assumption`, starting at synchronized
`main` commit `c2d61f8f3c76a56c4367e1ffdffd42d00254a904`. Preflight confirmed a
clean tree, expected origin, authenticated GitHub access, and previous task PR #3
merged into `main`. Fetch/fast-forward succeeded and local `main` equaled
`origin/main`. Owned scope: this progress record, the new FA1 scenario, glossary,
Decision/Requirement/Architecture Baseline documents, Evidence, relationships,
state/authority guidance, and open questions.

AI working decision under `docs/project/ai-delegation.md`: model an assumption as
an exact contextual premise within existing records for this investigation, rather
than introduce another entity/lifecycle. This is the simplest approach supported
by FA1; independent continuity has not been demonstrated. Revisit B2/S3 if reuse,
correction, or authorization history cannot be represented faithfully this way.
This working choice is not a modeled adoption or stakeholder policy determination.

Findings sharpen the existing model: preserved authorization/provenance does not
certify historical truth or current fitness for reliance; a demonstrated scoped
contradiction need not await revocation to be reported; a failed solution does not
change its obligation. New Evidence can defeat a claim without retracting its old
source. A five-minute finding and structural conformance may remain sound while
24-hour coverage fails. Impact follows necessary premises and contexts, including
external assessments and in-use systems, not every graph connection. Missing links
are an unresolved coverage gap, not proof of no impact.

Updated related invariants and relationships for those distinctions. Explicit
uncertainties remain in existing question IDs: assumption/reaffirmation identity,
Evidence sufficiency and endorsement, retrospective approval defects, impact
coverage/ownership, in-use containment and continued-use permissions, emergency
policy, and external mandates. CR1-RS governing force, coexistence, activation,
policy-setting authority, and old-baseline use remain unresolved. Recommended next
task is the shared/retracted Evidence scenario for the reason recorded above.

Changes are domain/scenario/progress documentation only. `PROJECT_STATE.yaml`
remains unchanged in `domain_discovery` with `implementation.allowed: false`.

Verification: reviewed FA1 against the related entity, Evidence, relationship,
state/authority, CR1, and CR1-RS documents; checked local link targets/headings,
claim/context boundaries, hypothetical-fact labels, and unresolved policy IDs.
No contradictions or unintended policy resolutions found. Reviewed task-owned
content for credentials and unintended/generated files; no issues found.
`git diff --check` passed. No application build or tests apply. Final staged
checks, commit, confirmed remote push, and draft-PR evidence belong in the PR
and completion report.

## Session record: 2027-01-02 — Batch 1.2 domain coverage

Added the [domain map](docs/domain/HARNESS_DOMAIN_MAP.md), refined existing
[questions](docs/domain/open-questions.md) on conflicting external records,
interrupted attempts and permission after change, and updated this progress
record. Branch `task/domain-coverage-review`
started at `d99f819cfa197e6ba8f0f83b022c06807fc76a4f` after a clean preflight,
confirmation of PR #4 merged into `main` and synchronization with `origin/main`.

AI working decision under [project delegation](docs/project/ai-delegation.md):
follow the owner's priority for breadth before more walkthroughs. The earlier
recommendation to investigate shared Evidence next becomes a focused Batch 2
variation. The [CR1 recovery experiment](notes/observations.md) demonstrated
recovery for that case and flagged vocabulary growth. Use existing records
and scoped histories first; revisit identity if a distinct correction, mandate
or history would otherwise be lost.

All eight checks have a place. Two rows draw on existing scenario findings.
The five work and change cases and the shared-source variation remain
hypotheses. The map separates expected outcomes, actual work and use, evidence
and authority. It identifies what to preserve across interruptions, what can
be referenced externally and where observation or prevention may fail.
Ownership, evidence thresholds, delegated and policy-setting mandates,
activation, coexistence and continued use remain open. No stakeholder policy
was decided and no Batch 2 walkthrough was performed.

Verification: entry-point self-review, scope, scenario consistency, question
references, local links and whitespace. No new fresh-session test or product
evaluation. `PROJECT_STATE.yaml` remains unchanged in `domain_discovery` with
`implementation.allowed: false`.

## Session record: Agent Harness roadmap

Branch `task/project-roadmap` started at synchronized `main` commit
`9dc0e45a192445144d38917531b3de3b5053a9b4` after a clean preflight and
confirmation that PR #5 merged into `main`. Added `docs/project/roadmap.md`
and linked it from `README.md`, `AGENTS.md` and this progress record.

The roadmap separates recorded findings and long-term direction from proposed
review criteria. The 2A/2B labels preserve the [investigation order](#next).
Neither walkthrough has started. `PROJECT_STATE.yaml` remains unchanged in
`domain_discovery` with `implementation.allowed: false`.

Self-review: checked the entry points, relative links and headings, coverage
counts and consistency with the product vision and current permissions.
Confirmed the Git workflow is unchanged. `git diff --check` and a separate
whitespace check of the new file passed. The map still awaits a fresh-session
test.

## Implementation

Not started and intentionally prohibited.
