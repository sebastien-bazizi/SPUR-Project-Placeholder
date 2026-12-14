# PLAN: New Jersey License-Plate Camera Research Guide (working title)

> **Purpose of this document:** decide *how* and *in what order* the specification gets built.
> **Input:** `SPECIFICATION.md` v0.2.1 (Draft).
> **Companion:** `BACKLOG.md` will hold granular, changing tasks.
> **Rule:** describe the approach and decisions; implementation details belong here only
> when they help someone carry out the work.

| Field | Value |
| --- | --- |
| Status | `Draft` |
| Spec version | 0.2.1 |
| Author | Not specified |
| Reviewer(s) | Not specified |
| Last updated | 2026-12-13 |

> **Documented timeline, not a capacity commitment:** the supplied email thread starts
> with a fall-semester kickoff on September 28, 2026 and schedules a final semester
> discussion session for December 14, 2026: 77 days, or 11 weeks. The thread gives no
> committed project hours per week or post-semester delivery date. This is an 11-week
> semester window, not a year-long schedule; do not infer a weekly allocation from
> personal availability windows. The
> estimates below are rough person-hour planning ranges, not a claim about available
> capacity; recalibrate them from M0/M2 actuals. No overall budget ceiling has been set
> and no expense is pre-approved.
> The concept and specification also remain drafts, so this plan is not authorization to
> spend money, publish research, or begin a public launch.

## 1. Approach in one paragraph

The first milestone attacks the riskiest project assumption: that a defensible, bounded
agency universe and useful agency-level evidence can be assembled from public sources
within the owner's actual capacity. M0 will both publish the existing minimal page to a
verified production URL and run a bounded research-feasibility test: reconcile the latest
state ownership and audit lists against a chosen official agency source, then time a
documented topic sweep for two contrasting agencies. Use those observed results to show
the candidate universe, unresolved gaps, likely effort, and any cost exposure; do not
proceed to a statewide commitment if the evidence does not support feasibility. M1 then
compares existing resources against owner-approved reader questions, sets the minimum
report inventory, and resolves research, evidence, privacy, accessibility, and performance
acceptance rules. Only after those gates pass should the pilot expand and a static site be
implemented using ordinary browser technologies and version-controlled JSON; the
proposed design needs no server, database, visitor sign-in, or paid service. The supplied
semester timeline informs an iterative, demo-oriented workflow and gives an 11-week
historical project window, but it does not establish weekly work hours or a post-semester
delivery date.

## 2. Technical decisions

The following are proposed choices for human review, not approved project decisions.
Resolve the relevant specification open questions before implementation depends on them.

