# BASE-DOC-000: Documentation Standard

| Reference Number | Version | Effective Date | Supersedes | Authority Level |
|------------------|---------|----------------|------------|-----------------|
| BASE-DOC-000 | 1.0 | 2026-12-07 | None | Constitutional |

## I. Purpose

This standard defines authority classification, namespace taxonomy, naming, terminology preservation, metadata, document structure, dependencies, and amendment requirements for the classroom governance framework.

## II. Scope

This standard governs formal framework documentation and its distinction from supporting reference, source, and review material. Authoring requirements do not independently create classroom obligations or confer authority on their authors.

## III. Authority Level

**Constitutional — Tier 1.** This standard is subordinate to BASE-CORE-001 and applicable external authorities. It organizes documentation within those boundaries; neither its namespace nor its subject permits it to redefine the supreme internal authority.

## IV. Dependencies

### Governing dependency

- [BASE-CORE-001](BASE-CORE-001_FOUNDATIONAL_GOVERNANCE.md): supremacy, authority boundaries, single ownership, documentation-only scope, temporal applicability, and amendment authority.

### Supporting reference

- [BASE-DOC-001](BASE-DOC-001_DOCUMENTATION_INDEX.md): the catalog maintained under this standard. This maintenance/navigation reference is not a superior or reciprocal source of authority.

## V. Authority Tiers

| Tier | Classification | Function |
|------|----------------|----------|
| 0 | Foundational | Core identity and boundaries; BASE-CORE-001 is expressly supreme over all other internal documents. |
| 1 | Constitutional | Structural governance, subject ownership, and organization of subordinate requirements. |
| 2 | Normative | Concrete classroom policies and documentation or operational procedures within higher-tier limits. |
| 3 | Informative | Explanations, evidence, examples, proposals, and history; no independent governing requirements. |

Namespace, folder, identifier, recency, imperative wording, and document title do not assign authority. An effective governing document identifies its approved tier, scope, version, applicability, and superior constraints. Another Foundational document cannot displace BASE-CORE-001 without an express amendment of that document.

Informative quotations retain provenance without acquiring independent authority. Archived material is labelled as historical, identifies its successor where one exists, and is not cited as current authority. It may evidence historically applicable policy without authorizing new retroactive action.

## VI. Namespace Taxonomy

| Namespace | Subject scope |
|-----------|---------------|
| BASE | Foundational authority, interpretation, and documentation governance |
| WORK | Student work, assignments, submission, late work, and academic integrity |
| ROU | Classroom routines, departure procedures, hall passes, and classroom use of CTH |
| COM | Classroom norms, interpersonal conduct, and a welcoming environment |
| ATT | Attendance, absences, special circumstances, and athletics |
| DEV | Responsible technology use and personal electronic devices |
| REC | Documentation governing records, blank templates, and prompt packages |

Namespace and authority tier are independent classifications. Each approved subject-ownership document states purpose, scope, governing authority, responsibilities, exclusions, dependencies, and truth supplied to or consumed from other namespaces. Naming a namespace does not decide an unstated cross-domain boundary or confer new authority.

Formal documents reside under `docs/<NAMESPACE>/`. Supporting discovery and review materials are organized separately. Directory placement expresses subject organization, not effective status or authority. REC contains documentation, never actual student records. ROU's description of classroom CTH use does not govern the external application's implementation or override school restrictions.

## VII. Identifiers and Filenames

Formal identifiers and filenames use:

```text
<NAMESPACE>-<SUBJECT>-<NNN>
<IDENTIFIER>_<DESCRIPTIVE_TITLE>.md
```

The namespace is one of the seven names in §VI. Subject codes describe subjects within a namespace, not new authority tiers or top-level namespaces. Codes require maintainer approval. CORE identifies core governance and DOC identifies documentation governance within BASE.

Identifiers use three-digit numbers, including leading zeros. Numbering distinguishes documents; it does not assign precedence. `000` may identify a subject's defining standard, but a foundation is not required to carry that number. BASE-CORE-001's supremacy derives from its declaration, not its suffix. BASE-DOC-000's relationship to BASE-DOC-001 derives from authority and dependencies, not numerical order.

