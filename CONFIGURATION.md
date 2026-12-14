# Configuration and import notes

These JSON exports are shared for inspection and further development. They are **not production-ready** and are not a complete standalone installation.

## Requirements

- An n8n installation with the relevant nodes available.
- Your own Google Gemini and Gmail credentials.
- A reachable PostgreSQL database with the schema expected by the SQL nodes.
- A client/script capable of submitting a delivery-note PDF to the n8n webhook.

**Not included:** the PostgreSQL schema/migrations and the external delivery-note upload script. Therefore, importing the two JSON files alone is insufficient to run the full workflow.

## Import into n8n

1. Import [`workflows/delivery-note-processing.json`](workflows/delivery-note-processing.json) and [`workflows/invoice-verification.json`](workflows/invoice-verification.json) as separate workflows.
2. Reconnect your **own** Google Gemini, Gmail OAuth, and PostgreSQL credentials to the appropriate nodes.
3. Configure the following values **inside your private n8n instance**, not in the publicly committed JSON files:

| Node | Placeholder / configuration |
| --- | --- |
| `Gmail Trigger` and `Alte Markierung entfernen` | `REPLACE_WITH_GMAIL_INBOX_LABEL_ID` — label for incoming invoices |
| `Die Eingangsmail als bearbeitet markieren` | `REPLACE_WITH_GMAIL_PROCESSED_LABEL_ID` — processed label |
| `Handlungsempfehlung per E-Mail` | `REPLACE_WITH_REPORT_RECIPIENT_EMAIL` — a recipient you control |
| `API Listener` | `CHANGE_ME_delivery_note_upload` — choose and protect your own webhook path |

4. Confirm the document-upload payload and binary property names match the webhook and Gemini input configuration.
5. Confirm the selected Gemini model is available to your credentials and compatible with the nodes.
6. Check every SQL query against your database schema, including the relevant tables for orders, delivery notes, invoices and positions.
7. Use **synthetic test data**, check all output paths and error handling, then decide whether and how to activate the workflows.

## Safety considerations

- The exports intentionally omit credentials, n8n instance IDs, and pinned execution/test data.
- A sample webhook path is **not** authentication. Restrict access to your n8n instance and protect any externally reachable endpoint.
- Never commit actual invoices, customer data, environment files, private URLs, API keys, OAuth tokens, or database passwords.
- The verification status is a recommendation for review, **not an authorization or execution of payment**.
- Inspect any newly exported JSON file before pushing it to a public GitHub repository; n8n may include environment-specific IDs or pinned data again.