| # | Decision | Chosen option | Why | Alternatives rejected |
| --- | --- | --- | --- | --- |
| D-01 | Hosting and publishing | Provisionally, GitHub Pages publishing from `main` and `/docs` | The repository already has a `docs/index.html`; publishing it from a branch folder is the shortest path to testing a real production URL. GitHub documents this option and automatic publication from the configured source. Verify permissions, repository visibility/plan, actual URL, and deployment in M0. [Publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) | A new hosting provider or custom domain adds accounts, setup, and potentially recurring cost without being required by the specification; GitHub Actions adds workflow configuration the initial static site does not need. |
| D-02 | Browser technology | Plain HTML, CSS, and JavaScript; no framework or compile/build step | The specified reader experience is a public, read-only directory and pages. Native browser features keep setup and maintenance small and avoid dependencies. | React/Vue or a site generator would add packages and a build pipeline before there is a demonstrated need. Reconsider only if measured complexity justifies it and the owner approves. |
| D-03 | Public research data | Version-controlled JSON files under `docs/data/`, validated before release | Static JSON can represent agencies, topic statuses, atomic claims, claim-specific source locators, search records, and citations without an API or database. It can be reviewed in Git and served with the site. Keep the public release dataset separate from any private research notes; never commit notes or sensitive operational ALPR data. | A database or hosted API adds infrastructure, accounts, security responsibilities, and cost. CSV alone is less convenient for linked claims, locators, sources, and the interface; a CSV download is not required unless OQ-07 is approved. |
| D-04 | Authentication and editing | No visitor accounts; public pages are read-only. Maintainers edit files through reviewed Git changes. | Matches the specification's public read-only experience and avoids collecting personal information or operating an account system. | Login, comments, submissions, and an administrative dashboard are explicitly outside v1 and add security and privacy work. |
| D-05 | Testing | Use manual browser acceptance checks plus a dependency-free dataset validator before release. Validate required entities/fields, unique IDs, references, one topic status per agency, claim-level citations, and complete SearchRuns for “Not located” statuses. | These checks directly cover the published research contract without a package or service; human review still checks source meaning and privacy. | A paid testing service or new dependency is not justified before evidence of need and owner approval. Unrecorded manual-only checks are rejected. |
| D-06 | Page structure | One directory view plus reader-facing profile, comparison, report, methods, and glossary views; keep profile navigation compatible with static hosting | Provides the screens the specification requires without a server-side router. Confirm the final URL and navigation behavior in M1 before population. | Separate applications/services for each page create unnecessary deployment and maintenance work. |
| D-07 | External services and spending | No new paid service, account, API, or records request without a written purpose, cost estimate, fallback, and owner approval | The specification says no spending is pre-approved even though no fixed cap was set. Public sources and local tools are the first choice. | Assuming a free tier will remain suitable, or incurring a records-request or hosting charge without approval, is not acceptable. |
| D-08 | Accessibility, browser, and performance acceptance | In M1, obtain owner/reviewer approval for the accessibility conformance target and test scope, supported browser/version and viewport matrix, and numeric performance threshold with reproducible dataset/device/network conditions. Implement only after these are recorded; test against the complete release data before acceptance. | The specification requires these choices to be testable but leaves their values to the owner/reviewer. Recording them before interface work prevents late assumptions and makes failures measurable. | Inventing a threshold, claiming conformance from informal keyboard checks, or testing only an empty/small dataset is rejected. |

## 3. Architecture

```text
Maintainer
   |
   | reviewed Git change to main
   v
Repository: docs/
   |-- static pages, styles, and browser script
   |-- public JSON research dataset
   `-- report and methods content
   |
   | GitHub Pages publishes main/docs
   v
Reader's browser
   |-- renders pages and profiles
   |-- searches and filters public agency records
   `-- compares records and follows citations to external sources
```

No application server, database, visitor account, analytics, or external API is proposed.
The published pages and data are public; do not put credentials, private working notes, or
excluded ALPR operational information in the publishing folder or any public commit.
Changes reach production only after a maintainer checks the diff and the acceptance
checklist, then merges the reviewed change to `main`.

| Component | Responsibility | Notes |
| --- | --- | --- |
| `docs/index.html` and other public pages | Render project overview, directory, profiles, reports, methods, and glossary | Use semantic HTML; each view needs its specified empty/error states. |
| `docs/styles.css` | Responsive layout, readable typography, focus indicators, and status presentation | Status must not be conveyed by colour alone. |
| `docs/app.js` | Load released public JSON and implement search, filters, profile navigation, and comparison | No network calls beyond loading this site's own files and opening cited public sources. |
| `docs/data/` | Released agency, topic, claim, search, and source records | Validate required fields, references, topic coverage, claim-level citations, and search completion before release. Do not store research notes here. |
| `docs/reports/` and methods/glossary content | Publish cited explainers, research limits, definitions, and update information | Every public factual claim follows the specification's evidence and citation rules. |
| GitHub Pages | Serve the committed static release at the public URL | Publishing availability and settings must be confirmed in M0; do not assume the site is already live. |

## 4. Repository layout

Keep the current project documents and minimal `docs/` starter. Expand only when each
directory has an actual use:

```text
repo/
├─ README.md
├─ CONCEPT-IDEA.md
├─ SPECIFICATION.md
├─ PLAN.md
├─ BACKLOG.md                 # create after plan review
├─ docs/
│  ├─ index.html              # project overview/directory entry
│  ├─ styles.css
│  ├─ app.js
│  ├─ data/
│  │  └─ agencies.json        # released, source-linked research records
│  ├─ reports/
│  ├─ methods.html
│  └─ glossary.html
└─ .github/
   └─ copilot-instructions.md
```

The precise split of page files is a working proposal; do not create empty files solely to
match this diagram. Research working notes, credentials, request correspondence, and
excluded operational data must not be copied into `docs/` or committed.

