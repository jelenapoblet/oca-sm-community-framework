# Proposal: Notify OCA maintainers about relevant Odoo work outside the OCA

> Status: Under WG review
>
> Idea issue: none, this PR is the initial proposal · Proposed owner: open (idea by @smaddlsoft) · Date: 2026-12-28

## Requested roadmap change

- **Change type:** Add initiative
- **Roadmap entry affected:** New. Related to `Contributor onboarding and recognition`, which takes over once somebody has been invited.
- **Proposed status:** Pending WG review
- **Proposed quarter / strategic sequencing:** Q1 rules and prototype, Q2 pilot, Q3 decision, in line with the [candidate sequencing](../../roadmap/2027.md#candidate-quarterly-sequencing--not-approved)
- **Reason for change and alternatives:** No current roadmap entry actively approaches developers who already publish Odoo modules elsewhere. Alternatives are listed below.
- **Roadmap diff included in this PR:** Yes

## Strategic alignment

- **OCA strategic goal:** 2, Welcoming home for contributions. Secondary: 1, Preferred open collaboration environment for Odoo delivery.
- **S&M objective(s):** 2.1 First-time contributor conversion (primary), 2.2 Contributor onboarding engagement, 1.2 Referrals to OCA App Store and repositories. See the [2027 objectives](../../strategy/2027-objectives.md), workstreams "Participation and recognition" and "Visibility and discoverability".
- **Cross-WG partners / dependencies:** Community Health (onboarding), Governance (AI policy), Internal Tools (bot account and hosting), PSCs of the repositories we point people to.

## Problem and audience

Many people improve Odoo in public repositories outside the OCA, and some do not know that the OCA exists. Their modules overlap with OCA modules or fill gaps the OCA has, but the work stays isolated.

This is based on personal observation. How many such repositories exist, and how many are a good match, is the first thing to measure.

The audience is developers and companies that publish Odoo modules on GitHub and do not contribute to the OCA yet.

## Proposed approach

1. An AI agent scans public GitHub repositories weekly for Odoo modules, through the GitHub API.
2. It compares them with OCA modules and open PRs, and sorts matches into overlap (an OCA module does something similar) and gap (nothing comparable in the OCA).
3. A bot notifies the maintainers of the matching module, similar to the existing OCA bot message when a module they maintain is modified: "There is relevant activity outside the OCA for a module you maintain, you may want to reach out." It includes the link, the reason for the match and a short text they can adapt.
4. Modules without a maintainer, and gaps, go to the PSC of the closest OCA repository.
5. The maintainer decides whether to reach out, in their own name. Doing nothing is fine, and no central team has to work through a queue.

The bot never writes in external repositories. The [OCA AI policy](https://github.com/OCA/.github/blob/master/AI_POLICY.md) does not permit unsupervised agentic tools, and the [GitHub Acceptable Use Policies](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies) prohibit bulk automated activity and unsolicited advertising. A message from somebody who maintains a related module is also more credible than one from a bot.

Alternatives considered:

- **Automatic comments in external repositories:** no effort for maintainers, but conflicts with the points above.
- **Volunteers who review and send every message:** depends on a permanent team that is unlikely to be available.
- **Public report only:** simple, but easily overlooked.

## Scope and deliverables

- **In scope:** weekly scan, matching, notifications to OCA maintainers and PSCs.
- **Out of scope:** automatic posting in external repositories, emails or other contact outside GitHub, copying external code into the OCA, judging the quality or licensing of other people's work in public.
- **Deliverables and acceptance criteria:**
  - Notification rules: grouped per maintainer, at most weekly, each external repository reported once, easy opt-out.
  - Scan prototype producing matches, with the reason for each one.
  - Notification and suggested outreach text agreed with the WG.
  - Pilot in a few OCA repositories whose PSCs agree, followed by a results report.

## Expected impact and measurement

- **Outcome / KPI:** external developers who open their first OCA PR after being contacted. Supporting: share of notifications maintainers find relevant, share that lead to contact, opt-outs.
- **Baseline:** to be measured
- **Target:** to be set after the pilot
- **Measurement source and reporting cadence:** log of notifications, maintainer feedback and GitHub activity, reported monthly during the pilot

## Resources and risks

- **Volunteer roles / skills:** Python and GitHub API developer, a few PSCs for the pilot. No permanent review team.
- **Estimated time and cost:** to be estimated with the prototype. Costs are AI usage and possibly hosting.
- **Dependencies, privacy, conflicts of interest and other risks:**
  - Notification fatigue, as maintainers are volunteers too: only strong matches, grouped, with opt-out.
  - Wrong matches: maintainers can mark them as not relevant, and the pilot measures this.
  - Personal data: store only repository, module, contact date and outcome, and agree on retention.
  - More first-time PRs than reviewers can handle: only repositories whose PSC agrees take part.
- **Approvals required:** S&M WG; Governance WG on the AI policy; Internal Tools and the participating PSCs for the notifications; Executive Director for budget.

## Execution plan

| Milestone | Owner | Target date | Related issue |
|---|---|---|---|
| Planning: notification rules, scan prototype | TBD | Q1 2027 (proposed) | TBD |
| Delivery: pilot | TBD | Q2 2027 (proposed) | TBD |
| Impact review: continue, change or stop | TBD | Q3 2027 (proposed) | TBD |

## Review and decision record

- **WG discussion:** this PR
- **Decision:** Pending
- **Decision owner(s):** TBD
- **Decision date:** TBD
- **Required authorizations completed / pending:** all pending
- **Related execution Issues / Project item:** TBD
- **Conditions / follow-up:** TBD
