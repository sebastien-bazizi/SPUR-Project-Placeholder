# BACKLOG: New Jersey License-Plate Camera Research Guide (working title)

> **Purpose of this document:** the living, ordered list of work. One item is small enough
> to finish in a sitting and traces to the specification or is explicitly infrastructure.
> **Inputs:** [SPECIFICATION.md](./SPECIFICATION.md) v0.2.1 and [PLAN.md](./PLAN.md).
> **Current guardrail:** only M0 and M1 work appears in `Now`. T-014 `GO` authorizes the
> approved M2 pilot and build work; T-028 is the owner's end-of-build calendar/capacity
> review, not a prerequisite to starting M3/M4.
> **Handoff state (2026-12-14):** T-016 is complete for the current owner's private
> workspace, and T-001's project/M0 approvals are recorded privately. The initial walking
> skeleton is on `main` and its live page returned HTTP 200. T-002's first source batch is
> complete. T-085/T-086 compared the available 2023/2024 official audit-list text against
> the interim candidate register; possible aliases and unmatched rows remain unresolved.
> T-015's bounded private protocol is approved by the owner; T-004–T-009 have bounded
> private review notes. T-010's readout records historical M0 actual hours as not reliably
> measured; the owner directed this must not block build-stage completion. Calendar feasibility remains
> pending until the owner reviews it at the end of the build. No delivery date or
> weekly-hours commitment is inferred. Public deployment and any expense still require
> their respective approvals.

| Field | Value |
| --- | --- |
| Last groomed | 2026-12-14 |
| Current milestone | M0 — local preview and bounded evidence baseline |

## How to read this file

- **ID** — stable identifier; never reuse an ID.
- **Ref** — specification user story/functional requirement, or `Infrastructure` for
  setup/deployment work without a direct behavior requirement.
- **Size** — `S` (<1 hour) or `M` (a few hours). Split larger work before moving it to
  `Now`.
- **Status** — `todo` / `doing` / `blocked` / `review` / `done`.
- A task's status describes the task itself. A `todo` task whose prerequisite is
  incomplete is not ready to start; use the dependency list below.
- **M0/M1** — task belongs to one of the first two plan milestones; no later milestone
  task may be moved into `Now` before the M0/M1 gate is complete.
- The owner's actual calendar feasibility/capacity is recorded in T-028 after the build;
  it is not a start gate for approved work.
- Each M0 research topic-group task is capped at one two-hour sitting. Complete only the
  approved M0 search scope within that time; anything not searched stays “Not checked yet.”
- Each later one-agency/topic-group research task is capped at two hours. If that is not
  enough to finish its approved scope, stop, record actual time, leave unfinished topics
  “Not checked yet,” and split the remaining scope into new sitting-sized tasks before
  continuing.
- Items in `Now` have Given/When/Then acceptance criteria. Research tasks name a concrete
  register, source log, profile, or decision record as their output; “do research” alone
  is not an acceptable task.
- New ideas arriving during a milestone go to `Later`; do not quietly add them to `Now`.
- Before pausing or handing work to another person, update the task status and this
  handoff record with the last completed action, exact output location, next action,
  blocker/decision needed, and actual time spent. Research records must include source
  URLs or identifiers, access/retrieval date, and what was and was not checked.
- Every factual research/report claim must be atomic, link directly to the source that
  supports or reports it, and include a pinpoint page/section/paragraph/table/time locator
  or a recorded reason a pinpoint could not be established. A source URL alone is not
  sufficient attribution.
- Keep working notes and source logs outside the public `docs/` tree and out of tracked
  files unless their publication is explicitly approved. T-016 established the current
  owner's accessible, non-public location before research starts; verify access before
  sharing with any backup maintainer.

## Handoff record

Update this record whenever work starts, pauses, changes owner, or reaches a decision gate.
The exact private workspace link/path is recorded only in the private handoff register;
never place it in this public backlog.

| Handoff field | Current value |
| --- | --- |
| Last update | 2026-12-14 |
| Last completed action | Prepared the private T-075 reader-question and public-resource proposal on the timeline/logged date 2026-12-14; owner/reviewer choices remain pending |
| Active task / owner | T-076 / maintainer; prepare a proposed minimum v1 report/explainer inventory for owner/reviewer decision |
| Next action | Prepare T-076's proposed inventory. T-075 has a private decision aid but awaits owner/reviewer selection of questions, essential elements, and resource boundary; T-011 and T-012 also await their recorded decisions. |
| Research workspace | Established privately; T-016 is complete for the current owner account. No backup maintainer access has been verified. |
| Last completed deliverable | Private T-075 proposal lists candidate reader questions, essential answer elements, bounded resource categories, access/authority criteria, and exclusions. It is explicitly unapproved and does not establish public demand. T-012's data-dictionary proposal and T-011's inclusion-rule recommendation also remain pending decisions. |
| Decisions / blockers | T-011's state/interstate boundary needs owner/reviewer approval before the rule is versioned and T-080 begins. T-012 awaits owner/reviewer review before its values and evidence/source classification rules are accepted. T-075 awaits owner/reviewer selection of questions, answer elements, and resource boundary before T-079 can proceed. Owner review remains required before reopening or linking any withheld source result recorded privately. Public v1 publication remains blocked pending repository Pages settings/deploy-permission verification and an owner-approved host notice. No expense without prior approval; calendar/capacity review is deferred to T-028. |
| Next review point | Owner/reviewer consideration of the T-011 boundary, T-012 data-dictionary proposal, and T-075 question/resource proposal; meanwhile proceed with independent T-076 work. |

