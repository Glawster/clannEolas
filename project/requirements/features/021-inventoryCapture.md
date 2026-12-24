# 021: Assisted inventory capture and verified product documentation

Priority: high
Owner: project maintainers

## Status

ToDo

## Outcome

As a household member or authorised representative, I need to add useful
equipment and appliance records from a photograph and find reliable operating
and maintenance documents, so that I can look after the home without retyping
identification plates or relying on missing paper manuals.

## Context

Manufacturer labels often contain a make, model, serial number and technical
details. They may be rotated, worn, poorly lit or partly obscured. A search
result is not proof of a useful manual: a link can be broken, require a login
or payment, or lead to a different model. Product information is reusable;
ownership, location and serial numbers identify individual household assets.

This is a later document-import use case built on requirement 008; it does not
expand that requirement's Phase 1 bank-statement scope.

## Scope

### Capture and review

- Accept a photograph taken by the user or imported from a device, including
  equipment rating plates, model labels, barcodes and QR codes in supported
  image formats. Support rotation, cropping and local OCR or other local
  extraction without altering the retained original.
- Propose manufacturer, exact model/product code, asset category, description,
  serial number and relevant labelled specifications where present. Preserve
  identifier characters, leading zeros and units; distinguish manufacturer
  facts, inferences, external facts and user-entered data.
- Show proposed values, available source regions and uncertainty in a simple
  accessible review. Allow manual correction, a replacement photograph,
  rejection and manual entry. Never invent unreadable values.
- Reuse the import framework's evidence, entity resolution, provenance and
  atomic user-confirmed commit. Detect exact duplicate images and probable
  duplicate assets without treating two items of the same model as duplicates.
- Support recording just the useful minimum. Permit optional property/room,
  responsible person, acquisition date, supplier, price, warranty, condition,
  maintenance and repair history. Apply classification and sharing controls.

### Product and asset knowledge

- Distinguish a reusable product identity (manufacturer and exact model,
  variant where known, specifications and general documentation) from an
  individual asset (serial number, household location, ownership and history).
- Resolve product and asset records through the shared domain model and
  confirmed relationships; avoid duplicate product details and documents.
- Permit a user to add useful inventory information even when a model cannot
  be identified or no documentation is available.
- Keep the inventory and retained evidence readable offline. Show document
  links and any available offline copies from the asset detail and relevant
  authorised handbook projection.

### Optional online document discovery and verification

- Offer an explicit, optional lookup by public manufacturer and model/product
  code. Prefer manufacturer documentation and support portals. Where official
  documentation is unavailable, identify reputable alternatives and label
  their source. Never send private label images, serial numbers, household
  details or other private fields as part of routine public product lookup.
- Find user manuals, installation instructions, maintenance and troubleshooting
  guides, specification sheets, warranty information, parts catalogues and
  relevant official product safety/recall references where available.
- Verify the actual destination, following safe redirects, rather than relying
  on an indexed search result or HTTP success alone. Confirm the document can
  be opened without registration, login or payment; confirm the applicable
  model/variant, language, media type and readable document content.
- Distinguish verified direct documents from manufacturer lookup pages,
  unverified candidates, inaccessible or restricted documents, mismatches and
  unavailable sources. Never label a link verified solely because it exists.
  Report uncertainty and allow manual review or entry of a better link.
- Associate multiple document records with a product, with document type,
  title, language, applicable model(s), source URL, final URL where relevant,
  source type, verification state, last attempted and last successful
  verification dates, and optional local evidence reference. Asset-specific
  receipts, warranties and repair documents remain linked to the asset.
- Offer a local copy of publicly accessible documentation where permitted,
  using the existing private evidence service, integrity checks and retention
  policies. Preserve the original source URL and document identity. Do not
  redistribute documentation through the public repository.
- Provide manual re-verification and an optional configurable periodic check
  when online lookup is enabled. Flag broken, changed or newly restricted links
  and allow replacement while preserving history and existing valid local
  copies. Do not silently replace an accepted document.
- Protect lookup and ingestion against unsafe destinations, redirects, active
  content, malicious files, embedded instructions and excessive resource use.
  Network errors or disabled access must not prevent manual capture or offline
  use.

## Out of scope

