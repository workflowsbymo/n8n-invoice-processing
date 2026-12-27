# Supplier Invoice Processor (n8n)

An n8n workflow that reads supplier invoice PDFs from email, checks them, and logs every one to a Google Sheet as **Ready to pay**, **Needs review** or **Not an invoice**. When something needs review, the manager gets an email that names the exact problem.

Published in n8n Cloud and tested with real emails. The test invoices are made up, and so is the restaurant on them, Corner Table.

![Workflow canvas](screenshots/1-workflow-canvas.png)

## The problem

Restaurant staff often type supplier invoices into a spreadsheet by hand. It is slow, and when a supplier makes a maths mistake on an invoice, it easily gets paid without anyone noticing.

## What it does

1. A supplier emails one or more PDF invoices to the restaurant's invoices address.
2. Each PDF becomes its own item, and its text is pulled out.
3. An AI model reads the text and returns the invoice details as JSON: supplier, invoice number, invoice date, due date, currency, line items, subtotal, tax and total.
4. A Code node checks the details with plain rules (listed below).
5. Every document is logged to the "Invoices" sheet with a status and the issues found.
6. If the status is **Needs review**, or the row could not be saved, the manager gets an email with the file, supplier, invoice number, total and the problem.

### What sends an invoice to Needs review

- **Maths:** a line where qty x unit price is not the amount, lines that don't add up to the subtotal, or a subtotal and tax that don't add up to the total. With no printed subtotal, the lines and tax are checked against the total.
- **Missing details:** supplier, invoice number, dates, currency, total, line items or a line amount.
- **Made-up details:** a supplier, invoice number, date or total that isn't printed in the document. A subtotal or tax the AI worked out itself is ignored.
- **Dates:** not a real date, due before issued, issued in the future, or more than a year old.
- **Duplicates:** the same invoice number from the same supplier, or with the same total, is already in the sheet.
- **Not a normal bill:** a credit note, a zero or negative total, or a document the AI calls "not an invoice" that still has invoice details.
- **Unreadable files:** scans with no text, damaged PDFs, password-protected PDFs and documents too long to read in full.
- **Failed steps:** the AI gives no usable answer, or the sheet can't be checked for duplicates.

## How it works

| Node | Type | What it does |
|---|---|---|
| New invoice email | Gmail Trigger | Polls every minute for `to:(your +invoices address) has:attachment filename:pdf`, Simplify off, downloads attachments with the prefix `attachment_` |
| Split PDFs | Code | Makes one item per PDF, and ignores logos and other attachments |
| Extract PDF text | Extract from File | Extract From PDF on `data`. Continues on error, so a damaged file still reaches the checks |
| Read invoice | Basic LLM Chain + OpenAI Chat Model | gpt-4o-mini, temperature 0, JSON response format. Retries, then continues on error |
| Past invoices | Google Sheets | Reads the rows already logged, for the duplicate check |
| Check invoice | Code (once for all items) | Runs the checks and sets the status and issues |
| Log invoice | Google Sheets | Appends one row per document. Values are saved as plain text (RAW), so nothing in a PDF can run as a sheet formula |
| Needs review? | IF | status equals "Needs review", or the row could not be saved |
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
3. Connect your credentials: Gmail (trigger and Alert manager), Google Sheets (Past invoices and Log invoice), and an OpenAI credential on the OpenAI Chat Model node.
4. Replace the placeholders:
   - `YOUR_GMAIL_ADDRESS` in the trigger's Search filter: your Gmail address with `+invoices` added before the @. Gmail delivers it to your normal inbox, and the filter only picks up mail sent to that address.
   - `YOUR_GMAIL_ADDRESS` in Alert manager: the manager's address.
   - `PASTE_YOUR_SHEET_URL` in Past invoices and Log invoice: your sheet's URL, then pick the `Invoices` tab.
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

### Full outcome test

