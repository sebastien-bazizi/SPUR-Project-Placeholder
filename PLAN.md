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
| Author | Project prompter; public name not recorded |
| Reviewer(s) | Domain and technical reviewer roles; individual names and sign-off pending |
| Last updated | 2026-12-14 |

> **Documented timeline, not a capacity commitment:** the supplied email thread starts
> with a fall-semester kickoff on September 28, 2026 and schedules a final semester
> discussion session for December 14, 2026: 77 days, or 11 weeks. The thread gives no
> committed project hours per week or post-semester delivery date. This is an 11-week
> semester window, not a year-long schedule; do not infer a weekly allocation from
> personal availability windows. The
> estimates below are rough person-hour planning ranges, not a claim about available
> capacity; recalibrate them from M0/M2 actuals. The owner will confirm calendar feasibility
> and capacity at the end of the build, not as a prerequisite to starting approved work.
> No overall budget ceiling has been set
> and no expense is pre-approved.
> The concept and specification also remain drafts, so this plan is not authorization to
> spend money, publish research, or begin a public launch.

## 1. Approach in one paragraph

The first milestone establishes safe handling and runs a bounded research test: reconcile
the latest available state ownership and audit lists against a chosen official agency
source, then time a documented topic sweep for two contrasting agencies. M0 produces a
local preview, candidate-universe reconciliation, source/access gaps, observed effort, and
cost exposure; it does not require owner-confirmed weekly capacity or publicly deploy the
site. M1 compares existing resources against owner-approved reader questions, sets the
minimum report inventory, and resolves research, evidence, privacy, and release rules.
Once the product gap and required evidence/privacy decisions support continuing, M2
expands the pilot and implementation proceeds using static browser technologies and
version-controlled JSON. Cost approval, safe research, evidence-quality rules, and public
release/privacy decisions remain gates; unknown calendar capacity does not block approved
build work. The owner will assess actual calendar feasibility after the build. The
historical semester dates establish neither available work hours nor a product deadline.

## 2. Technical decisions

The following are proposed choices for human review, not approved project decisions.
Resolve the relevant specification open questions before implementation depends on them.