## 5. Milestones

The supplied thread records a fall-semester project from the September 28, 2026 kickoff
through the December 14 final discussion session, an 11-week historical window. This
does not establish weekly work hours or a post-semester delivery date. M0 is the first
evidence-gathering milestone after approval; M3 effort depends on the agency universe
and measured research time. Do not assign calendar weeks until the owner confirms the
remaining schedule and focused hours available.

| # | Milestone | Demonstrable outcome (under one minute) | Covers | Sequence / buffered effort |
| --- | --- | --- | --- | --- |
| M0 | Production deployment and feasibility gate | Open the verified production URL, then show a one-page feasibility readout: the reconciled *candidate* agency universe from named official lists, two contrasting agency cases with a timed, source-linked assessment of every common topic, open coverage/cost gaps, and a buffered forecast. Compare it with owner-confirmed remaining capacity if available; otherwise mark statewide feasibility `UNRESOLVED`. This tests the central assumption first; it does not claim statewide completion. | Deployment prerequisite; evidence for US-03, US-05, US-08, US-09 | First approved work block; 30–42 buffered person-hours |
| M1 | Product-gap review, report scope, research/privacy rules, and pilot authorization | Show the dated resource-to-reader-question comparison, minimum approved report inventory, approved finite research matrix and data dictionary, a complete sample with atomic claims and search runs, privacy/release procedure, measurable accessibility/browser/performance acceptance criteria, cost checkpoints, and a written decision on whether the product gap is supported and the expanded pilot is approved. M1 `GO` authorizes M2 only; it is not a statewide feasibility decision or production-build commitment. | US-05, US-08, US-09, US-10 | After M0; 30–52.5 buffered person-hours |
| M2 | Expanded research pilot and calibrated estimate | Show up to five varied agency profiles, each with a status for every required topic and traceable sources; update the per-agency estimate using measured M0/M2 effort and record the final capacity-based T-028 decision before M3/M4. | US-03, US-04, US-05, US-08, US-09 | After M1 pilot authorization; 30–54 buffered person-hours |
| M3 | Statewide research corpus | Open the structured release dataset and inspect one source-linked agency record, showing the coverage limits and separate ownership/use/access/audit facts. All included agencies have a profile and a status for every common topic. | US-03, US-04, US-05, US-08, US-09 | Only after T-028 `GO`; 6–12 buffered hours per additional agency |
| M4 | Public directory and comparison | On the deployed site, search for an agency, apply and clear filters, open a profile, and compare at least two agencies without a score; demonstrate each required empty/error state using an appropriate test record. | US-01, US-02, US-03, US-04, US-05, US-06, US-08 | Only after T-028 `GO`; 39–66 buffered person-hours |
| M5 | Reports, quality review, and v1 release | In under a minute, show the approved statewide rules explainer and report inventory, methods/coverage, glossary, claim-level citations, and passing accessibility, browser, performance, privacy, and error-state checks on the production URL; confirm the directory, profiles, filters, and comparison remain available. | US-01, US-02, US-03, US-04, US-05, US-06, US-07, US-08, US-09, US-10; all Must | After M3 and M4; 39–67.5 buffered person-hours |

**Milestone demo rule:** each demo uses a live local or production page and a short
script/checklist. A slide, mockup, or claim that a feature works does not count in place of
the working outcome. M0 must include both a real production deployment and the bounded feasibility test; later
previews may be local until reviewed.

## 6. Sequence and dependencies

```text
Human review of concept + specification + plan
                    |
                    v
M0: publish + test statewide research feasibility
                    |
                    v
M1: product/research gate; GO authorizes M2 pilot only
                    |
                    v
M2: expanded pilot -----> calibrate effort and update backlog
          |
          v
T-028: final capacity-based go / revise / stop gate
          |
          ├── GO ──> M3: statewide research
          └── GO ──> M4: directory and comparison implementation
                    \         /
                     v       v
                 M5: review and v1 release
```

- Human approval of the concept and specification blocks M1 and any claim that the
  specification is the approved source of truth.
- M0 needs repository administrator access to enable Pages and a successful public
  deployment. Request/confirm this at the start of M0. If access or eligibility fails,
  stop and ask for approval before choosing another host or incurring cost.
