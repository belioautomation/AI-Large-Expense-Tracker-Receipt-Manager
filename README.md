# AI Expense Tracker & Receipt Manager

<p align="center">
  <img src="https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/OpenRouter-AI%20Extraction-6C63FF?style=for-the-badge" alt="OpenRouter">
  <img src="https://img.shields.io/badge/Google%20Drive-Receipt%20Intake-34A853?style=for-the-badge&logo=googledrive&logoColor=white" alt="Google Drive">
  <img src="https://img.shields.io/badge/Google%20Sheets-Expense%20Log-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets">
  <img src="https://img.shields.io/badge/Telegram-Alerts-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  <img src="https://img.shields.io/badge/License-MIT-success?style=for-the-badge" alt="MIT License">
</p>

An AI-assisted receipt processing workflow built with n8n. It monitors a Google Drive folder for new PDF receipts, extracts receipt text, converts the information into structured expense fields, records the result in Google Sheets, and routes high-value expenses to notification channels.

The project demonstrates document extraction, structured AI output, data normalization, threshold-based routing, and Google Workspace integration.

## At a glance

| Area | Implementation |
|---|---|
| Workflow engine | n8n |
| Receipt intake | Google Drive folder trigger |
| Current file extraction | PDF |
| AI extraction | OpenRouter chat model |
| Structured data | n8n Structured Output Parser |
| Normalization | JavaScript |
| Expense log | Google Sheets |
| Large-expense alerts | Telegram and Gmail |
| Current alert threshold | Greater than ₱5,000 |
| Receipt archive | Google Drive |

## The problem

Manual receipt processing requires repeatedly reading receipts, extracting vendor and payment details, categorizing expenses, updating spreadsheets, and noticing unusually large transactions. This process is repetitive and can lead to inconsistent records.

## The solution

The workflow watches a configured Google Drive folder, downloads a new PDF receipt, extracts its text, and asks an AI agent to return structured fields. A JavaScript node normalizes numeric values before the expense record is appended to Google Sheets. A conditional branch checks the configured threshold and sends alerts for large expenses before moving the receipt into a processed folder.

## Workflow architecture

<p align="center">
  <img src="docs/workflow.png" alt="AI Expense Tracker workflow" width="100%">
</p>

```text
Google Drive — Incoming
          |
          v
Download PDF Receipt
          |
          v
Extract PDF Text
          |
          v
AI Receipt Analyzer
          |
          v
Structured Output Parser
          |
          v
Normalize Expense Values
          |
          v
Append Record to Google Sheets
          |
          v
Check Amount > ₱5,000
       /          \
      /            \
     v              v
Large Expense     Standard Expense
     |              |
     v              |
Telegram Alert      |
     |              |
     v              |
Gmail Alert         |
     |              |
     +-------+------+
             |
             v
Move Receipt to Processed Folder
```

## Key capabilities

- **Automated receipt intake** — monitors a specific Google Drive folder for new files.
- **PDF text extraction** — extracts text from PDF receipts using n8n's Extract From File node.
- **AI field extraction** — returns vendor, date, amount, currency, category, payment method, tax, and summary.
- **Structured output validation** — uses an output parser to enforce the expected data shape.
- **Value normalization** — converts amount and tax values into numeric fields and applies a fallback category.
- **Expense logging** — appends structured records to Google Sheets.
- **Threshold-based alerts** — checks for amounts greater than ₱5,000 and sends Telegram and Gmail notifications.
- **Receipt organization** — moves processed files into the configured Google Drive folder.

## Demo and sample

- [View workflow demo video](docs/workflow-demo.webm)
- [Open sample receipt PDF](examples/sample_receipt.pdf)
- [View receipt-analysis prompt](prompts/receipt-analysis.md)

## Example expense record

The following is an illustrative output schema, not a claim of a live production transaction.

| Field | Example |
|---|---|
| Date | 2026-07-30 |
| Vendor | Example Store |
| Category | Office Supplies |
| Amount | 5,250 |
| Currency | PHP |
| Payment Method | Card |
| Tax | 250 |
| Summary | Office supplies purchase |

## Repository structure

```text
AI-Large-Expense-Tracker-Receipt-Manager/
├── README.md
├── LICENSE
├── AI Large Expense Tracker & Receipt Manager.json
├── docs/
│   ├── workflow.png
│   └── workflow-demo.webm
├── examples/
│   └── sample_receipt.pdf
└── prompts/
    └── receipt-analysis.md
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/belioautomation/AI-Large-Expense-Tracker-Receipt-Manager.git
cd AI-Large-Expense-Tracker-Receipt-Manager
```

### 2. Import the workflow

Import:

```text
AI Large Expense Tracker & Receipt Manager.json
```

### 3. Configure credentials

Create your own n8n credentials for:

- Google Drive OAuth2
- OpenRouter API
- Google Sheets OAuth2
- Telegram Bot API
- Gmail OAuth2

### 4. Configure folders and spreadsheet

Update the Google Drive incoming and processed folders, then select your own Google Sheets document and worksheet.

### 5. Configure notification destinations

Replace the placeholders in the workflow:

- `YOUR_TELEGRAM_CHAT_ID`
- `YOUR_ALERT_EMAIL`

### 6. Review the threshold

The exported IF node checks whether the amount is greater than **₱5,000**. Adjust the threshold and currency handling if your use case differs.

### 7. Test with sample PDFs

Use the sample receipt or a non-sensitive test receipt. Verify the extracted fields, numeric values, spreadsheet row, alert routing, and file movement before activating the workflow.

## Security and financial-data handling

- Store API credentials in n8n's credential manager.
- Use test receipts without personal or payment-card information.
- Restrict access to the Drive folders and expense spreadsheet.
- Validate extracted amounts and tax values against the original receipt before relying on them.
- Do not treat AI extraction as an accounting control or fraud-detection system.

## Current limitations

- The current exported extraction path is configured for **PDF receipts**; image-specific OCR handling is not included in this workflow export.
- The threshold is a fixed value in the exported IF node and should be adjusted for other currencies or policies.
- AI extraction can make mistakes; human review is required for financial records.
- No budget dashboard, accounting-system integration, approval workflow, or fraud-detection engine is included.
- The workflow is exported as **inactive** and requires live credential and execution testing.

## Skills demonstrated

AI workflow automation · PDF processing · Structured AI output · Data normalization · JavaScript · Google Drive integration · Google Sheets automation · Conditional routing · Notification automation

## Author

**Belio Sinangote**  
GitHub: [belioautomation](https://github.com/belioautomation) · LinkedIn: [Belio Sinangote](https://www.linkedin.com/in/belio-sinangote-180375402/)

## License

This project is licensed under the [MIT License](LICENSE).
