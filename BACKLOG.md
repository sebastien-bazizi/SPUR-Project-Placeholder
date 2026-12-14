# BACKLOG: New Jersey License-Plate Camera Research Guide (working title)

> **Purpose of this document:** the living, ordered list of work. One item is small enough
> to finish in a sitting and traces to the specification or is explicitly infrastructure.
> **Inputs:** [SPECIFICATION.md](./SPECIFICATION.md) v0.2.1 and [PLAN.md](./PLAN.md).
> **Current guardrail:** T-014 `GO` authorizes the approved M2 pilot and build work,
> subject to the Plan's dependencies and separate release gates. T-028 is the owner's
> end-of-build calendar/capacity review, not a prerequisite to starting M3/M4.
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
| Current milestone | M2 — bounded pilot and calibration |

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
| Last completed action | Directly checked P.L. 2026, c. 4 section 5(b)-(g) and cross-checked the five private sharing claims; T-114 ended unresolved. T-104/T-115 did not establish case C procurement; T-116 did not establish current Directive 2022-12 status; T-107 did not establish case E use/access; T-117 did not verify case A final action; T-118 did not find a named case-C audit outcome. T-024/T-026 remain open. |
| Active tasks / owner | No research sitting is currently active. T-114 ended without resolving the case C identity match; T-104/T-115 ended without procurement evidence; T-105/T-106 ended with case D topics incomplete; T-107 ended without case E use/access evidence; T-108/T-110 ended with case B/C oversight topics incomplete; T-109/T-117 ended without case A final-action evidence; T-116/T-118 ended with directive status and case-C audit outcome unresolved. T-101/T-102 case E sittings ended; procurement, audit, and agency-specific topics remain incomplete. T-024 per-profile draft reviews, T-025 effort calibration, and T-026 release prechecks remain active / researcher. All five records remain private drafts. |
| Latest checkpoint | Five private, source-linked partial drafts still each cover 13 topic rows; none is a validated profile or approved for release. T-104/T-115 stopped before procurement searches; T-116 could not verify current directive status; T-107 did not verify Cranford use/access; T-117 did not verify Atlantic City final action; T-118 did not find an NJ TRANSIT Police-specific audit outcome. T-114 identity remains unresolved; affected topic rows and T-024/T-026 reviews remain open. Actual human effort remains unmeasured, not invented. |
| Next action | Continue only safe, authorized checks under fresh bounded task IDs; preserve unknowns and keep held sources closed. Case C procurement/oversight, case D use/access and current directive status, case E use/access/procurement, and case A final action remain incomplete. Leave T-025 provisional without inventing hours; T-024/T-026 remain open. |
| Current follow-up checkpoint | T-114 ended unresolved. T-104/T-115 identified case C procurement entry-point metadata, then stopped before querying or reading record rows; awards and Bid Express remain unopened. T-105/T-106 ended with case D topics incomplete; T-116's official index snippets did not surface a later ALPR directive, but direct 2022-2026 index fetches returned HTTP 403 and current status remains unverified. T-107's official state snippets did not establish Cranford-specific use/access. T-108/T-110 ended with agency-specific oversight incomplete. T-117 found the official case-A minutes PDF but only metadata; no vote text was available without opening the broad document. T-118 returned statewide audit snippets only, with no case-C-specific finding. All listed topics remain incomplete; no profile validation, human review, or release approval was produced. |
| Research workspace | Established privately; T-016 is complete for the current owner account. No backup maintainer access has been verified. |
| Last completed deliverable | Private universe v0.7 preserves 698 source-candidate rows: five provisionally included and 693 pending. All 523 entries parsed from the saved audit extraction have provisional exact-string cross-references; this is not complete identity reconciliation or independent source verification. Matrix v0.6 binds the unchanged 28 rows to v0.7. |
| Decisions / blockers | T-014 `GO` authorizes M2 and approved build work, not public release. Affected case C and D sources/results and a case E index remain withheld; do not reopen them without the recorded safety decision. No complete-universe claim is allowed; candidates, aliases, duplicates, and source access remain unresolved. T-013's original sample has an insufficiently supported use label and conflicting audit page locators; its separate corrected revision retains historical bindings and is not a current profile. Its sources and saved audit extractions require re-verification before publication. The owner has stated they will review and sign off; that review has not yet occurred and remains a release gate. Pages settings/deploy permissions and owner-approved host notice also remain release gates. No expense without prior approval; historical M0 effort is unmeasured and is not a blocker; calendar/capacity review is deferred to T-028. |
| Next review point | After the pilot topic groups and profile checks, calibrate the remaining research estimate and retain separate public-release gates. |

