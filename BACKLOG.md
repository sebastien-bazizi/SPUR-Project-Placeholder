# BACKLOG: New Jersey License-Plate Camera Research Guide (working title)

> **Purpose of this document:** the living, ordered list of work. One item is small enough
> to finish in a sitting and traces to the specification or is explicitly infrastructure.
> **Inputs:** [SPECIFICATION.md](./SPECIFICATION.md) v0.2.1 and [PLAN.md](./PLAN.md).
> **Current guardrail:** only M0 and M1 work appears in `Now`. M1 `GO` authorizes the
> expanded M2 pilot only; do not start statewide research or full directory implementation
> unless T-028 records the final capacity-based `GO`.
> **Handoff state (2026-12-13):** no backlog task is recorded as started or done. T-001 is
> the next action and remains blocked on project approval and a post-semester schedule.
> The email thread documents an 11-week fall-semester window ending with a December 14
> discussion session; it does not establish available project hours or a future deadline.
> Estimate in person-hours only until the owner confirms the remaining calendar and weekly
> allocation. Public deployment still needs explicit approval. No expense is pre-approved.

| Field | Value |
| --- | --- |
| Last groomed | 2026-12-13 |
| Current milestone | M0 — production deployment and feasibility gate |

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
  files unless their publication is explicitly approved. T-016 must establish an
  accessible, non-public location before research starts; do not guess one.

## Handoff record

Update this record whenever work starts, pauses, changes owner, or reaches a decision gate.
The links below are created in T-016; until then the work location is unresolved.

| Handoff field | Current value |
| --- | --- |
| Last update | 2026-12-13 |
| Last completed action | Backlog quality pass; no project task started |
| Active task / owner | None / not assigned |
| Next action | Project owner resolves T-001 |
| Research workspace | Not established; T-016 is blocked |
| Last completed deliverable | This draft backlog |
| Decisions / blockers | Concept/specification/plan approval; post-semester schedule and available hours are unknown; public-deployment permission is unresolved; expense rule remains approval-before-spend |
| Next review point | After T-001; then confirm T-003/T-016 before research starts |

For each active task, record: task ID; current owner and status; last action completed;
exact output link/path; next action; decision or person needed; and actual time spent.
Do not mark a research task done until its source/search log and unfinished topics are
available to the next maintainer.

## 🔥 Now — M0 and M1 only

**Next action:** the project owner resolves T-001. Until approval for the bounded M0
research is recorded, do not begin research. The thread's September 28–December 14 dates
are historical semester context, not a future work window; the owner must confirm
post-semester timing and focused hours/week before calendar feasibility can be assessed.
Public deployment requires its own recorded approval. After T-001, complete T-016 and
T-003; T-002 may proceed once T-016 is complete.

**Dependency order:**