For each active task, record: task ID; current owner and status; last action completed;
exact output link/path; next action; decision or person needed; and actual time spent.
Do not mark a research task done until its source/search log and unfinished topics are
available to the next maintainer.

## 🔥 Now — M0 and M1 only

**Next action:** prepare T-076's report/explainer inventory proposal while owner/reviewer
decisions for T-011, T-012, and T-075 are pending. T-001, T-002,
T-004, T-005, T-006, T-007, T-008, T-009, T-010, T-016, T-081, T-085, T-086, and
T-015 are complete. T-011 has a private recommendation but is not approved; T-012's
proposal and T-075's decision aid are prepared but not approved. T-076 through T-078
can proceed independently; T-079 depends on T-075 approval.
Keep each T-004–T-009 topic
group within its two-hour limit and the approved public-source-only/privacy rules.
T-016 is complete for the current owner and T-001/T-015 approvals are recorded privately;
do not submit a records request or incur a fee. T-003's public-source assessment is
complete, but unresolved Pages
settings and the owner-approved host notice keep further public publication blocked. No
weekly-hours or calendar confirmation is required to start approved work.

**Dependency order:**

```text
T-003 host, cost, access, and visitor-data assessment (completed from public sources; settings/notice gates remain)
T-016 private workspace and private owner-decision register
  └─ T-001 record project/M0 approvals and deferred capacity review
       └─ T-002 candidate agency register and provisional official source
            └─ T-081 locate earlier official audit lists and check extracted passages
                 └─ T-085 compare the 2024 official audit list and check 2023 access
                      └─ T-086 compare the 2023 official audit list
                           └─ T-015 M0 agency selection and bounded search protocol
                 ├─ Case A: T-004, T-005, T-006 ─┐
                 └─ Case B: T-007, T-008, T-009 ─┴─> T-010 M0 readout (also needs T-003)
                                                        ├─ T-011 inclusion rule ──> T-080 search matrix ─────┐
                                                        ├─ T-012 data dictionary ───────────────────────────┤
                                                        ├─ T-075 reader questions/resources ─> T-079 ──────┤
                                                        ├─ T-076 report inventory ─────────────────────────┤
                                                        ├─ T-077 privacy procedure ────────────────────────┤
                                                        └─ T-078 measurable quality targets ──────────────┤
                                                             {T-011, T-012, T-080, M0 samples} ─> T-013 ──┤
                                                             All M1 decisions and outputs ────────────────┴─> T-014
```

T-011, T-012, T-075, T-076, T-077, and T-078 can proceed after T-010. T-080 defines the
finite source/search matrix after T-011; T-013 depends on T-011, T-012, T-080, and the
completed M0 sample evidence. T-079 follows T-075. T-014 is the final M1 gate and depends
on T-011, T-012, T-013, T-075 through T-079, and T-080. A T-014 `GO` authorizes M2 and
approved build work. T-028 records the owner's final calendar/capacity assessment after
the build; it does not gate M3/M4.

