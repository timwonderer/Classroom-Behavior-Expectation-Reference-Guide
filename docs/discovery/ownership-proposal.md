# Namespace ownership and migration proposal

**Status: proposed architecture, not ratified domain truth.** Prepared 2026-12-07. Source references below use the IDs in the [provision inventory](provision-inventory.md).

The seven namespaces can cover the current source without adding a new namespace. WORK is the proposed owner of academic decisions, ATT of attendance classification, ROU of classroom movement and operational procedures, COM of interpersonal conduct, and DEV of device use. BASE supplies common scope and interpretive rules. REC is an emerging documentation boundary; the PDF does not establish its proposed records procedures.

## Proposed domain truths and ownership matrix

All domains would inherit the PDF's school/district precedence and syllabus-specificity rule through BASE. Naming a domain does not create authority to change the underlying policy. The maintainer's role as framework approver and any amendment procedure still need explicit foundational documentation.

| Namespace | Proposed purpose and authoritative responsibility | Source basis | Truth consumed | Truth supplied and exclusions |
| --- | --- | --- | --- | --- |
| BASE | Define framework scope, normative vocabulary, precedence, applicability, and document governance | S01–S02 explicitly establish scope and custom terminology. Amendment/version/temporal governance is proposed, not present in the source. | Applicable higher-authority requirements and approved maintainer decisions | Other domains consume one set of scope/interpretation rules. BASE does not independently alter their substantive policies. |
| WORK | Own assignments, submission, deadlines, academic integrity, AI academic use, scoring, and academic recovery criteria | S05–S07, S09, S16–S17 | ATT classification/clearance; ROU pass usage; BASE scope; applicable accommodations | Supplies missing-work status, academic permission, eligibility, and outcomes. Does not classify absences, prescribe device possession, or invent record-retention rules. AI/recovery ownership remains a proposal. |
| ROU | Own contacts/tutoring arrangements, departure procedures, passes, classroom hopping, request allocations, and classroom use of CTH | S03, S11–S15 | WORK missing-work status; school pass restrictions; BASE precedence | Supplies classroom pass usage and movement conditions. Does not redefine CTH software/economic truth, school permission, or assignment extension eligibility. Source does not define late-pass price or purchasing mechanics. |
| COM | Own participation, group interaction, academic-risk norms, respectful speech, and welcoming learning conditions | S04, S19 | BASE scope and external school/civil-rights requirements | Supplies interpersonal expectations and reporting reference. Does not determine academic-integrity scores or manufacture a new sanction schedule. |
| ATT | Own classroom attendance classification, special circumstances, and recognition of required clearance | S08, S10 and the clearance clause within S09.02 | BASE precedence and school clearance authority | Supplies excused/unexcused/conditional status to WORK. Does not itself award an extension or infer school-wide authority to classify attendance. Attendance-triggered work-habits consequences stay attached pending an approved boundary. |
| DEV | Own technology stewardship, account-use expectations, installation restrictions, personal-device storage, and device consequences | S18, S20 | BASE; school/district requirements; instructional context from WORK | Supplies device-use boundaries. Does not grant academic permission to use AI or redefine misconduct scoring. |
| REC | Own approved documentation for record handling, blank templates, and evidence-request procedures | Namespace proposed by maintainer; evidence-of-originality requirement exists in S16.09, but no standalone REC policy exists | WORK evidence purpose and substantive decision criteria; BASE repository/authority limits | Would supply documented handling procedures only after approval. Does not store actual records, adjudicate misconduct, establish recovery eligibility, or create collection/retention powers by implication. |

The complete S09.02 paragraph remains together in the inventory under proposed WORK ownership. During migration, its absence/clearance predicate would reference ATT, while the five-day contact and extension rules would remain WORK-owned. That split requires review against the original paragraph, not two independently rewritten versions.

## Cross-domain dependencies

| Source owner | Consumer | Truth crossing the boundary | Constraint |
| --- | --- | --- | --- |
| BASE | All | Scope, term definitions, precedence, approved temporal rules | Peers do not redefine common meanings |
| ATT | WORK | Excused classification and required clearance | Necessary condition does not automatically grant extension; preserve five-day rule |
| WORK | ROU | Missing-assignment status | ROU owns automatic classroom-hopping denial; WORK owns what missing means |
| ROU | WORK | Classroom late-pass usage/status | WORK owns whether late/locked work can be accepted; do not invent pass validity rules absent from source |
| WORK | REC | Purpose of evidence and recovery criteria | Proposed interface; no new transcript collection or retention duties |
| REC | WORK | Approved handling process, if later established | Handling compliance is not proof of misconduct or recovery eligibility |
| DEV | WORK/ROU | Device availability and use restrictions | Academic task permission is not a personal-device exemption |
| COM | WORK | Non-coercive participation norms | Encouraged collaboration does not make every assignment group work |
| School policies | ROU | Restricted passes and movement limits | Class/CTH allowances cannot override these limits |