### M2 continuation checkpoint (2026-12-14)

The five private drafts each have 13 topic rows; 32 topics remain “Not checked yet.”
A cross-profile structure/reference check passed, but this is not source-content
verification, T-024 acceptance, owner sign-off, or release approval. The owner clarified
that human effort includes prompting and facilitating the agent; no numeric total was
provided, so actual effort remains unmeasured and T-025 provisional. This must not stop
continued draft progress. Rate limits, timeouts, inaccessible originals, unresolved
locators, and held sources remain visible; no blocked result is treated as a negative
finding. The T-101 official-domain case-E search reached Tavily's monthly keyless limit
before results and remains incomplete; no paid retry was used. A later built-in search
located the official public bid index, but fetching it failed at transport. An
alternative search produced no usable official evidence and was stopped at a
privacy-risk preview without opening or retaining the result; ordinary browser access
to the official index also timed out without content. No procurement evidence was
obtained; the topic remains not checked.

T-102's direct attempt to access the official 2025 NJSP ALPR audit report returned
HTTP 403 before content loaded. The source remains inaccessible; no retry or alternate
route was used, and audit/oversight rows remain incomplete.

T-103's identity-comparison timebox ended with the case C name match unresolved.
T-114's fresh official-source checks also ended without a safe identity match; the
candidates remain separate and pending, and held police/parent-board material stays
closed. T-104/T-115 completed metadata-only procurement safety checks without
establishing case C procurement. T-116 could not establish Directive 2022-12's
current status, T-107 did not establish Cranford-specific use/access, and T-117
did not establish case A final action. T-118 found no case-C-specific audit
outcome in the snippets checked.

### T-112 statutory text check (2026-12-14)

