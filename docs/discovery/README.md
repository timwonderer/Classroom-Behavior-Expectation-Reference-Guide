# Reference guide refactor discovery

This package inventories the current classroom expectations and proposes ownership across BASE, WORK, ROU, COM, ATT, DEV, and REC. It is **non-normative planning material**, prepared on 2026-12-07. It does not establish domain truth, amend classroom policy, or authorize new record collection.

## Review materials

- [Provision inventory](provision-inventory.md): 120 source units across 20 content sections, with source wording, page locations, classifications, actors, conditions, consequences, proposed owners, and dependencies.
- [Ownership and migration proposal](ownership-proposal.md): domain boundaries, document structure, unresolved findings, and decisions before migration.
- [Machine-readable inventory](provision-inventory.json): the same 120 units, including explicit inherited-context links.
- [Preserved source PDF](sources/chemistry-expectation-2026-2027.pdf): the eight-page attachment supplied for this refactor.
- [PDF text extraction](sources/pdf-text-extraction.json): page-specific extraction retained for comparison; PDFKit reading order sometimes differs from rendered reading order.

## Source baseline

The source title is *Chemistry in the Earth Systems — Student Behavior Expectation — 2026–2027*. Its About section applies expectations to all classes taught by Mr. Chang, subject to a more specific syllabus rule and school/district precedence. The chemistry cover does not alone narrow that stated scope.

The maintainer confirmed on 2026-12-07 that athletics being always excused, restricted-pass requirements, and the CTH/school-policy limitation are recent changes. They are intentional current-source provisions, not conflicts to reconcile against the older Markdown attachment in the referenced conversation. Their exact effective dates have not been supplied. The school-year label is not evidence that each recent amendment applied from the beginning of that year.

Source SHA-256: `c50515c71ba1d53fab56cabbc835ba2a4c281d641210eb00b90348ee98fddeaa`.

The [earlier discussion](chatgpt-conversation://6b15c176-e9b0-83e8-befb-a86053dcbcb5) provides planning context. The maintainer proposed the seven namespaces and confirmed that this is a documentation repository, not a place to retain actual records. Assistant-generated governance conventions in that conversation remain proposals unless separately approved.

## Repository assessment

The baseline is commit `748c1aa0a0db92e4701e3d9f7ae568cf0496225d`, dated 2026-12-07, titled `remove obsolete old docs`. Its tracked tree is empty. The worktree was clean before this package was added.

Local history contains a Class Norms document, StackEdit metadata, and temporary/duplicate variants. The last substantive pre-deletion file at `3203b05:1_Class_Norms.md` is dated 2025-08-22. It provides provenance, not a current policy baseline. Examples of historical differences:

| Historical Class Norms | Current PDF | Migration treatment |
| --- | --- | --- |
| Explicit school, district, state, and federal precedence | About section names school/district; Class Norms names school rules | Preserve current wording; discuss a broader hierarchy as governance work |
| Explicit warning against risks causing bodily injury | Academic-risk encouragement without that separate warning | Do not silently restore historical text |
| Relevant materials “and nothing else” | Relevant materials required; extra phrase absent | Use current wording |
| SHOULD try multiple communication methods | CAN use different methods | Preserve the change in defined term |
| SHOULD report unjustified peer pressure | No corresponding reporting sentence | Do not create a reporting duty during migration |

No local INV-CORE, INV-ARC, DOM, FEAT, licensing document, publication configuration, application code, or `pytest_result` directory exists at the baseline. There is therefore no local INV-ARC or FEAT specification to cite as implementation authority. This package is authorized by the maintainer's request to inventory and propose ownership; it is not implementation of a software feature. CTH remains an architectural reference, with no imported normative authority and no dependency on its repository.

## Inventory method and verification

The inventory preserves paragraphs and list items as source units. Some units contain multiple linked provisions; 120 is not an atomic-duty count. Original words remain in order within each unit, while whitespace and list markers are normalized. Inherited context is explicit for contact options, class norms, late-work exceptions, absence categories, departure reasons, AI rules, attribution elements, technology recommendations, and device examples.

The earlier Markdown export was used as a transcription aid, then reconciled against the current PDF, including both recent changes. Verification found identical content-word counts between the complete inventory and PDF pages 2–8 after excluding headings and list markers. This is an omission/duplication check, not proof of normative equivalence or typography preservation. Of 120 units, 116 also matched a contiguous normalized word sequence on their assigned PDF page. The four extraction-order exceptions are S02.03, S04.02, S04.06, and S11.02; their reading order was checked against rendered pages 2, 3, and 5. Athletics placement and the new pass paragraph were visually checked on pages 4 and 5.

The preserved PDF is byte-identical to the supplied attachment. Inventory IDs are unique, inherited-context references resolve, all seven namespaces remain in the proposal, and REC has no invented source provisions. Targeted document checks were used; no application test suite exists or was run. External policy/legal references were retained as unverified source assertions; this package is not a compliance assessment.

The inventory does not reproduce boxed normative typography. The PDF remains the evidence for that distinction, including the unboxed MUST terms in the recent pass paragraph. A future migration needs a separate typography/force review before equivalence can be approved.