WORK and ROU have two distinct directional dependencies; each fact has one owner. They need references, not copies or a shared implementation layer. Grade consequences use “Work Habits,” “work habits,” and “schoolwide” language in different places. Do not collapse these into one grading concept without a decision.

## Minimum foundational documents

| Proposed document | Content already sourced | New decisions required |
| --- | --- | --- |
| DOM-BASE-001 | Framework scope and limits from S01 | Domain ownership, independent downstream governance, documentation-only repository boundary |
| POL-BASE-001 | S01 scope/precedence and S02 custom normative vocabulary | Encoding of boxed terms; exact relationship of syllabus specificity to cross-domain rules |
| POL-BASE-002 | No source amendment procedure | Maintainer approval process, document precedence, versioning, effectiveness, supersession, explicit limits on retroactivity |

DOM-BASE-001 would describe ownership and boundaries; POL-BASE-001 would hold the actual source-derived scope/interpretation provisions, avoiding duplicate rules. Proposed precedence is higher-authority requirements, then the approved BASE governance rules, then domain-owned policy under those rules, then procedures/templates and published representations. A domain document defines ownership rather than overriding a peer's substantive policy. This hierarchy is a governance proposal, not a finding that it already exists.

Use the four metadata fields discussed earlier—Version, Effective Date, Supersedes, Authority—if approved. Start document versions at 1.0 on establishment; do not equate that establishment date with policy effectiveness. Use `Unverified — maintainer determination required` rather than inventing an effective date in a draft. A final effective document needs an approved applicability statement. Recent amendments may require separate dated provisions or documents so that one header does not falsely backdate them. No repository-wide retroactivity rule is proposed.

## Proposed structure and initial document inventory

Retain this discovery package separately from future canonical documents. Introduce only DOM and POL identifiers initially, plus templates/procedures when actual content is approved. There is no demonstrated need for an INV-ARC or FEAT software layer in this documentation repository. Any adoption of those additional types should be a separate decision rather than an imitation of CTH.

```text
docs/
  discovery/                     current evidence and proposals
  BASE/                          DOM-BASE-001, POL-BASE-001, POL-BASE-002
  WORK/                          DOM-WORK-001, POL-WORK-001 through 003
  ROU/                           DOM-ROU-001, POL-ROU-001, quick-facts.md
  COM/                           DOM-COM-001, POL-COM-001 through 002
  ATT/                           DOM-ATT-001, POL-ATT-001
  DEV/                           DOM-DEV-001, POL-DEV-001 through 002
  REC/                           DOM-REC-001 after scope approval
```

| Proposed destination | Source mapping | Notes |
| --- | --- | --- |
| POL-BASE-001 scope and interpretation | S01–S02 | Preserve custom definitions and typography semantics |
| ROU quick facts | S03.01–02 and S03.05–08 | Contact options remain linked to the ordering requirement |
| POL-ROU-001 classroom routines | S03.03–04, S11–S15 | Written tutoring notice, contact ordering, movement, and passes; retain recent additions |
| POL-COM-001 class norms | S04 | Do not restore historical deleted duties |
| POL-COM-002 welcoming environment | S19 | Preserve external assertions as source material pending verification |
| POL-WORK-001 assignments and submission | S05–S07, S09 | ATT owns clearance predicate in S09.02; preserve cross-reference and full original context |
| POL-WORK-002 AI academic use | S16 | Includes disclosure, scoring, and source recovery evidence requirement |
| POL-WORK-003 academic integrity | S17 | Attribution and copying; cross-reference AI policy |
| POL-ATT-001 attendance | S08, S10; classification/clearance predicate from S09.02 | Athletics stays always excused; do not imply unconditional extension |
| POL-DEV-001 responsible technology use | S18 | Keep recommendation lead-ins attached to child bullets |
| POL-DEV-002 personal devices | S20 | Preserve school hours, device examples, and consequence wording |
| DOM-REC-001 records boundary | Maintainer-approved architecture, not migrated source policy | No invented postmortem, retention, evidence-request, or recovery amendment |

Identifiers are proposed stable names, not approved authority. A source unit may have multiple destination references only when each clause's ownership is explicit; there should be one normative copy of each clause. The ledger will need clause-level child IDs for any such split before migration. The PDF source inventory is complete at paragraph/list-item granularity, not yet a migration-equivalence certification.

## Unresolved findings

These findings describe interpretation or design questions. They do not correct the source.