Identifiers remain stable across ordinary revisions. Version numbers belong in metadata; titles use underscore-separated descriptive words in filenames. A deliberate identifier change records the prior identifier in Amendment and updates the index and inbound references. It does not create a compatibility alias or duplicate normative copy. Additional document families require explicit justification and approval.

## VIII. Normative Terminology and Meaning Preservation

### Canonical authoring convention

Defined normative keywords use uppercase spelling enclosed in Markdown inline code delimiters. Only explicitly marked keywords invoke the specialized definitions below. Unmarked occurrences retain their ordinary contextual meaning.

The absence of a marked keyword does not automatically make a provision non-normative. Declarative requirements may derive their force from the document's authority, scope, and applicability. Visual presentation communicates normative meaning but does not independently establish it.

### Classroom policy vocabulary

The following definitions preserve the established classroom-specific wording. Conventional technical-specification meanings do not replace them.

| Terms | Source definition |
|-------|-------------------|
| `MUST` / `MUST NOT` | “something has to be followed exactly as written or serious consequences will happen.” |
| `SHOULD` / `SHOULD NOT` | “something is considered to be the best option available and following it is highly recommended to get the best outcome.” |
| `CAN` / `CANNOT` | “something is a possible option to be chosen and you should choose based on your preference and context.” |
| `WILL` / `WILL NOT` | “this is the only outcome or result that can happen” |
| `MAY` / `MAY NOT` | “strong recommendation for or against something or high possibility for a particular outcome” |

### Canonical Markdown examples

These examples illustrate keyword representation; they do not independently establish classroom rules.

```markdown
Students `MUST` follow submission instructions.

Students `SHOULD` review their work.

Students `CAN` use authorized resources.

Students `MUST NOT` use AI during examinations.
```

Alternative publication formats may use different visual treatments, including bold, boxed, gray-highlighted presentation, provided the semantic distinction remains accessible and unambiguous. The canonical convention uses standard Markdown and requires neither a custom Markdown dialect nor a custom renderer.

### Historical terminology migration

The canonical representation does not retroactively determine the meaning of historical typography. Convert historically marked normative keywords into the inline-code representation while preserving the contextual force of unmarked language. Do not automatically convert every uppercase occurrence into a defined keyword. Refer ambiguous or inconsistent historical formatting to the maintainer for explicit determination.

Preserve inherited normative force from list lead-ins and surrounding provisions, along with actors, conditions, exceptions, outcomes, and the distinction between explanation and governing requirements. A change of representation is not authorization to alter these meanings. Quoting vocabulary or providing authoring examples does not independently create sanctions or student obligations.

## IX. Metadata and Document Structure

Every formal document begins with its title and this five-column metadata structure:

| Reference Number | Version | Effective Date | Supersedes | Authority Level |
|------------------|---------|----------------|------------|-----------------|
| Document identifier | Revision | Effective applicability | Replaced instrument/version or None | Explicit tier |

Reference Number identifies the document. Version identifies a revision. Effective Date states applicability, not file creation or document establishment. Supersedes identifies the replaced instrument/version and any partial replacement scope. Authority Level states the tier independently of namespace.

Draft metadata visibly identifies draft status and non-effectiveness. An index entry, version label, or file date cannot supply missing approval. Document establishment and approval evidence are recorded under Amendment; no additional mandatory metadata column is required. Mixed effective dates use identified provision-level applicability rather than a misleading common date. Recording earlier verified policy effectiveness does not claim that the documenting instrument existed earlier.

Formal documents use this section order:

1. **I. Purpose** — one paragraph stating the document's objective.
2. **II. Scope** — governed subjects, audiences, and boundaries.
3. **III. Authority Level** — tier and subordination or explicit supremacy.
4. **IV. Dependencies** — governing dependencies distinguished from supporting references.
5. **V onward: Content sections** — enduring document-specific requirements or catalog content.
6. **Last: Amendment** — amendment procedure, approval/establishment record, applicability, provenance, and revision history.

Keep enduring requirements separate from transient project state. Findings, pending proposals, draft-review decisions, and phase-specific restrictions belong in Amendment or supporting review records, not in the permanent normative body. Catalog entries identify documents without declaring them effective; actual review/approval status is recorded in their metadata and Amendment records. Revision notes belong under Amendment, not ahead of Purpose. Informal discovery artifacts do not become governing documents merely by resembling this structure. Agent instructions, agent memory, and AI-generated findings are non-authoritative; they cannot establish, amend, or override framework requirements.

