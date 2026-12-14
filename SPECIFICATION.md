# SPECIFICATION: New Jersey License-Plate Camera Research Guide (working title)

> **Purpose of this document:** define what the public research resource does precisely
> enough that different people could produce the same reader experience and research
> records.
> **Input:** `CONCEPT-IDEA.md`.
> **Output:** the source of truth for `PLAN.md` and `BACKLOG.md`.
> **Rule:** describe behaviour, data, and rules — not implementation details.

| Field | Value |
| --- | --- |
| Status | `Draft` |
| Concept doc | [CONCEPT-IDEA.md](./CONCEPT-IDEA.md) |
| Author | Not specified |
| Reviewer(s) | Not specified |
| Version | 0.2.1 |
| Last updated | 2026-12-14 |

> **Status note:** `CONCEPT-IDEA.md` remains labelled `Draft`. This specification records
> the owner's subsequent decisions on statewide research, a browsable public page, search,
> filters, comparison, and ongoing cost review. Review the concept and specification
> together before approving either.

---

## 1. Summary

This project will research public records about New Jersey law-enforcement agencies and
automated license plate readers (ALPRs), then publish the findings in a citizen-friendly,
browsable public guide, dataset, and reports. Readers can search and filter the statewide
agency directory, inspect source-linked profiles, and compare what is documented without
being given agency scores or legal-compliance judgments. Research is bounded by an
owner-approved agency universe and finite source/search matrix. The project will disclose
unsearched records, additions, exclusions, and other limits; it will not claim to have
examined every relevant record or agency beyond what those rules establish.

### Evidence informing the specification

The concept document contains the source ledger for local reporting and official materials,
including retrieval dates, passage/section locators, and access limitations. Those reports
document discussion at particular meetings only; they do not establish statewide demand,
representativeness, or that speakers' factual/legal claims are true. A Reddit result that
could not be retrieved is not used as evidence.

