# REQ-021: Assisted inventory capture and verified product documentation

## Role

Refine and plan delivery of
`project/requirements/features/021-inventoryCapture.md`. Implement only after
its dependencies and acceptance scope are agreed and it enters InProgress.

## Constraints and scope

- Read the repository agent instructions, requirements management, repository
  layout, testing process, linked requirements and ADRs before work.
- Reuse the shared domain and document-import services; do not create a
  competing asset store or expand requirement 008 Phase 1.
- Deliver a bounded vertical slice from local photo capture and review to
  confirmed asset and product record, then verified documentation and offline
  retrieval. Keep extraction and lookup independent of presentation.
- Follow the authoritative specification for all acceptance criteria.
- Do not transmit private photos or identifiers; use optional public make/model
  lookup only. No automatic commitment or silent merges/replacements.
- Use fictional safe fixtures; do not commit maintainer household evidence.

## Verification and handoff

Follow the requirement's verification plan and repository test standards.
Run `python -m pytest` in the Eolas development environment, including the
relevant expensive suites when required for acceptance. Document real-path
extraction and persistence, controlled network failure tests, privacy/offline
results and accessibility evidence. Report changed files, decisions, criterion
coverage, outstanding risks and next action. Update currentIncrement.md only
when delivery starts.