- M0's research test must name the exact state lists and official agency source checked,
  record their date/version and reconciliation, and complete a bounded topic sweep for two
  contrasting agency cases. Prefer one named in the current ownership report and one
  named in the audit list but not the ownership report; if that contrast is unavailable,
  document the alternative and why it tests a different evidence condition. Before
  searching, define safe handling and direct-link withholding rules in T-015; do not copy
  excluded details into notes. Track actual time by agency and topic. Mark only genuinely
  searched topics “Not located”; mark the rest “Not checked yet.” The readout must include
  the working candidate list, unmatched names/discrepancies, source search log, time per
  agency/topic, buffered remaining-work forecast, known fee exposure, and unresolved
  questions. Stop before a records request or other fee and present an estimate for
  approval.
- At the end of M0, compare the buffered estimate for remaining research and delivery with
  the owner's explicitly confirmed remaining hours and schedule, if provided. Record
  `GO`, `REVISE`, `STOP`, or `UNRESOLVED` with the evidence and reason. `GO` may authorize
  only the next approved planning step; it must not imply statewide feasibility unless
  the scope has a defensible working universe, the remaining-work forecast fits
  owner-confirmed capacity, and no unapproved cost is required. If capacity is unknown,
  statewide feasibility is `UNRESOLVED`. `REVISE` means
  resolve a specific method/scope issue and rerun the
  affected part of the test before implementation; `STOP` means evidence shows the current
  approach cannot meet the assumed constraints. The overall statewide feasibility remains
  conditional until the working-universe count, pilot-calibrated per-agency effort, and
  owner-confirmed remaining capacity are known; do not describe the project as feasible
  based on an assumed schedule.
- M1 `GO` authorizes only the expanded pilot (M2). It requires a supported resource gap,
  a defensible provisional universe, approved research/privacy/quality rules, and explicit
  approval of the pilot's estimated 30–54 buffered person-hours; it does not authorize
  statewide research or the full interface build.
- M1 must settle or explicitly document the agency-universe method, field vocabularies,
  source quality rules, records-request trigger, reader-question/resource comparison,
  minimum report inventory, safe research/release procedure, and measurable interface
  acceptance targets. If the owner has not approved the required accessibility, browser,
  and performance test conditions, interface implementation is blocked. Until OQ-02/OQ-03
  are resolved, use “working universe” and do not claim completeness.
- M2 must finish before committing to M3's duration or starting M4 implementation. Track
  actual time for each pilot agency and topic; revise M0 estimates based on M2 evidence.
  At T-028, calculate the remaining-work forecast using the approved universe size,
  observed pilot rate, and 50% buffer. Only a final `GO` against owner-confirmed
  remaining capacity authorizes M3 and M4. If capacity or the post-semester schedule is
  unknown, record `UNRESOLVED`; do not substitute a guessed weekly commitment. A `REVISE` decision
  requires a documented retest; a `STOP` decision blocks statewide implementation.
  M4 cannot be accepted until populated data passes release checks and the interface
  preserves every evidence status.
- M5 depends on M3's reviewed research and M4's tested public experience. It also needs
  completed checks against the M1-approved accessibility, browser, and performance
  criteria, the final public name, and cost review.
- **Before scheduling work after the semester session:** ask the owner to confirm the
  intended post-December 14, 2026 delivery window, available focused hours per week, and
  reviewer. The December 14 email describes a final session to discuss work and learning;
  it does not set a product-release deadline or state a weekly project allocation. Until
  those inputs are supplied, estimate effort in person-hours only and leave calendar
  feasibility unresolved.
- **Before any expenditure or records request:** present purpose, amount/range, alternative,
  and fallback to the owner; wait for explicit approval. Review at M0 before any potentially
  billable setup, at M1, after each research tranche, before any fee-based request/service,
  and before build/hosting or publication costs.

## 7. Environments and deployment

| Environment | URL | Deployed from | Who can deploy |
| --- | --- | --- | --- |
| Local preview | Browser-opened local files or a local static preview; exact method to be set in the backlog | Working copy | Maintainer |
| Production (proposed) | Expected project-site form: `https://sebastien-bazizi.github.io/SPUR-Project-Placeholder/`; actual URL is **unverified** and must be copied from repository Settings → Pages after M0 | `main` branch, `/docs` folder | Repository maintainer with permission to merge to `main` and configure Pages |

