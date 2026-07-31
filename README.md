# 🚀 AI Large Expense Tracker & Receipt Manager

![n8n](https://img.shields.io/badge/n8n-Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-AI-4285F4?style=for-the-badge)
![Google Drive](https://img.shields.io/badge/Google%20Drive-API-34A853?style=for-the-badge&logo=googledrive&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-API-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-API-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-success?style=for-the-badge)

An AI-powered expense automation workflow built with **n8n** that automatically processes receipts, extracts structured expense information using AI, logs records into Google Sheets, detects high-value expenses, sends real-time notifications, and archives processed receipts in Google Drive.

---

# 📖 Overview

## Problem

Tracking business expenses manually can be slow, repetitive, and prone to human error. Processing receipts, extracting important information, categorizing expenses, updating spreadsheets, and monitoring unusually large transactions often consume valuable time.

## Solution

This workflow automates the entire expense management process using **n8n**, **AI**, and **Google Workspace**. It continuously monitors uploaded receipts, extracts structured information using OCR and AI, records expenses into Google Sheets, detects high-value transactions, sends notifications, and archives processed receipts automatically.

---

# ✨ Features

## 📄 Receipt Processing

- Automatically monitor Google Drive for new receipts
- OCR text extraction from PDF and image files
- AI-powered receipt analysis
- Vendor recognition
- Receipt date extraction
- Payment method detection
- Tax / VAT extraction

## 💰 Expense Management

- AI expense categorization
- Automatic Google Sheets logging
- Data normalization
- Structured JSON parsing

## 🚨 Smart Notifications

- Detect large expenses automatically
- Telegram alerts
- Gmail notifications
- Conditional workflow routing

## 📂 File Management

- Archive processed receipts
- Organize Google Drive folders
- Maintain a clean workflow pipeline

---

# 🏗️ Workflow Architecture

```text
Finance/Incoming
        │
        ▼
Google Drive Trigger
        │
        ▼
Download Receipt
        │
        ▼
Extract Text (OCR)
        │
        ▼
AI Receipt Analyzer
(Google Gemini / OpenRouter)
        │
        ▼
Structured Output Parser
        │
        ▼
Normalize Receipt Data
(Code Node)
        │
        ▼
Google Sheets
(Expense Tracker)
        │
        ▼
Check Expense Amount
      (IF > ₱5,000)
        │
 ┌──────┴────────┐
 │               │
 ▼               ▼
Telegram Alert  Archive Receipt
 │
 ▼
Gmail Alert
 │
 ▼
Archive Receipt
```

---

# 📸 Workflow Screenshot

<p align="center">
    <img src="docs/workflow.png" width="100%">
</p>

---

# 🛠️ Tech Stack

## 🤖 Workflow Automation

- n8n

## 🧠 Artificial Intelligence

- Google Gemini
- OpenRouter

## ☁️ Google Workspace

- Google Drive API
- Google Sheets API
- Gmail API

## 🔗 Integrations

- Telegram Bot API
- OCR (Extract From File)

## 💻 Programming

- JavaScript

---

# 📊 Google Sheets Output

| Date | Vendor | Category | Amount | Currency | Payment Method | Tax | Summary |
|------|---------|----------|--------:|----------|----------------|------|---------|
| 2026-07-30 | Starbucks | Food & Beverage | ₱245 | PHP | Credit Card | ₱26 | Coffee and snacks |

---

# 📂 Google Drive Structure

```text
Finance/
│
├── Incoming/
├── Processed/
└── Error/ (Optional)
```

---

# 📂 Repository Structure

```text
AI-Large-Expense-Tracker-Receipt-Manager/
│
├── workflow/
│   └── workflow.json
│
├── docs/
│   ├── workflow.png
│   └── architecture.png
│
├── prompts/
│   └── receipt-analysis.md
│
├── examples/
│   └── sample_receipt.pdf
│
├── README.md
└── LICENSE
```

---

# ⚙️ Setup Guide

### 1. Import the Workflow

Import the workflow JSON into your n8n instance.

### 2. Configure Credentials

Configure the following credentials:

- Google Drive OAuth2
- Google Sheets OAuth2
- Google Gemini API or OpenRouter
- Gmail OAuth2
- Telegram Bot

### 3. Configure Workflow

Update:

- Google Drive Folder ID
- Google Sheets Spreadsheet ID
- Telegram Chat ID
- Large Expense Threshold
- AI Prompt (Optional)

### 4. Activate the Workflow

Enable the workflow to begin monitoring incoming receipts automatically.

---

# 🔐 Required Credentials

| Service | Purpose |
|----------|----------|
| Google Drive | Monitor uploaded receipts |
| Google Sheets | Store structured expense records |
| Google Gemini / OpenRouter | AI receipt analysis |
| Gmail | Email notifications |
| Telegram Bot | Real-time alerts |
| n8n | Workflow orchestration |

---

# 💼 Business Value

This workflow helps organizations and individuals:

- Reduce manual expense processing
- Improve financial record accuracy
- Detect unusually large expenses instantly
- Automate bookkeeping tasks
- Maintain organized digital receipts
- Increase productivity through workflow automation

---

# 💡 Skills Demonstrated

- AI Workflow Automation
- OCR & Document Processing
- Prompt Engineering
- Structured JSON Parsing
- Google Workspace Automation
- Google Drive API Integration
- Google Sheets Automation
- Gmail API Integration
- Telegram Bot Integration
- REST API Integration
- JavaScript Data Transformation
- Conditional Workflow Routing
- Financial Process Automation

---

# 🚀 Future Improvements

- Multi-currency support
- AI fraud detection
- Budget analytics dashboard
- Monthly expense reports
- Duplicate receipt detection
- Accounting software integration (QuickBooks, Xero)
- Receipt approval workflow
- AI-powered spending insights

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

**Belio C. Sinangote**

BS Information Technology Student  
AI Automation Developer | n8n Workflow Builder

- GitHub: https://github.com/belioautomation
- LinkedIn: https://www.linkedin.com/in/belio-sinangote-180375402

⭐ If you found this project helpful, consider giving it a **Star**!