| ID | Task | Ref | Size | Status | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| T-002 | Reconcile the first candidate-universe source batch. | FR-02, FR-03, FR-20 | M | done | **Accountable role:** researcher, owner/reviewer consulted. **Timebox:** one sitting of up to 2 hours for the first batch. **Given** T-001 authorizes M0 research and T-016 is complete, **when** the first available NJSP ownership/audit source batch is checked, **then** save an interim register in the private workspace with source title/URL/version or publication date/retrieval date, extracted names/aliases, source membership, apparent duplicates/unmatched names, observed discrepancies, and access limits; identify the next official source to check if not yet located. If any source/list remains unchecked at the timebox, create a separate continuation task with a fresh ID, a bounded source batch, and its own timebox; leave remaining sources “not checked.” Never call this initial register a complete candidate universe or imply that meeting reports establish statewide demand. |
| T-081 | Locate the 2023/2024 NJSP ALPR audit lists and check available extracted passages against the interim register. | FR-02, FR-03, FR-20 | M | done | **Accountable role:** researcher, owner/reviewer consulted. **Timebox:** one sitting of up to 2 hours. **Given** T-002's interim register and source log, **when** the official 2023 and 2024 audit reports linked from the NJSP ALPR Program page are checked, **then** record report title/URL/issue date or version, retrieval date, stated totals, selected source-membership/name-variant results, discrepancies, and access limits in the private source log. The extracted text was partial, so the complete lists and remaining candidate membership are explicitly unchecked and unresolved; T-085 continues that work. Do not infer absence, statewide demand, or agency practice from audit completion records. Actual effort was not reliably measured. No records requests or fees were incurred. |
| T-085 | Compare the 2024 official ALPR audit list against the candidate register and check the 2023 source access. | FR-02, FR-03, FR-20 | M | done | **Accountable role:** researcher, owner/reviewer consulted. **Timebox:** one sitting of up to 2 hours. **Given** T-081's extracted passages and the T-002 interim register, **when** the official 2023 and 2024 audit reports are checked through ordinary official-source access, **then** compare the available 2024 list against the private register and record report URLs, issue dates, retrieval date, and list locators; record the initial 2023 extraction limitation and continue it under T-086. The 2024 comparison found 205 exact string matches, 132 possible descriptor aliases, and 13 unresolved rows; no result establishes identity or absence. Do not bypass access restrictions, submit records requests, incur fees, or claim a complete universe. Actual effort was not reliably measured. |
| T-086 | Compare the 2023 NJSP ALPR audit agency list against the interim candidate register. | FR-02, FR-03, FR-20 | M | done | **Accountable role:** researcher, owner/reviewer consulted. **Timebox:** one sitting of up to 2 hours. **Given** T-085's incomplete initial extraction, **when** the official 2023 report's list following its 517-agency statement is checked through ordinary official extraction, **then** compare all 350 interim candidate rows and record the report URL, issue/publication date, retrieval date, list section locator, reported count, and access notes in the private register. The extracted list has 223 exact string matches, 108 possible descriptor aliases, and 19 unresolved rows; aliases and unmatched entries remain provisional and do not establish identity or absence. Preserve county-specific duplicates, do not bypass restrictions, submit records requests, incur fees, or claim a complete universe. Actual effort was not reliably measured. |
| T-004 | Assess ownership, documented use, data access, and audit-list completion for case A selected in T-015. | FR-04, FR-05, FR-13, FR-20 | M | done | **Given** T-015's bounded search protocol and case A, **when** this topic group is checked and actual time is recorded, **then** each topic has its own status, atomic claims point to their source records with date and attribution, completed SearchRuns exist before using “Not located,” and ownership is not used to infer use/access/audit status. Stop at the two-hour cap and leave unfinished topics “Not checked yet.” |
| T-005 | Assess policy/authority, purpose, procurement/approval, and vendor/contract/funding for case A selected in T-015. | FR-05, FR-06, FR-13, FR-20 | M | done | **Given** T-015's bounded search protocol and case A, **when** this topic group is checked and actual time is recorded, **then** each topic has its own status and source attribution; each atomic claim links directly to dated source records; SearchRuns preserve checked scope/results; sources are not conflated; and unfinished topics remain “Not checked yet.” Stop at the two-hour cap. |
| T-006 | Assess aggregate equipment count, retention/data handling, sharing, oversight/audit, and official reported complaints/findings for case A selected in T-015. | FR-05, FR-06, FR-13, FR-17, FR-20 | M | done | **Given** T-015's bounded search protocol and case A, **when** this topic group is checked and actual time is recorded, **then** each topic has its own status, atomic claims have direct source links, SearchRuns preserve completed/incomplete scope, excluded operational data and precise camera locations are absent, and unfinished topics remain “Not checked yet.” Stop at the two-hour cap. |
| T-007 | Assess ownership, documented use, data access, and audit-list completion for case B selected in T-015. | FR-04, FR-05, FR-13, FR-20 | M | done | **Given** T-015's bounded search protocol and case B, **when** this topic group is checked and actual time is recorded, **then** each topic has its own status and atomic claims with direct dated source records, “Not located” is used only after the defined SearchRuns are complete, and audit completion is not used to infer the other categories. If the planned contrast is unavailable, use and document T-015's approved alternative. Stop at the two-hour cap. |
| T-008 | Assess policy/authority, purpose, procurement/approval, and vendor/contract/funding for case B selected in T-015. | FR-05, FR-06, FR-13, FR-20 | M | done | **Given** T-015's bounded search protocol and case B, **when** this topic group is checked and actual time is recorded, **then** each topic has its own status and source attribution; each atomic claim links directly to dated source records; SearchRuns preserve checked scope/results; sources are not conflated; and unfinished topics remain “Not checked yet.” Stop at the two-hour cap. Actual effort was not reliably measured. |
| T-009 | Assess aggregate equipment count, retention/data handling, sharing, oversight/audit, and official reported complaints/findings for case B selected in T-015. | FR-05, FR-06, FR-13, FR-17, FR-20 | M | done | **Given** T-015's bounded search protocol and case B, **when** this topic group is checked and actual time is recorded, **then** each topic has a status, atomic claims have direct source links, SearchRuns preserve completed/incomplete scope, excluded operational data and precise camera locations are absent, and unfinished topics remain “Not checked yet.” Stop at the two-hour cap. Actual effort was not reliably measured. |
| T-010 | Produce the M0 evidence, access, and cost readout with a provisional person-hour forecast. | US-08, US-09 | M | done | **Given** T-002 through T-009, T-015, and the M0 host assessment from T-003 are complete, **when** the readout is prepared, **then** it links to the private candidate register and source/search notes; states source/access gaps, fee exposure, unresolved questions, and the PLAN.md buffered outlook; records credible actual M0 effort if contemporaneous records are available, or explicitly reports it as unmeasured without inventing a number; and keeps calendar feasibility `UNRESOLVED` for T-028. Unavailable historical effort is a disclosed limitation, not a blocker to build-stage completion, as directed by the owner on 2026-12-14. Do not compare the forecast with guessed or requested weekly capacity, invent an agency-count threshold, or incur an unapproved fee. |
| T-011 | Approve and version the working-universe inclusion and agency-identity rules. | FR-02, FR-03, FR-14 | M | blocked | **Given** the M0 candidate register and unresolved agency-universe questions, **when** the owner/reviewer decides the inclusion rules, **then** a dated protocol in the T-016 workspace defines eligibility, treatment of aliases/duplicates, and disposition of interstate/statewide entities; assign an `AgencyUniverseVersion` label, record its approved rule and source versions/dates, and preserve each candidate's inclusion, exclusion, duplicate, or pending-review disposition within that version. Record the approving role/date only after approval is given; unresolved choices name an owner and next decision point. Private recommendation prepared; owner/reviewer decision on the state/interstate boundary is pending. T-080 remains dependent on this approval. |
| T-012 | Confirm the M1 controlled vocabularies and evidence/source classification rules. | FR-05, FR-06, FR-14 | M | blocked | **Given** the proposed agency types, topics, source types, relationship states, and evidence statuses in the specification, **when** the owner/reviewer completes the M1 review, **then** a dated data dictionary in the T-016 workspace lists accepted values or exact changes, keeps relationship state separate from evidence quality/status, defines primary-source rules by topic, and prevents a forum or news report from being represented as an official policy/practice finding. A private proposal transcribes the specification's current values and identifies the county-value enumeration and value-storage format for review; no values or rules are treated as approved. |
| T-080 | Approve a finite, versioned source/search matrix and the criteria for a completed search. | FR-14, FR-20 | M | todo | **Given** the approved inclusion rule from T-011 and the M0 source/search logs, **when** the owner/reviewer resolves the matrix, **then** the private decision register links a dated `SearchMatrixVersion` with stable row IDs, required repositories/source categories and query/method for each topic, inclusion/exclusion criteria, access-failure handling, and any records-request trigger/cost approval. Every `SearchRun` records both its `SearchMatrixRow` and `AgencyUniverseVersion`; a “Not located” result requires a completed run linked to every required row in the applicable versions. Any unresolved row is marked unresolved and prevents a completeness claim. |
| T-013 | Create and review one complete sample agency/source/fact record against the agreed data rules. | FR-04, FR-05, FR-13, FR-14, FR-20 | M | todo | **Given** the M1 rules and completed M0 topic-group assessments, **when** the sample record is checked, **then** a dated sample in the T-016 workspace has one status for every common topic, separate relationship/evidence states, candidate dispositions tied to an `AgencyUniverseVersion`, matrix-version/row references, atomic claims linked to supporting source records and a pinpoint locator or reason unavailable, SearchRuns linked to both matrix rows and the universe version, completed required searches before “Not located,” visible conflicts, and no excluded operational or unnecessary personal information. |
| T-075 | Approve priority reader questions, essential answer elements, and the bounded public-resource set. | US-10, FR-19 | M | blocked | **Given** no reader-question set or comparison boundary has been approved, **when** the owner/reviewer defines them, **then** a dated note in the T-016 register lists each priority question, its minimum essential answer elements, why each current public resource is in scope, accessible/authoritative-source criteria, and exclusions. These criteria define what counts as a material gap; the note is a desk-review framework, not representative evidence of public demand. A private proposal is prepared on the logged date, but the owner/reviewer has not selected or approved its questions, essential elements, or bounded resource set; T-079 cannot begin until that decision is recorded. |
| T-079 | Compare approved resources against each priority question and classify the information gap. | US-10, FR-19 | M | todo | **Given** T-075's approved questions, essential answer elements, and resource set, **when** the desk review is complete, **then** a dated matrix in the T-016 register maps each essential element to accessible authoritative resources, records answered/missing elements, source/access limits and retrieval dates, and whether permitted traceable public evidence could supply missing elements without unresolved privacy concerns. Label `SUPPORTED` only if at least one approved question has a missing essential element the guide can supply from permitted evidence; label `UNSUPPORTED` if all essential elements are already answered or no distinct answerable gap exists on checked evidence; label `INCONCLUSIVE` if criteria, source access, or evidence prevent deciding. State that this is a resource comparison, not representative evidence of public demand; link the matrix and rationale from T-014. |
| T-076 | Define the minimum v1 report/explainer inventory and acceptance criteria. | US-07, FR-12, FR-16 | M | todo | **Given** OQ-08 and the draft reports/explainers requirements, **when** the owner/reviewer approves report scope, **then** a dated inventory lists each required item, its question/purpose, minimum evidence and citations, scope/limitations, acceptance criteria, and whether it is required for v1; unresolved items remain explicitly unresolved and block publication of any report whose question/scope is unapproved. |
| T-077 | Define private research-data handling, personal-information minimization, host disclosure, release checks, and incident response. | FR-17, Infrastructure | M | todo | **Given** research may encounter excluded ALPR details or personal information and a public host may process visitor data, **when** the owner/reviewer approves the procedure, **then** the private decision register records the safe workspace boundary, prohibited material, minimization/redaction and stop/escalation rules, source-link withholding criteria, pre-commit/release checks, host-disclosure approval requirement, and public-removal/history/cache remediation steps. Do not copy excluded ALPR data or private personal details into this public backlog or the procedure. |
| T-078 | Record measurable accessibility, browser/viewport, and performance acceptance criteria. | US-01, US-02, Infrastructure | M | todo | **Accountable role:** project owner/reviewer; names pending. **Proposed relative due:** M1, before interface acceptance. **Given** the specification's open NFR decisions, **when** the owner/reviewer approves test criteria, **then** the private decision register records the accessibility conformance target/version and test scope, supported browser/version and viewport matrix, and numeric performance threshold with dataset version/size, device/browser, network/cache conditions, sample count, and repeatable measurement method. These values block interface acceptance until recorded and passed; implementation may proceed before that acceptance gate. Never infer a target or passing result. |
| T-014 | Record the M1 decision on the pilot and approved build scope. | US-08, US-09, US-10 | S | todo | **Accountable role:** project owner; reviewer role consulted, names pending. **Proposed relative due:** after T-010, T-011–T-013, and T-075–T-080, before M2 and downstream build tasks proceed. **Escalation timing:** if no decision is recorded by the planned M2 start, escalate to the owner/reviewer and keep affected work blocked. **Given** the M0 evidence, resource comparison, and approved research/privacy/quality rules, **when** the owner/reviewer decides whether the gap and bounded method support continuing, **then** record a dated `GO`, `REVISE`, `STOP`, or `UNRESOLVED` in the private decision register and link its evidence. `GO` requires a `SUPPORTED` gap and authorizes M2 and approved build work; it does not claim calendar feasibility. An `INCONCLUSIVE` result remains `UNRESOLVED` until evidence is resolved or the owner chooses revise/stop. Do not require owner-confirmed weekly capacity or a delivery date. If privacy handling or costs remain unresolved, keep only the affected work blocked; if the gap is unsupported, stop or formally narrow scope. |
## ⏭️ Next — M2 pilot and approved build after a recorded M1 `GO`