| ID | Evidence | Finding and required treatment |
| --- | --- | --- |
| F01 | S02; S13.02 | Defined force depends on boxed formatting. Recent restricted-pass MUST terms are unboxed. Maintainer confirmed the addition's substance, not its typographic interpretation. Preserve source and decide representation explicitly. |
| F02 | S10.08; S13.02; maintainer clarification | Recent changes are intentional. Exact effective dates remain unknown; do not backdate from the school-year title. |
| F03 | S09.02 and S10 | Excused categories versus named clearance and five-day extension eligibility: clarify how clearance applies to always-excused cases. Do not silently exempt them from a stated prerequisite. |
| F04 | S07.04; S09.02 | Permanent grading-period locks, written extensions, and accommodations have unclear interaction at the period boundary. Preserve all wording; do not invent precedence among these clauses. |
| F05 | S12.01–04; S13.01; S15.02 | General explicit-permission requirement includes imminent-threat relocation; no-pass windows coexist with emergency restroom route. Source does not specify reconciliation. School emergency/accessibility rules need separate verification before asserting compatibility. |
| F06 | S02.06; S13.01; S14.01; S20.08 | MAY/MAY NOT mean recommendation or probability in the source, yet appear in one-student limits, hopping, and device-return language. Do not translate them into conventional permission/prohibition automatically. |
| F07 | S16.09 | AI detection standard, acceptable originality evidence, reviewer, procedure, and recovery outcome are not defined. No authority to mandate AI transcripts or postmortems follows from this gap. |
| F08 | S16.03–08 | AI use is allowed for some work but AI-generated portions do not score. Preserve both; do not interpret permission as credit eligibility. |
| F09 | S17.01 and S17.05 | Attribution explicitly covers paraphrase/summary, while copying including paraphrase/summary is prohibited. Intended distinction needs explanation or amendment; no silent rewrite. |
| F10 | S17.05 | Zero also applies to the student whose work is copied, with no stated knowledge/consent condition. Preserve this condition gap for review. |
| F11 | S07.06; S08.01; S11.01; S16.09; S20.09 | Grade concepts, “repeated,” “excessive,” and “more serious consequences” are not fully defined. No new thresholds or sanction schedule in structural migration. |
| F12 | S18.02–09 and S18.11–17 | Child bullets saying “Never” inherit SHOULD lead-ins. Flattening them into MUST NOT would strengthen policy. |
| F13 | S18.18 | Responsibility includes unauthorized account activity without specified exceptions or an adjudication process. Do not add exceptions or enforcement machinery during migration. |
| F14 | S15.02; S18.10/19; S19.02/03; S20.09 | External school/district/legal assertions lack complete dated source citations here. No compliance finding is made. Verification is separate from verbatim migration. |
| F15 | S20.01/05 and S20.08/09 | Definition uses “not related to classroom learning” but lists personal laptops/tablets. Classroom-use exceptions, accommodations, and instructional-time versus school-hours scope need review, not assumptions. |
| F16 | S03.03–08 | Contact order is mandatory but escalation timing and audience are unspecified; tutoring notice's exact scope is unclear. Keep original phrasing. |
| F17 | S01; historical Class Norms | Current source names school/district precedence; historical text additionally named state/federal authority. A broader foundation must be approved rather than silently restored from history. |
| F18 | Repository baseline and source | No license or exact overall effective date established. Do not claim downstream permission or select a license on the maintainer's behalf. |
| F19 | S16.09; proposed REC namespace | Source requires evidence for recovery but establishes no retention, access, disposal, or evidence-request system. These are new governance work if desired. |

## Decisions before decomposition

1. Approve the ownership matrix, particularly WORK ownership of AI and recovery criteria, ATT ownership of attendance/clearance, and REC's non-adjudicative boundary.
2. Approve document identifiers, the minimal DOM/POL structure, foundational authority, and version/metadata conventions. CTH conventions may inform this choice without becoming a normative dependency.
3. Decide how source typography maps to canonical text, including the unboxed recent additions. This affects meaning, not just visual style.
4. Supply or explicitly leave unresolved the effective dates of the baseline and recent amendments. Decide licensing before offering downstream reuse rights.
5. Identify findings that block a faithful decomposition versus those to preserve unchanged and address in a later policy-amendment process. Approval of architecture alone does not resolve findings or authorize new policy.

## Recommended migration sequence

1. Review this inventory and record decisions against the matrix and findings. Retain the current PDF and its fingerprint as source evidence.
2. Draft only the approved foundational/domain documents, clearly separating newly established governance from source-derived classroom provisions. Do not claim that all governance rules already existed in the monolith.
3. Assign clause-level child locators wherever a compound unit must split across destinations. Record original text, destination, and preserved context for every clause; unexplained omissions, additions, and duplicate normative ownership block completion.
4. Move source-derived text without policy edits. Keep list lead-ins, exceptions, examples, actor relationships, time windows, sanctions, and custom vocabulary attached. Review WORK/ATT and WORK/ROU interfaces together.
5. Review equivalence against the PDF, including boxed terms and condition-to-outcome relationships. Text comparison alone cannot certify equivalence. Retain an unresolved-findings register and obtain explicit approval of the migrated baseline.
6. Make policy amendments separately, with their own authority, effective dates, and supersession statements. New REC procedures belong here unless separately approved as new governance.
7. Consider student-facing publication only after the baseline is approved. A static site or compiled PDF should represent canonical documents; no site, release automation, or records application is part of this discovery work.