The official New Jersey Legislature text for
[P.L. 2026, c. 4](https://pub.njleg.gov/Bills/2026/PL26/4_.HTM), sections 3,
5(b)(1)-(3), 5(e), and 9, was directly checked. It defines ALPR information,
limits certain government-entity sales, sharing, and transfers subject to listed
exceptions, separately conditions vendor services, and requires entities to review
applicable confidentiality policies, make necessary changes no later than one
calendar year after the effective date, and publish those changes prominently.
Section 9 says the act takes effect immediately except section 6 and states approval
on March 25, 2026.

This is a summary of statutory text, not a legal conclusion about its relationship
to Directive 2022-12 or about local implementation/compliance. The source-level
comparison of sharing claims A-C-13, B-C-11, C-C-11, D-C-11, and E-C-11 is recorded
below; this statewide check does not complete an agency-specific SearchRun or release
gate.

### T-113 sharing-claim statutory cross-check (2026-12-14)

The five source-derived sharing claims remain descriptions of the cited directive or
program page, not complete current-law summaries or evidence of local sharing.
The full section 5 text was directly checked during this continuation. It also sets
written-consent conditions and disclosure-notice rules, treats certain sharing
agreements as public records, addresses vendor restrictions and Attorney General
access remedies, and provides a civil remedy for knowing misuse. No claim, agency
status, or statute-directive relationship was inferred from this comparison. T-024 and
T-026 remain not passed for all five profiles.

Case E's official bid-index fetch failed at transport, the alternative search was
stopped at a privacy-risk preview, and T113-SR-01's ordinary browser access timed out
before any content was available. No procurement evidence was obtained; procurement
remains not checked. Any further search requires a fresh bounded task and a safe
official source.

For each active task, record: task ID; current owner and status; last action completed;
exact output link/path; next action; decision or person needed; and actual time spent.
Do not mark a research task done until its source/search log and unfinished topics are
available to the next maintainer.

## 🔥 Now — M2 pilot

**Next action:** continue safe bounded checks for cases A through E under fresh task IDs,
using the private case mapping and approved search matrix; do not extend T-101 or reopen
held sources. T-014's `GO` is recorded under delegated owner authority,
not as human reviewer sign-off or public-release approval.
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
                                                             T-014 reassessment ──> T-087–T-092 ──> T-014 GO ──> T-093 / T-020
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
| T-094 | Assess ownership, documented use, data access, and audit-list status for M2 case C. | FR-04, FR-05, FR-13, FR-20 | M | blocked | **Accountable role:** researcher; agency identity is in the private T-020 mapping. **Timebox:** one sitting of up to 2 hours. **Given** the approved v0.7 universe and v0.6 matrix, **when** this case's topic group is checked, **then** record per-topic statuses, atomic claims with dated direct sources and locators, SearchRuns, access limits, unfinished topics, and effort in a private case note. Keep ownership, use, access, and audit certification distinct; do not merge an unresolved possible duplicate or infer absence from an incomplete search. Do not incur costs, submit records requests, or bypass access restrictions. The sitting ended with unfinished scope; T-103 continues it. Human effort was unmeasured. |
| T-097 | Assess ownership, documented use, data access, and audit-list status for M2 case D. | FR-04, FR-05, FR-13, FR-20 | M | blocked | **Accountable role:** researcher; agency identity is in the private T-020 mapping. **Timebox:** one sitting of up to 2 hours. **Given** the approved v0.7 universe and v0.6 matrix, **when** this case's topic group is checked, **then** record per-topic statuses, atomic claims with dated direct sources and locators, SearchRuns, access limits, unfinished topics, and effort in a private case note. Keep ownership, use, access, and audit certification distinct; do not infer absence from an incomplete search. Do not incur costs, submit records requests, or bypass access restrictions. The sitting ended with unfinished scope; T-105 continues it. Human effort was unmeasured. |
| T-098 | Assess policy, purpose, procurement, and vendor/contract/funding for M2 case D. | FR-05, FR-06, FR-13, FR-20 | M | blocked | **Accountable role:** researcher; agency identity is in the private T-020 mapping. **Timebox:** one sitting of up to 2 hours. **Given** the approved v0.7 universe and v0.6 matrix, **when** this case's topic group is checked, **then** record per-topic statuses, atomic claims with dated direct sources and locators, SearchRuns, access limits, unfinished topics, and effort in a private case note. Separate statewide rules from local practice and proposals from adopted or executed actions. Do not infer absence from an incomplete search, incur costs, submit records requests, or bypass access restrictions. The sitting ended with unfinished scope; T-106 continues it. Human effort was unmeasured and the source hold remains. |
| T-100 | Assess ownership, documented use, data access, and audit-list status for M2 case E. | FR-04, FR-05, FR-13, FR-20 | M | blocked | **Accountable role:** researcher; agency identity is in the private T-020 mapping. **Timebox:** one sitting of up to 2 hours. **Given** the approved v0.7 universe and v0.6 matrix, **when** this case's topic group is checked, **then** record per-topic statuses, atomic claims with dated direct sources and locators, SearchRuns, access limits, unfinished topics, and effort in a private case note. Keep ownership, use, access, and audit certification distinct; do not infer absence from an incomplete search. Do not incur costs, submit records requests, or bypass access restrictions. The sitting ended with unfinished scope; T-107 continues it. Human effort was unmeasured and the index hold remains. |

## ⏭️ Next — M2 pilot and approved build

T-014 has authorized the pilot and approved build scope, subject to the listed dependencies.
Calendar/capacity uncertainty does not hold M2 or M3/M4 tasks; T-028 is the owner's
end-of-build review.
T-021–T-023 are task templates, not one task that covers multiple agencies. Before starting
one, copy it into a new row with a fresh stable ID and the named agency; each selected
agency needs all three topic groups. T-050–T-052 follow the same rule for statewide work.
Do not mark a template complete as a substitute for completing its agency-specific copies.

| ID | Task | Ref | Size | Notes |
| --- | --- | --- | --- | --- |
| T-021 | Assess ownership, documented use, data access, and audit-list completion for one selected M2 pilot agency. | FR-04, FR-05, FR-13, FR-20 | M | Duplicate once per selected agency; one sitting-sized topic group per agency, with atomic claims, direct source records, SearchRuns, statuses, and actual time logged. |
| T-022 | Assess policy/authority, purpose, procurement/approval, and vendor/contract/funding for one selected M2 pilot agency. | FR-05, FR-06, FR-13, FR-20 | M | Duplicate once per selected agency; one sitting-sized topic group per agency, preserving claim-level source attribution, SearchRuns, and actual time. |
| T-023 | Assess equipment count, retention/data handling, sharing, oversight/audit, and official complaints/findings for one selected M2 pilot agency. | FR-05, FR-06, FR-13, FR-17, FR-20 | M | Duplicate once per selected agency; one sitting-sized topic group per agency, exclude operational data, preserve claim-level source attribution and SearchRuns, and log actual time. |
| T-024 | Review one pilot agency record for completeness and consistency against the approved data rules. | FR-04, FR-05, FR-13, FR-14, FR-20 | M | Duplicate once per M0/M2 pilot agency; each task checks one profile only, with one status per topic, claim-to-source locator mapping, required completed SearchRuns, visible conflicts/unknowns, and no excluded information. Log and resolve findings before counting that profile as complete. |
| T-025 | Recalculate the per-agency and remaining-statewide effort estimate from M0 and M2 time logs. | US-08, US-09 | S | Record actual hours by task/topic, show the calculation and approved-universe count, update the per-agency planning range from the pilot, identify cost exposure, and state what remains unsearched. Apply only the plan's provisional buffer to uncompleted work; do not compare against an assumed weekly allocation or treat the estimate as a calendar-feasibility decision. |
| T-026 | Prepare and apply the public-data release checklist to one M2 pilot agency record. | FR-05, FR-13, FR-17, FR-18, FR-20 | S | Duplicate once per M2 agency; checklist records claim-level source/locator checks, evidence labels, required SearchRuns, excluded information, and cost approvals; do not copy private notes or operational ALPR data into the public dataset. |

### M2 case-specific research tasks

Cases C–E identify distinct agencies in the private T-020 mapping. Each task is one
agency and one topic group, has a two-hour sitting limit, uses universe v0.7 and matrix
v0.6, and produces its own private note with per-topic statuses, dated source/locator
links, SearchRuns, unfinished work, access limits, and an effort record. Record elapsed
wall time separately from measured human effort; do not invent hours. Apply the T-080
source, privacy, cost, and incomplete-search rules.

| ID | Case | Topic group | Ref | Size |
| --- | --- | --- | --- | --- |
| T-095 | C | Policy/authority, purpose, procurement/approval, vendor/contract/funding; metadata-only follow-ups in T-104/T-115 ended without procurement evidence; topics remain incomplete | FR-05, FR-06, FR-13, FR-20 | M |
| T-096 | C | Equipment count, retention, sharing, oversight/audit, official complaints/findings; sitting ended with unfinished scope, with T-110/T-118 follow-ups also ending without case-specific findings | FR-05, FR-06, FR-13, FR-17, FR-20 | M |
| T-099 | D | Equipment count, retention, sharing, oversight/audit, official complaints/findings; in progress, with statewide directive text rechecked and agency-specific topics unchecked | FR-05, FR-06, FR-13, FR-17, FR-20 | M |
| T-101 | E | Policy/authority, purpose, procurement/approval, vendor/contract/funding; timebox ended with procurement unchecked | FR-05, FR-06, FR-13, FR-20 | M |
| T-102 | E | Equipment count, retention, sharing, oversight/audit, official complaints/findings; sitting ended with the 2025 audit report inaccessible (HTTP 403) and agency-specific topics unchecked | FR-05, FR-06, FR-13, FR-17, FR-20 | M |

**Continuation acceptance:** Given the prior private checkpoint and applicable approved
matrix rows, when the bounded scope below is checked, then record dated source and
locator details, actual SearchRuns, access limits, topic states, unfinished scope, and
measured human effort if available in a new private note. Each task has a separate
two-hour sitting; split any remaining work again. Do not reopen held material, infer
absence from incomplete searches, incur costs, or submit records requests.

| ID | Case | Bounded continuation | Ref | Size |
| --- | --- | --- | --- | --- |
| T-103 | C | Continue T-094's unresolved audit-name identity comparison using independently safe official identity evidence; T-103 and the T-114 continuation ended without resolving the match. | FR-03, FR-04, FR-13, FR-20 | M |
| T-114 | C | Continue T-103's identity comparison using safe official organizational sources only; sitting ended without resolving identity; held police/parent-board material remains closed. | FR-03, FR-04, FR-13, FR-20 | M |
| T-104 | C | Metadata-only safety assessment of T-095 procurement entry points ended; official calendar/awards links and external Bid Express portal identified; no child destination opened. | FR-05, FR-06, FR-13, FR-20 | M |
| T-105 | D | T-097 agency-specific use/access continuation timebox ended; agency-specific topics remain unchecked and the separately held source/results page remains closed. | FR-04, FR-05, FR-13, FR-20 | M |
| T-106 | D | Selected Directive 2022-12 passages checked; sitting ended, but current status, effective scope, and local implementation remain unverified; T-116 official index fetches returned HTTP 403. | FR-05, FR-06, FR-13, FR-20 | M |
| T-107 | E | Official state-source searches ended with statewide program descriptions only; Cranford-specific use/access remain unchecked and the held police-page index stays closed. | FR-04, FR-05, FR-13, FR-20 | M |
| T-108 | B | Sitting ended after statewide directive context and an unrelated policy-index check; agency-specific data handling and oversight remain incomplete; held result closed. | FR-05, FR-06, FR-13, FR-17, FR-20 | M |
| T-109 | A | Sitting ended with agenda items and no verified final action; T-117 found only minutes metadata, so adoption, payment, installation, and current inventory remain unverified. | FR-05, FR-06, FR-13, FR-17, FR-20 | M |
| T-110 | C | Sitting ended after official police-page request returned HTTP 403; T-118 found only statewide audit material and no case-specific outcome. | FR-05, FR-06, FR-13, FR-17, FR-20 | M |
| T-115 | C | T-095/T-104 procurement continuation ended at the source-safety check; no search or record inspection; official calendar interface has broad description/location/contact fields, awards page and Bid Express remain unopened. | FR-05, FR-06, FR-13, FR-20 | M |
| T-116 | D | Official directive-index search snippets did not surface a later ALPR directive; direct 2022-2026 index fetches returned HTTP 403, so current Directive 2022-12 status remains unresolved. | FR-05, FR-06, FR-13, FR-20 | M |
| T-117 | A | Official minutes search returned metadata only; the 11.6 MB meeting record was not opened, so item P 719 final action remains unverified. | FR-05, FR-06, FR-13, FR-17, FR-20 | M |
| T-118 | C | Official audit-release searches returned statewide snippets only; no NJ TRANSIT Police-specific finding established; audit PDF remains inaccessible under T-102. | FR-05, FR-06, FR-13, FR-17, FR-20 | M |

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
| T-094 source only | Reopen one withheld source and related index | Safety review of unrelated identifying information encountered in the source; other research may continue. | 2026-12-14 | Project owner and assigned human reviewer |
| T-098 source only | Reopen one withheld source and results page | Safety review of incident-level material displayed in a search snippet; other safe research may continue. | 2026-12-14 | Project owner and assigned human reviewer |
| T-100 index only | Reopen one withheld index | Safety review of an incident-specific lead that may contain excluded information; the lead was not opened and other research may continue. | 2026-12-14 | Project owner and assigned human reviewer |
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
| T-011 | Approve and version the working-universe inclusion and agency-identity rules. | FR-02, FR-03, FR-14 | 2026-12-14 | Adopted under the owner's explicit delegation: state/interstate candidates require authoritative New Jersey role/jurisdiction evidence; version `NJ-ALPR-UNIVERSE-2026-12-14-v0.1` preserves all 350 source rows as `pending_review` because candidate identity, aliases, and final eligibility are not established. The private snapshot and source limitations remain outside the repository. Public status update in this PR; this is not human reviewer sign-off or a complete-universe claim. |
| T-075 | Approve priority reader questions, essential answer elements, and the bounded public-resource set. | US-10, FR-19 | 2026-12-14 | Under the owner's explicit delegation, a private decision adopted the priority questions, essential answer elements, bounded resource set, access/authority criteria, and exclusions. PR #27 recorded the public handoff; the private decision and source limitations remain outside the repository. This is not human reviewer sign-off or evidence of representative public demand. |
| T-012 | Confirm the M1 controlled vocabularies and evidence/source classification rules. | FR-05, FR-06, FR-14 | 2026-12-14 | Adopted under the owner's explicit delegation. Private dictionary records the specification's exact labels, the topic-specific source hierarchy, separate relationship/evidence/source-access/search states, and canonical county labels with source spellings retained. Public status update in this PR; no human reviewer sign-off is claimed. |
| T-079 | Compare approved resources against each priority question and classify the information gap. | US-10, FR-19 | 2026-12-14 | Private matrix classifies the gap as `SUPPORTED` within the bounded T-075 resource set because permitted official sources can be synthesized into a claim-attributed agency-level relationship view; ALPR-specific access remains “Not checked yet,” and Q2/Q3 remain partly answered or inconclusive. This is not evidence of representative demand, statewide coverage, or the absence of other resources. Public status update in this PR; private source matrix remains outside the repository. |
| T-080 | Approve a finite, versioned source/search matrix and the criteria for a completed search. | FR-14, FR-20 | 2026-12-14 | Adopted under the owner's explicit delegation as `NJ-ALPR-SEARCH-2026-12-14-v0.1`, applied to T-011 universe v0.1 and the T-012 dictionary. Private matrix contains 28 unique stable rows covering identity reconciliation, all 13 topics, and optional lead-only sources, with inclusion, exclusion, access, cost, and “Not located” gates. Public status update in this PR; no human reviewer sign-off or complete-universe claim. |
| T-013 | Create and review one complete sample agency/source/fact record against the agreed data rules. | FR-04, FR-05, FR-13, FR-14, FR-20 | 2026-12-14 | Private sample has one status for each of the 13 topics, separate relationship/evidence states, atomic source-linked claims and locators, and SearchRun references to matrix rows and T-011 v0.1. Historical runs are explicitly retrospective/incomplete; no “Not located” result, candidate inclusion, or complete-universe claim is made. Fresh extraction remained unavailable under the research provider's usage limit; verify sources before publication. Public status update in PR #33; no human reviewer sign-off. |
| T-076 | Define the minimum v1 report/explainer inventory and acceptance criteria. | US-07, FR-12, FR-16 | 2026-12-14 | Adopted under the owner's explicit delegation. Private inventory requires a statewide ALPR rules explainer and methods/coverage page; standalone statewide findings and supplemental-topic reports are deferred until evidence and scope support them. The report index is required as an interface, but is not itself a report. Public status update in PR #34; this is not human reviewer sign-off or publication approval. |
| T-077 | Define private research-data handling, personal-information minimization, host disclosure, release checks, and incident response. | FR-17, Infrastructure | 2026-12-14 | Private procedure establishes handling boundaries, stop/escalation rules, source-link withholding, release checks, host-disclosure approval, and coordinated current-content/history/cache remediation. It does not claim complete erasure from forks/caches or authorize public release. Public status update in PR #35; this is not human reviewer sign-off or host approval. |
| T-078 | Record measurable accessibility, browser/viewport, and performance acceptance criteria. | US-01, US-02, Infrastructure | 2026-12-14 | Adopted under explicit delegation as `NJ-ALPR-QUALITY-2026-12-14-v0.1`: WCAG 2.2 AA, current-stable browser families/version-at-test rules, responsive viewports, 3.0-second full-dataset readiness over 10 cold runs, and 200 ms p95 search/filter response over 20 warm interactions under recorded conditions. These are acceptance targets, not passing results. No full-dataset tests have been run; verify the official W3C reference before testing, and retain human review before interface acceptance. |
| T-087 | Reconcile one bounded batch of candidate agency identities. | FR-02, FR-03, FR-20 | 2026-12-14 | Private v0.2 snapshot preserves all 350 v0.1 rows, with one source-supported provisional inclusion and 349 pending; v0.1 remains unchanged. The private note records source/locator, identity rationale, search runs, and access limits. Audit-only source coverage and matrix applicability remain unresolved; T-014 remains `UNRESOLVED`. No human review or completeness claim. Actual effort was not reliably measured. |
| T-088 | Reconcile one bounded batch of audit-source candidates against the working snapshot. | FR-02, FR-03, FR-20 | 2026-12-14 | Private v0.3 snapshot preserves the 350 earlier rows and adds one audit-source candidate: two candidates are provisionally included and 349 remain pending. The private note records identity evidence, source runs, direct-access limits, and unchecked remainder. T-014 remains `UNRESOLVED`; no human review or completeness claim. Actual effort was not reliably measured. |
| T-089 | Decide search-matrix applicability to the updated universe version. | FR-14, FR-20 | 2026-12-14 | Adopted matrix `NJ-ALPR-SEARCH-2026-12-14-v0.2` as the unchanged 28 T-080 rows plus a private applicability overlay binding universe v0.3. Prior matrix, universe snapshots, and incomplete historical runs remain unchanged; no search was completed by rebinding versions. No human reviewer sign-off or publication approval. |
| T-090 | Continue a bounded audit-source candidate comparison. | FR-02, FR-03, FR-20 | 2026-12-14 | Compared nine audit-source entries: six had one same-name prior candidate and three had no exact-name candidate. Private v0.4 preserves prior rows and adds three pending candidates, for two included and 352 pending. Matrix v0.3 binds the unchanged rows to v0.4; earlier runs remain incomplete. The remaining audit entries are unchecked by this batch; no identity or completeness claim. Actual effort was not reliably measured. |
| T-091 | Continue a bounded audit-source candidate comparison. | FR-02, FR-03, FR-20 | 2026-12-14 | Compared the next 20 audit-source entries: three had one same-name prior candidate and 17 had no exact-name candidate. Private v0.5 preserves prior rows and adds 17 pending candidates, for two included and 369 pending. Matrix v0.4 binds the unchanged rows to v0.5; earlier runs remain incomplete. The remaining audit entries are unchecked by this batch; no identity or completeness claim. Actual effort was not reliably measured. |
| T-092 | Continue a bounded audit-source candidate comparison. | FR-02, FR-03, FR-20 | 2026-12-14 | Compared the remaining 494 parsed audit-extraction entries: 167 had one same-name prior candidate and 327 had no exact-name candidate. Private v0.6 preserves prior rows and adds 327 pending candidates, for two included and 696 pending; matrix v0.5 binds the unchanged rows to v0.6. All 523 parsed entries have provisional cross-references, not independently verified source coverage or identity decisions. Actual effort was not reliably measured. |
| T-014 | Record the M1 decision on the pilot and approved build scope. | US-08, US-09, US-10 | 2026-12-14 | `GO` recorded privately under delegated owner authority: T-079's bounded gap is supported, the provisional source-defined universe and required research/privacy/quality decisions are recorded, and two pilot identities have source support. M2 and approved build work may proceed under Plan dependencies; 696 candidates remain pending and source access is limited. This is not human reviewer sign-off, complete-universe coverage, calendar feasibility, expense approval, or public-release authorization. |
| T-093 | Verify a bounded batch of potential additional pilot agency identities. | FR-02, FR-03, FR-20 | 2026-12-14 | Checked three candidates against official identity pages and the saved ownership-source extraction. Private v0.7 preserves 698 rows with five provisionally included and 693 pending; matrix v0.6 binds the unchanged rows to v0.7. A potential duplicate remains pending, and source access and other candidate identities remain unresolved. No ALPR relationship, complete-universe, human-review, or release claim follows. Actual effort was not reliably measured. |
| T-020 | Select up to three additional, varied pilot agencies from the accepted working universe. | FR-02, FR-03, FR-14 | 2026-12-14 | Selected three source-supported provisional cases alongside the two M0 cases and documented their varied evidence conditions and limitations privately. T-094–T-102 are separate case/topic research tasks. No pending candidate was selected; possible duplicates and source access remain unresolved. Selection is not a representative-sample, human-review, expense, or release decision. |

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
- [ ] Every `Now` item fits the authorized milestone and traces to a spec ID or is marked `Infrastructure`
- [ ] The top `Now` item is the most valuable next action; blocked dependencies are visible
- [ ] No task says only “research”; each has a concrete deliverable
- [ ] Finished work moves to `Done` with its date and PR number when available
- [ ] Blocked items have a responsible person/role and an identified date
- [ ] Handoff record has the current owner, output location, next action, blockers, and time spent
- [ ] New ideas from the week are in `Later`, not silently in `Now`