Keep these out of `Now` until T-014 authorizes the pilot and approved build scope.
Calendar/capacity uncertainty does not hold M2 or M3/M4 tasks; T-028 is the owner's
end-of-build review.
T-021–T-023 are task templates, not one task that covers multiple agencies. Before starting
one, copy it into a new row with a fresh stable ID and the named agency; each selected
agency needs all three topic groups. T-050–T-052 follow the same rule for statewide work.
Do not mark a template complete as a substitute for completing its agency-specific copies.

| ID | Task | Ref | Size | Notes |
| --- | --- | --- | --- | --- |
| T-020 | Select up to three additional, varied pilot agencies from the accepted working universe (no more than five total including the two M0 cases). | FR-02, FR-03, FR-14 | S | After T-014 `GO`, record each agency, why it tests a distinct evidence condition, and any selection limitation; do not imply the pilot is representative of every agency. |
| T-021 | Assess ownership, documented use, data access, and audit-list completion for one selected M2 pilot agency. | FR-04, FR-05, FR-13, FR-20 | M | Duplicate once per selected agency; one sitting-sized topic group per agency, with atomic claims, direct source records, SearchRuns, statuses, and actual time logged. |
| T-022 | Assess policy/authority, purpose, procurement/approval, and vendor/contract/funding for one selected M2 pilot agency. | FR-05, FR-06, FR-13, FR-20 | M | Duplicate once per selected agency; one sitting-sized topic group per agency, preserving claim-level source attribution, SearchRuns, and actual time. |
| T-023 | Assess equipment count, retention/data handling, sharing, oversight/audit, and official complaints/findings for one selected M2 pilot agency. | FR-05, FR-06, FR-13, FR-17, FR-20 | M | Duplicate once per selected agency; one sitting-sized topic group per agency, exclude operational data, preserve claim-level source attribution and SearchRuns, and log actual time. |
| T-024 | Review one pilot agency record for completeness and consistency against the approved data rules. | FR-04, FR-05, FR-13, FR-14, FR-20 | M | Duplicate once per M0/M2 pilot agency; each task checks one profile only, with one status per topic, claim-to-source locator mapping, required completed SearchRuns, visible conflicts/unknowns, and no excluded information. Log and resolve findings before counting that profile as complete. |
| T-025 | Recalculate the per-agency and remaining-statewide effort estimate from M0 and M2 time logs. | US-08, US-09 | S | Record actual hours by task/topic, show the calculation and approved-universe count, update the per-agency planning range from the pilot, identify cost exposure, and state what remains unsearched. Apply only the plan's provisional buffer to uncompleted work; do not compare against an assumed weekly allocation or treat the estimate as a calendar-feasibility decision. |
| T-026 | Prepare and apply the public-data release checklist to one M2 pilot agency record. | FR-05, FR-13, FR-17, FR-18, FR-20 | S | Duplicate once per M2 agency; checklist records claim-level source/locator checks, evidence labels, required SearchRuns, excluded information, and cost approvals; do not copy private notes or operational ALPR data into the public dataset. |

