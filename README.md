# Parsewell

Document extraction with a person in the loop. Receipts, invoices and scanned documents go in; checked, approved database records come out. Anything the engine is unsure about goes to a reviewer, with the reason shown next to the field.

**Live:** [parsewell.praxline.com](https://parsewell.praxline.com) (the public demo at `/try` takes your own receipt)
**Code:** private. I'm happy to walk a reviewer through it or give temporary read access on request.

All screenshots use invented sample documents: every merchant, number and tax ID in them is made up.

![Side-by-side review of a faded receipt](docs/faded.jpg)

## What it does

- **Reads documents.** Photos, scans and PDFs. PDFs with a text layer are read directly; images and scanned pages go through OCR. Skewed images are straightened first, and very faded scans get a second, stronger pass.
- **Turns text into fields.** A rules engine finds the document type, merchant, tax ID, date, currency, payment method, line items, subtotal, tax and total, each with a confidence score. Claude vision can be switched on per workspace by saving an Anthropic key in Settings.
- **Checks its own work.** Validation against a JSON schema plus business checks: line items must add up to the subtotal, subtotal plus tax must equal the total, dates that could be read two ways are flagged with both options, and low-confidence fields are marked.
- **Puts a person in the loop.** Documents move through uploaded, processing, needs review, approved, failed and rejected. Reviewers see the source next to the fields with highlights on the words that were read, fix values, and approve with a keyboard shortcut. Nothing reaches the records table without approval.
- **Catches duplicates.** By file hash, and by the same merchant, date and total.
- **Measures accuracy.** A test-run page scores the engine against hand-checked answers on a fixed sample set. The current score is 79 of 81 fields correct, and 0 that are wrong without being flagged, which is the number that matters most.
- **Runs as a workspace.** Admin, reviewer and viewer roles, API keys, a webhook on approval, an activity log, and CSV or JSON export of approved records.

| Dashboard | Test runs against hand-checked answers |
|---|---|
| ![Dashboard](docs/dashboard.jpg) | ![Test runs](docs/testruns.jpg) |

| Documents | Public demo |
|---|---|
| ![Documents](docs/documents.jpg) | ![Public demo](docs/try.jpg) |

## How it's built

- **Server:** Node and Express 5, with SQLite through better-sqlite3. JWT sessions, bcrypt passwords, helmet, rate limits, and multer for uploads.
- **Extraction pipeline:** sharp for image clean-up and deskewing, tesseract.js for OCR, pdf.js for PDF text, and poppler to turn scanned PDF pages into images. A rules engine handles fields and currencies, and an optional Claude vision path uses the same output schema.
- **Validation:** Ajv against a JSON schema that admins can edit, plus arithmetic and date checks.
- **Front end:** React, React Router and Tailwind, built with Vite. There's a public site, a public demo and the signed-in workspace.
- **Public demo safety:** demo uploads are deleted after two hours and limited to 12 an hour per IP.
- **Deploy:** Docker on my own Linux server behind Nginx Proxy Manager with HTTPS.

## Stack

JavaScript · Node.js · Express · SQLite · React · Tailwind CSS · Vite · tesseract.js · sharp · pdf.js · Ajv · Anthropic API · Docker

## My role

I designed and built Parsewell: the extraction pipeline, validation rules, review interface, test set and deployment.