- Mandatory internet access, cloud OCR or AI, vendor accounts or subscriptions.
- Sending private data to third-party services without a separate approved
  capability and informed consent under requirement 008.
- Automatic commits, unreviewed entity merges, automated purchase, warranty
  registration, repair advice or recall determinations from incomplete evidence.
- Full household valuation, insurance claims and stock-control systems.
- Prescribing a specific UI framework, OCR engine or online search provider.

## Acceptance criteria

1. Given fictional safe label photographs covering different native
   resolutions, rotations and worn or obscured text, capture correctly
   proposes visible make, model, serial and units, with uncertainty or missing
   fields flagged; an authorised user can correct them and confirm a record.
2. Given a new photo of an existing asset, a duplicate file and a second asset
   of the same model with a different fictional serial, review proposes the
   existing asset or evidence as appropriate; the second asset remains
   distinct and reuses the confirmed product information.
3. Given an official manufacturer model lookup yielding an English PDF, an
   unrelated model, a dead link, an HTML login/payment gate and a misleading
   successful HTTP response, verification accepts only the matching accessible
   document; other outcomes have clear distinct failure or review states.
4. Given an accessible fallback manual from another source, review identifies
   the source and model match and does not misrepresent it as manufacturer
   hosted. Multiple accepted documents are independently accessible.
5. Given an agreed local copy and a subsequently dead or changed remote link,
   the document remains readable offline with provenance and integrity intact;
   re-verification flags the link and preserves the original record/history.
6. Given no network, a declined lookup, or an extraction failure, manual
   inventory entry and access to existing records work; no private content
   leaves the device and no unreviewed record is committed.
7. Given an external lookup with private fictional identifiers in the original
   label, transmitted requests and diagnostic logs contain none of those identifiers,
   private image data or household information; unsafe redirects and malicious
   content are rejected without execution.
8. Given keyboard-only and supported assistive-technology use, a user can
   review, correct, confirm, open a document and understand its verification
   state without relying on colour or technical jargon.

## Dependencies and decisions

- Requires [002 — Privacy and security](002-privacyAndSecurityModel.md) and
  [008 — Document Import Framework](008-documentImportFramework.md), plus the
  shared Asset, Property, Organisation and evidence concepts.
- Related to [005 — Annual review](005-annualReviewProcess.md) and
  [018 — Utilities](018-utilities.md).
- Apply ADRs [002 — Offline first](../../adr/002-offlineFirst.md),
  [004 — Public templates, private data](../../adr/004-publicTemplatesPrivateData.md),
  [005 — Information classification](../../adr/005-informationClassification.md),
  [006 — Shared domain model](../../adr/006-sharedDomainModel.md),
  [007 — Knowledge before documents](../../adr/007-knowledgeBeforeDocuments.md)
  and [011 — Private data root](../../adr/011-platformPrivateDataRoot.md).
- Before delivery, resolve the product/asset identity mapping, supported
  image formats, local extraction approach, lookup permissions and document
  verification/retention policy. Record significant choices as ADRs.
- Principles: [P-001, P-002, P-003, P-004, P-005, P-007, P-008, P-009 and
  P-010](../../../documentation/principles.md).

## Verification

- Trace each criterion to focused tests or documented manual evidence.
- Use independently reviewed, fictional, legally distributable label
  photographs, varied native capture resolutions, rotations and text layouts;
  test the real image-to-review-to-persistence path and clean-room recovery.
- Test lookup verification with controlled web fixtures for matching PDFs,
  redirects, wrong model/language, login/payment pages, corrupt content,
  malicious destinations, dead links and timeouts. Supplement with a
  documented optional live manufacturer lookup smoke test (no private data).
- Verify evidence integrity, duplicate handling, cross-Clann isolation,
  classification, atomic commit, privacy-safe logs and offline access.
- Review the accessible capture and document-opening flow with a representative
  non-technical user. Run repository-standard tests and relevant expensive
  acceptance tests in the project environment before completion.

## Traceability

- Implementation: pending
- Tests: pending
- Documentation: pending
- Pull request: pending
- Agent runs: initial capture

## Change history

- 2026-12-24: created from a maintainer's appliance-label capture example and
  experience of broken and registration-gated manual links. No private
  photograph or household identifiers are included in the public specification.