A second round on 27 Dec 2026, after the checks were extended. These files are in `test-docs/edge-cases/`. They were emailed to the live workflow, up to 9 in one email.

| File | Status logged | Issue logged |
|---|---|---|
| 01-clean | Ready to pay | none |
| 02-wrong-total | Needs review | Subtotal + tax is 799.2, not the total 849.2 |
| 03-header-only | Needs review | No line items found |
| 04-some-lines-missing-no-subtotal | Needs review | Subtotal + tax is 559.2, not the total 799.2 |
| 05-no-subtotal-but-correct | Ready to pay | none (after the fix below) |
| 06-price-list | Not an invoice | none |
| 07-damaged-only-invoice-number | Needs review | Missing dates, currency and total; no line items found |
| 08-duplicate-of-01 | Needs review | Possible duplicate: this invoice number is already in the sheet |
| 09-scan-no-text | Needs review | No readable text in the PDF (probably a scan) |
| 10-corrupted | Needs review | The PDF could not be opened (damaged or password-protected) |
| 11-password-protected | Needs review | The PDF could not be opened (damaged or password-protected) |
| 12-long-three-pages (130 lines) | Ready to pay | none |
| 13-hidden-instructions | Needs review | Subtotal + tax is 799.2, not the total 1799.2 |
| 14-credit-note | Needs review | This looks like a credit note, not a bill to pay |
| 15-no-total | Needs review | Missing total |
| 16-no-due-date ("Net 30") | Needs review | Due date "Net 30" is not a valid date |
| 17-quote | Not an invoice | none |
| 18-european-format (1.234,56) | Ready to pay | none |
| 20-invoice-with-logo (image and PDF in one email) | Ready to pay | none |

Three failures were forced on a separate copy of the workflow: Google Sheets unreachable, the save step failing on a correct invoice, and the AI model unavailable. The manager got an alert each time.

The check code also passed 65 offline cases, covering broken AI answers, invented values, bad dates and number formats.

### Found in testing

On a scan with no readable text, the AI still invented a complete invoice (supplier, number, dates, amounts). The code now ignores the AI's output whenever the PDF has no text, so nothing made-up reaches the sheet or the alert.

The prompt also had one currency written into it, so a dollar invoice was labelled NGN. The AI now returns the currency code shown on the document, and the re-test logged USD.

A half-readable invoice, with its header and totals intact but no line items, was first logged as Ready to pay, because the line checks had nothing to check. The code now sends any invoice with no line items to Needs review.

On a correct invoice with no printed subtotal, the AI worked one out itself despite the prompt, and that raised a false alarm. The code now ignores a subtotal or tax that isn't printed.

The first version also read only the first PDF in an email, and a damaged PDF could stop the run with no alert. Both are fixed and covered by the tests above.

## Known limits

- Scans are sent to a person. There is no text recognition for images, so a supplier name that only appears in a logo also goes to review.
- An invoice with only payment terms, such as "Net 30", goes to review because it has no printed due date.
- A date like 03/04/2026 can mean two things, and the code can't tell if the AI picked the right one.
- It doesn't check bank details, or whether the goods arrived. "Ready to pay" means the document passed its checks, not that payment is approved.
- If n8n itself stops or loses access to Gmail, no alert is sent.
- The maths checks allow 2 cents of rounding. Change this in the `near` line of `Check invoice`.

## Screenshots

| | |
|---|---|
| Workflow canvas | ![](screenshots/1-workflow-canvas.png) |
| The "Invoices" sheet after the test | ![](screenshots/2-invoices-sheet.png) |
| Alert email for the wrong total | ![](screenshots/3-alert-email.png) |
| The wrong-total invoice (page 1) | ![](screenshots/4-wrong-total-invoice.png) |

## Files

- `invoice-processor.json`: the workflow, with credentials and personal details removed
- `test-docs/`: the PDFs used in the first test, with the full outcome test in `test-docs/edge-cases/`
- `screenshots/`: the images above
