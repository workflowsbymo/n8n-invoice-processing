# Supplier Invoice Processor (n8n)

An n8n workflow that reads supplier invoice PDFs from email, checks them, and logs every one to a Google Sheet as **Ready to pay**, **Needs review** or **Not an invoice**. When something needs review, the manager gets an email that names the exact problem.

Built in n8n Cloud and tested for a demo restaurant, Corner Table. The test PDFs in `test-docs/` are demo files; nothing in them is real.

![Workflow canvas](screenshots/1-workflow-canvas.png)

## The problem

Restaurant staff often type supplier invoices into a spreadsheet by hand. It is slow, and when a supplier makes a maths mistake on an invoice, it easily gets paid without anyone noticing.

## What it does

1. A supplier emails a PDF invoice to the restaurant's invoices address.
2. The text is pulled out of the PDF.
3. An AI model reads the text and returns the invoice details as JSON: supplier, invoice number, invoice date, due date, currency, line items, subtotal, VAT and total.
4. A Code node checks the details with plain rules:
   - at least one line item was read
   - every line: qty x unit price = amount
   - the line amounts add up to the subtotal
   - subtotal + VAT = total
   - the due date is not before the invoice date
   - supplier, invoice number, dates and total are all present
   - the PDF has readable text (a scanned image has none)
5. Every document is logged to the "Invoices" sheet with a status and the issues found.
6. If the status is **Needs review**, the manager gets an email with the file, supplier, invoice number, total and the problem.

## How it works

| Node | Type | What it does |
|---|---|---|
| New invoice email | Gmail Trigger | Polls every minute for `to:(your +invoices address) has:attachment filename:pdf`, Simplify off, downloads attachments with the prefix `attachment_` |
| Extract PDF text | Extract from File | Extract From PDF on `attachment_0` |
| Read invoice | Basic LLM Chain + OpenAI Chat Model | gpt-4o-mini, temperature 0, JSON response format. Returns the invoice fields and `is_invoice` |
| Check invoice | Code (once for each item) | Checks the maths, dates and missing fields, and sets the status and issues |
| Log invoice | Google Sheets | Appends one row per document (Map Automatically) |
| Needs review? | IF | status equals "Needs review" |
| Alert manager | Gmail | Plain-text email to the manager, true branch only |

## Why the AI only reads and code decides

The prompt tells the model to copy every number exactly as printed and never to calculate, correct or round anything, even when the numbers don't add up. Its only job is reading.

That matters because a model that "helpfully" fixes a wrong total hides the supplier's mistake. Because the model copies the printed numbers, the Code node sees what the supplier actually wrote, and plain rules decide whether the invoice is safe to pay. In the test below, the model copied the wrong total (849.20) as printed, and the code flagged it.

## Sheet columns

Tab "Invoices", row 1:

`received_at, file_name, supplier, invoice_number, invoice_date, due_date, days_until_due, currency, subtotal, tax, total, line_items, status, issues`

- `days_until_due` is counted from the moment the invoice was processed (negative means overdue).
- `line_items` is written as `qty x description @ unit price`, separated by `;`.

## Setup

1. Create a Google Sheet with a tab named `Invoices` and the 14 headers above in row 1.
2. In n8n, import `invoice-processor.json` (or paste it onto an empty canvas).
3. Connect your credentials: Gmail (trigger and Alert manager), Google Sheets, and an OpenAI credential on the OpenAI Chat Model node.
4. Replace the placeholders:
   - `YOUR_GMAIL_ADDRESS` in the trigger's Search filter: your Gmail address with `+invoices` added before the @. Gmail delivers it to your normal inbox, and the filter only picks up mail sent to that address.
   - `YOUR_GMAIL_ADDRESS` in Alert manager: the manager's address.
   - `PASTE_YOUR_SHEET_URL` in Log invoice: your sheet's URL, then pick the `Invoices` tab.
5. Set the workflow timezone and publish it.

## Test results

Tested on 27 Dec 2026 with the published workflow. Four emails, subject "Invoice", each with one PDF from `test-docs/`, were sent to the +invoices address. The workflow was not run manually; the Gmail Trigger picked the emails up on its own. File 5 was added later the same day, after the line items rule went live, and file 1 was sent again to confirm a normal invoice still passes.

| File | Expected | Status logged | Issues logged | Alert |
|---|---|---|---|---|
| 1-invoice-greenfield.pdf | Ready to pay | Ready to pay | none | none |
| 2-invoice-harbor-wrong-total.pdf | Needs review | Needs review | Subtotal + tax is 799.2, not the total 849.2 | 1 |
| 3-price-list-not-an-invoice.pdf | Not an invoice | Not an invoice | none | none |
| 4-scanned-invoice-no-text.pdf | Needs review | Needs review, supplier and amounts blank | No readable text in the PDF (probably a scan) | 1 |
| 5-invoice-header-only.pdf | Needs review | Needs review | No line items found | 1 |

Details:

- **Greenfield Foods** (file 1): GF-3051, 2026-12-21, due 2027-01-20, subtotal 648.00, tax 51.84, total 699.84 USD, 3 line items. All checks passed.
- **Harbor Seafood Supply** (file 2): the invoice prints a subtotal of USD 740.00, tax of USD 59.20 and a total due of USD 849.20, which is $50 more than subtotal + tax. The AI copied the total as printed, and the code flagged it.
- **Price list** (file 3): logged as Not an invoice with no alert.
- **Scan** (file 4): no readable text, so the code ignored the AI's output. The alert used the file name in its subject because the supplier is blank.
- **Header only** (file 5): the supplier, dates and totals are readable but the line items are not. The totals add up, so only the missing line items flag it.

### Found in testing

On a scan with no readable text, the AI still invented a complete invoice (supplier, number, dates, amounts). The code now ignores the AI's output whenever the PDF has no text, so nothing made-up reaches the sheet or the alert.

The prompt also had one currency written into it, so a dollar invoice was labelled NGN. The AI now returns the currency code shown on the document, and the re-test logged USD.

A half-readable invoice, with its header and totals intact but no line items, was first logged as Ready to pay, because the line checks had nothing to check. The code now sends any invoice with no line items to Needs review.

## Known limit

The maths checks allow a difference of up to 1 unit of currency for rounding, so a smaller error is not flagged. Change this in the `near` line of `Check invoice`.

## Screenshots

| | |
|---|---|
| Workflow canvas | ![](screenshots/1-workflow-canvas.png) |
| The "Invoices" sheet after the test | ![](screenshots/2-invoices-sheet.png) |
| Alert email for the wrong total | ![](screenshots/3-alert-email.png) |
| The wrong-total invoice (page 1) | ![](screenshots/4-wrong-total-invoice.png) |

## Files

- `invoice-processor.json`: the workflow, with credentials and personal details removed
- `test-docs/`: the five demo PDFs used in the test
- `screenshots/`: the images above
