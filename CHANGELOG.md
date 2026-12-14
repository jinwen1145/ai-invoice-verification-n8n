# Changelog

Notable changes and future releases of this project will be documented here.

## [Unreleased]

### Planned
- Improve matching of technical specifications when article numbers are identical.
- Strengthen duplicate line-item checks.
- Add structured validation of AI extraction results.
- Expand automated test coverage and failure handling.

## [0.1.0] - Initial prototype (baseline)

### Added
- n8n workflow for delivery-note intake and Gemini-based field extraction.
- n8n workflow for invoice processing and three-way matching.
- PostgreSQL integration, semantic item assessment, and email reports.
- Sanitized JSON exports and initial project documentation.

### Known limitations
- An identical article number can mask different technical specifications.
- The current export requires external credentials, database schema, and an upload client.
- Evaluation was limited to synthetic documents; not production-ready.

> The `v0.1.0` release tag should only be created after the initial repository files are committed. This changelog entry describes the baseline; it does not claim that a GitHub Release has already been published.