GitHub documents the project-site URL form as
`https://<owner>.github.io/<repositoryname>` and supports publishing from a branch folder
such as `/docs`. Confirm the live URL in repository Settings → Pages; repository visibility,
account plan, and permissions can affect whether this proposed setup is available. See
[GitHub Pages project sites](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#types-of-github-pages-sites)
and [publishing from a branch](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

**Deployment steps (proposed):**

1. In M0, a repository administrator checks whether Pages is available and enables
   publishing from `main` and `/docs`; confirm the actual URL and visit it from a
   non-editor browser session.
2. Make changes locally. Check the changed files, links, data validation, exclusions, and
   acceptance checklist; preview before asking for review.
3. Open a pull request. Read the full diff, run the applicable checks, and have a human
   review it. Never put secrets, private notes, reader data, or operational ALPR data in
   the public tree.
4. Merge the reviewed change to `main`. With branch publishing, GitHub Pages publishes
   changes from the configured source; wait for deployment to complete.
5. Visit the production URL and check the changed flow, citations, mobile layout, and
   relevant empty/error state. If it is broken, correct it promptly or roll back through
   a new reviewed change; do not call the release done until verified live.

No custom domain, separate deployment service, analytics, or paid build step is planned.

## 8. Quality bar

- **Definition of ready:** a backlog item has a specification requirement or an explicitly
  approved plan task, testable acceptance criteria, known dependencies, and a privacy/cost
  check where relevant. A research task also names the agency/topic, repositories/search
  scope, and evidence status it must produce.
- **Definition of done (per item):** the agreed behavior is implemented or the research
  record is complete; applicable acceptance criteria pass; the diff has been reviewed;
  no secret, private note, excluded operational data, or unsupported claim is introduced;
  the change is merged; and, for public changes, the production result has been checked.
- **Research quality:** exactly one summary fact/status exists for each common topic per
  agency in the released universe. Every factual assertion maps directly to its source
  record(s) and a claim-specific pinpoint locator or an explicit reason one is unavailable;
  search gaps map to required completed SearchRuns and checked dates. Conflicts remain
  visible. Missing evidence is never treated as proof of absence.
- **Dataset validation:** validate each agency record against the data contract as it is
  completed: required fields, one topic status per agency-topic, valid claim/source/locator
  references, and completed SearchRuns for every “Not located” status. Before release,
  confirm every agency check passed and check global ID uniqueness/cross-record references.
  Manual validation is the baseline; propose a dependency-free validator only if the pilot
  shows repeatable errors and the owner approves. Do not describe manual checks as
  automated.
- **Manual checks:** test all Must acceptance criteria, keyboard and focus order, labels
  and instructions, announced result/error updates, reflow/zoom, status text without
  colour, each approved browser/viewport, source links/access status, search
  OR-within-group and AND-across-groups behavior, empty/no-match/load-error states,
  comparison with missing/conflicting data, privacy checklist, and the production URL.
  Record steps, expected/actual results, versions, and failures in the backlog or release
  checklist.
- **Performance:** use the exact numeric threshold and repeatable conditions approved in
  M1; measure the complete release dataset on the approved device/browser/network setup
  and record the result. A failed target blocks acceptance until corrected or formally
  changed by the owner.
- **Accessibility:** use the conformance target and test scope approved in M1. Record
  pass/fail for every required interaction and do not claim formal conformance without
  review appropriate to that target. A failed required check blocks acceptance.
- **Human review:** review the concept, specification, this plan, the final research
  methodology, and the live v1 before calling the project approved or complete. AI output
  and all factual citations require human verification.

## 9. Risks

| # | Risk | Likelihood | Impact | Mitigation | Trigger to act |
| --- | --- | --- | --- | --- | --- |
| R-01 | **Central assumption: public sources can support a defensible statewide research corpus within the owner's capacity** | High | Critical | In M0 reconcile named state/agency lists and fully time a two-agency topic sweep; project remaining hours with a 50% buffer; compare with explicitly owner-confirmed remaining capacity; if capacity is unknown, record statewide feasibility as `UNRESOLVED`; recalibrate after M2 before statewide implementation. | Candidate universe and calibrated remaining-work estimate exceed confirmed capacity, capacity is not provided, or source lists cannot support a defensible working universe |
| R-02 | GitHub Pages cannot be enabled with the current repo/access/visibility setup | Medium until checked | High | Verify permissions and publish the existing `docs/` page in M0; do not choose a paid fallback without approval. | No successful production URL during M0 |
| R-03 | Statewide records research takes longer or costs more than expected | High | High | Pilot representative agencies; time each topic; reassess after each tranche; estimate and obtain approval before fees; never silently drop statewide coverage. | Pilot exceeds its estimate by 50%, or a fee is proposed |
| R-04 | A source is inaccessible, removed, or misrepresented | Medium | High | Preserve identifying citation and access status; corroborate important claims; distinguish attributed claims from findings. | A material claim has no accessible confirming source |
| R-05 | Public release exposes sensitive operational information or overstates a claim | Low/Medium | Critical | Exclude plate reads, movement histories, case identifiers, exact camera locations, private notes, and unsupported legal/performance claims; require a pre-release review. | Any proposed release includes excluded data or an uncited factual claim |
| R-06 | Interface or data behavior hides unknowns or filters imply false absence | Medium | High | Test every evidence label and filter against explicit fixtures; show matching topic/status; keep absence distinct from “not located.” | A missing fact is omitted, rendered as a negative, or silently filtered away |
| R-07 | No post-semester work window or weekly allocation is established, so a calendar schedule could be misleading | High | High | Use the September 28–December 14, 2026 thread dates only as the 11-week fall-semester context; record the post-semester window and available hours with the owner at T-001; until then report person-hours and keep calendar feasibility `UNRESOLVED`. | A delivery date is proposed without a confirmed work window or the estimated work exceeds confirmed capacity |
| R-08 | Scope expands during implementation | Medium | Medium/High | Put new ideas in `BACKLOG.md` under Later; preserve Must requirements and require owner approval for scope changes. | A new feature appears during a milestone |
| R-09 | Static JSON or directory performance becomes inadequate at full scale | Low/Medium; unmeasured | Medium | Measure with the full release dataset on mobile; simplify rendering first; revisit architecture only with evidence and approval. | Agreed mobile-load target fails on the full dataset |
| R-10 | Required checks fail late or the public deployment differs from local preview | Medium | High | Deploy M0 first; use small reviewed changes; test the production URL after each release. | A Pages deployment fails or production behavior differs from acceptance checks |
| R-11 | Existing resources already answer the selected reader questions, so a separate product gap is unsupported | Medium | High | Complete FR-19's bounded, cited resource comparison in M1; do not treat local meeting reports as representative demand; record supported/unresolved/unsupported and stop or revise if unsupported. | M1 review finds no distinct gap or cannot verify the resource comparison |
| R-12 | Accessibility, browser, and performance expectations are approved too late or cannot be met | Medium | High | Approve measurable targets and test conditions in M1 before interface implementation; use them in design and release checks. | A target is missing at M1, or a prototype fails any required check |
| R-13 | Research notes or linked source pages expose sensitive or excluded operational details | Low/Medium | Critical | Establish the private research location in T-016 and approve M0 safe-handling/direct-link rules in T-015 before searching; complete T-077's release/incident procedure in M1; inspect every changed file and destination link before commit/release. | An excluded detail is discovered in notes, Git history, or a proposed public link |

## 10. Rough effort and schedule

The estimates below are **rough person-hours**, not measured project history. They use a
single-maintainer estimation model and assume no stakeholder interviews, public-source
desk research, no paid services, and no records-request fees. The thread does not state
the maintainer's experience or available work hours. The number of eligible agencies is
not yet known, so a single total would be misleading. M2 calibrates the per-agency range;
replace it with observed effort before committing to M3 or M4.

| Milestone | Initial estimate (before buffer) | Estimate with 50% buffer | Sequence / schedule condition |
| --- | --- | --- | --- |
| M0 — deployment and two-agency feasibility test | 20–28 h | 30–42 h | First approved work block |
| M1 — resource/product review, research rules, and decision gate | 20–35 h | 30–52.5 h | After M0 |
| M2 — schema and expanded pilot (up to five agencies) | 20–36 h | 30–54 h | Only after M1 authorizes the pilot |
| M3 — remaining statewide research and profile validation | 4–8 h per additional agency, after pilot calibration | 6–12 h per additional agency | Includes three topic-group tasks plus that agency's data-contract review |
| M4 — directory, profiles, filters, comparison | 26–44 h | 39–66 h | Only after M2/T-028 final `GO`; then can overlap M3 |
| M5 — reports, accessibility, QA, release | 26–45 h | 39–67.5 h | After M3/M4; assumes the minimum report inventory described below |
| Fixed subtotal, excluding M3 research | 112–188 h | 168–282 h | Does not include remaining agencies beyond the up-to-five-agency pilot |

**Bottom-up M0 estimate:** T-002 (candidate-universe reconciliation and official source
assessment) is 2–4 h; T-003 (deployment) is 1–3 h; T-015 (case selection and protocol) is
2–4 h; T-004–T-009 are six topic-group assessments capped at 2 h each, or 12 h total; and
T-010 (readout and forecast) is 3–5 h. Total: 20–28 h before buffer. The topic caps are
ceilings, not proof the scope can be completed in the cap; unfinished work stays
“Not checked yet” and must be included in the feasibility decision.

**Bottom-up M1 estimate:** T-011 (inclusion rules) 2–3 h; T-012 (data/evidence rules)
2–3 h; T-080 (finite search matrix) 2–3 h; T-013 (sample-record review) 2–4 h; T-075
(approve reader questions/resource comparison boundary) 2–3 h; T-079 (complete the
resource comparison) 2–4 h; T-076 (report inventory and acceptance criteria) 2–4 h;
T-077 (privacy handling and incident/release procedure) 2–4 h; T-078
(accessibility/browser/performance acceptance criteria) 2–4 h; and T-014 (gate and
decision record) 2–3 h. Total: 20–35 h before buffer.

**M3 per-agency task model:** T-050–T-052 cover three topic groups, each capped at two
hours; T-082 adds 1–2 h to validate that agency's complete profile. Actual per-agency
effort therefore has a 4–8 h planning range before buffer. Split any group that cannot
finish its approved scope within its cap and keep unfinished topics “Not checked yet.”
Replace the range with observed pilot effort before scheduling statewide work.

**Semester-window workload check:** the thread's September 28–December 14 dates span 11
weeks. Completing only the fixed buffered work (168–282 hours) within that entire window
would require an average of about 15.3–25.6 focused hours each week, before adding
6–12 buffered hours for every additional agency after the pilot. This is a workload
calculation, not evidence that those hours were or are available; it also treats every
calendar week as productive. The window has now elapsed except for the final discussion
session, and the backlog records no project task as started or done. Therefore, the full
planned scope cannot credibly be scheduled into the remaining fall-semester time. Treat
the December 14 session as a progress/learning review unless the owner confirms a
specific deliverable deadline. Statewide feasibility remains `UNRESOLVED` until the
owner confirms a post-semester schedule and available hours, M0 establishes the working
universe, and M2 measures per-agency effort.

For any confirmed future window, calculate remaining buffered hours as
`fixed remaining hours + (additional agencies × observed buffered hours per agency)`.
If the owner confirms `H` focused hours per week, a first-pass duration is
`ceil(remaining buffered hours / H)` weeks, then add calendar time for review, approvals,
and milestone dependencies. Do not publish an agency-count capacity threshold until
both `H` and the approved working-universe count are known.

**Bottom-up M4/M5 estimate:** M4 allows 2–4 h for data-load states (T-053), 2–4 h for
search (T-054), 5–10 h for the five filter groups (T-055), 2–3 h for result controls
(T-056), 4–6 h for profiles (T-057), 4–6 h for comparison (T-058), 2–3 h for the
overview (T-061), 3–5 h for empty/error integration, and 2–3 h for responsive
integration/fixes: 26–44 h before buffer. M5 allows 2–4 h for methods/coverage (T-059),
5–8 h for the required statewide-rules explainer (T-060), 2–4 h for glossary (T-062),
1–2 h for the reports index (T-063), 1–3 h for final empty/error-state verification
(T-064), 2–3 h for privacy/cost release review
(T-067), 1–2 h each for four screen-group accessibility checks (T-065, T-069–T-071),
1–2 h for full-dataset performance (T-066), 3–5 h for an independent accessibility review
(T-073), 2–4 h for the approved browser/viewport matrix (T-074), 1 h for final naming
(T-072), and 2–4 h to publish and verify the release (T-083): 26–45 h before buffer. The
report estimate
assumes the minimum required explainer and index; if T-076 approves more report content,
re-estimate before the M1 gate. These are planning assumptions; the first working
interface and data review must replace them with observed effort before full implementation
is treated as feasible.

**Buffer calculation:** every buffered estimate is the initial estimate multiplied by
`1.5` (a 50% addition). For ranges, both endpoints are multiplied. For example, M0 is
`20–28 h × 1.5 = 30–42 h`. These broad estimates are planning assumptions, not measured
benchmarks. M0/M1 actual effort and M2 pilot results must replace them when available.

**Calendar calculation:** do not assume a weekly allocation or project duration.
Calculate the duration as `ceil(remaining buffered person-hours / H)` only after the
owner confirms `H` focused hours per week and the post-semester work window, then add
calendar time for review and dependency gates. If the Must scope does not fit the
confirmed window, present the conflict for an explicit time/scope decision. M0 must
happen first.

The supplied semester email timeline shows an initial project kickoff on September 28,
2026, a startup-guide orientation on October 6, subsequent experimentation/check-ins, an
in-person progress meeting on November 6, and a final discussion session scheduled for
December 14. These dates establish an 11-week semester activity window, not available
project hours or a post-semester implementation deadline. As of December 13, only one
day remains until that session; since the backlog records no project task as started, the
full planned scope is not a credible deliverable for that session. Use the session to
review progress and decide whether to approve a post-semester continuation.

## 11. What we will do if we run out of time

Preserve the specification's Must stories, statewide research intent, source traceability,
evidence statuses, and privacy restrictions unless the owner explicitly approves a
specification change. Cut in this order:

1. Defer optional visual polish, animations, nonessential illustrations, and advanced
   presentation refinements; keep a clear, accessible interface.
2. Defer extra filters beyond county, agency type, ALPR relationship, evidence status, and
   documented vendor; retain the required filters and accurate results.
3. Defer downloadable dataset exports unless OQ-07 is approved; retain the browsable
   directory dataset.
4. Keep comparison to the simplest two-or-more-agency side-by-side view; defer optional
   convenience features but retain the Must comparison and missing-status behavior.
5. Publish the required statewide rules explainer and a concise, source-linked report;
   move additional report topics to a later release.
6. If statewide research cannot be completed within the approved schedule, publish no
   claim of complete coverage and do not silently shrink the agency universe. Ask the owner
   to approve more time, a clearly labelled partial release, or a formal specification
   change before proceeding.
7. Keep records requests, paid research tools, custom domains, paid hosting, analytics,
   authentication, and a backend out of scope unless separately estimated and approved.

---

## Reviewer sign-off

- [ ] Every milestone ends in something demonstrable
- [ ] Every `Must` story from the spec appears in at least one milestone
- [ ] Technical decisions include reasons, not just choices
- [ ] Dependencies, the M0 risk test, and go/revise/stop triggers are explicit
- [ ] Risks have mitigations that are actually actionable
- [ ] The owner-confirmed post-semester schedule and available hours cover the
      agency-universe/pilot estimate, or the remaining scope is explicitly revised
- [ ] The "run out of time" cut list exists
- [ ] Hosting, data handling, and cost assumptions are reviewed

**Verdict:** `Approved` / `Approved with changes` / `Needs rework`

**Reviewer notes:**

> Confirm the post-semester work window, available focused hours, reviewer, and any
> separate product delivery date. The December 14, 2026 session is described in the
> thread as a final progress/learning discussion, not a product-release deadline. Verify
> the M0 production URL and GitHub Pages access; compare M0/M2 measured research effort
> and the approved working-universe size against confirmed remaining capacity before
> making a final go/revise/stop decision.
