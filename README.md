# 🧾 Invoice PDF Processing Automation

A document-processing pipeline for turning emailed PDF quotes into structured invoice information and a standardized document, with automated extraction and data transformation handled through n8n.

---

## 🎥 Demo

[![Watch Demo](https://img.shields.io/badge/▶%20Watch%20Demo-Loom-625DF5?style=for-the-badge\&logo=loom\&logoColor=white)](https://www.loom.com/share/f41cdb787269448fafd8b533aaf47d43)

---

## 📌 Overview

This automation handles the processing of invoice and quote documents received as PDF email attachments. When a new email containing a PDF arrives, the workflow extracts the document content, identifies the required business and transaction details, processes the extracted information, and uses those values to populate a standardized invoice design.

The project was built in **n8n** and focuses on automating a document-heavy process that would otherwise require manually opening the PDF, locating the required information, transferring the values into a new document, and preparing the final output.

---

## 🎯 Objective

The main objective is to automate the conversion of an incoming PDF quote into a structured, ready-to-use invoice document.

The automation is designed to capture important information such as:

* Quote / Invoice Number
* Quote Date
* Client Name
* Client Email
* Billing Address
* Ship To Name
* Ship To Address
* Item Description
* Quantity
* Unit Price
* Total Amount

The extracted information is then processed and mapped into the new invoice layout.

---

## 💡 Key Features

* 📩 Automated processing of PDF attachments received through email
* 📄 Extraction of structured information from PDF quotes
* 💻 Custom JavaScript data processing
* 👤 Customer and shipping information extraction
* 📦 Product and item detail extraction
* 💰 Quantity, pricing, and total extraction
* 📑 Standardized invoice document generation
* 🔄 Automated data mapping between source and output documents
* ⚙️ n8n-based end-to-end automation

---

## ⚙️ How It Works

### 1. 📩 Email Trigger

The automation starts when a new email is received through Gmail.

The incoming email is monitored for the PDF document that contains the quote or invoice information to be processed.

### 2. 📄 Extract PDF Content

The attached PDF is passed through n8n's file extraction process to make the document content available for further processing.

This converts the information contained in the PDF into data that can be handled by the following automation steps.

### 3. 💻 Process Extracted Data

Custom JavaScript processing is used to work with the extracted document content and prepare the required values.

The processing focuses on identifying and organizing the invoice fields needed for the final document, including customer information, shipping details, item information, quantities, pricing, and totals.

### 4. 📁 Prepare the Invoice Document

The automation works with the invoice document template and prepares the required file for the extracted information.

The original document structure is used as the basis for the new invoice output rather than creating the document layout from scratch for every invoice.

### 5. 🔄 Map & Populate Invoice Data

The processed values are mapped into the corresponding sections of the invoice design.

This includes the quote number, dates, customer details, shipping information, item description, quantity, unit price, and total amount.

### 6. 📄 Final Invoice Output

The completed document contains the extracted information in the standardized invoice layout.

For the provided sample, the automation processes **Quote #SB9002**, including its customer information, shipping details, lanyard item, quantity of 1,400, unit price of $0.727, and total of $1,017.80.

---

## 🔍 Data Extraction

The automation is designed around the information commonly required from the source quote.

| Field            | Example                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------ |
| Quote Number     | SB9002                                                                                           |
| Quote Date       | 06/25/2025                                                                                       |
| Client Name      | U.S. Travel Association                                                                          |
| Client Email     | [tpowell@ustravel.org](mailto:tpowell@ustravel.org)                                              |
| Ship To Name     | Jennifer Pierrot                                                                                 |
| Ship To Address  | 1899 Pennsylvania Ave NW, 11th Floor, Washington, DC 20006-3602                                  |
| Item Description | 3/4" X 36" Sublimated Lanyards, Double Bulldog Clip with adjustable strap, Printed On both sides |
| Quantity         | 1,400                                                                                            |
| Unit Price       | $0.727                                                                                           |
| Total            | $1,017.80                                                                                        |

## These values are present in the supplied quote and are reflected in the generated document.

## 📑 Input & Output

### Input

A PDF quote or invoice received as an email attachment.

The sample input used for this project is **Quote #SB9002**, containing customer, shipping, product, pricing, and quote information.

### Output

A new document populated using the extracted information and the standardized invoice design.

The generated sample contains the corresponding quote number, dates, billing and shipping information, item details, pricing, and final total.

---

## 🧩 Workflow Architecture

```text
Gmail Trigger
      ↓
Extract PDF Content
      ↓
JavaScript Data Processing
      ↓
Prepare Invoice File
      ↓
JavaScript Data Processing
      ↓
HTTP Request
      ↓
Final Invoice Output
```

The workflow combines n8n's built-in file-processing capabilities with custom JavaScript and HTTP-based processing to move information from the original PDF into the final document.

---

## 🛠️ Technology Stack

| Technology         | Purpose                                          |
| ------------------ | ------------------------------------------------ |
| **n8n**            | Automation orchestration                         |
| **Gmail**          | Receives PDF quote/invoice attachments           |
| **JavaScript**     | Processes and structures extracted data          |
| **Google Drive**   | Handles document/file operations                 |
| **HTTP Request**   | Supports external document-processing operations |
| **DOCX**           | Standardized invoice output format               |

---

## 🔄 Workflow

![Invoice PDF Processing Automation](screenshots/workflow.png)

---

## 👤 Author

**Muhammad Abbas**

Software Engineer • AI Automation Engineer

[![GitHub](https://img.shields.io/badge/GitHub-View%20Profile-0969DA?style=for-the-badge\&logo=github\&logoColor=white)](https://github.com/MdAbbas762)

[![Email](https://img.shields.io/badge/Email-Contact%20Me-F97316?style=for-the-badge\&logo=gmail\&logoColor=white)](mailto:abbas63891@gmail.com)