## 🧊 Later — future milestones, not optional requirements

These are downstream specification requirements, not approved scope cuts. Promote the M3
research templates and begin M4 implementation after T-014 authorizes the scope, T-012
freezes the data rules, and the M2 sample is available. T-078's approved values block
interface acceptance until recorded and passed, not the start of approved implementation.
M5 waits for the relevant M3 and M4 outputs and its listed release gates. T-083 is the
public-release task; it requires all privacy/cost/host checks and one T-082 validation task
per included agency to pass. T-028 follows the build outputs and does not gate them.
Do not treat this section as authorization to publish or spend.

| ID | Task | Ref | Why not now |
| --- | --- | --- | --- |
| T-027 | Create the first batch of up to five specific statewide agency/topic tasks from the accepted working universe. | US-08, US-09 | M3; after T-014 `GO` and M2 calibration; each task names one agency, one topic group, the output record, prerequisite, and sitting-sized limit. |
| T-028 | Record the owner's end-of-build calendar/capacity feasibility review. | US-08, US-09 | **Accountable role:** project owner; reviewer role consulted, names pending. **Proposed relative due:** after M3/M4 build outputs and measured effort are available, at project close. **Given** T-025 and the completed build record are available, **when** the owner reviews actual effort, remaining scope, and any maintenance commitment, **then** record `CONFIRMED`, `UNRESOLVED`, or a documented revise/stop decision in the private T-016 decision register; include evidence and any owner-supplied calendar/capacity facts. No weekly hours, date, or capacity is assumed. This review does not gate starting or completing approved build work and does not authorize an invented delivery date. Escalate unresolved feasibility to the owner at project close; leave it `UNRESOLVED` rather than guessing. |
| T-050 | For one agency in the accepted statewide universe, complete ownership, use, data-access, and audit-list status facts. | FR-02, FR-04, FR-13, FR-20 | M3; after T-014 `GO`, M2 calibration, and approval of the working universe/matrix; clone once per agency, one topic group per task; each atomic claim directly maps to source records and a pinpoint locator or reason unavailable; each SearchRun links to its matrix row and universe version; use the private workspace and release gates. |
| T-051 | For one agency in the accepted statewide universe, complete policy, purpose, procurement, vendor, contract, and funding facts. | FR-05, FR-06, FR-13, FR-20 | M3; clone once per agency after T-014 `GO` and M2; leave unsearched topics “Not checked yet”; map each claim to its source and locator or reason unavailable; track matrix-row and universe-version search scope; record actual time. |
| T-052 | For one agency in the accepted statewide universe, complete equipment-count, retention, sharing, oversight, and official complaint/finding facts. | FR-05, FR-06, FR-13, FR-17, FR-20 | M3; clone once per agency after T-014 `GO` and M2; exclude operational data and precise camera locations; map each claim to its source and locator or reason unavailable; track matrix-row and universe-version SearchRuns and actual time. |
| T-053 | Implement directory data loading with distinct loading, loaded, empty, and error states. | FR-10, FR-21 | M4; use fixtures for each state; show a programmatically announced loading status, provide retry after failure, and never show a failed load as zero agencies. |
| T-054 | Implement case-insensitive directory search across the fields specified in FR-07. | FR-07 | M4; verify matching and no-match behavior using representative test data. |
| T-055 | Implement one directory filter group and verify its documented matching behavior. | FR-08 | M4; clone for county, agency type, relationship state, evidence status, and vendor as separate small tasks; relationship filters use the recorded state and never infer explicit absence from a missing search result. |
| T-056 | Implement directory result count, alphabetical order, active-filter display, and clear-all control. | FR-09 | M4; verify count and reset against a known fixture. |
| T-057 | Render one agency profile with all topic rows, relationship states, evidence statuses, dates, source citations, and attribution. | FR-04, FR-05, FR-06, FR-13, FR-21 | M4; validate one sample record before extending to the full release dataset; distinguish pending loads from missing information. |
| T-058 | Implement the agency comparison selection and side-by-side topic rows without score or ranking. | FR-11 | M4; test at least two records, including missing and conflicting facts. |
| T-059 | Write the methods/coverage page from the approved universe and completed matrix/search records. | FR-14 | M5; show the current universe version, source dates, matrix version, safe candidate dispositions, and coverage limits; do not publish private decision references or claim a broader universe/search than the record supports. |
| T-060 | Draft one source-linked section of the statewide-rules explainer for one approved research question. | FR-12, FR-13 | M5; one question/section per task, with atomic factual claims, source locators or reasons unavailable, and stated scope/limitations. |
| T-061 | Implement the public project overview in plain language. | FR-01 | M4; align it with the reviewed concept and state exclusions clearly. |
| T-062 | Add plain-language glossary definitions for terms used in the public content. | FR-15 | M5; cite definitions that assert legal or technical rules. |
| T-063 | Add one report to the reports index with its topic and publication/update date. | FR-16 | M5; test the “reports not yet available” state separately. |
| T-064 | Verify loading, not-yet-published, empty-corpus, no-match, retry, and data-load-error states against the specification. | FR-10, FR-21 | M5; use a distinct fixture for each state; record expected/actual result and confirm a pending or failed load is never presented as an empty or negative result. |
| T-065 | Check the project overview against its share of the approved accessibility criteria. | US-01, FR-01 | M5; verify keyboard operation, logical headings/focus order, visible focus, readable zoom/reflow, and non-colour status meaning where applicable; record expected/actual results against T-078's approved scope. |
| T-066 | Check the complete released directory on mobile and desktop against the approved performance target. | US-02, FR-07 | M5; record full dataset version, device/browser, test conditions, measured result, and target; do not test an empty or tiny sample. |
| T-067 | Complete the pre-release privacy, host-disclosure, and cost review for one proposed release. | FR-17, FR-18 | M5; check changed files, destination links, excluded-data handling, incident readiness, approved provider-data notice and its display, maintainer access, and recorded cost approvals; do not publish on failure. |
| T-068 | Assess a downloadable dataset or additional report only if its open question is approved. | US-07, US-08 | Later; not part of v1 by default; create separate, sized tasks only after scope approval. |
| T-069 | Check directory search, filters, and clear-all against their share of the approved accessibility criteria. | US-02, FR-07, FR-08, FR-09 | M5; verify keyboard operation, labels/instructions, visible focus, announced result/error updates, reflow/zoom, and non-colour status meaning; record each control/flow against T-078's approved scope and fix blockers before release. |
| T-070 | Check agency profiles and comparison against their share of the approved accessibility criteria. | US-03, US-06, FR-04, FR-11 | M5; verify keyboard/focus order, source links, table/topic relationships, missing/conflicting status announcements, and reflow/zoom; record results against T-078 and fix blockers. |
| T-071 | Check reports, methods, and glossary against their share of the approved accessibility criteria. | US-07, US-08, FR-12, FR-14, FR-15, FR-16 | M5; verify keyboard/focus order, headings, links, zoom/reflow, and status/error communication; record results against T-078 and fix blockers before release. |
| T-072 | Confirm the final public project name and update public-facing labels consistently. | US-01, FR-01 | Before M5 release; resolve OQ-01 with the owner, update the approved content, and do not silently treat the working title as final. |
| T-073 | Conduct an independent accessibility review against the approved conformance target. | US-01, US-02 | M5; a human reviewer checks the target and scope approved in T-078, records findings and evidence, and verifies blockers are fixed; do not claim conformance based only on the manual checklist. |
| T-074 | Test the supported browser/version and viewport matrix on the public experience. | US-01, US-02, Infrastructure | M5; after T-067 approves host and disclosure, test each approved combination from T-078 on the verified production URL, cover key directory/profile/report flows and loading/error states, record versions/results, and block release for unapproved exclusions or failures. |
| T-082 | Manually validate one agency's completed profile against the approved data contract. | FR-02, FR-04, FR-05, FR-13, FR-14, FR-20 | M3; duplicate once per agency after T-050–T-052; target 1–2 h per agency; use the approved checklist to check required fields, one status per topic, relationship/evidence states, the version-specific `CandidateAgency.id` disposition record and its `AgencyUniverseVersion.id`, matrix-version/row references, claim/source/locator links, Source metadata, and completed matrix-row SearchRuns for every “Not located” status. Resolve failures before counting the profile complete. Global IDs and cross-record/version references are checked in T-083. |
| T-083 | Publish the reviewed v1 release and verify the production site. | Infrastructure, FR-01, FR-10, FR-17, FR-21 | M5; confirm every per-agency T-082 check passed; verify every CandidateAgency disposition references the correct AgencyUniverseVersion, every SearchRun links to its SearchMatrixRow and AgencyUniverseVersion, and all global IDs/cross-record links are valid; confirm T-067 host/privacy/cost review passed and the owner-approved host notice is public. Merge only after the release checklist passes, wait for deployment, then record the public URL, release/version, deployment result, and checks of the primary reader flows and loading/empty/error states. If production differs from the accepted preview, stop the release and fix before calling it done. T-028 follows the verified build/release record; it is not a release prerequisite. |

