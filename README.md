# AI-Powered Invoice Verification with n8n

**An AI-assisted automation prototype that extracts data from invoices and delivery notes, compares it with purchase orders, and prepares explainable verification reports.**

**Tech stack:** `n8n` · `Google Gemini` · `PostgreSQL` · `JavaScript` · `SQL` · `Gmail`

> **Project status:** Experimental prototype, originally developed in 2026 and now maintained as an independent personal project. It is not production-ready and **does not approve or initiate payments**.

## What the system does

Invoice checks often require comparing information from three sources: a purchase order, a delivery note, and the supplier invoice. This project combines AI-assisted document extraction with deterministic business rules and a human review step.

The solution contains **two n8n workflows**:

| Workflow | Process |
| --- | --- |
| **Delivery-note processing** | Receives a PDF through an HTTP webhook, extracts fields with Gemini, and stores the document header and line items in PostgreSQL. |
| **Invoice verification** | Retrieves invoice attachments from Gmail, extracts and stores their data, performs three-way matching in JavaScript, optionally assesses unmatched item identifiers using Gemini, and emails a verification report. |

### Workflow 1 — Delivery-note processing

![Delivery-note workflow in n8n](assets/delivery-note-workflow.png)

### Workflow 2 — Invoice processing and verification

![Invoice verification workflow in n8n](assets/invoice-verification-workflow.png)

## How it works

```mermaid
flowchart TD
  A[Delivery-note PDF] --> B[n8n webhook]
  C[Invoice attachment] --> D[Gmail trigger]
  B --> E[Gemini document extraction]
  D --> F[Gemini document extraction]
  E --> G[(PostgreSQL)]
  F --> G
  G --> H[JavaScript three-way matching]
  H --> I{Unmatched item identifiers?}
  I -->|Yes| J[Gemini semantic assessment]
  I -->|No| K[Verification status]
  J --> K
  K --> L[Email verification report]
  L --> M[Human review / payment decision]
```

The diagram is a simplified representation; the JSON exports in [`workflows/`](workflows/) contain the actual n8n node graphs.

**Rule-based checks** include document association, article identifiers, quantities, units, unit prices, line-item calculations, and invoice totals. If an item cannot be matched by its identifier, an additional AI-assisted semantic assessment supports manual review. This assessment is not an automatic acceptance of the item or a payment authorization.

## Technical implementation

| Component | Responsibility |
| --- | --- |
| **n8n** | Orchestrates document intake, extraction, database operations, matching, and reporting. |
| **Google Gemini** | Extracts structured data from PDFs/images and assists with semantic comparisons. |
| **PostgreSQL** | Stores order, delivery-note, invoice, and line-item data. |
| **JavaScript** | Implements custom three-way matching, data transformations, and report preparation. |
| **SQL** | Performs inserts, updates, and retrieval of comparison data. |
| **Gmail** | Receives invoice attachments and delivers verification reports. |

**My contribution:** Process and workflow design, integration of AI and database services, implementation of custom validation logic, and scenario-based evaluation.

## Evaluation and limitations

The initial prototype was evaluated using **40 synthetic test cases** (80 processed delivery-note and invoice documents). The results below apply to this controlled, single-run evaluation only.

| Evaluation measure | Result |
| --- | --- |
| Test cases with the expected final verification status | **39 / 40** |
| Designed discrepancy cases recognized | **11 / 12** |
| Semantic assessments matching the expected assessment | **8 / 8** |
| Verification reports generated and delivered | **40 / 40** |

**Known critical limitation:** In one test case, a purchase order specified a **24 V** power supply while the delivery note and invoice specified **12 V**, but all three shared the same item number. The workflow treated the matching identifier as sufficient and incorrectly recommended approval. The differing description appeared in the report, but did not change the result. This issue is a priority for the next iteration.

Other limitations include restricted support for partial/grouped deliveries, incomplete schema validation for model-extracted data, and lack of production security/load testing. These findings do **not** establish reliability for real-world accounting operations.

## Repository contents

```text
.
├── assets/
│   ├── delivery-note-workflow.png
│   └── invoice-verification-workflow.png
├── workflows/
│   ├── delivery-note-processing.json
│   └── invoice-verification.json
├── README.md
├── CONFIGURATION.md
├── CHANGELOG.md
└── .gitignore
```

## Import and configuration

The workflow exports are **sanitized**, with account-specific credentials, pinned execution data, and private configuration removed. They can be imported into n8n, but **are not a complete one-click deployment**. You must reconnect your own Gmail, Gemini, and PostgreSQL credentials, configure Gmail labels and email recipient, and supply the matching database schema and delivery-note upload client (these two supporting components are not currently published).

See **[CONFIGURATION.md](CONFIGURATION.md)** for setup notes and the placeholder values. Only activate a workflow after reviewing its configuration and testing with non-sensitive sample data.

## Roadmap

- [ ] Detect conflicting technical item specifications even when article numbers match.
- [ ] Improve detection and handling of duplicate invoice line items.
- [ ] Validate extracted JSON fields against a defined schema.
- [ ] Improve error handling and validation after semantic matching.
- [ ] Extend regression tests and document repeatability.
- [ ] Improve setup documentation and reproducibility.

Progress and future releases are recorded in [CHANGELOG.md](CHANGELOG.md). These are planned improvements, not features of the currently published prototype.

## Project background

The original version was developed as part of a **bachelor's thesis (2026)** on AI-assisted business process automation with low-code technologies. The project is now maintained and improved independently.

*No license has been assigned at this stage. Publication of implementation materials is subject to applicable rights and permissions.*
