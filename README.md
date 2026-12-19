# Invoice Processing Automation | UiPath

A modular RPA portfolio project that downloads PDF invoice attachments from Gmail, extracts structured invoice data using regular expressions, generates an Excel report, and prepares the result for email delivery.

**Technologies:** UiPath Studio · Visual Basic expressions · Regex · Gmail integration · PDF text extraction · Microsoft Excel

## Business problem

Manually transferring invoice details from PDF attachments into spreadsheets is repetitive and error-prone. This workflow demonstrates how a predefined invoice format can be processed consistently, with validation before exporting the data.

## Process

```mermaid
flowchart LR
    A[Gmail inbox] --> B[Download five PDF attachments]
    B --> C[Read PDF text and extract 10 fields]
    C --> D{Validation passed?}
    D -- Yes --> E[Create Excel report]
    E --> F[Prepare result email]
    D -- No --> G[Log and raise business exception]
```

The project is split into four reusable workflows, coordinated by `Main.xaml`.

| Workflow | Responsibility |
| --- | --- |
| `MailEkleriniIndir.xaml` | Prepare the input directory, find a matching email, download PDF attachments, and validate the expected file count. |
| `FaturalariOku.xaml` | Read each text-based PDF, extract fields with Regex, reject incomplete records, and build a DataTable. |
| `ExcelOlustur.xaml` | Write the DataTable to Excel, preserve the subtotal and total columns as text, format the header, and autofit columns. |
| `SonucMailiGonder.xaml` | Check that the report exists, handle email retries, and attach the report. The public demo defaults to draft mode. |

The main workflow checks that the number of extracted invoice records matches the number of PDFs, logs exceptions and rethrows failures.

## Output schema

The report contains ten columns:

| Invoice information | Product and order information |
| --- | --- |
| Invoice No | Item Name |
| Customer Name | Quantity |
| Date | Product Code |
| Ship Mode | Subtotal |
| Order ID | Total |

The generated workbook is `InvoiceResults.xlsx`, with one row per invoice in the expected single-item layout.

## Demo data

This repository includes five fictional PDF invoices under [examples/invoices](examples/invoices) and an [expected CSV output](examples/expected-output.csv). The examples contain no real customer information.

Example result:

| Invoice No | Customer Name | Item Name | Quantity | Total |
| --- | --- | --- | ---: | ---: |
| 90001 | Demo Customer 1 | Desk Lamp | 1 | $15.00 |
| 90002 | Demo Customer 2 | Notebook Set | 2 | $40.00 |

Each example is a text-based PDF designed for the original extraction rules.

## Getting started

### Requirements

- UiPath Studio on Windows, with access to the project packages listed in `project.json`.
- Microsoft Excel installed and available to the robot.
- A dedicated test Gmail account and a UiPath Integration Service connection authorized for Gmail.

The original dependency versions include preview releases of UiPath Excel, GSuite, and PDF activities. Restore the listed versions or review compatibility before upgrading.

### Run the demo

1. Clone the repository or download the source, then open `project.json` in UiPath Studio.
2. Restore dependencies and open `Main.xaml`.
3. In `MailEkleriniIndir.xaml`, configure your test Gmail connection in both the email-list and attachment-download activities. The connection ID in the public source is a placeholder; it must be replaced using the Studio activity configuration.
4. Send a test email to the dedicated test account with the subject **Invoice Automation Demo** and attach all five demo PDFs.
5. In `SonucMailiGonder.xaml`, select your test Gmail connection and replace `recipient@example.invalid` with your own test email address. The result-email activity is set to save a draft by default. Enable sending only after checking your configuration and output.
6. Run the main workflow from Studio. Review the generated `InvoiceResults.xlsx`, compare it to the expected CSV, and inspect the email draft.

**Important:** the workflow deletes existing PDF files in the project-relative `Invoices/` directory before downloading a new batch. Use a dedicated test directory and do not place irreplaceable documents in it. The original input filter expects exactly five PDFs and selects at most one matching message.

## Repository structure

```text
.
├── Main.xaml
├── project.json
├── project.uiproj
├── entry-points.json
├── Workflows/
│   ├── MailEkleriniIndir.xaml
│   ├── FaturalariOku.xaml
│   ├── ExcelOlustur.xaml
│   └── SonucMailiGonder.xaml
├── examples/
│   ├── invoices/
│   └── expected-output.csv
└── .gitignore
```

## Validation and limitations

- This is a portfolio demonstration, not a production-ready invoice processing system.
- The original extraction logic targets a specific English invoice layout with one item per PDF. It does not perform OCR or handle arbitrary invoice layouts.
- Five synthetic PDFs were checked by extracting their text and applying the equivalent Regex patterns: all 50 expected fields matched.
- The sanitized version has not been run end-to-end in UiPath Studio, Gmail or Excel. Connection setup and dependency restoration must be tested on a Windows machine.
- The original PDFs, generated workbook, personal email recipient and connection identifier were removed. The email subject and body are now demo-specific, and the email activity defaults to saving a draft.

## Author

Cahit Yunus Özdikiş
