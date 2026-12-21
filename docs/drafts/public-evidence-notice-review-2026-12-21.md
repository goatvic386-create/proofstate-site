# PROOFSTATE public evidence notice — review draft

- Date prepared: 2026-12-21
- Status: DRAFT FOR VICTOR REVIEW — NOT PUBLISHED
- Scope: proposed replacement/addition to the public site's evidence notice.
- Budget: $0; no paid services or trials used.
- Approval boundary: Victor approved preparing the revised draft and recording the work. No live-site publication, default-branch change, merge, or transfer is authorized by this record.

## Inspection findings

The current `proofstate-site` default branch is `main`, at commit `130e39cc1a620a0408d058dfcd289e9d36fea3ee`.

The inspected `index.html` currently contains a general verification note saying the page describes project aims and does not claim every proposed capability is complete or independently validated. The exact phrase “Content is user-generated and unverified” does not appear in that file. Therefore, the origin/location of that exact phrase remains UNKNOWN until the Claude Artifact or other page containing it is inspected.

The current public page is an overview, not an implementation specification. The wording below is deliberately limited: it explains project principles and does not claim that every safeguard is already enforced.

## Reconciled terminology

The Dec 15 master project state records these claim labels: `ESTABLISHED`, `REPORTED BUT UNVERIFIED`, `INFERENCE`, and `UNKNOWN`. It also requires contradictions to remain visible and says confidence is not evidence. This draft uses those recorded terms rather than introducing `DISPUTED` or a separate `VERIFIED` label as a competing taxonomy.

Working definitions in the HTML are proposed public explanations, not a claim that a complete approved glossary or every enforcement mechanism has been independently audited.

## Draft content

See `public-evidence-notice-2026-12-21.html` in this branch.

## Safeguards and unresolved items

1. Do not say “each claim is evaluated” unless the workflow guarantees this for every claim.
2. Do not promise originals are always preserved unaltered unless implementation and tests establish that guarantee end-to-end.
3. Keep source/provenance distinct from evidence and from claim status.
4. Keep conflicting evidence visible; do not silently resolve it.
5. AI review or model agreement is not independent verification of real-world facts.
6. Before adding a correction contact, Victor must select and approve the actual public contact channel.
7. Before publication, compare this draft against the actual Claude Artifact and confirm no content, links, or functionality are lost.
8. Check the final wording against the implemented application and its tests; mark anything not demonstrated as NOT VERIFIED.

## Current status

- Public site inspected: ESTABLISHED for the inspected `index.html` and `README.md` versions only.
- Exact warning origin: UNKNOWN.
- Revised notice: prepared as a non-public draft.
- Live site/default branch: NOT CHANGED.
- Publication/merge: NOT AUTHORIZED.
- Claude Artifact inspection: awaiting its exact link or source export.
