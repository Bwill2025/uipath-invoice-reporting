# Automation of Invoice Reporting with UiPath

**TripleTen AI Automation | Project 6**
**Tools:** UiPath Studio, Document Understanding, GenAI Activities, Google Drive, Google Sheets

## Problem

A business receives supplier invoices every week, and finance managers need to know which ones are coming due. Someone opens each invoice by hand, copies the invoice number, supplier, due date, and amount into a spreadsheet, then skims the text to write a note about what was purchased. It is slow and repetitive, typing errors are easy to make, and managers can't see what an invoice is for without opening it.

## Solution

A UiPath workflow reads every invoice in a Google Drive folder and extracts the key fields with Document Understanding. It checks how confident the extraction is, uses GenAI to write a short purchase description, and adds one row per invoice to a Google Sheet. Invoices with an unreliable invoice number are flagged for manual review instead of being written to the sheet.

**Output:** a clean five-column report (invoice number, supplier, due date, total amount, purchase description) with no manual data entry.

![UiPath RPA workflow diagram](screenshots/workflow-diagram.png)

## Benefits

- **Saves time:** nobody opens, reads, and retypes each invoice.
- **Fewer data entry errors:** values come straight from the document.
- **Instant context:** the AI description shows what was purchased without opening the PDF.
- **Built-in quality control:** low-confidence extractions go to a human instead of silently entering the report.

## Challenges

- **Poor scan quality:** one blurry invoice was harder to read, which is why the confidence check matters.
- **Setup issues:** Document Understanding had to be enabled on the tenant, and a local install pop-up had to be dismissed.
- **Date requirement:** the manager only wanted invoices due on or before 22 September 2025, so one invoice fell outside the report.

## Next improvements

1. Add an automatic due-date filter so out-of-range invoices are skipped.
2. Send flagged invoices to a review queue or email Finance directly.
3. Check confidence on more fields, such as total amount and due date.
4. Format the date and currency columns in the sheet.

---

Built by **Brandon Williams** as part of the TripleTen AI Automation program. See the full portfolio on my [GitHub profile](https://github.com/Bwill2025).
