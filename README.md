# 🧾 AI-Powered Receipt Accountant & Expense Tracker

An end-to-end automation system that eliminates manual data entry by using **Multimodal AI (Computer Vision)** to extract, structure, and categorize financial data from raw receipt images. Built with **n8n**, **Google Gemini 2.5 Flash**, and **Google Sheets**.

> **⚡ Short on time? [Jump straight to the 2-minute Video Demo 🎥](#demo-video)**

![Workflow Diagram](src/receipt_automation-overview.png)

## 🚀 The Problem
Expense reporting is often the most hated task in business operations. It involves manually transcribing messy paper receipts, collecting emails, and typing data into spreadsheets. This friction leads to lost documents, delayed reporting, and "garbage data" entry errors.

## 💡 The Solution
I built a "Zero-Touch" **AI Accounting Pipeline** that turns an email inbox into an automated data processor:
1.  **Watches** a dedicated email folder (e.g., "Expenses") for incoming receipts via IMAP.
2.  **Extracts** the raw attachment (JPG, PNG, or PDF).
3.  **Analyzes** the visual document using Google Gemini 2.5 Flash (Multimodal AI).
4.  **Structures** the extracted data (Vendor, Date, Total) into a strict JSON format.
5.  **Categorizes** the expense automatically based on context (e.g., "Latte" → "Food & Beverage").
6.  **Logs** the clean, verified transaction into the database instantly.

## 🛠️ Tech Stack
* **Orchestration:** [n8n](https://n8n.io/) (Self-Hosted/Local)
* **AI Logic:** Google Gemini 2.5 Flash (Vision Model)
* **Database:** Google Sheets
* **Ingestion:** Gmail (IMAP / Binary Data Handling)
* **Data Format:** JSON & Binary Streams

## ⚙️ Architecture: The Vision Pipeline
Unlike standard text automation, this project handles **unstructured binary data**. The workflow is designed for speed and privacy:

### 1. The Watchtower (Input)
* **Trigger:** IMAP Email Node.
* **Logic:** Monitors a specific Gmail Label (`Expenses`) to prevent spam processing. Only triggers on unread emails with attachments.
* **Privacy:** Configured to "Download Attachments" locally for processing without third-party storage.

### 2. The Vision Engine (Processing)
* **Multimodal Input:** Passes the binary file directly to Gemini 2.5 Flash.
* **Prompt Engineering:** Uses a strict system instruction to force the AI to act as an "OCR + Logic" layer.
* **Constraint:** The AI is forbidden from hallucinating data; if the Total is invisible, it flags the field as `null` rather than guessing.

### 3. The Accountant (Storage)
* **Data Parsing:** Converts the AI's string response into a JSON Object.
* **Database Action:** Appends a new row to the Master Expense Sheet with the extracted fields + the original email subject line for audit trails.

## 📸 Key Features & Challenges Solved

### 1. Multimodal Data Ingestion
Most automations only read text. This system processes **Images and PDFs** natively. It doesn't use traditional OCR (which is brittle); it uses a Vision LLM that "understands" the layout of the receipt, allowing it to work on crumpled, dark, or handwriting-heavy receipts.

### 2. Contextual Categorization
A standard script sees "Starbucks" and just logs the name. This system infers the **Category**.
* *Input:* "Shell Station - 500 THB"
* *AI Inference:* "Transport / Fuel"
* *Result:* No manual tagging required by the user.

### 3. Local-First Architecture
Because financial data is sensitive, this workflow runs on a self-hosted local n8n instance. Data flows from Email -> Local Machine -> Google Sheets API, minimizing exposure.

## 🚀 How to Run This

1.  **Prerequisites:**
    * Node.js installed locally (for self-hosted n8n).
    * Google Cloud Console Project (with Sheets API enabled).
    * Google Gemini API Key (AI Studio).
    * Gmail App Password (for IMAP security).
2.  **Import:**
    * Download the `.json` workflow file from this repo.
    * Import it into n8n.
3.  **Setup:**
    * Create a Google Sheet with headers: `vendor`, `date`, `total`, `category`.
    * Configure the IMAP node with your email credentials and target folder.
    * Update the Gemini node with your API Key.

<a id="demo-video"></a>
## 🎥 Demo (coming soon)

[Link to Loom Video of Demo](https://www.loom.com/share/...)

---
## License ##

**© 2026 Ondrej Klimek. All Rights Reserved.**

This project is free to use for personal, educational, and portfolio review purposes.

**Commercial use, redistribution, or modification for business purposes is strictly prohibited without my written permission.**

**IMPORTANT** - in the subject, include the following words and phrases: **permission\***, **custom solution\*\***

\* *for commercial use permission*

\*\* *for building a custom solution for your business*
