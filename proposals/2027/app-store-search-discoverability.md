# Proposal: Improve search and discovery in the OCA App Store

> **Status:** Pending S&M WG review — **illustrative example**, not an approved OCA project
>
> **Idea issue:** Not required; this PR serves as the initial concrete proposal
>
> **Proposed owner:** TBD (joint initiative, with technical owner to be confirmed)
>
> **Date:** 2026-12-14

## Requested roadmap change

- **Change type:** Refine an existing exploratory initiative into a concrete project proposal.
- **Roadmap entry affected:** `App Store and discoverability improvements` in `roadmap/2027.md`.
- **Proposed status:** Pending WG review.
- **Proposed quarter / strategic sequencing:** Discovery and baseline in Q1 2027; implementation timing TBD after technical review.
- **Reason for change and alternatives:** Turn a broad discoverability goal into a reviewable initiative with an owner, evidence-gathering and measurable outcomes. Alternative: retain the broad roadmap entry until a technical audit is available.
- **Roadmap diff included in this PR:** Yes. Avoids adding a duplicate initiative under the existing App Store discoverability umbrella.

> This is a strategic proposal. It does **not** establish that the current search is defective, commit OCA to a particular implementation, or authorize technical work or spending.

## Strategic alignment

- **OCA strategic goal:** Goal 1 — Preferred open collaboration environment for Odoo delivery.
- **S&M objective(s):** 1.2 — Referrals to OCA App Store and repositories; related website discoverability and qualified visitor engagement.
- **Cross-WG partners / dependencies:** Internal Tools (App Store/site implementation and technical feasibility); App Store maintainers and relevant PSCs; S&M (positioning, user needs and measurement); Executive Director (resource coordination). Validate the appropriate technical ownership before proceeding.

## Problem and audience

**Hypothesis to validate:** Users may struggle to discover the most relevant OCA modules and applications for a business need, Odoo version or functional category. This could reduce adoption and visibility of community-maintained solutions.

**Audiences:** Odoo implementers and developers, consultants, OCA contributors and business users exploring available open-source functionality.

We have **not** yet performed a search usability audit, collected user evidence or established baseline search-to-discovery metrics. Do not treat this hypothesis as a confirmed defect.

## Proposed approach

### Phase 1 — Discovery and evidence (proposed)

1. Review the current App Store search experience and its technical architecture with the responsible maintainers.
2. Collect representative search use cases from integrators and contributors: functional keyword, module name, category, Odoo version, repository and maintainer.
3. Identify gaps using observed behavior and evidence (for example: ambiguous results, relevant items difficult to find, unclear filter behavior). Do not assume any capability is absent before testing it.
4. Establish baseline search usage and onward navigation metrics, where measurement is technically and legally feasible.
5. Produce a prioritized set of improvements and a minimal viable scope for technical review.

### Phase 2 — Candidate improvements (subject to findings)

- Clearer ranking or relevance when searching by functionality.
- Review of existing filters and discoverability of version, category, repository and maintenance status **where data is available**.
- Better module descriptions, metadata or search aliases where maintainers agree.
- Clearer onward navigation to repositories and contribution opportunities.
- Search analytics and feedback loop with appropriate privacy controls.

These are candidate options, **not approved requirements**.

## Scope and deliverables

**In scope for the initial proposal:**
- Usability / search discovery audit.
- Evidence-backed user scenarios and baseline.
- Technical feasibility review with the owning WG and maintainers.
- Prioritized requirements and proposed KPI definitions.
- Follow-up execution Issues only after authorization.

**Out of scope until separate technical approval:**
- Changes to production App Store architecture or search engine.
- Repository metadata schema migrations.
- New hosted services, procurement or spending.
- Promising specific performance gains without baseline evidence.

**Acceptance criteria for discovery:**
- Documented current-state assessment and stakeholder feedback.
- Prioritized improvement list with technical dependencies and estimated effort.
- Baseline/measurement plan and draft success criteria.
- Identified owner and decision on whether to proceed with implementation.

## Expected impact and measurement

| Measure | Baseline | Candidate direction | Source |
|---|---|---|---|
| Search-to-repository navigation rate | TBD | Increase | App Store analytics, if supported |
| Successful task completion in sample search scenarios | TBD | Increase | Structured user testing |
| Zero-result or reformulated searches | TBD | Reduce friction where measured | Search logs/analytics, subject to privacy review |
| Qualified referrals from OCA website to App Store | TBD | Increase | Web analytics |

No numerical targets are proposed until instrumentation and baselines are confirmed.

## Resources and risks

- **Volunteer roles / skills:** App Store maintainer, search/backend developer (if implementation proceeds), UX reviewer, analytics contributor, S&M liaison.
- **Estimated time and cost:** TBD after technical scoping. Discovery ideally volunteer-led; no budget commitment is implied.
- **Dependencies:** Existing platform capabilities, taxonomy/metadata quality, compatibility/version representation, analytics/privacy constraints and technical owner capacity.
- **Risks:** Treating the App Store as a marketing-owned technical project, duplicating ongoing Internal Tools work, over-promising features, or modifying production without owner consent.
- **Approvals required:** S&M WG strategic alignment; Internal Tools / responsible maintainers for technical scope and delivery; Executive Director and/or Board if resource, budget or policy decisions fall beyond delegated authority.

## Execution plan

| Milestone | Owner | Target date | Related issue |
|---|---|---|---|
| Review strategic fit and confirm technical counterpart | S&M WG + relevant WG | TBD | TBD |
| Collect search use cases and assess current experience | TBD | Q1 2027 (proposed) | TBD |
| Validate metrics and baseline | TBD | Q1 2027 (proposed) | TBD |
| Agree feasible MVP / resources | Technical owner + relevant decision-makers | TBD | TBD |
| Implementation and impact review | To be decided after scope approval | TBD | TBD |

## Review and decision record

- **WG discussion:** Pending.
- **Decision:** Pending S&M WG review.
- **Decision owner(s):** TBD.
- **Decision date:** TBD.
- **Required authorizations completed / pending:** None assumed; technical and resource review pending.
- **Related execution Issues / Project item:** Not created; this PR is the demonstration.
- **Conditions / follow-up:** Confirm whether this should remain within the broader App Store discoverability initiative or become a separate workstream. Do not merge as an approved project until the relevant decision is recorded.