## ⛔ Blocked

Every blocker names the person/role who can resolve it and the date it was identified.
If the role is not yet known, the owner must identify that person before work begins.
Calendar/capacity uncertainty alone does not block approved M0–M5 work; only T-028's
end-of-build assessment remains pending.

| ID | Task | Blocked by | Since | Who can unblock |
| --- | --- | --- | --- | --- |
| T-083 | Publicly deploy and verify v1 | Pages source/settings, account plan and deploy permissions are unverified; public-v1 permission, final cost review, and owner-approved host-level privacy notice remain unresolved. | 2026-12-14 | Project owner and repository administrator; names pending |

## ✅ Done

Move a task here only after its acceptance criteria pass; use the timeline/logged date and
include a pull request number when one exists. Keep each row as the progress record for
that completed item. The skeleton is recorded retrospectively because its commit and live
result were already verified.

| ID | Task | Ref | Completed | PR / evidence |
| --- | --- | --- | --- | --- |
| T-016 | Establish a verified non-public research workspace and private owner-decision register (current owner access verified; backup access not verified). | Infrastructure | 2026-12-14 | Private register confirms completion; private location omitted. |
| T-001 | Confirm project/M0 approvals and record them in the private decision register. | US-08, US-09 | 2026-12-14 | Owner approval recorded privately; not a GitHub review. |
| T-084 | Create and verify the initial M0 walking skeleton on `main`. | Infrastructure | 2026-12-14 | No PR; commit [`656bd3e`](https://github.com/sebastien-bazizi/SPUR-Project-Placeholder/commit/656bd3eb12d44b7eb549268180d8ce222954fd1f); [live page](https://sebastien-bazizi.github.io/SPUR-Project-Placeholder/) returned HTTP 200 with the expected project name and pitch. |
| T-003 | Assess proposed hosting, repository access, cost, and visitor-data practices; record inaccessible settings and retain release gates. | Infrastructure | 2026-12-14 | PR #6; public repository metadata and official GitHub Pages documentation reviewed; settings, account plan, deploy permissions, and owner-approved notice remain unresolved. |
| T-002 | Reconcile the first candidate-universe source batch. | FR-02, FR-03, FR-20 | 2026-12-14 | PR #8 records the public backlog update; the source comparison and interim register are private. Actual effort was not reliably measured. |
| T-081 | Locate the 2023/2024 NJSP ALPR audit lists and check available extracted passages against the interim register. | FR-02, FR-03, FR-20 | 2026-12-14 | PR #11 records the public handoff; report totals and selected name variants are in a private note. Full appendices and candidate membership remain unchecked; T-085 continues them. Actual effort was not reliably measured. |
| T-085 | Compare the 2024 official ALPR audit list against the candidate register and check the 2023 source access. | FR-02, FR-03, FR-20 | 2026-12-14 | PR #12 records the public handoff; the private comparison found 205 exact strings, 132 possible aliases, and 13 unresolved candidate rows for 2024. The 2023 list comparison continued under T-086. Actual effort was not reliably measured. |
| T-086 | Compare the 2023 NJSP ALPR audit agency list against the interim candidate register. | FR-02, FR-03, FR-20 | 2026-12-14 | PR #13 records the public handoff; the private comparison found 223 exact strings, 108 possible aliases, and 19 unresolved candidate rows. PR #12 added the bounded task. Possible aliases and unmatched rows remain provisional. Actual effort was not reliably measured. |
| T-015 | Select the two contrasting M0 agencies and define the bounded source/search protocol. | FR-02, FR-03, FR-05, FR-14, FR-17, FR-20 | 2026-12-14 | Approved private protocol and owner decision recorded; case/source details remain private. Public status update in this PR; human reviewer is not assigned. Actual effort was not reliably measured. |
| T-004 | Assess ownership, documented use, data access, and audit-list completion for case A selected in T-015. | FR-04, FR-05, FR-13, FR-20 | 2026-12-14 | Private topic findings, source citations, and search runs recorded; ALPR-specific data access remains “Not checked yet.” Safety escalation recorded privately; no affected source link or excerpt published. Public backlog update in this PR. Actual effort was not reliably measured. |
| T-005 | Assess policy/authority, purpose, procurement/approval, and vendor/contract/funding for case A selected in T-015. | FR-05, FR-06, FR-13, FR-20 | 2026-12-14 | Private findings and search log cover official purpose statements and council-agenda purchase/transfer items; final adoption, execution, and spending remain unverified, and local ALPR policy remains “Not checked yet.” Public backlog update in this PR. Actual effort was not reliably measured. |
| T-006 | Assess aggregate equipment count, retention/data handling, sharing, oversight/audit, and official reported complaints/findings for case A selected in T-015. | FR-05, FR-06, FR-13, FR-17, FR-20 | 2026-12-14 | Private note records statewide rules separately from agency practices, the council-agenda item for five readers, and statewide audit findings; local implementation, total inventory, and ACPD-specific complaint/finding status remain unverified. No private source links or excerpts published. Actual effort was not reliably measured. |
| T-007 | Assess ownership, documented use, data access, and audit-list completion for case B selected in T-015. | FR-04, FR-05, FR-13, FR-20 | 2026-12-14 | Private note records the prior official list comparison and the official University Police page; police-specific use and data access remain “Not checked yet.” The distinct parking LPR procedure is excluded from police findings. Public backlog update in this PR. Actual effort was not reliably measured. |
| T-008 | Assess policy/authority, purpose, procurement/approval, and vendor/contract/funding for case B selected in T-015. | FR-05, FR-06, FR-13, FR-20 | 2026-12-14 | Private note records a bounded review of official University Police and university procurement pages. ALPR-specific policy, purpose, procurement approval, vendor, contract, and funding remain “Not checked yet”; no purchase or expenditure is inferred. Public backlog update in this PR. Actual effort was not reliably measured. |
| T-009 | Assess aggregate equipment count, retention/data handling, sharing, oversight/audit, and official reported complaints/findings for case B selected in T-015. | FR-05, FR-06, FR-13, FR-17, FR-20 | 2026-12-14 | Private note distinguishes statewide requirements and report statements from local practices. Current equipment count, local implementation/sharing, and case-specific complaint/finding status remain “Not checked yet.” Public backlog update in this PR. Actual effort was not reliably measured. |
| T-010 | Produce the M0 evidence, access, and cost readout with a provisional person-hour forecast. | US-08, US-09 | 2026-12-14 | Private readout records source/access gaps, expense exposure, and the PLAN.md buffered outlook. Historical actual M0 effort was not reliably measured; no numeric actual or recalibration is claimed, and the owner directed this must not block build-stage completion. Public status update in this PR. |
| T-011 | Approve and version the working-universe inclusion and agency-identity rules. | FR-02, FR-03, FR-14 | 2026-12-14 | Private evidence-backed recommendation prepared; final state/interstate scope, approval, `AgencyUniverseVersion`, and candidate dispositions remain pending owner/reviewer decision. T-080 does not start before this approval. |

## 🐞 Bugs

No implementation bugs are recorded. The initial M0 walking skeleton is complete; bounded
M0 research has started, and later product implementation has not started.

| ID | Symptom | Steps to reproduce | Severity | Status |
| --- | --- | --- | --- | --- |

## ❓ Questions for the reviewer

| ID | Question | Asked | Answered |
| --- | --- | --- | --- |
| Q-01 | Are `CONCEPT-IDEA.md`, `SPECIFICATION.md`, and `PLAN.md` approved for the M0/M1 feasibility work? | 2026-12-13 | Approved by the owner on 2026-12-14; this private owner decision is not GitHub review. |
| Q-02 | Confirm actual calendar feasibility/capacity at the end of the build, without inferring weekly hours or a delivery date. | 2026-12-14 | Deferred to T-028 per owner instruction; not a start gate. |
| Q-03 | Who has repository administrator permission to check Pages settings, and what host-level privacy notice will the owner approve before public deployment? | 2026-12-13 | |
| Q-04 | Does the owner/reviewer approve the official agency source proposed and documented in T-002, or require another source? | 2026-12-13 | |
| Q-05 | Are records requests allowed after a cost estimate and explicit approval, or should M0/M1 feasibility use only already-public records? | 2026-12-13 | |
| Q-06 | Is the T-016 non-public workspace accessible to the project owner and any intended backup maintainer without exposing notes in the public repository? | 2026-12-13 | Current owner access verified; no backup maintainer has been designated or verified. Private location omitted. |

## Grooming checklist

- [ ] Everything in `Now` is sized `S` or `M` and has Given/When/Then acceptance criteria
- [ ] Every `Now` item is M0/M1 work and traces to a spec ID or is marked `Infrastructure`
- [ ] The top `Now` item is the most valuable next action; blocked dependencies are visible
- [ ] No task says only “research”; each has a concrete deliverable
- [ ] Finished work moves to `Done` with its date and PR number when available
- [ ] Blocked items have a responsible person/role and an identified date
- [ ] Handoff record has the current owner, output location, next action, blockers, and time spent
- [ ] New ideas from the week are in `Later`, not silently in `Now`