The [NJSP 2026 ownership report](https://njsp.njoag.gov/wp/wp-content/uploads/2026/11/New_Jersey_Law_Enforcement-Agencies_Owning_Automated_License_Plate_Recognition_Technology-2026.pdf)
was extracted on 2026-12-13; Section II, “State or Interstate Law Enforcement Agencies,”
states that five agencies own ALPR technology and then names six. This discrepancy was
not independently confirmed with NJSP. On 2026-12-14, the report and the
[NJSP ALPR Program page](https://njsp.njoag.gov/njsp/alpr-program) returned HTTP 403 to
the current retrieval method, so their contents could not be rechecked in this pass. No
page number is asserted because the earlier extraction did not provide a dependable page
locator. The release must quote the source accurately and flag the discrepancy, not
resolve it by choosing one count; record access limits and do not describe the discrepancy
as independently confirmed.

The [NJSP ALPR Program page](https://njsp.njoag.gov/njsp/alpr-program) is the linked
official program page; its current contents could not be rechecked because the retrieval
method returned HTTP 403. The [DeFlock New Jersey
page](https://deflocktheusa.com/flock-cameras/new-jersey) provides a community-mapped
camera map and reported counts. The latter is a different product scope; its counts were
not independently audited, and this project must not reproduce its precise locations.
On 2026-12-14, the DeFlock page described its map data as volunteer-reported and
project-curated, and its displayed count differed between page text (2,605) and a map
label (2,604). These are DeFlock-reported figures, not independently audited totals; do not
reconcile the difference or repeat precise camera locations. These sources establish
existing resources, not the absence of a reader need. A bounded comparison of current
resources against reader questions is required before committing to the full
public-product scope.

On 2026-12-14, GitHub's [GitHub Pages data-collection documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection)
stated that visitor IP addresses are logged and stored for security purposes, whether or
not the visitor is signed in. That page does not specify a retention duration or all
processing details. This is host-level processing, not data collected by this project;
if GitHub Pages is selected, the owner must approve and publish an appropriate disclosure
before public release. Recheck the documentation and actual service configuration at
deployment; the host and production URL are not yet selected or confirmed.

## 2. Goals and non-goals

**Goals (v1 must achieve):**

1. Research every agency in the owner-approved working universe, using the owner-approved
   finite source/search matrix. Record additions, exclusions, unsearched matrix items, and
   coverage limits; do not claim that every possible public record has been found.
2. Provide a browsable statewide agency directory with plain-language, source-linked
   profiles and an understandable status for each research topic.
3. Let readers search and filter agencies, inspect records, and compare documented
   information without ranking agencies.
4. Explain ALPR terminology, statewide rules, research methods, source limits, and the
   difference between ownership, use, access, and audit participation.
5. Publish reports and a dataset from the same source-linked research records so that
   statements remain traceable and gaps are visible.

**Non-goals (explicitly not in v1):**

1. Collect, store, republish, or analyze plate scans, vehicle movement histories, or
   case-level records; publish precise camera locations; or build a camera-location map.
2. Rank agencies, score safeguards, determine whether an agency complies with law, or
   present allegations, advocacy statements, or a resident's concern as an established
   finding.
3. Conduct stakeholder interviews or expand the research to surveillance technologies
   other than ALPRs.
4. Operate ALPR cameras, offer an ALPR data-search service, or provide advice for
   identifying or tracking a vehicle or person.
5. Claim a complete inventory of all New Jersey law enforcement or camera deployments
   unless the sources and method actually establish completeness.

## 3. Users and permissions

The public resource is read-only. Research and editorial work happens before material is
published; there is no public account or submission feature in v1.

| Role | Can do | Cannot do |
| --- | --- | --- |
| Visitor (not signed in) | Read the project overview, agency directory and profiles, reports, methods, and glossary; search, filter, and compare public agency records; open cited sources | Edit or submit records; view private research notes; search plate scans or individual vehicle records |
| Standard user | Not applicable; v1 has no signed-in user role | Sign in, save private collections, comment, or edit content |
| Research editor / maintainer | Identify agencies and sources; create and update agency facts, source citations, reports, methodology, and glossary; mark unknowns and conflicts; prepare a release | Publish unsupported statements as facts; infer “no ALPR use” from a missing source; include out-of-scope operational data; silently erase corrections or source conflicts |

The way an editor authenticates or publishes material is not specified here. The public
must never receive write access through the public pages.

## 4. User stories

| ID | Story | Priority |
| --- | --- | --- |
| US-01 | As a New Jersey resident, I want to understand what the project covers and what a license-plate-reading camera does, so that I can decide whether the resource answers my question. | Must |
| US-02 | As a reader, I want to find an agency by name or narrow the directory with filters, so that I can find information relevant to my community. | Must |
| US-03 | As a reader, I want to see what is known about an agency's ALPR ownership, use, access, policies, and oversight, so that I can understand what the available records say. | Must |
| US-04 | As a reader, I want to open the records behind a statement, so that I can check the source and its date. | Must |
| US-05 | As a reader, I want to see whether information is source-supported, reported, conflicting, not located, or not checked, so that I do not mistake a gap for proof of absence. | Must |
| US-06 | As a reader, I want to compare agencies on the same documented topics, so that I can see similarities and differences without an unexplained score. | Must |
| US-07 | As a reader, I want plain-language explanations and reports, so that I can understand the statewide rules and the research behind the directory. | Must |
| US-08 | As a reader, I want to know which agencies and records the research covered, so that I can judge how complete a result or conclusion is. | Must |
| US-09 | As the project owner, I want potential costs identified before they are incurred and reviewed as research progresses, so that I can decide whether to approve them. | Must |
| US-10 | As the project owner, I want a desk-based comparison of existing resources against defined reader questions before committing to the full product, so that I can identify whether a distinct information gap is supported without claiming representative public demand. | Must |

## 5. Functional requirements

| ID | Requirement | Story | Acceptance criteria |
| --- | --- | --- | --- |
| FR-01 | The home page shall state the project subject, intended audience, purpose, output types, statewide scope, and major exclusions in plain language. | US-01 | **Given** a first-time visitor, **when** they read the home page, **then** they can identify that the project researches public information about New Jersey law-enforcement ALPR use, is for interested residents, publishes a searchable guide/dataset/reports, and does not provide plate tracking or camera-location mapping. |
| FR-02 | The directory shall include every distinct agency in the owner-approved working universe, initially reconciled from the latest available official NJSP ALPR ownership report and annual audit list plus the official agency sources selected in the approved research protocol. Additional agencies discovered in qualifying public records shall be logged and dispositioned under the same inclusion rule. | US-02, US-08 | **Given** the approved agency-inclusion rule and source list, **when** a release is prepared, **then** it identifies the current `AgencyUniverseVersion`; each candidate has a disposition snapshot tied to that version and one canonical entry or a documented exclusion/duplicate decision; every addition has an introducing source; and the published coverage statement names the checked universe and known gaps without claiming every possible agency or record was found. Changes to the approved universe create a new version while retaining prior disposition records. Audit-list appearance is not treated as proof of ownership, use, or access. |
| FR-03 | The directory shall preserve agency identity, aliases, agency type, county, and the source supporting inclusion or identity where known. Distinct agencies shall not be merged merely because they serve the same place. | US-02, US-08 | **Given** two similarly named or co-located agencies, **when** the records are reviewed, **then** they remain separate unless an authoritative source establishes they are the same organization; aliases are searchable and the canonical name is displayed. |
| FR-04 | The directory and each profile shall represent ALPR ownership, documented use, access to other agency data, and annual-audit completion as separate facts, with a relationship state separate from the evidence-status label. | US-03, US-05 | **Given** an agency appears only in an ownership report or only in an audit appendix, **when** its profile is viewed, **then** only the category supported by that source is stated; each relationship has the appropriate relationship state and a separate evidence-status label; each other category is separately marked “Not checked yet,” “Not located in sources checked,” or source-supported “Not applicable,” as applicable. |
| FR-05 | Each agency profile shall show the research topics in the common topic set, including the applicable agency-fact evidence status for each topic, even when the status is “Not checked yet,” “Not located in sources checked,” or source-supported “Not applicable.” | US-03, US-05, US-08 | **Given** a profile, **when** a reader opens it, **then** it shows agency identity, ALPR relationship categories, available local policy/procurement/vendor information, stated use and data practices, access/sharing, oversight/audit, source links, and research status for each topic; unavailable information is not silently omitted. |
| FR-06 | The agency profile shall distinguish statewide requirements from an agency's own documented policy or practice. It shall label agency, vendor, journalist, and community statements by their source type. | US-03, US-04, US-05, US-07 | **Given** a statement about a rule or practice, **when** it appears on a profile, **then** a reader can tell whether it comes from a statewide rule, an agency record, a vendor statement, journalism, or a community/forum source, and the statement is not presented as an independent legal conclusion. |
| FR-07 | Directory text search shall match case-insensitively against agency canonical names, aliases, county, agency type, documented vendor names, public profile statements, topic names, and evidence-status labels. Leading/trailing whitespace shall be ignored. | US-02 | **Given** a query matching any searchable field, **when** a visitor submits it, **then** matching agencies appear; a query matching no agency produces the no-results state. Search shall never inspect plate scans or private/case-level data because none is collected. |
| FR-08 | The directory shall provide filters for county, agency type, ALPR relationship state (ownership, documented use, data access, or audit-list completion), agency-fact evidence status, and documented vendor. | US-02, US-05 | **Given** one or more filters, **when** a visitor applies them, **then** results include only agencies matching all selected filter groups; multiple values selected within one group match any selected value in that group. Relationship filter options use the recorded state and are not inferred from missing records. The result identifies the topic and state that matched; an unselected agency is not thereby shown to lack that relationship. |
| FR-09 | The directory shall show the result count, applied filters, and a control to clear all filters and search text. Results shall default to alphabetical order by canonical agency name. | US-02 | **Given** a filtered directory, **when** results are shown, **then** the count reflects the displayed matching agencies, active filters are visible, and clear-all restores the unfiltered directory in alphabetical order. |
| FR-10 | The directory shall distinguish an empty research corpus from a search/filter combination with no matches and from a failed directory load. | US-02, US-08 | **Given** no research entries have been published, **when** the directory opens, **then** it says the directory is not yet available; **when** a query has no matches, **then** it says no matches were found and offers clear-all; **when** records fail to load, **then** it reports an error and does not show an empty result as success. |
| FR-11 | A reader shall be able to select two or more agencies for a side-by-side comparison of the common ALPR topics. The comparison shall not calculate scores, grades, or a winner. | US-03, US-05, US-06 | **Given** two or more selected agencies, **when** the reader opens comparison, **then** matching topic rows appear side by side, each fact's evidence status and source links are preserved, and missing facts are shown as “Not located in sources checked,” “Not checked yet,” or source-supported “Not applicable,” as applicable, rather than omitted. |
| FR-12 | Reports and explanatory pages shall state their question or subject, explain findings in plain language, cite factual claims, and disclose relevant scope and limitations. | US-04, US-07, US-08 | **Given** a published report or explainer, **when** a reader checks a factual statement, **then** they can open its supporting source citation or see that it is explicitly labelled as a project inference, attributed report, conflict, “Not checked yet,” or “Not located in sources checked,” as applicable. |
| FR-13 | Every public source citation shall display its title, publisher when known, source type, publication date when known, last-checked/access status, and claim-specific locator when available; opening it shall take the reader to the cited external record or location when the destination supports it. | US-04, US-05 | **Given** a source citation for a factual claim, **when** a reader views it, **then** available metadata and its page/section/paragraph/table/time locator are visible; if no pinpoint locator can be established, the record states why; **when** the source cannot be opened, **then** citation details remain sufficient to identify it and the source is marked inaccessible when known. |
| FR-14 | A methods and coverage page shall explain the approved agency-universe version and inclusion rule, candidate dispositions, source/search-matrix version and rows, research topics, evidence-status labels, known exclusions, unresolved gaps, and last research update. | US-05, US-08 | **Given** a reader asks how coverage was established, **when** they open the methods page, **then** it identifies the checked universe version, its approval/source dates, and inclusion rule; names the approved matrix version and applicable rows; summarizes candidate inclusion/exclusion/duplicate dispositions without exposing private notes; explains that ownership/audit/use/access differ; lists status rules; and states unsearched/inaccessible sources and coverage limits. A complete-coverage claim is prohibited unless the approved inclusion rule and every required matrix row are satisfied. |
| FR-15 | The public page shall define ALPR and other technical terms used in the reports using plain-language glossary entries. | US-01, US-07 | **Given** a reader opens the glossary, **when** they select a term, **then** they see a plain-language definition and, where a definition depends on a rule or source, a citation to that source. |
| FR-16 | The public page shall provide a reports/explainers index that links to each published report and indicates its topic and publication/update date when known. | US-07 | **Given** one or more published reports, **when** a reader opens the index, **then** each is listed with its title, topic, and known date; if none are published, the index says reports are not yet available. |
| FR-17 | No public page, report, profile, comparison, or dataset shall contain plate scans, vehicle movement histories, case identifiers, or precise camera locations. Research handling and release review shall prevent these items from entering public files or source excerpts. | US-03, US-06 | **Given** any proposed research or public release, **when** it is handled/reviewed, **then** excluded data are not copied into notes, tracked files, or outputs; sources containing such data are linked only if the destination does not expose the excluded detail, otherwise identifying metadata is retained and the direct link is withheld with an explanation; the reviewer records a pass/fail result. If accidentally committed or published, publication stops and the incident is escalated to the repository/site administrator for removal from public access and history/cache remediation. |
| FR-18 | Research planning shall identify possible fees or paid services before they are incurred and review cost exposure at each research phase checkpoint. | US-09 | **Given** a planned records request, paid source, or other potentially billable research step, **when** its cost is known or can be estimated, **then** the estimate and purpose are surfaced for the owner's decision before commitment; no fixed budget ceiling is assumed by this specification. |
| FR-19 | Before the full product scope is authorized, the project shall compare existing public resources against owner-approved priority reader questions and the minimum essential answer elements for each, documenting overlap, unanswered elements, and a plausible distinct gap. | US-10 | **Given** the owner-approved questions and essential answer elements, **when** the desk review is complete, **then** a dated matrix links each question to current accessible authoritative resources, records which essential elements are answered or missing, source/access limits, and whether permitted public evidence could supply missing elements without unresolved privacy concerns. Classify the resource gap as `SUPPORTED` only if at least one priority question has a missing essential element that the guide can supply from traceable permitted evidence; `UNSUPPORTED` if every question's essential elements are already answered or no distinct answerable gap exists on the evidence checked; or `INCONCLUSIVE` if question criteria, source access, or evidence prevent deciding. State that the comparison does not measure representative public demand. Store the matrix, criteria approval, and rationale in the private owner-decision register defined by backlog task T-016; this is a planning artifact, not a public application data entity or screen. Link it from the M1 decision record. |
| FR-20 | The research process shall retain a reproducible log of searches used to assign “Not located in sources checked” and to establish coverage. | US-05, US-08 | **Given** a research topic and an approved search-matrix row, **when** a search is performed, **then** the log records the agency or project-level universe check, `AgencyUniverseVersion`, topic, matrix version and row, actual repository/source, query or method, date, result, access problem, and related source/claim IDs; a “Not located” state is permitted only when all required rows for that topic and agency are logged as completed. An inaccessible or incomplete row cannot count as a completed negative search. |
| FR-21 | Every screen that depends on released data shall expose a distinct loading, loaded, and error state; a pending or failed load shall never appear as an empty result or confirmed absence. | US-01, US-02, US-03, US-04, US-05, US-06, US-07, US-08 | **Given** a visitor opens a data-backed screen while its content is unavailable, **when** the content is being obtained, **then** the screen shows a visible, programmatically announced loading status and does not show success or empty-state content; **when** data becomes available, **then** it renders the loaded state; **when** the data request fails or exceeds the approved initial-load threshold, **then** it shows the screen-specific error and a retry action, and does not show a false zero count or “not located” result. |

### Common evidence-status labels

Every agency-profile topic and `AgencyFact` shall use an agency-fact label from this list.
`ReportClaim` may also use “Project inference,” but that label shall not be used for agency
facts or directory filters. Accompany statuses with a plain-language explanation where
needed:

| Label | Meaning |
| --- | --- |
| **Confirmed in a primary source** | An official law, state/agency record, adopted policy, contract, meeting record, or other primary document directly supports the statement. This label does not mean an independent legal audit has verified actual practice. |
| **Reported by an agency or vendor** | The statement is attributed to an agency or vendor, but the project has not independently confirmed the underlying claim. |
| **Reported by journalism or community source** | A news, advocacy, forum, or community source reports the statement; identify the source type and do not present it as an official finding. |
| **Project inference** | The project draws an interpretation from cited sources rather than repeating a source's statement. Explain the reasoning and do not present the interpretation as an established agency fact. Use only for report claims, not agency facts or directory filters. All other labels in this table may be used for agency facts. |
| **Conflicting sources** | Identified sources make materially different claims; show both and describe the conflict without choosing one without evidence. |
| **Not located in sources checked** | The documented search did not locate evidence for this topic. The profile must name the source types/repositories checked and the date; this does not mean the record or practice does not exist. |
| **Not checked yet** | Research for this topic has not been completed. Do not describe this as a negative finding. |
| **Not applicable (source-supported)** | A source establishes that this topic does not apply to this agency. Show that source; do not use this label merely because no record was found. |
| **Withheld or denied** | A record custodian or source explicitly withheld or denied access; cite the response and any stated basis when safe and available. |

## 6. Screens / interface

All pages are public and read-only. Screen names describe reader-facing behavior, not a
specific technical implementation. The editor/maintainer prepares content before release;
there is no public sign-in, submission, comment, or edit capability.

Every screen follows FR-21. The application shell and navigation may render immediately,
but any data-backed content remains in a labelled loading state until its data is ready.
Loading is distinct from the screen's empty state. A failed data load or the approved
initial-load threshold being exceeded transitions to an explicit error state; retry
repeats the failed load and preserves the current route and selections where possible. If
the content is bundled and available before the screen is rendered, no visible loading
interval is required. External
source destinations are opened as links, not embedded; their availability is shown through
the citation's recorded access status, not a project-controlled loading indicator.

### 6.1 Home / project overview

- **Purpose:** Explain the project and direct readers to the directory, reports, and methods.
- **Key elements:** Plain-language pitch; scope and exclusions; links to agency search,
  reports, methods, and glossary; overall last-updated date derived from released records.
- **Actions available:** Open the directory, reports index, methodology, or glossary.
- **Permissions:** Any visitor may read and navigate; only the editorial maintainer may
  prepare content for publication.
- **Loading state:** While released overview data or the overall last-updated date is
  unavailable, retain the page shell and show a labelled loading status; do not substitute
  a blank overview or an invented date.
- **Empty state:** If no research has been published, say the resource is being prepared;
  do not imply that New Jersey has no ALPR systems.
- **Error state:** If a linked section is unavailable, state that it could not be loaded and
  retain links to other available sections.

### 6.2 Statewide agency directory

- **Purpose:** Find relevant agencies across New Jersey and see the evidence status at a
  glance.
- **Key elements:** Search box; filters for county, agency type, ALPR relationship, evidence
  status, and documented vendor; result count; active-filter display; alphabetical result
  list; each result shows canonical name, county/type when known, relationship statuses,
  and latest research date when available. This directory is the browsable public dataset.
- **Actions available:** Search, apply multiple filters, clear all, open an agency profile,
  or add an agency to comparison.
- **Permissions:** Any visitor may search/filter/view/select. Editors may change the
  underlying research only through the editorial process, not through this page.
- **Empty state:** Distinguish (a) no agency research released yet, (b) no matches for the
  current search/filter selection, and (c) no documented vendor/relationship value for a
  particular filter. State (b) offers clear-all; state (c) is not shown as proof of no use.
- **Error state:** If directory data cannot be loaded, show an explicit error and retry
  option where available; do not show zero results or a false agency count.
- **Loading state:** Show a labelled loading status instead of the directory, result count,
  or empty state until the released agency dataset and filter values are ready.
- **Permissions boundary:** No visitor can add, remove, or edit agency records.

### 6.3 Agency profile

- **Purpose:** Show what public evidence says about one agency and what remains unknown.
- **Key elements:** Canonical agency name, aliases and agency type/county when known;
  separate ownership, use, access, and audit-list facts; sections for the common topic set:
  policy/authority, purpose, procurement and approval, vendor/contract/funding, aggregate
  equipment counts where publicly documented, retention/data handling, access and sharing,
  oversight/audits, and reported complaints or findings when an official public source
  supports inclusion. Each topic shows its status and relevant date/period; each factual
  statement is an atomic claim with its direct source citation and pinpoint locator or
  recorded reason no locator is available. No exact camera locations or operational read
  data.
- **Actions available:** Follow citations; return to directory; add profile to comparison.
- **Permissions:** Any visitor may read; only editors may update the underlying profile
  before a public release.
- **Empty state:** If an agency is in the source-defined research universe but no ALPR
  evidence is located, show the topics checked, evidence statuses, and search scope. Do not
  render a blank profile or infer that the agency does not use ALPR.
- **Error state:** If profile data fails to load, identify which profile is unavailable and
  offer return to search; never show an empty profile as a confirmed “no information” result.
- **Loading state:** Identify the requested agency and show a labelled loading status until
  its profile and supporting claim/source records are ready.
- **Permissions boundary:** A profile cannot expose plate scans, case identifiers, precise
  camera positions, private working notes, or reader-submitted content.

### 6.4 Agency comparison

- **Purpose:** Compare documented facts across selected agencies without ranking them.
- **Key elements:** Selected agency names; common topic rows; each agency's atomic
  statements, evidence status, dates, and source links with claim-specific locators;
  explicit missing/conflicting/not-checked states.
- **Actions available:** Add/remove agencies; open an agency profile; follow sources; return
  to the directory.
- **Permissions:** Any visitor may compare public profiles. Editors do not change facts
  from this view.
- **Empty state:** Before two agencies are selected, explain that at least two profiles are
  needed and provide a link back to the directory.
- **Error state:** If selected data cannot be loaded, identify the unavailable profiles and
  keep available profiles visible; do not drop unavailable agencies silently.
- **Loading state:** Keep the selected agency names visible and mark each pending profile
  as loading; render available profiles as they resolve without presenting pending profiles
  as missing.
- **Permissions boundary:** No overall score, “best/worst” label, compliance judgment, or
  ordering by presumed quality is shown.

### 6.5 Reports and explainers

- **Purpose:** Explain statewide rules, research questions, and findings in language
  residents can follow.
- **Key elements:** Report title, topic, question or purpose, summary, atomic claims and
  citations with claim-specific locators, scope/limitations, publication/update date when
  known, and related agency profiles.
- **Actions available:** Read, open cited sources, and follow related profile links.
- **Permissions:** Any visitor may read; editors prepare and publish. No comments or public
  submissions.
- **Empty state:** If no report has been released, say reports are not yet available.
- **Error state:** If a report cannot load, show an unavailable message rather than an empty
  report; retain citations for inaccessible source links and disclose access status.
- **Loading state:** Show the report title or selected report identity with a labelled
  loading status until its report and claim records are ready.
- **Permissions boundary:** Reports cannot present a legal conclusion, an advocacy claim, or
  a reported allegation as an independently verified fact.

### 6.6 Methods, coverage, and glossary

- **Purpose:** Let residents understand how the agency set was assembled, what the evidence
  labels mean, how to read gaps, and what technical terms mean.
- **Key elements:** The official state list sources used; the universe source version/date;
  how candidate agencies were included, excluded, or treated as duplicates; the approved
  source/search-matrix version and applicable rows; common research topics;
  evidence-status and relationship-state definitions; source search scope; exclusions;
  coverage/update date; glossary definitions and their sources. Show safe public summaries
  only, not private decision records or working notes.
- **Actions available:** Read, follow cited methods/rule sources, and navigate to directory
  or reports.
- **Permissions:** Any visitor may read; editors may update published methodology and terms.
- **Empty state:** If a method or term has not yet been documented, label it “not yet
  documented”; do not imply that no method or term exists.
- **Error state:** If a methods page or glossary fails to load, show an explicit unavailable
  state and retain navigation to other sections.
- **Loading state:** Show a labelled loading status until the approved coverage, matrix, and
  glossary content needed by the selected view is ready; never present a partially loaded
  coverage summary as complete.
- **Permissions boundary:** This page does not expose private search notes, credentials, or
  non-public records.

### 6.7 Source citation / external record

- **Purpose:** Help readers identify and open the document or report supporting a claim.
- **Key elements:** Source title, publisher, source type, publication date, last checked
  date, access status, claim-specific page/section/paragraph/table/time locator or reason
  unavailable, and direct link when available.
- **Actions available:** Open the external source at the pinpoint location when supported,
  otherwise use the displayed locator to find it; return to the statement/profile.
- **Permissions:** Any visitor may read citation details and follow public links.
- **Empty state:** If a citation is pending, the content must not be published as
  source-supported; show an explicit “source not located” status instead.
- **Error state:** If a source is removed, blocked, or broken, preserve its known identifying
  details and show that it could not be accessed; do not silently substitute another source.
- **Loading state:** Citation metadata loads with its parent profile or report. When a reader
  follows an external link, use normal browser navigation; do not imply that the project can
  control or recover the external source's loading failure.
- **Permissions boundary:** No source page reproduces restricted records or sensitive ALPR
  data.

## 7. Data model

This logical model covers public research records and the restricted editorial workflow
needed to support them. It does not store project-site user accounts, camera reads, or case
data. Fields below are included because a specified screen, filter, evidence rule, or
release-control rule needs them. A public release is a reviewed projection of these
records, not a dump of every internal field: private approval references, internal notes,
and detailed search logs are never published.

For each agency in the released universe, store exactly one `AgencyFact` status row for
each common topic below. The status row summarizes coverage; each distinct factual
assertion is a separate `AgencyClaim` linked directly to the source record(s) supporting
or reporting that exact assertion. Competing claims remain separate and visible. A
status summary must not combine several factual assertions without claim-level citations.

### Entity: `Agency`

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | unique text | yes | Stable identifier for this agency record |
| canonical_name | text | yes | Public display name |
| aliases | list of text | no | Other names used in official lists or sources; searchable |
| agency_type | controlled text | yes | One primary type: municipal police, regional police, county police, county sheriff, county prosecutor, state law enforcement, interstate/bi-state law enforcement, transit/port authority police, campus police, other public law enforcement, or unknown |
| county | controlled text | yes | One of New Jersey's 21 counties, “not applicable” for statewide/interstate entities where appropriate, or “unknown” |
| inclusion_source_ids | list of Source references | yes | Sources identifying the agency for the research universe |

### Entity: `AgencyFact`

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | unique text | yes | Stable identifier for this evidence item |
| agency_id | Agency reference | yes | Agency this item concerns |
| topic | controlled text | yes | One common topic: ownership, use, data access, audit-list completion, policy/authority, purpose, procurement/approval, vendor/contract/funding, aggregate equipment count, retention/data handling, sharing, oversight/audit, or official reported complaint/finding |
| status_summary | text | yes | Short plain-language explanation of this topic's status; do not put multiple unsupported factual assertions here |
| evidence_status | controlled text | yes | One of the agency-fact evidence-status labels in Section 5; “Project inference” is not valid for an agency fact |
| applicable_period | date/range or unknown | yes | Period the statement applies to; “unknown” if not specified |
| checked_date | date | yes | Date the research item was last checked |
| relationship_state | controlled text or null | conditional | For ownership, use, data access, and audit-list completion topics only: `documented_present`, `source_documented_absent`, `not_located_in_sources_checked`, `not_checked_yet`, `conflicting`, `withheld_or_denied`, or `not_applicable_source_supported`. This describes the relationship finding; it is separate from `evidence_status`, which describes the support/attribution quality of the statement. Null for other topics. |
| search_run_ids | list of SearchRun references | yes | Required for “Not located in sources checked”; identifies completed approved searches. May be empty only for “Not checked yet.” |
| claim_ids | list of AgencyClaim references | yes | Atomic source-linked claims for this topic; may be empty only when no claim is published, such as “Not checked yet” or “Not located.” |

### Entity: `AgencyClaim`

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | unique text | yes | Stable identifier for one factual or attributed assertion |
| agency_fact_id | AgencyFact reference | yes | Topic status row this claim belongs to |
| statement | text | yes | One plain-language assertion; split separate assertions into separate claims |
| evidence_status | controlled text | yes | Status appropriate to this individual assertion; do not use “Project inference” for an agency fact |
| source_ids | list of Source references | yes | Sources supporting or reporting this exact assertion; at least one is required |
| source_locators | list of locator records | yes | One entry for each source_id, identifying the page, section, paragraph, table, timestamp, or other pinpoint location supporting this assertion; if unavailable, state why it could not be established |
| applicable_period | date/range or unknown | yes | Period the assertion applies to |
| vendor_names | list of text | yes | Normalized vendor names stated in this claim; empty if none; used by directory search/filter |

### Entity: `AgencyUniverseVersion`

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | unique text | yes | Stable identifier for one approved working-universe snapshot |
| version_label | text | yes | Human-readable version displayed on the methods/coverage page |
| approved_date | date or pending | yes | Date the owner approved the inclusion rule and snapshot |
| inclusion_rule_summary | text | yes | Public summary of eligibility, duplicate, and exclusion rules |
| source_ids | list of Source references | yes | Official sources and versions/dates used to assemble the snapshot |
| approval_role | controlled text | yes | Accountable role that approved the snapshot; do not invent a person's name |
| approval_record_ref | private record reference or withheld | yes | Pointer to the private project decision record; never expose private notes or workspace paths on the public page |
| scope_summary | text | yes | Public explanation of included scope and known limitations |

### Entity: `CandidateAgency`

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | unique text | yes | Stable identifier for this candidate disposition within one universe version; preserve prior version records |
| universe_version_id | AgencyUniverseVersion reference | yes | Approved universe snapshot to which this disposition belongs |
| candidate_name | text | yes | Name as found before identity reconciliation |
| source_ids | list of Source references | yes | Source(s) that introduced or identify the candidate |
| disposition | controlled text | yes | `included`, `excluded`, `duplicate`, or `pending_review`; pending candidates block a complete-universe claim |
| canonical_agency_id | Agency reference or null | conditional | Required for included candidates and duplicates; points to the canonical record |
| disposition_reason | text | yes | Rule-based explanation for the decision; do not treat a lead or anecdote alone as proof of ALPR use |
| decided_date | date or pending | yes | Date disposition was made, or pending |

### Entity: `SearchMatrixVersion`

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | unique text | yes | Stable identifier for one approved version |
| version_label | text | yes | Human-readable version displayed on the methods/coverage page |
| approved_date | date or pending | yes | Date owner approval was recorded |
| approval_role | controlled text | yes | Accountable role that approved the matrix; do not invent a person's name |
| approval_record_ref | private record reference or withheld | yes | Pointer to the private project decision record; never expose private notes or workspace paths on the public page |
| scope_summary | text | yes | Public explanation of included topics and known limitations |

### Entity: `SearchMatrixRow`

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | unique text | yes | Stable identifier for a required search method within one matrix version |
| matrix_version_id | SearchMatrixVersion reference | yes | Version containing this row |
| topic | controlled text | yes | Research topic or project-level universe reconciliation |
| repository_or_source_category | text | yes | Named public repository or bounded source category |
| query_or_method_template | text | yes | Approved search method, including how agency/vendor terms are applied |
| required | boolean | yes | Whether completion is required before a “Not located” finding for the relevant scope |
| inclusion_exclusion_criteria | text | yes | Which results qualify and how out-of-scope material is handled |

### Entity: `SearchRun`

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | unique text | yes | Stable identifier for one search/check |
| matrix_row_id | SearchMatrixRow reference | yes | Approved row this run executes; this link is required for a “Not located” decision |
| universe_version_id | AgencyUniverseVersion reference | yes | Approved candidate-universe snapshot this search supports |
| agency_id | Agency reference, CandidateAgency reference, or project-level | yes | Agency/candidate checked, or project-level for agency-universe searches |
| actual_repository | text | yes | Actual repository or source checked; record deviations from the approved row |
| actual_query_or_method | text | yes | Actual query or reproducible method; do not store excluded operational data |
| checked_date | date | yes | Date the search was performed |
| result | controlled text | yes | Located source, no source located, inaccessible, withheld/denied, or search incomplete |
| access_problem | text or none | yes | Specific limitation that prevented or constrained the search, or `none` |
| source_ids | list of Source references | yes | Sources located or responses received; empty only where none was located or search incomplete |

### Entity: `Source`

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | unique text | yes | Stable citation identifier |
| title | text | yes | Source title or clear identifying label |
| publisher | text or unknown | yes | Issuer/publisher, or unknown |
| source_type | controlled text | yes | One of: law, regulation, or directive; state/agency report; agency policy or record (including meeting, procurement, budget, or contract records); vendor statement; journalism; advocacy/community publication; public forum; other (identify specifically) |
| url | URL, intentionally withheld, or unavailable | yes | Do not expose a URL that leads directly to excluded operational details; retain safe identifying citation metadata and explain withholding |
| publication_date | date or unknown | yes | Date source was issued; unknown if not established |
| checked_date | date | yes | Last date the link/content was checked |
| access_status | controlled text | yes | Accessible, partially accessible, inaccessible, or not checked |

### Entity: `Report`

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | unique text | yes | Stable report identifier |
| title | text | yes | Public title |
| topic | text | yes | Topic shown in reports index |
| question_or_purpose | text | yes | Research question or purpose |
| summary | text | yes | Plain-language summary |
| scope_and_limitations | text | yes | Coverage, exclusions, uncertainties |
| publication_date | date or unknown | yes | Show when known |
| update_date | date or unknown | yes | Show when known |

### Entity: `ReportClaim`

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | unique text | yes | Stable claim identifier |
| report_id | Report reference | yes | Report containing the claim |
| statement | text | yes | One factual statement in the report |
| evidence_status | controlled text | yes | One of the Section 5 labels, including “Project inference”; the report must explain and cite inferences |
| source_ids | list of Source references | yes | Sources supporting or reporting the statement; empty only for “Not checked yet” or “Not located in sources checked.” For a not-located claim, describe the completed search scope in the report's limitations. |
| source_locators | list of locator records | yes | One entry for each source_id, identifying the pinpoint location supporting or reporting the statement; if unavailable, state why. Empty only when source_ids is empty. |

### Entity: `GlossaryTerm`

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| term | text | yes | Public-facing term |
| definition | text | yes | Plain-language definition |
| source_ids | list of Source references | yes | Sources for legal/technical definitions; may be empty only where the definition is explicitly a plain-language description rather than an asserted rule |
| source_locators | list of locator records | yes | One entry for each source_id, identifying the definition's pinpoint location; empty only when source_ids is empty |

### Entity: `EditorialChange`

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | unique text | yes | Stable identifier for one material correction or status change |
| changed_entity_type | controlled text | yes | Public entity type changed, such as AgencyFact, AgencyClaim, Report, or Source |
| changed_entity_id | text | yes | Identifier of the changed public record |
| changed_date | date | yes | Date the correction/change was made |
| changed_by_role | controlled text | yes | Accountable editor/maintainer role; personal identity is not published by default |
| reason | text | yes | Why the record changed |
| previous_public_summary | text | yes | Safe summary of the value previously released; never copy excluded ALPR data |
| corrected_public_summary | text | yes | Safe summary of the corrected value |
| supporting_source_ids | list of Source references | yes | Sources supporting the correction; may be empty only for a correction of a non-factual editorial error, with reason recorded |

**Locator record:** A locator record contains `source_id` (a `Source` reference) and
`locator` (a page, section, paragraph, table, timestamp, or equivalent location, or an
explicit reason a pinpoint location could not be established). Its `source_id` must match
a source reference on the containing claim or glossary term.

**Relationships:** One agency has one status row per common topic, zero or more atomic
claims per row, and zero or more search runs linked to approved matrix rows. Each claim
links directly to the sources supporting that exact claim and the specific location within
each source. Each candidate has a disposition and, if included or duplicated, a canonical
agency link. A matrix version has one or more rows; a run must cite the exact row executed.
Reports have many claims with the same direct source mapping; glossary terms may link to
sources. The directory filters and comparisons operate on published `Agency`,
`AgencyFact`, and `AgencyClaim` records, using `relationship_state` for relationship
filters and `evidence_status` for evidence-quality filters; no score is stored. The methods
page derives coverage and matrix-version details from the universe, matrix, and run records.
Editorial changes are retained internally before corrections are published; public display
of a change log remains an owner decision.

**Personal-data inventory and retention:** The project does not intentionally collect
visitor names, contact details, account data, precise location, or other visitor
identifiers. The public site has no accounts, forms, comments, or project analytics in v1.
The host may process request metadata under its own practices. If GitHub Pages is selected,
the verified documentation says visitor IP addresses are logged and stored for security;
it does not state a retention period in the checked page. This is host-level processing,
not a project-maintained dataset; provide an owner-approved notice before release and do not
promise a retention period the project cannot verify or control.

Research records contain public-source bibliographic details, claims, search results, and
editorial changes only. Private working notes and owner decisions remain in the private
project workspace/decision record, not in the published data model or public repository.
Retain research records and version/correction history according to an owner-approved
retention rule before public release; do not retain or publish excluded operational ALPR
data or unnecessary personal information in public records. Editors use repository/host
accounts rather than project-site accounts. Restrict write/publish permission to
owner-approved maintainers, review changes before release, and revoke access when a
maintainer's role ends. A suspected exposure pauses publication; the maintainer notifies
the repository/site administrator, removes public access, requests appropriate
history/cache remediation, records the incident without duplicating sensitive data, and
resumes only after the owner or designated maintainer verifies remediation.

## 8. Business rules and edge cases

### Agency universe and research coverage

- Define the working universe in the M1-approved inclusion protocol. At minimum, reconcile
  the latest available NJSP ownership report and annual audit list with the finite official
  agency source(s) selected in that protocol. Add new agencies found in qualifying records
  to the candidate register and disposition each under the same inclusion rule. This is a
  reproducible working universe, not proof that every New Jersey agency or record has been
  identified.
- Before agency-by-agency research begins, approve a finite source/search matrix by topic:
  named repository or source category, queries/method, date checked, inclusion/exclusion
  criteria, and whether a records request is allowed after explicit cost approval. The
  matrix must include agency/parent-government public websites and records portals,
  relevant official meeting/procurement/budget/contract records, current NJSP/Attorney
  General ALPR program materials, and a defined role for journalism/community sources.
  Do not leave an open-ended “search more when a lead appears” instruction as the sole
  completion rule. A newly discovered relevant source is logged, assessed, and either added
  to the approved matrix or recorded as out of scope with a reason.
- Search agency and known vendor names using the matrix's approved terms, including
  “ALPR,” “LPR,” “automated license plate reader/recognition,” and “license plate reader.”
  A “Not located in sources checked” status requires a completed `SearchRun` for every
  matrix row required for that topic. Failed, inaccessible, or incomplete searches do not
  count as completed negative searches.
- Build one public profile per distinct agency, not per town or camera location. Preserve
  aliases. Do not merge a municipal department, county office, prosecutor, transit agency,
  or other separate body merely because they serve overlapping areas. Merge records only
  when an authoritative identity source establishes they describe the same agency; otherwise
  keep them separate and disclose a possible duplicate.
- An appearance on an ownership list, audit list, agency policy, contract, news report, or
  forum carries only the meaning that source supports. In particular, audit completion is
  not equivalent to ownership, use, or access.
- If an official source list is internally inconsistent, reproduce its content accurately,
  flag the inconsistency, and preserve the source link; do not silently correct the count.
- “Not located in sources checked” is allowed only after the stated search scope was
  completed and documented. “Not checked yet” remains distinct. Neither means “does not
  exist” or “not in use.”
- The phrase “statewide” describes the intended New Jersey scope, not a guarantee of
  completeness. The methods page must disclose the source-defined agency universe and
  unresolved holes before any complete-coverage claim is made.
- The coverage claim is testable only against the approved universe and matrix: every
  candidate has an inclusion/duplicate/exclusion disposition, and every included
  agency-topic has a status backed by claims or completed search runs. State the
  universe's source version/date and the matrix version/date on the methods page.

### Research topic set and evidence

- For every agency, provide exactly one `AgencyFact` summary for each common topic listed
  in `AgencyFact.topic`. A topic may be marked not checked, not located, conflicting,
  withheld, or source-supported not applicable; it may not be omitted just because the
  evidence is difficult to find.
- Separate ownership, documented use, data access, and audit participation into different
  facts. Never infer one from another.
- Set `relationship_state` to `source_documented_absent` only when a source explicitly
  documents absence. A completed search with no evidence is
  `not_located_in_sources_checked`, never absence. Keep the claim's `evidence_status`
  separate; for example, an agency's statement that it has no system is still attributed
  unless independently established.
- Separate statewide law/directives from local implementation and vendor descriptions.
  State a source's actual claim and attribution; do not convert it into a legal conclusion
  or proof of real-world compliance.
- Where local records provide procurement approval, vendor, contract term, price, funding,
  or an aggregate device count, publish only the details the source supports. Exact
  deployment coordinates are excluded.
- Where a source makes a performance or public-safety claim, identify who made it and the
  evidence they offered. Do not assert causal effectiveness or accuracy rates unless
  independently sourced and within an explicitly approved research question.
- If sources conflict, show the competing claims, dates, and source types together. Do not
  silently select or average them.
- Attach citations to individual claims, not merely to a multi-claim topic summary. A
  source that reports a statement supports the fact that it was reported, not necessarily
  the underlying assertion. Give each source a claim-specific pinpoint locator or an
  explicit reason why one could not be established; a source URL alone is not a pinpoint
  citation.
- A source's unavailability does not make its claim false. Preserve the citation and mark
  access status.
- Every supported agency fact, report claim, and sourced glossary definition must link to
  its source record. A claim marked “Not checked yet” or “Not located in sources checked”
  must not be dressed as fact.

### Search, filters, and comparisons

- Text search is case-insensitive, ignores leading/trailing whitespace, and searches the
  directory fields listed in FR-07. It searches only the public research dataset, never
  surveillance data.
- For a multiword query, every non-empty query word must occur somewhere in the combined
  searchable text for a result; words may occur in different searchable fields. Partial
  words match. Search does not require the words to appear next to one another.
- Selected values within one filter group are combined with OR; separate filter groups
  and the text query are combined with AND.
- A directory result matches an evidence-status filter if at least one of its relevant
  public agency facts has that status; the result shows which topic/status caused the match.
- Filter options are based on documented values. Do not add a “no vendor,” “no use,” or
  equivalent negative filter value from a missing record.
- With no search or filters, the directory shows all agencies in the current released
  agency universe, in alphabetical order by canonical name. The displayed count is the
  number of matching agencies in that universe, not a count of all ALPR cameras or all
  agencies in New Jersey.
- Comparison uses the same fixed topic rows for each selected agency. It preserves empty,
  conflicting, and unchecked statuses and never hides an agency because some facts are
  missing. No ranking or aggregate score is calculated.

### Privacy, correction, and cost

- Do not collect or publish plate scans, movements, vehicle-specific search histories, case
  identifiers, or precise camera locations. Redact or exclude them from source excerpts
  and analysis.
- The project itself collects no visitor identity or contact data in v1: no accounts,
  forms, comments, or project analytics. Hosting-provider request processing is separate
  from project collection. The GitHub Pages documentation checked on 2026-12-14 says
  visitor IP addresses are logged and stored for security purposes; the checked page does
  not give a retention duration. If GitHub Pages is chosen, obtain owner approval for a
  plain-language disclosure and publish it before deployment. Recheck the current host
  documentation and actual configuration at deployment. Do not claim that the project
  controls host logs or knows their retention period.
- Do not download, copy, or paste excluded operational data into notes, the private research
  workspace, Git, issues, or release files. Record only the minimum safe bibliographic
  metadata needed to substantiate an in-scope claim. If a public source itself exposes
  excluded details, do not link directly to that destination; retain safe identifying
  metadata and explain why the direct link is withheld. Link to a safe official index or
  alternative source when one exists.
- Keep the working research workspace private and access-limited; never place private
  correspondence, access tokens, or unreviewed research notes in the public repository.
  Do not collect or retain personal details about private individuals merely because they
  appear in a public record. Minimize/redact them unless specifically necessary to
  substantiate an in-scope public claim; if safe handling is uncertain, stop processing and
  escalate to the owner before copying, citing, or publishing the material.
  Before every commit and release, review changed files and links against the exclusions.
  If excluded data is accidentally committed or published, stop release, restrict/remove
  public access, notify the repository/site administrator, and request appropriate
  history/cache remediation. Do not assume deleting the latest file removes its history.
- Record corrections and material status changes in the editorial history before updating
  public facts; the exact public change-log display remains an open question.
- No fixed budget or time ceiling is set. Before any paid service, records-request fee, or
  other potential expenditure, estimate and describe the cost and obtain the owner's
  approval before committing to it. At minimum, review cost and workload when the agency
  universe/source inventory is set, after each defined research tranche, before any
  fee-based request or service, and before build/hosting or public release. Do not reduce
  statewide research silently to avoid a cost.

## 9. Non-functional requirements

| Category | Requirement |
| --- | --- |
| Performance | The directory must remain usable across the full released agency universe. Before implementation acceptance, the owner/reviewer must record approval of the numeric initial-load threshold, dataset version/size, device/browser, network conditions, cache state, sample count, and repeatable measurement method. The approved initial-load threshold is also the point after which a still-pending data load must show the error state in FR-21. Test that exact setup and record measurements; no “fast enough” assertion is accepted without the threshold. This gates acceptance, not the start of approved build work. |
| Accessibility | Plain language, logical headings, keyboard operation, visible focus, form labels/instructions, status text independent of colour, result/error announcement to assistive technology, logical focus order, and usable reflow/zoom. Before interface acceptance, the owner/reviewer must record the conformance target (including its version), included pages/interactions, testing tools and manual checks, and any exclusions. Record pass/fail against each criterion; automated scans and keyboard checks alone do not establish conformance. This gates acceptance, not the start of approved build work. |
| Devices / browsers | The page must be usable on mobile and desktop. Before interface acceptance, the owner/reviewer must record the browser names/versions, viewport dimensions, operating systems or device classes, and any exclusions in a test matrix. Test and record results against that approved matrix. This gates acceptance, not the start of approved build work. |
| Privacy | Collect no reader personal information by default. Never expose plate reads, movement histories, case-level data, or precise camera locations. Do not copy excluded data into research notes or repository history. Avoid third-party tracking unless separately approved. |
| Security | Public pages are read-only. No credentials, secrets, excluded source material, or private research notes are published. Only owner-approved maintainers receive repository write/publish access; access is removed when their role ends, and changes are reviewed before release. Each commit/release receives an exclusion scan; a suspected exposure pauses publication, triggers notification to the repository/site administrator, public removal and history/cache remediation requests, and an owner/designated-maintainer verification before release resumes. |
| Cost | No fixed project budget has been set. Estimate and review potential recurring or one-time costs at each research/build phase and before any spending; no cost may be treated as approved merely because no cap exists. |
| Availability | V1 is best-effort availability; no uptime service-level target is promised. A failed data/page load must be reported as an error, not displayed as zero agencies or no matches. Source-link failures are labelled. |
| Evidence quality | Every factual public claim is traceable; source type/date/access and evidence status are visible; partial coverage, conflicts, and unknowns are not converted into certainty. |
| Updateability | Each fact and source has a check date. The public page must show when research was last checked. Before release, the owner must approve the correction workflow, update cadence, correction-response target, internal editorial-history retention, and public change-log content/visibility (OQ-10). Until then, publish no freshness or correction-response promise. |

## 10. External dependencies

| Service | Used for | Account needed | Cost | Fallback if unavailable |
| --- | --- | --- | --- | --- |
| New Jersey State Police / Attorney General public records | State ALPR rules, ownership lists, audit lists, and official program material | No project account specified | Public access; possible request costs unknown | Preserve source citation and mark an unavailable source; identify coverage gap |
| Municipal, county, and other agency public records | Local policies, approvals, contracts, audit information, and agency statements | No project account specified | Public access; records-request fees may apply | Mark not located/withheld/inaccessible with search scope; estimate costs before requests |
| Journalism, public forums, and community sources | Evidence of questions raised and leads to public records | No project account specified | Not specified | Do not treat as primary proof of agency policy; continue with available primary records |
| Public page hosting and publishing service | Make directory, reports, and dataset browsable | Not decided | Not decided | Before deployment, select a host, review cost and access controls, verify current visitor-data practices, approve and publish any required disclosure, and test the actual project URL and publishing configuration. GitHub Pages' current eligibility and production URL are not confirmed. If unavailable, assess a documented alternative before commitment. |

## 11. Definition of done (for the whole v1)

- [ ] The public page, directory, agency profiles, report index, methods page, and glossary
  meet their specified behaviors and have tested loading, empty, and error states.
- [ ] The agency universe is reconciled from the source lists described in Section 8, with
  agency aliases and exclusions documented.
- [ ] Each agency in the released universe has one profile and a status for every common
  research topic; no unsearched topic is silently presented as a negative finding.
- [ ] Search and filters return the correct result set under the specified OR/AND rules,
  show result counts, and recover cleanly from no matches or load errors.
- [ ] Comparison displays common topics and evidence states without scores or hidden
  missing values.
- [ ] Every public factual statement is source-linked or explicitly labelled as a project
  inference, attributed report, conflict, “Not checked yet,” or “Not located in sources
  checked,” as applicable.
- [ ] The public materials clearly distinguish ownership, use, access, and audit-list
  completion and disclose the limits of the statewide denominator.
- [ ] No excluded operational ALPR data or precise camera locations appear in public
  outputs.
- [ ] Each factual agency/report statement has claim-level source mapping; each “Not
  located” topic has completed search runs linked to every required row in the approved,
  versioned matrix.
- [ ] The research handling and accidental-exposure procedure has been followed and the
  release review has a recorded pass.
- [ ] Potential costs have been assessed at phase checkpoints; no unapproved expenditure
  has been committed.
- [ ] The owner-approved host-level privacy notice is published if the selected provider
  processes visitor data, and the deployed service and actual URL have been verified.
- [ ] Performance, accessibility, and browser/viewport targets and test methods are
  recorded by the owner/reviewer and results pass for the approved acceptance matrix.
- [ ] A person unfamiliar with the project can use the page to find an agency, understand
  the evidence labels, and open a cited source without assistance.
- [ ] Human review approves the concept and specification before `PLAN.md` and
  implementation work are treated as authorized.

## 12. Open questions carried forward

| ID | Question | Owner | Needed by |
| --- | --- | --- | --- |
| OQ-01 | What final project name should be used? | Project owner | Before public release |
| OQ-02 | What owner-approved inclusion rule and finite official source set define the working universe, and how should agency eligibility, duplicates, and non-NJ/state-interstate entities be handled? | Project owner / reviewer | Before M1 gate |
| OQ-03 | Which finite repositories/search methods are required for each topic, what qualifies as a completed search, and when may a records request be proposed? | Project owner / researcher | Before agency-by-agency research |
| OQ-04 | Do the fixed agency-type and source-type values in this draft need any additions before dataset collection? Unless changed, use exactly the listed values; evidence-status labels and research topics are defined in this specification. | Project owner / reviewer | Before dataset collection |
| OQ-05 | Which sources should qualify as “primary” for each topic, and what source-quality standard applies to secondary reports and public forum posts? | Project owner / researcher | Before evidence is classified |
| OQ-06 | Are additional filters needed beyond the county, agency type, ALPR relationship, evidence-status, and vendor filters specified for v1? Unless approved, v1 uses only the listed filters. | Project owner | Before interface design |
| OQ-07 | Should readers be able to download the dataset in addition to browsing it? Unless approved, v1 provides the browsable directory but no separate downloadable file. | Project owner | Before interface design |
| OQ-08 | What is the minimum approved v1 report/explainer inventory and acceptance criteria, including the statewide-rules explainer? | Project owner / reviewer | Before M1 gate and report research |
| OQ-09 | Should a comparison selection limit apply? Unless approved, v1 has no fixed maximum and permits comparison of any two or more selected agencies. | Project owner | Before interface design |
| OQ-10 | What correction workflow, update cadence, correction-response target, internal editorial-history retention period, and public change-log content/visibility should be approved? | Project owner / reviewer | Before first release |
| OQ-11 | What accessibility conformance target, supported browser/version matrix, and test scope should be used? | Project owner / reviewer | Before interface implementation |
| OQ-12 | What hosting/publishing approach and recurring costs are acceptable, and what host-level data-processing disclosure is needed? Assess and report cost and current privacy practices before commitment; record the approved notice before deployment. | Project owner / plan author | Before host commitment and public deployment |
| OQ-13 | Which owner-approved maintainers will maintain and publish the research, and how will repository write/publish access be granted, reviewed, and revoked? | Project owner | Before publication |
| OQ-14 | What skills are available, and what completion/progress measures should be used for the delivered product? | Project owner | Before backlog is finalized |
| OQ-15 | Is the concept document approved after incorporating the expanded statewide public-page scope? It currently remains labelled `Draft`. | Project owner / reviewer | Before specification approval |
| OQ-16 | If GitHub Pages or another host is selected, what plain-language notice will describe host-level visitor-data processing, and who verifies the current provider policy and live configuration? GitHub Pages documentation checked 2026-12-14 says IP addresses are logged and stored for security, but the checked page does not specify retention duration. | Project owner / maintainer | Before public deployment |

## Scope and cost review

No fixed project budget ceiling is documented, and the owner has asked for statewide
research. The operational boundary is the owner-approved agency universe and finite source/search
matrix; this does not promise to find every agency or public record that may exist. Even
within that boundary, reconciling agency populations, researching multiple records topics
for each agency, building a searchable public directory, writing reports, and maintaining
evidence status may require substantial effort and could incur records-request or hosting
costs. This draft does not claim that those costs are known. Assess costs and obtain owner
approval before any expenditure. The owner will confirm actual calendar feasibility and
capacity at the end of the build; that confirmation is not a blanket prerequisite to
starting approved build work. The historical Sep 28–Dec 14, 2026 semester context does not
establish weekly hours or a release date. No delivery date or weekly-hours commitment is
implied. Before interface acceptance, the owner/reviewer must approve the performance measurement
conditions, accessibility conformance target and test scope, and supported browser/viewport
matrix. Until those decisions and test results exist, performance and conformance remain
unverified, not satisfied by assumption.

Review potential cost and workload at each research phase checkpoint and before any
expenditure. Do not cut statewide geographic coverage as the default response to a
workload concern. If a later review finds the public-page build or timing too large, first
defer optional interface features (for example, advanced comparison or dataset downloads)
while preserving the statewide research goal, source traceability, evidence statuses, and
privacy exclusions. Any scope reduction requires the owner's decision and must be reflected
in the concept and specification.

---

## Reviewer sign-off

- [ ] Every `Must` story has at least one functional requirement
- [ ] Every functional requirement has testable Given/When/Then acceptance criteria
- [ ] The data model covers everything the screens display and filters use
- [ ] Empty states, error states, permissions, and edge cases are specified
- [ ] Non-functional requirements are realistic for the time and budget available
- [ ] Nothing here contradicts the approved `CONCEPT-IDEA.md`
- [ ] Scope and cost are reviewed; if any reduction is needed, the cut is agreed and documented

**Verdict:** `Approved` / `Approved with changes` / `Needs rework`

**Reviewer notes:**

>