```text
T-001 approval; record post-semester work window and available weekly hours
  ├─ T-003 production deployment
  └─ T-016 non-public working location and handoff record
       └─ T-002 candidate agency register and provisional official source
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
on T-011, T-012, T-013, T-075 through T-079, and T-080. Do not start M2 unless T-014 is
recorded as `GO`.

| ID | Task | Ref | Size | Status | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| T-001 | Confirm project approvals and record the post-semester schedule and available capacity. | US-08, US-09 | S | blocked | **Given** the documents and M0/public-deployment approvals are unresolved and the thread documents a fall-semester window ending December 14, 2026 without stating weekly project hours, **when** the owner responds, **then** record approvals, a future work window, focused hours/week, reviewer, and any delivery milestone with owner/date; until those inputs exist, record calendar feasibility as `UNRESOLVED` and estimate only in person-hours. Also record the expense-approval rule; no expense is authorized by the absence of a budget cap. |
| T-002 | Reconcile a candidate agency universe from the latest NJSP ownership and annual audit lists and identify a suitable official New Jersey agency source. | FR-02, FR-03, FR-20 | M | todo | **Given** T-001 authorizes M0 research and T-016 is complete, **when** the candidate sources are checked, **then** the dated register in the T-016 workspace records each source's title/URL/version or publication date/retrieval date, agency names/aliases, source membership, duplicates, unmatched names, and count discrepancies; it records why the official agency source is suitable or states that none was located and needs review. Label the result a working universe, not a complete statewide denominator. |
| T-003 | Enable and verify the production site from `main` and `/docs`, using the existing minimal page. | Infrastructure | M | blocked | **Given** T-001 records public-deployment approval and a repository administrator enables the approved Pages source, **when** deployment completes, **then** record the actual production URL, deployment date/source, and the non-editor check result; if Pages is unavailable, record the reason and stop before choosing a paid host. |
| T-004 | Assess ownership, documented use, data access, and audit-list completion for case A selected in T-015. | FR-04, FR-05, FR-13, FR-20 | M | todo | **Given** T-015's bounded search protocol and case A, **when** this topic group is checked and actual time is recorded, **then** each topic has its own status, atomic claims point to their source records with date and attribution, completed SearchRuns exist before using “Not located,” and ownership is not used to infer use/access/audit status. Stop at the two-hour cap and leave unfinished topics “Not checked yet.” |
| T-005 | Assess policy/authority, purpose, procurement/approval, and vendor/contract/funding for case A selected in T-015. | FR-05, FR-06, FR-13, FR-20 | M | todo | **Given** T-015's bounded search protocol and case A, **when** this topic group is checked and actual time is recorded, **then** each topic has its own status and source attribution; each atomic claim links directly to dated source records; SearchRuns preserve checked scope/results; sources are not conflated; and unfinished topics remain “Not checked yet.” Stop at the two-hour cap. |
| T-006 | Assess aggregate equipment count, retention/data handling, sharing, oversight/audit, and official reported complaints/findings for case A selected in T-015. | FR-05, FR-06, FR-13, FR-17, FR-20 | M | todo | **Given** T-015's bounded search protocol and case A, **when** this topic group is checked and actual time is recorded, **then** each topic has a status, atomic claims have direct source links, SearchRuns preserve completed/incomplete scope, excluded operational data and precise camera locations are absent, and unfinished topics remain “Not checked yet.” Stop at the two-hour cap. |
| T-007 | Assess ownership, documented use, data access, and audit-list completion for case B selected in T-015. | FR-04, FR-05, FR-13, FR-20 | M | todo | **Given** T-015's bounded search protocol and case B, **when** this topic group is checked and actual time is recorded, **then** each topic has its own status and atomic claims with direct dated source records, “Not located” is used only after the defined SearchRuns are complete, and audit completion is not used to infer the other categories. If the planned contrast is unavailable, use and document T-015's approved alternative. Stop at the two-hour cap. |
| T-008 | Assess policy/authority, purpose, procurement/approval, and vendor/contract/funding for case B selected in T-015. | FR-05, FR-06, FR-13, FR-20 | M | todo | **Given** T-015's bounded search protocol and case B, **when** this topic group is checked and actual time is recorded, **then** each topic has its own status and source attribution; each atomic claim links directly to dated source records; SearchRuns preserve checked scope/results; sources are not conflated; and unfinished topics remain “Not checked yet.” Stop at the two-hour cap. |
| T-009 | Assess aggregate equipment count, retention/data handling, sharing, oversight/audit, and official reported complaints/findings for case B selected in T-015. | FR-05, FR-06, FR-13, FR-17, FR-20 | M | todo | **Given** T-015's bounded search protocol and case B, **when** this topic group is checked and actual time is recorded, **then** each topic has a status, atomic claims have direct source links, SearchRuns preserve completed/incomplete scope, excluded operational data and precise camera locations are absent, and unfinished topics remain “Not checked yet.” Stop at the two-hour cap. |
| T-010 | Produce the M0 feasibility readout and buffered remaining-work forecast. | US-08, US-09 | M | todo | **Given** T-002 through T-009, T-015, and T-003 are complete, **when** the readout is prepared, **then** it links to the candidate register, source/search/time logs and deployment check; states gaps, fee exposure and unresolved questions; estimates remaining effort with the plan's 50% buffer; compares the forecast with owner-confirmed remaining capacity if available, otherwise marks calendar feasibility `UNRESOLVED`; records any agency-count threshold only when both capacity and universe count are supported; and records variance from M0's 30–42 buffered hours. No unapproved fee is incurred. |
| T-011 | Approve the working-universe inclusion and agency-identity rules. | FR-02, FR-03 | M | todo | **Given** the M0 candidate register and unresolved agency-universe questions, **when** the owner/reviewer decides the inclusion rules, **then** a dated protocol in the T-016 workspace defines eligibility, treatment of aliases/duplicates, and disposition of interstate/statewide entities; every candidate has an inclusion, exclusion, or duplicate path, and unresolved choices name an owner and next decision date. |
| T-012 | Confirm the M1 controlled vocabularies and evidence/source classification rules. | FR-05, FR-06, FR-14 | M | todo | **Given** the proposed agency types, topics, source types, and evidence statuses in the specification, **when** the owner/reviewer completes the M1 review, **then** a dated data dictionary in the T-016 workspace lists accepted values or exact changes, primary-source rules by topic, and rules preventing a forum or news report from being represented as an official policy/practice finding. |
| T-080 | Approve a finite source/search matrix and the criteria for a completed search. | FR-14, FR-20 | M | todo | **Given** the approved inclusion rule from T-011 and the M0 source/search logs, **when** the owner/reviewer resolves the matrix, **then** a dated matrix in the T-016 workspace lists required repositories/source categories and query/method for each topic, inclusion/exclusion criteria, access-failure handling, and any records-request trigger/cost approval; a “Not located” result requires a completed SearchRun for every required matrix row. Any unresolved row is marked unresolved and prevents a completeness claim. |
| T-013 | Create and review one complete sample agency/source/fact record against the agreed data rules. | FR-04, FR-05, FR-13, FR-14, FR-20 | M | todo | **Given** the M1 rules and completed M0 topic-group assessments, **when** the sample record is checked, **then** a dated sample record in the T-016 workspace has one status for every common topic, atomic claims linked to their supporting source records and a pinpoint locator or reason unavailable, SearchRuns with scope/date/results, complete searches before any “Not located” status, visible unresolved conflicts, and no excluded operational data. |
| T-075 | Agree the reader questions and bounded set of existing public resources for the desk comparison. | US-10, FR-19 | M | todo | **Given** no reader-question set or comparison boundary has been approved, **when** the owner/reviewer defines them, **then** a dated note lists the exact questions and public resources to check, why each resource is in scope, and any exclusion; the list is explicitly a desk-review framework, not representative evidence of public demand. |
| T-079 | Compare the approved public resources against each approved reader question and record whether a distinct information gap is supported. | US-10, FR-19 | M | todo | **Given** T-075's approved questions/resource set, **when** the desk review is complete, **then** a dated matrix in the T-016 workspace links each question to resources checked, summarizes overlap and unanswered parts, records source/access limits and retrieval dates, and labels the gap supported, unresolved, or unsupported. It states that this is a resource comparison, not representative evidence of public demand; the M1 decision links to the matrix. |
| T-076 | Define the minimum v1 report/explainer inventory and acceptance criteria. | US-07, FR-12, FR-16 | M | todo | **Given** OQ-08 and the draft reports/explainers requirements, **when** the owner/reviewer approves report scope, **then** a dated inventory lists each required item, its question/purpose, minimum evidence and citations, scope/limitations, acceptance criteria, and whether it is required for v1; unresolved items remain explicitly unresolved and block publication of any report whose question/scope is unapproved. |
| T-077 | Define the private research-data handling, public-link review, release-check, and accidental-exposure procedure. | FR-17, Infrastructure | M | todo | **Given** research may encounter excluded ALPR details or private material, **when** the owner/reviewer approves the procedure, **then** the T-016 workspace records where permitted notes may be kept, prohibited material, safe bibliographic metadata, direct-link withholding rules, named review responsibility, a pre-commit/release checklist, and steps to stop publication and request public-access/history/cache remediation after exposure. No operational ALPR data is copied into the procedure or notes. |
| T-078 | Approve measurable accessibility, browser/viewport, and performance acceptance criteria before interface implementation. | US-01, US-02, Infrastructure | M | todo | **Given** the specification's open NFR decisions, **when** the owner/reviewer approves test criteria, **then** a dated record specifies the accessibility conformance target and test scope, supported browser/version and viewport matrix, and numeric performance threshold with dataset version/size, device/browser, network conditions, and repeatable measurement method. **Then** missing approval blocks interface implementation/acceptance; no target or passing result is inferred. |
| T-014 | Decide whether to authorize the expanded pilot (M2). | US-08, US-09, US-10 | S | todo | **Given** the M0 readout and T-011 through T-013 plus T-075 through T-080, **when** the owner/reviewer applies the M1 gate, **then** a dated decision links all evidence; `GO` authorizes only M2 and requires a defensible provisional universe, a supported resource gap, approved research/privacy/quality rules, and explicit approval of the pilot's 30–54 buffered person-hours. If approval or capacity for the pilot is unresolved, record `UNRESOLVED`; if the gap is unsupported or the pilot is not approved, record `STOP` or obtain an explicit scope/time revision. M1 `GO` does not authorize M3/M4; T-028 is the final statewide feasibility gate. |
| T-015 | Select the two contrasting M0 agencies and define the bounded source/search protocol. | FR-02, FR-03, FR-05, FR-14, FR-17, FR-20 | M | todo | **Given** T-001, T-002 and T-016 are complete, **when** the researcher prepares the M0 protocol, **then** a dated protocol in the T-016 workspace identifies case A from the ownership list, case B from the audit list but not the ownership list (or explains a distinct alternative), specifies sources/search categories and queries by topic, and records inclusion/exclusion rules and the two-hour cap for each topic group. Include the official source chosen in T-002, safe handling and direct-link withholding rules, a response if excluded information is encountered, note any source gap, and obtain owner/reviewer approval before T-004–T-009 begin. |
| T-016 | Establish and verify the non-public research workspace and handoff record location. | Infrastructure | S | blocked | **Given** research notes and source logs must stay out of public/tracked files, **when** the project owner selects a non-public location accessible to the intended maintainer(s), **then** record its access instructions without exposing private data here, confirm the intended maintainer can open it, and create a dated index linking the candidate register, source/time logs, sample records, and decision readout. If no suitable location is available, mark research tasks blocked and do not put private working notes in the repository. |

## ⏭️ Next — M2 pilot after a recorded M1 `GO`

These are planned M2 tasks only. Keep them out of `Now` until T-014 authorizes the pilot,
then recalculate feasibility against owner-confirmed remaining capacity.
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
| T-025 | Recalculate the per-agency and remaining-statewide effort estimate from M0 and M2 time logs. | US-08, US-09 | S | Apply the plan's 50% buffer; show the observed inputs, calculation, approved-universe count, remaining-agency count beyond the pilot, comparison against owner-confirmed remaining hours if available (otherwise mark calendar feasibility `UNRESOLVED`), cost exposure, and any change from the previous estimate. |
| T-026 | Prepare and apply the public-data release checklist to one M2 pilot agency record. | FR-05, FR-13, FR-17, FR-18, FR-20 | S | Duplicate once per M2 agency; checklist records claim-level source/locator checks, evidence labels, required SearchRuns, excluded information, and cost approvals; do not copy private notes or operational ALPR data into the public dataset. |
| T-028 | Record the final statewide feasibility decision after the expanded pilot. | US-08, US-09 | S | **Given** T-020–T-026, the approved working-universe count, measured pilot rates, and owner-confirmed remaining schedule/capacity, **when** the owner/reviewer calculates the remaining 50%-buffered work, **then** record the calculation, fee exposure, evidence, blockers, and a dated `GO`, `REVISE`, `STOP`, or `UNRESOLVED` in T-016. `GO` authorizes M3 and M4 only if all remaining work fits the confirmed capacity and no unapproved cost is required; unknown capacity, universe/count, or unreliable pilot rates means `UNRESOLVED`; a forecast over capacity means `REVISE` or `STOP` unless time/scope is explicitly changed. |

## 🧊 Later — future milestones, not optional requirements

These are downstream specification requirements, not approved scope cuts. Promote the M3
research templates and begin M4 implementation only after T-028 records a final `GO`
against owner-confirmed remaining capacity. If capacity is unknown, record `UNRESOLVED`.
M4 also requires T-012 to
freeze the data rules and T-078 to record interface acceptance targets. M5 waits for the
relevant M3 and M4 outputs and its listed review gates. T-083 is last; it requires all
release checks and one T-082 validation task per included agency to pass. Do not treat
this section as authorization to publish or spend.

| ID | Task | Ref | Why not now |
| --- | --- | --- | --- |
| T-027 | Create the first batch of up to five specific statewide agency/topic tasks from the accepted working universe. | US-08, US-09 | M3; only after T-028 is `GO`; each task names one agency, one topic group, the output record, prerequisite, and sitting-sized limit. |
| T-050 | For one agency in the accepted statewide universe, complete ownership, use, data-access, and audit-list status facts. | FR-02, FR-04, FR-13, FR-20 | M3; clone once per agency after T-028 `GO`; one agency/topic group per task; each atomic claim directly maps to source records and a pinpoint locator or reason unavailable, required SearchRuns are recorded, and the agreed private work location/release gate is used. |
| T-051 | For one agency in the accepted statewide universe, complete policy, purpose, procurement, vendor, contract, and funding facts. | FR-05, FR-06, FR-13, FR-20 | M3; clone once per agency; leave unsearched topics “Not checked yet”; map each claim to its source and locator or reason unavailable, track search scope, and record actual time. |
| T-052 | For one agency in the accepted statewide universe, complete equipment-count, retention, sharing, oversight, and official complaint/finding facts. | FR-05, FR-06, FR-13, FR-17, FR-20 | M3; clone once per agency; exclude operational data and precise camera locations; map each claim to its source and locator or reason unavailable, track SearchRuns and actual time. |
| T-053 | Implement directory data loading and distinct not-yet-published versus load-error states. | FR-10 | M4; use test data for each state; do not show errors as zero agencies. |
| T-054 | Implement case-insensitive directory search across the fields specified in FR-07. | FR-07 | M4; verify matching and no-match behavior using representative test data. |
| T-055 | Implement one directory filter group and verify its documented matching behavior. | FR-08 | M4; clone for county, agency type, relationship, evidence status, and vendor as separate small tasks; relationship matches require positive supporting facts. |
| T-056 | Implement directory result count, alphabetical order, active-filter display, and clear-all control. | FR-09 | M4; verify count and reset against a known fixture. |
| T-057 | Render one agency profile with all topic rows, statuses, dates, source citations, and attribution. | FR-04, FR-05, FR-06, FR-13 | M4; validate one sample record before extending to the full release dataset. |
| T-058 | Implement the agency comparison selection and side-by-side topic rows without score or ranking. | FR-11 | M4; test at least two records, including missing and conflicting facts. |
| T-059 | Write the methods/coverage page from the approved, actually completed source and search log. | FR-14 | M5; do not claim a broader universe or search than the record supports. |
| T-060 | Draft one source-linked section of the statewide-rules explainer for one approved research question. | FR-12, FR-13 | M5; one question/section per task, with atomic factual claims, source locators or reasons unavailable, and stated scope/limitations. |
| T-061 | Implement the public project overview in plain language. | FR-01 | M4; align it with the reviewed concept and state exclusions clearly. |
| T-062 | Add plain-language glossary definitions for terms used in the public content. | FR-15 | M5; cite definitions that assert legal or technical rules. |
| T-063 | Add one report to the reports index with its topic and publication/update date. | FR-16 | M5; test the “reports not yet available” state separately. |
| T-064 | Verify not-yet-published, empty-corpus, no-match, and data-load-error states against the specification. | FR-10 | M5; use a distinct fixture for each state; record expected/actual result and confirm an error is never presented as an empty result. |
| T-065 | Check the project overview against its share of the approved accessibility criteria. | US-01, FR-01 | M5; verify keyboard operation, logical headings/focus order, visible focus, readable zoom/reflow, and non-colour status meaning where applicable; record expected/actual results against T-078's approved scope. |
| T-066 | Check the complete released directory on mobile and desktop against the approved performance target. | US-02, FR-07 | M5; record full dataset version, device/browser, test conditions, measured result, and target; do not test an empty or tiny sample. |
| T-067 | Complete the pre-release privacy and cost review for one proposed release. | FR-17, FR-18 | M5; check changed files, destination links, excluded-data handling, incident readiness, and recorded cost approvals; do not publish on failure. |
| T-068 | Assess a downloadable dataset or additional report only if its open question is approved. | US-07, US-08 | Later; not part of v1 by default; create separate, sized tasks only after scope approval. |
| T-069 | Check directory search, filters, and clear-all against their share of the approved accessibility criteria. | US-02, FR-07, FR-08, FR-09 | M5; verify keyboard operation, labels/instructions, visible focus, announced result/error updates, reflow/zoom, and non-colour status meaning; record each control/flow against T-078's approved scope and fix blockers before release. |
| T-070 | Check agency profiles and comparison against their share of the approved accessibility criteria. | US-03, US-06, FR-04, FR-11 | M5; verify keyboard/focus order, source links, table/topic relationships, missing/conflicting status announcements, and reflow/zoom; record results against T-078 and fix blockers. |
| T-071 | Check reports, methods, and glossary against their share of the approved accessibility criteria. | US-07, US-08, FR-12, FR-14, FR-15, FR-16 | M5; verify keyboard/focus order, headings, links, zoom/reflow, and status/error communication; record results against T-078 and fix blockers before release. |
| T-072 | Confirm the final public project name and update public-facing labels consistently. | US-01, FR-01 | Before M5 release; resolve OQ-01 with the owner, update the approved content, and do not silently treat the working title as final. |
| T-073 | Conduct an independent accessibility review against the approved conformance target. | US-01, US-02 | M5; a human reviewer checks the target and scope approved in T-078, records findings and evidence, and verifies blockers are fixed; do not claim conformance based only on the manual checklist. |
| T-074 | Test the supported browser/version and viewport matrix on the public experience. | US-01, US-02, Infrastructure | M5; test each approved combination from T-078 on the production URL, cover the key directory/profile/report flows and their error states, record versions/results, and block release for unapproved exclusions or failures. |
| T-082 | Validate one agency's completed profile against the approved data contract. | FR-02, FR-05, FR-13, FR-14, FR-20 | M3; duplicate once per agency after T-050–T-052; target 1–2 h per agency; check required fields, one status per topic, claim/source/locator references, Source metadata, and completed SearchRuns for every “Not located” status; resolve failures before counting that agency's profile complete. Global ID uniqueness and cross-record references are checked as part of the final release review. |
| T-083 | Publish the reviewed v1 release and verify the production site. | Infrastructure, FR-01, FR-10 | M5; confirm every per-agency T-082 check passed and global IDs/references are valid, merge only after the release checklist passes, wait for deployment, then record the public URL, release/version, deployment result, and checks of the primary reader flows and failure states. If production differs from the accepted preview, stop the release and fix before calling it done. |

## ⛔ Blocked

Every blocker names the person/role who can resolve it and the date it was identified.
If the role is not yet known, the owner must identify that person before work begins.

| ID | Task | Blocked by | Since | Who can unblock |
| --- | --- | --- | --- | --- |
| T-001 | Confirm approval and post-semester planning window | Concept/spec/plan and bounded M0 research approval are not recorded; post-semester schedule and available weekly hours are unknown. | 2026-12-13 | Project owner |
| T-003 | Enable and verify GitHub Pages production deployment | Public deployment permission and repository Pages access must be confirmed. | 2026-12-13 | Repository administrator; project owner to identify/obtain access |
| T-016 | Establish and verify the non-public research workspace and handoff record location | A shared, non-public destination has not been selected or verified. | 2026-12-13 | Project owner; intended maintainer(s) to verify access |

## ✅ Done

No backlog tasks have been completed yet. Move a task here only after its acceptance
criteria pass; include the completion date and pull request number when one exists. Keep
each row as the demo script/progress record for that completed item.

| ID | Task | Ref | Completed | PR |
| --- | --- | --- | --- | --- |

## 🐞 Bugs

No implementation bugs are recorded; no implementation work has started.

| ID | Symptom | Steps to reproduce | Severity | Status |
| --- | --- | --- | --- | --- |

## ❓ Questions for the reviewer

| ID | Question | Asked | Answered |
| --- | --- | --- | --- |
| Q-01 | Are `CONCEPT-IDEA.md`, `SPECIFICATION.md`, and `PLAN.md` approved for the M0/M1 feasibility work? | 2026-12-13 | |
| Q-02 | What post-semester work window and focused hours/week are actually allocated, and is there a separate product delivery date? | 2026-12-13 | |
| Q-03 | Who has repository administrator permission to enable Pages, and is publishing this project publicly approved? | 2026-12-13 | |
| Q-04 | Does the owner/reviewer approve the official agency source proposed and documented in T-002, or require another source? | 2026-12-13 | |
| Q-05 | Are records requests allowed after a cost estimate and explicit approval, or should M0/M1 feasibility use only already-public records? | 2026-12-13 | |
| Q-06 | Is the T-016 non-public workspace accessible to the project owner and any intended backup maintainer without exposing notes in the public repository? | 2026-12-13 | |

## Grooming checklist

- [ ] Everything in `Now` is sized `S` or `M` and has Given/When/Then acceptance criteria
- [ ] Every `Now` item is M0/M1 work and traces to a spec ID or is marked `Infrastructure`
- [ ] The top `Now` item is the most valuable next action; blocked dependencies are visible
- [ ] No task says only “research”; each has a concrete deliverable
- [ ] Finished work moves to `Done` with its date and PR number when available
- [ ] Blocked items have a responsible person/role and an identified date
- [ ] Handoff record has the current owner, output location, next action, blockers, and time spent
- [ ] New ideas from the week are in `Later`, not silently in `Now`