| # | Decision | Chosen option | Why | Alternatives rejected |
| --- | --- | --- | --- | --- |
| D-01 | Hosting and publishing | GitHub Pages is the proposed first host for full v1; the minimal M0 skeleton is already publicly served from this repository and returned HTTP 200 on 2026-12-14. This existing skeleton is not approval for a full public release or confirmation of the Pages configuration. | The public repository API reports this repository is public and has Pages enabled; settings, account plan, custom domain, and deploy permissions are not visible through the unauthenticated API. GitHub Docs checked 2026-12-14 say Pages is available for public repositories on GitHub Free; visitor IP addresses are logged and stored for security, but the cited page gives no retention duration. The cited Pages docs do not state a separate per-site charge. Obtain owner approval for a suitable host-level privacy notice before further product publication; do not incur any expense without prior owner approval. [Publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [Data collection](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection) | A different host or custom domain adds setup and may add recurring cost; choose an alternative only after cost, privacy practices, and publication behavior are reviewed and approved. |
| D-02 | Browser technology | Plain HTML, CSS, and JavaScript; no framework or compile/build step | The specified reader experience is a public, read-only directory and pages. Native browser features keep setup and maintenance small and avoid dependencies. | React/Vue or a site generator would add packages and a build pipeline before there is a demonstrated need. Reconsider only if measured complexity justifies it and the owner approves. |
| D-03 | Public research data | Version-controlled JSON files under `docs/data/`, checked against the manual T-082/T-083 acceptance checklists before release | Static JSON can represent agencies, public candidate dispositions, relationship states, topic statuses, atomic claims, claim-specific source locators, approved matrix summaries, and citations without an API or database. Publish only owner-approved correction summaries; keep detailed search logs, private working records, and decision references outside the public tree. Never commit sensitive operational ALPR data. | A database or hosted API adds infrastructure, accounts, security responsibilities, and cost. CSV alone is less convenient for linked records; a CSV download is not required unless OQ-07 is approved. |
| D-04 | Authentication and editing | No visitor accounts; public pages are read-only. Maintainers edit files through reviewed Git changes. | Matches the specification's public read-only experience and avoids collecting personal information or operating an account system. | Login, comments, submissions, and an administrative dashboard are explicitly outside v1 and add security and privacy work. |
| D-05 | Data validation | For v1, use the manual per-agency T-082 checklist and the release-wide T-083 checklist; do not require an automated validator | The backlog checklists name the fields, relationship/evidence states, candidate and matrix references, claim/source locators, required SearchRuns, and global IDs/cross-record references to check. This makes the v1 acceptance work explicit without adding a separate script and tool-maintenance task before actual corpus size and error patterns are known. Human review remains necessary for source meaning, attribution, privacy, and claim accuracy. | A dependency-free Node.js validator could catch repeated structural errors, but is not a v1 prerequisite. Reconsider it only if M0/M2 validation records show recurring structural errors; size the work and obtain owner approval before adding it. |
| D-06 | Page structure | One directory view plus reader-facing profile, comparison, report, methods, and glossary views; keep profile navigation compatible with static hosting | Provides the screens the specification requires without a server-side router. Confirm local route/base-path behavior in M1; verify the actual host URL before public deployment. | Separate applications/services for each page create unnecessary deployment and maintenance work. |
| D-07 | External services and spending | No new paid service, account, API, or records request without a written purpose, cost estimate, fallback, and owner approval | The specification says no spending is pre-approved even though no fixed cap was set. Public sources and local tools are the first choice. | Assuming a free tier will remain suitable, or incurring a records-request or hosting charge without approval, is not acceptable. |
| D-08 | Accessibility, browser, and performance acceptance | Record owner/reviewer-approved targets and test conditions in M1; do not accept the interface until those values are recorded and the complete release dataset passes | The specification requires testable values but leaves them to the owner/reviewer. Recording them in M1 guides design; implementation may proceed, but acceptance remains blocked until measurable criteria and results exist. | Inventing a threshold, claiming conformance from informal keyboard checks, or testing only an empty/small dataset is rejected. |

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
The selected host's own request processing is distinct from project-collected data. The
minimal M0 skeleton is already public on GitHub Pages; this does not approve full v1
publication. Before extending the public content or releasing v1, publish the
owner-approved notice about documented IP logging; do not claim a retention period that
the checked documentation does not provide.

| Component | Responsibility | Notes |
| --- | --- | --- |
| `docs/index.html` and other public pages | Render project overview, directory, profiles, reports, methods, and glossary | Use semantic HTML; each view needs its specified empty/error states. |
| `docs/styles.css` | Responsive layout, readable typography, focus indicators, and status presentation | Status must not be conveyed by colour alone. |
| `docs/app.js` | Load released public JSON and implement search, filters, profile navigation, and comparison | No network calls beyond loading this site's own files and opening cited public sources. |
| `docs/data/` | Reviewed release projection of agency, candidate, matrix, topic, claim, search, editorial-change, and source records | Validate required fields, unique IDs, references, topic coverage, claim-level citations, matrix-row search completion, and exclusions before release. Do not store private notes or decision references here. |
| `docs/reports/` and methods/glossary content | Publish cited explainers, research limits, definitions, and update information | Every public factual claim follows the specification's evidence and citation rules. |
| GitHub Pages | Proposed host for full v1; the minimal M0 skeleton is already live | Repository visibility and `has_pages` are verified from public metadata, but branch/folder settings, account plan, custom domain, and deploy permissions remain unverified. Resolve cost and the owner-approved host-level notice before extending public content or releasing v1. |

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
does not establish weekly work hours or a product delivery date. M0 is the first
evidence-gathering milestone after approval; M3 effort depends on the agency universe
and measured research time. Calendar feasibility remains for the owner's end-of-build
review and does not block approved build work.

| # | Milestone | Demonstrable outcome (under one minute) | Covers | Sequence / buffered effort |
| --- | --- | --- | --- | --- |
| M0 | Bounded evidence, handling, and cost baseline | Show a local preview and one-page feasibility readout: the reconciled *candidate* agency universe from named official lists, two contrasting agency cases with a timed, source-linked topic sweep, source/access gaps, cost exposure, and a provisional person-hour forecast. This tests research scope; it does not claim statewide completion or decide calendar feasibility. No public deployment is required at M0. | Evidence for US-03, US-05, US-08, US-09 | First approved work block; 30–42 buffered person-hours |
| M1 | Product-gap review, report scope, research/privacy rules, and pilot authorization | Show the dated resource-to-reader-question comparison, minimum approved report inventory, approved finite research matrix and data dictionary, a complete sample with atomic claims and search runs, privacy/release procedure, measurable accessibility/browser/performance acceptance criteria, cost checkpoints, and a written decision on whether the product gap is supported. If the evidence and required handling rules support continuing, M1 `GO` authorizes M2 and approved build work; no weekly-capacity confirmation is required to begin. | US-05, US-08, US-09, US-10 | After M0; 30–52.5 buffered person-hours |
| M2 | Expanded research pilot and calibrated estimate | Show up to five varied agency profiles, each with a status for every required topic and traceable sources; replace the initial per-agency estimate with measured pilot effort and document remaining unknowns, source gaps, and costs. The estimate informs the end-of-build owner review but does not gate M3/M4 on unknown calendar capacity. | US-03, US-04, US-05, US-08, US-09 | After M1 pilot authorization; 30–54 buffered person-hours |
| M3 | Statewide research corpus | Open the structured release dataset and inspect one source-linked agency record, showing the coverage limits and separate ownership/use/access/audit facts. All included agencies have a profile and a status for every common topic. | US-03, US-04, US-05, US-08, US-09 | After M2 and approved research rules; 10.5–12 buffered hours per additional agency |
| M4 | Public directory and comparison | On a local or approved preview, search for an agency, apply and clear filters, open a profile, and compare at least two agencies without a score; demonstrate loading, empty, and error states using appropriate test records. | US-01, US-02, US-03, US-04, US-05, US-06, US-08 | After M1 data-contract decisions and M2 sample; may overlap M3; 39–66 buffered person-hours |
| M5 | Reports, quality review, privacy-gated v1 release, and owner end-of-build review | Show the approved statewide rules explainer and report inventory, methods/coverage, glossary, claim-level citations, and passing accessibility, browser, performance, privacy, and loading/error checks. Public release occurs only after host, cost, privacy-disclosure, and publication checks are approved and the deployed URL is verified. Record the owner's calendar/capacity assessment after build work; it does not retroactively block approved build work. | US-01, US-02, US-03, US-04, US-05, US-06, US-07, US-08, US-09, US-10; all Must | After M3 and M4; 39–72 buffered person-hours |

**Milestone demo rule:** each demo uses a live local or production page and a short
script/checklist. A slide, mockup, or claim that a feature works does not count in place of
the working outcome. M0 uses local previews for new work; the initial minimal skeleton is
already public, but that does not constitute a v1 release or approve further publication.
Public v1 release belongs to M5 after host, cost, privacy-disclosure, and release decisions
are satisfied.

## 6. Sequence and dependencies

```text
Human review of concept + specification + plan
                    |
                    v
M0: safe setup + bounded research test
                    |
                    v
M1: product-gap and research/privacy decision
                    |
                    v
M2: expanded pilot -----> calibrate effort and update backlog
          |                              |
          v                              v
M3: statewide research      M4: directory and comparison build
          \                              /
           v                            v
           M5: quality, privacy-gated release, and owner end-of-build review
```

- Human approval of the concept and specification blocks M1 and any claim that the
  specification is the approved source of truth.
- M0 uses local previews for new work. The initial minimal skeleton is already live as
  recorded in Environments; that existing page is not a public v1 release or approval for
  additional publication. Check hosting eligibility/settings and identify cost, access,
  and host-level privacy requirements. GitHub Pages documentation checked 2026-12-14 says
  visitor IP addresses are logged and stored for security; the cited page does not specify
  a retention duration. Obtain owner approval for the host and notice before extending
  public content or releasing v1, and verify the actual URL and configuration.
- M0's research test must name the exact state lists and official agency source checked,
  record their date/version and reconciliation, and complete a bounded topic sweep for two
  contrasting agency cases. Prefer one named in the current ownership report and one
  named in the audit list but not the ownership report; if that contrast is unavailable,
  document the alternative and why it tests a different evidence condition. Before
  searching, define safe handling and direct-link withholding rules in T-015; do not copy
  excluded details into notes. Track actual time by agency and topic. Mark only genuinely
  searched topics “Not located”; mark the rest “Not checked yet.” The readout must include
  the working candidate list, unmatched names/discrepancies, source search log, time per
  agency/topic,   buffered remaining-work forecast, known fee exposure, and unresolved questions. Stop
  before a records request or other fee and present an estimate for
  approval. Record observed effort as planning evidence; do not compare it with guessed
  weekly hours.
- M1 `GO` requires a supported distinct resource gap, a defensible provisional universe,
  approved research/privacy/quality rules, and owner approval of any proposed costs. It
  authorizes M2 and the approved product build; it is not a claim that final calendar
  feasibility is known. If the resource gap is unsupported, stop or narrow only through
  an owner-approved concept/specification change; if inconclusive, document the gap and
  what bounded desk research would resolve it. Capacity uncertainty alone does not block
  M2, M3, or M4.
- M1 must settle or explicitly document the agency-universe method, field vocabularies,
  source quality rules, records-request trigger, reader-question/resource comparison,
  minimum report inventory, safe research/release procedure, and measurable interface
  acceptance targets. Record owner-approved accessibility, browser/viewport, and
  performance values and test methods in M1; these block interface acceptance until
  recorded and passed, but do not require waiting to begin approved implementation.
  Until OQ-02/OQ-03 are resolved, use “working universe” and do not claim completeness.
- M2 must finish before committing to M3's per-agency effort; it supplies the data sample
  for M4. Track actual time for each pilot agency and topic, then update the estimate and
  backlog. M3 and M4 proceed under approved scope, cost, privacy, and evidence rules;
  neither is gated on an owner-confirmed calendar or weekly allocation. A substantive
  research or privacy failure still requires the affected work to stop or be revised.
  M4 cannot be accepted until populated data passes release checks and the interface
  preserves every relationship and evidence status.
- M5 depends on M3's reviewed research and M4's tested public experience. It also needs
  completed checks against the M1-approved accessibility, browser, and performance
  criteria, the final public name, and cost review.
- **At the end of the build (T-028):** after the M3/M4 build outputs and measured effort are
  available, the owner records actual calendar feasibility/capacity and any maintenance
  commitment in the private decision record. The September 28–December 14, 2026 thread
  window is historical context only; it supplies no weekly allocation or release date.
  Until the owner confirms the final assessment, report person-hours and leave calendar
  feasibility `UNRESOLVED`. T-028 does not gate the start or continuation of approved
  build work and does not authorize an invented delivery date.
- **Before any expenditure or records request:** present purpose, amount/range, alternative,
  and fallback to the owner; wait for explicit approval. Review at M0 before any potentially
  billable setup, at M1, after each research tranche, before any fee-based request/service,
  and before build/hosting or publication costs.

## 7. Environments and deployment

| Environment | URL | Deployed from | Who can deploy |
| --- | --- | --- | --- |
| Local preview | Browser-opened local files or a local static preview; exact method to be set in the backlog | Working copy | Maintainer |
| Public site (live initial walking skeleton; not a v1 release) | `https://sebastien-bazizi.github.io/SPUR-Project-Placeholder/` — verified HTTP 200 on 2026-12-14; serves the M0 project-name and one-sentence page. Reverify deployment and settings before further publication or release. | Live content matches `main` and `/docs`; current Pages source settings are not visible through the unauthenticated API | Owner-approved maintainer with permission to merge to `main` and configure Pages |

GitHub documents the project-site URL form as
`https://<owner>.github.io/<repositoryname>` and supports publishing from a branch folder
such as `/docs`. Confirm the live URL in repository Settings → Pages; repository visibility,
account plan, and permissions can affect whether this proposed setup is available. See
[GitHub Pages project sites](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#types-of-github-pages-sites)
and [publishing from a branch](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

**Deployment steps (proposed):**

1. In M0, check whether Pages is available, what account/repository settings are needed,
   and what host-level data notice is required. The initial skeleton is already public;
   this is not approval to extend public content or release v1. Obtain owner approval for
   the host and notice before further publication; use a local preview meanwhile.
2. Make changes locally. Check the changed files, links, data validation, exclusions, and
   acceptance checklist; preview before asking for review.
3. Open a pull request. Read the full diff, run the applicable checks, and have a human
   review it. Never put secrets, private notes, reader data, or operational ALPR data in
   the public tree.
4. Merge the reviewed change to `main`. With branch publishing, GitHub Pages publishes
   changes from the configured source; wait for deployment to complete.
5. Before M5 deployment, confirm host/cost/privacy decisions and publish the approved
   host-level notice. Then configure the approved publishing source, copy the actual URL
   from repository settings, and visit it from a non-editor browser session.
6. Check the deployed flow, citations, mobile layout, loading/empty/error states, and
   current disclosure. If it is broken, correct it through a reviewed change; do not call
   the public release done until verified live.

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
- **Dataset validation:** for v1, use the manual checklist encoded in T-082 for each
  agency and T-083 for the release-wide check. T-082 checks required fields, unique IDs,
  agency/topic coverage, separate relationship/evidence states, candidate and
  matrix-version/row references, claim/source/locator links, and completed SearchRuns for
  every “Not located” result. T-083 checks global IDs and cross-record references.
  Record expected and actual results; a failed check blocks acceptance until corrected.
  Manual review also remains necessary for source meaning, attribution,
  personal-information minimization, privacy, and exclusions. Consider a separate
  automated validator task only if M0/M2 records show recurring structural errors, with
  an estimate and owner approval; it is not required for v1.
- **Manual checks:** test all Must acceptance criteria, announced loading/error states,
  keyboard and focus order, labels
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
- **Privacy and host review:** inventory data intentionally collected by the project,
  distinguish it from provider logs, approve and publish any required host-level notice,
  restrict publishing access to owner-approved maintainers, and verify incident/removal
  steps before public release.
- **Human review:** review the concept, specification, this plan, the final research
  methodology, and the live v1 before calling the project approved or complete. AI output
  and all factual citations require human verification.

## 9. Risks

| # | Risk | Likelihood | Impact | Mitigation | Trigger to act |
| --- | --- | --- | --- | --- | --- |
| R-01 | **Central assumption: approved public sources can support the bounded statewide evidence model** | High | Critical | In M0 reconcile named state/agency lists and time a two-agency topic sweep; in M2 update the research effort forecast; keep every claim attributed and every gap explicit. Capacity is assessed by the owner at the end of the build, not used as an assumed early gate. | The approved lists cannot support a defensible working universe, required searches are inaccessible, or the resource gap is unsupported |
| R-02 | Proposed host is unavailable, unaffordable, or cannot support an acceptable privacy notice | Medium until checked | High | In M0 assess eligibility, access, cost, and provider data practices; keep work in local preview until the owner approves a host and disclosure. Do not select a paid fallback without approval. | No approved, testable hosting option and privacy notice before public deployment |
| R-03 | Statewide records research takes longer or costs more than the rough estimate | High | High | Pilot representative agencies; time each topic; reassess after each tranche; estimate and obtain approval before fees; never silently drop statewide coverage. Use actuals to update future estimates, not to assume capacity. | Actual effort materially exceeds the planning range or a fee is proposed |
| R-04 | A source is inaccessible, removed, or misrepresented | Medium | High | Preserve identifying citation and access status; distinguish reported/attributed claims from independently established facts; corroborate only when a source is accessible and relevant. | An attributed report is presented as an independently established fact, or a material claim has no accessible supporting source |
| R-05 | Public release exposes sensitive operational information or overstates a claim | Low/Medium | Critical | Exclude plate reads, movement histories, case identifiers, exact camera locations, private notes, and unsupported legal/performance claims; require a pre-release review. | Any proposed release includes excluded data or an uncited factual claim |
| R-06 | Interface or data behavior hides unknowns or filters imply false absence | Medium | High | Test every evidence label and filter against explicit fixtures; show matching topic/status; keep absence distinct from “not located.” | A missing fact is omitted, rendered as a negative, or silently filtered away |
| R-07 | Calendar feasibility is unknown until the owner completes the end-of-build review | Medium | Medium | Keep calendar feasibility explicitly `UNRESOLVED`, report only person-hours, and complete T-028 after build outputs and actual effort are available. The historical Sep 28–Dec 14, 2026 thread supplies neither weekly hours nor a product deadline. This uncertainty does not gate approved build work. | Anyone proposes a delivery date or claims calendar feasibility before the owner confirms the final review |
| R-08 | Scope expands during implementation | Medium | Medium/High | Put new ideas in `BACKLOG.md` under Later; preserve Must requirements and require owner approval for scope changes. | A new feature appears during a milestone |
| R-09 | Static JSON or directory performance becomes inadequate at full scale | Low/Medium; unmeasured | Medium | Measure with the full release dataset on mobile; simplify rendering first; revisit architecture only with evidence and approval. | Agreed mobile-load target fails on the full dataset |
| R-10 | Required checks fail late or the public deployment differs from local preview | Medium | High | Use local previews and small reviewed changes; satisfy host/privacy/cost gates before M5 deployment; test the production URL after each public release. | A Pages deployment fails or production behavior differs from acceptance checks |
| R-11 | Existing resources already answer the selected reader questions, so a separate product gap is unsupported | Medium | High | Complete FR-19's bounded, cited resource comparison in M1; do not treat local meeting reports as representative demand; record supported/unresolved/unsupported and stop or revise if unsupported. | M1 review finds no distinct gap or cannot verify the resource comparison |
| R-12 | Accessibility, browser, and performance expectations are approved too late or cannot be met | Medium | High | Approve measurable targets and test conditions in M1 before interface implementation; use them in design and release checks. | A target is missing at M1, or a prototype fails any required check |
| R-13 | Research notes or linked source pages expose sensitive or excluded operational details | Low/Medium | Critical | Establish the private research location in T-016 and approve M0 safe-handling/direct-link rules in T-015 before searching; complete T-077's release/incident procedure in M1; inspect every changed file and destination link before commit/release. | An excluded detail is discovered in notes, Git history, or a proposed public link |

## 10. Rough effort and schedule

The estimates below are **rough person-hours**, not measured project history. They use a
single-maintainer estimation model and assume no stakeholder interviews, public-source
desk research, no paid services, and no records-request fees. The thread does not state
the maintainer's experience or available work hours. The number of eligible agencies is
not yet known, so a single total would be misleading. M0/M2 actuals will update the
remaining-work forecast; this estimate does not establish a calendar schedule or block
approved build work.

| Milestone | Initial estimate (before buffer) | Estimate with 50% buffer | Sequence / schedule condition |
| --- | --- | --- | --- |
| M0 — local preview and two-agency bounded research test | 20–28 h | 30–42 h | First approved work block; no public deployment |
| M1 — resource/product review, research rules, and decision gate | 20–35 h | 30–52.5 h | After M0 |
| M2 — schema and expanded pilot (up to five agencies) | 20–36 h | 30–54 h | Only after M1 authorizes the pilot |
| M3 — remaining statewide research and profile validation | 7–8 h per additional agency, after pilot calibration | 10.5–12 h per additional agency | Three topic groups capped at up to 2 h each, plus 1–2 h validation |
| M4 — directory, profiles, filters, comparison | 26–44 h | 39–66 h | After M2 sample and M1 data-contract decisions; may overlap M3 |
| M5 — reports, accessibility, QA, release | 26–48 h | 39–72 h | After M3/M4; assumes the minimum report inventory described below |
| Fixed subtotal, excluding M3 research | 112–191 h | 168–286.5 h | Does not include remaining agencies beyond the up-to-five-agency pilot |

**Bottom-up M0 estimate:** T-002 (candidate-universe reconciliation and official source
assessment) is 2–4 h; T-003 (local preview and hosting/privacy feasibility check) is 1–3 h;
T-015 (case selection and protocol) is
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

**M3 per-agency task model:** T-050–T-052 cover three topic groups, each capped at up to
two hours; T-082 adds 1–2 h to validate that agency's complete profile. Actual
per-agency effort therefore has a 7–8 h initial planning range (`3 × up to 2 h + 1–2 h
validation`) before buffer, or 10.5–12 h with the provisional 50% buffer. Split any group
that cannot finish its approved scope within its cap and keep unfinished topics “Not
checked yet.” Replace this planning range with measured M0/M2 pilot effort; use no
invented agency-count or calendar threshold.

**Historical semester context:** the September 28–December 14, 2026 thread window is
historical context only. It establishes neither weekly project hours nor a product
deadline. Do not divide the effort estimate by the semester weeks, infer a weekly
allocation, or schedule a delivery date from those timestamps. The owner will confirm
actual calendar feasibility and capacity at the end of the build.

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
(T-072), and 2–4 h to publish and verify the release (T-083): 26–48 h before buffer. The
report estimate
assumes the minimum required explainer and index; if T-076 approves more report content,
re-estimate before the M1 gate. These are provisional planning assumptions, not an
industry benchmark. Re-estimate only uncompleted work as measured actuals become
available; the first implementation/data review may refine M4/M5.

Arithmetic check: M4 low/high are
`2+2+5+2+4+4+2+3+2 = 26 h` and
`4+4+10+3+6+6+3+5+3 = 44 h`. M5 low/high are
`2+5+2+1+1+2+4+1+3+2+1+2 = 26 h` and
`4+8+4+2+3+3+8+2+5+4+1+4 = 48 h`. The four screen-group accessibility checks sum to
4–8 h.

**Buffer calculation:** `50%` is a provisional contingency assumption, not a benchmark
or evidence-based productivity factor. Multiply an unmeasured estimate by `1.5`; for
example, M0 is `20–28 h × 1.5 = 30–42 h`, and the fixed subtotal is
`(20+20+20+26+26)–(28+35+36+44+48) = 112–191 h`, then
`112–191 h × 1.5 = 168–286.5 h`. M3 is `7–8 h × 1.5 = 10.5–12 h` per additional
agency, and M5 is `26–48 h × 1.5 = 39–72 h`. When M0/M1/M2 work is completed, record
actual hours for those tasks and do not buffer completed work again. Use M0 actuals to
recalibrate remaining fixed tasks and M2 actual topic-by-topic pilot effort to replace
the provisional per-agency estimate. Keep any contingency on uncompleted work explicit
and owner-approved;
do not automatically carry 50% forward as a measured rate.

**Calendar decision:** do not compute weeks or announce a delivery date from these
person-hour estimates. T-028 records the owner's actual calendar feasibility/capacity at
the end of the build using completed work, measured actuals, and any remaining scope. It
does not block approved M0–M5 build work.

## 11. If remaining scope or calendar feasibility is unfavorable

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
6. At the end-of-build owner review, if the full approved scope or any future calendar
   commitment is not feasible, publish no claim of complete coverage and do not silently
   shrink the agency universe. Ask the owner to choose whether to continue, approve a
   clearly labelled partial release, or formally change the specification. This review
   does not prevent starting or completing the already approved build work.
7. Keep records requests, paid research tools, custom domains, paid hosting, analytics,
   authentication, and a backend out of scope unless separately estimated and approved.

---

## Reviewer sign-off

- [ ] Every milestone ends in something demonstrable
- [ ] Every `Must` story from the spec appears in at least one milestone
- [ ] Technical decisions include reasons, not just choices
- [ ] Dependencies, the M0 risk test, and go/revise/stop triggers are explicit
- [ ] Risks have mitigations that are actually actionable
- [ ] T-028 records the owner's end-of-build calendar/capacity assessment; no weekly
      allocation or delivery date is inferred, and this is not a prerequisite to approved
      build work
- [ ] The "run out of time" cut list exists
- [ ] Hosting, data handling, and cost assumptions are reviewed

**Verdict:** `Approved` / `Approved with changes` / `Needs rework`

**Reviewer notes:**

> The owner will confirm actual calendar feasibility/capacity at the end of the build.
> The December 14, 2026 session is historical context, not a product-release deadline or
> weekly-hours commitment. Keep effort in person-hours until that owner review. Verify
> host eligibility, visitor-data practices, approved disclosure, actual production URL,
> and M0/M2 measured research effort before public release; do not merge or claim
> approval on the owner's behalf.
