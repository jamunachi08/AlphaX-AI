# AlphaX AI Platform (Frappe App)

**App Title:** AlphaX AI Platform

**Technical App Name:** `alphax_ai_platform`

**Module Namespace:** `alphax_ai`

This repository provides a Frappe app skeleton for an enterprise AI layer inside ERPNext.


## Compatibility
- **ERPNext:** v15 onwards
- **Frappe Framework:** v15 onwards
- **Python:** 3.10+

> Design goal: run cleanly on ERPNext v15 and remain forward-compatible with v16+ by avoiding deprecated APIs.

## Quick start (bench)
```bash
bench get-app <your-git-repo-url>
bench --site <site> install-app alphax_ai_platform
bench restart
```

## API
Chat endpoint:
- `alphax_ai_platform.alphax_ai.api.chat.chat`

## Notes
- This skeleton includes a Mock provider and an OpenAI provider stub. Wire the OpenAI SDK in `alphax_ai/providers/openai_provider.py` when you enable production LLM calls.
- A simple Desk Page called `alphax-ai-assistant` can be created from the UI (see `INSTALL_NOTES.md`).

## OCR & Document Ingestion (Phase 0.2.x)

AlphaX AI Platform can ingest **images / PDFs / Excel** and create **DRAFT ERPNext documents** (Sales Order, Purchase Order, Payment Entry, Employee, etc.) in a permission-safe manner.

### What works in 0.2.x
- **PDF (digital text)**: extracted via `PyPDF2`
- **Excel / CSV**: extracted via `pandas` (`openpyxl` for xlsx)
- **Images (OCR)**: extracted via `pytesseract` + `Pillow` *(optional)*

> For scanned PDFs (image-based), use image OCR or wire an enterprise OCR provider (Azure/AWS/Google) in the next phase.

### Required optional dependencies
- PDF text extraction:
  - `pip install PyPDF2`
- Excel extraction:
  - `pip install pandas openpyxl`
- Image OCR:
  - `pip install pillow pytesseract`
  - and install the OS `tesseract` binary (server-level)

### API: Ingest a file and create a draft document
Server method:
- `alphax_ai_platform.alphax_ai.api.ingest.ingest_file`

Example (from Console / client script):
```js
frappe.call({
  method: "alphax_ai_platform.alphax_ai.api.ingest.ingest_file",
  args: {
    file_url: "/files/sample.pdf",   // or /private/files/...
    target_doctype: "Sales Order",
    create_draft: 1
  }
}).then(r => console.log(r.message));
```

The ingestion will create:
- **AI Ingested Document**
- **AI OCR Result**
- and if permitted, a **draft ERPNext document** linked back to the ingestion record.


## OCR + Blueprint Wizard (User-driven)
This build includes a **Blueprint Wizard** to let functional users configure ingestion for *any* DocType (standard or custom):

- Route: **/app/alphax-ai-blueprint-wizard**
- Templates included (fixtures):
  - **Purchase Order Intake (Template)**
  - **Employee Creation Intake (Template)**

### OCR Engine options
You can select OCR engine **per blueprint** and **per ingestion**:

- **Option A (Azure)**: Azure Form Recognizer / Document Intelligence  
  Set environment variables:
  - `AZURE_FORM_RECOGNIZER_ENDPOINT`
  - `AZURE_FORM_RECOGNIZER_KEY`

- **Option B (On-Prem)**: Tesseract via `pytesseract` + OS tesseract binary

### Ingest API (supports blueprint)
- `alphax_ai_platform.alphax_ai.api.ingest.ingest_file`

Example:
```js
frappe.call({
  method: "alphax_ai_platform.alphax_ai.api.ingest.ingest_file",
  args: {
    file_url: "/files/vendor_quote.pdf",
    blueprint_name: "Purchase Order Intake (Template)",
    create_draft: 1
  }
})
```

> Draft-first by design. Posting/submission should go through an approval workflow (AI Action Request).

## Phase 2: Parsing & Mapping (PO + Employee)
- Parses extracted content into canonical structures for Purchase Order and Employee.
- Applies Blueprint schema mappings + Mapping Template defaults.
- Runs basic validation; creates AI Action Request when validation fails.
