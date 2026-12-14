# Sanitization Notes

These two workflow JSON files have been sanitized for publication. The original source files are not included.

## Removed or replaced

- Embedded pinned execution/test data (`pinData`) including a real email, mail headers, attachment metadata and a local webhook execution.
- n8n credential references (`credentials`) and root workflow / instance identifiers (`id`, `versionId`, `meta`).
- Hard-coded personal report-recipient email in the invoice workflow, replaced with `REPLACE_WITH_REPORT_RECIPIENT_EMAIL`.
- Account-specific Gmail label IDs, replaced by `REPLACE_WITH_GMAIL_INBOX_LABEL_ID` and `REPLACE_WITH_GMAIL_PROCESSED_LABEL_ID`.
- A personally identifying name in the demo-company text, replaced with `Demo Maschinenbau GmbH`.
- Original delivery-note webhook path, replaced with `CHANGE_ME_delivery_note_upload`; webhook IDs regenerated.
- Both workflows set to inactive (`active: false`) and given project-oriented names.

## Before using the workflows in n8n

1. Import the JSON in n8n and reconnect your own Gmail, Gemini and PostgreSQL credentials.
2. Replace the three `REPLACE_WITH_...` placeholders in the invoice workflow with your own email address and actual Gmail label IDs. Only do this in your private n8n instance. Avoid re-exporting these values publicly.
3. Set a suitable, protected webhook path in the delivery-note workflow, and update any client/script that sends delivery notes to that path. Do not expose unauthenticated production webhooks.
4. Review the workflow settings, validate your database schema, and test with synthetic data before activating either workflow.
5. The GitHub files intentionally omit environment-specific configuration; they are demonstrator/source exports, not ready-to-run deployments.

## Scope and assurance

The cleaning script preserved node count, node names/types, connections, and JavaScript business logic, except the literal demo-company name. A static scan of both cleaned exports found no literal email addresses or known personal values from the original exports. The check cannot guarantee that all environment-specific information or secrets are absent from future exports or that imported workflows will run without configuration.