## X. Dependencies and Index Integrity

A governing dependency identifies the authority and requirements consumed. Supporting references provide explanation, navigation, or provenance without conferring authority. Architectural examples are labelled as such and do not import their external system's requirements.

The internal governing direction is BASE-CORE-001 → BASE-DOC-000 → BASE-DOC-001. BASE-CORE-001 has no superior internal dependency. Supporting references in the opposite direction do not create authority edges. Mutual citations cannot bootstrap authority or activate unratified documents.

Cross-namespace dependencies identify what is consumed without independently redefining the owner's truth. A later date or an index entry is not an amendment. Unresolved ownership is referred for an explicit decision.

The index covers every formal document. Registration cannot ratify a document, change its tier, assign an unknown effective date, or supersede another instrument. Additions, revisions, relocations, and retirement require targeted checks of identifiers, index coverage, dependencies, provenance, and affected local links.

## XI. Amendment

### Amendment procedure

The first ratified revision is version 1.0. Until explicit maintainer ratification, the document retains draft status. Ratification identifies the approved document revision and its effective date; approval and establishment are recorded under this Amendment section. A commit, merge, index entry, or publication event is not evidence of ratification.

Revisions remain subordinate to BASE-CORE-001. Identify changed sections and distinguish editorial changes, source-preserving structural changes, new governance, and substantive policy amendments. Record the approving maintainer and decision, establishment date, effective applicability, replaced version/scope, and effects on dependent documents.

Update Version and Supersedes on adoption. Review Effective Date for accuracy rather than mechanically resetting it on every edit. Preserve unchanged applicability. Any retroactive authorization remains explicit, named, and scoped within its governing document. No revision of this standard can indirectly amend BASE-CORE-001.

### Ratification and establishment

| Record | Value |
|--------|-------|
| Approved document | BASE-DOC-000 |
| Approved source revision | Draft v0.3 normative contents |
| Established version | 1.0 |
| Approving Maintainer | Timothy Chang |
| Establishment Date | 2026-12-07 |
| Effective Date | 2026-12-07 |
| Supersedes | None — no previously effective framework instrument |
| Approval basis | Explicit maintainer declaration, “Foundational Governance — Ratification,” recorded in the [foundational decision register](../discovery/foundational-decision-register.md) |

The approved normative contents of draft v0.3 are preserved without substantive modification. This establishment authorizes no retroactive application of newly established foundational governance and no further migration or policy amendment.

### Provenance

The exact vocabulary in §VIII derives from page 2 of the [source PDF](../discovery/sources/chemistry-expectation-2026-2027.pdf), inventory S02. The maintainer authorized uppercase inline-code representation for canonical keywords. This does not decide the force of historically unboxed or inconsistently marked terms. F01 and F06 remain source-interpretation findings where applicable; no source conversion is performed here.

Metadata, section order, tier labels, and reference-integrity conventions adapt CTH SOP-DOC-000 v3.7 and SOP-DOC-001 v3.80. They supply no governing authority, document families, software requirements, or publication implementation. Source fingerprints and detailed adaptation provenance remain in the register. F07/F19 and other policy findings are not resolved.

### Revision history

- **1.0, established and effective 2026-12-07:** Timothy Chang explicitly ratified the normative contents of draft v0.3. Updated metadata, approval/establishment records, and affected references only; no substantive normative change and no previously effective instrument superseded.
- **0.3 (draft), prepared 2026-12-07:** Established the authorized inline-code authoring convention while retaining all five paired definitions; added historical-interpretation safeguards, non-authoritative agent-material treatment, and first-ratified version 1.0. No custom renderer, source migration, or ratification.
- **0.2 (draft), prepared 2026-12-07:** Accepted Constitutional classification for review; revised root references to BASE-CORE-001; removed the unnumbered-root exception and universal `000` foundation assumption; moved project state to Amendment and the register. Establishment and effectiveness unassigned.
- **0.1 (draft), prepared 2026-12-07:** Initial unratified documentation-standard proposal. No effective predecessor replaced.
