# Statement Manager

A small browser application for importing, searching and grouping bank statement transactions.

## Supported files

- Excel: `.xlsx`, `.xls`
- CSV: `.csv`
- Text-based PDF: `.pdf`

Scanned image-only PDFs are not supported.

## Use the app

Open `index.html` in a modern browser, or use GitHub Pages:

1. Open the repository **Settings**.
2. Choose **Pages**.
3. Set **Build and deployment** to **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder.
5. Save. GitHub will provide a public app URL.

## Privacy and storage

Transactions are stored in the browser's local storage. They are not uploaded to a server. Clearing browser data deletes the transactions, so use **Back up** regularly.

Backups are JSON files containing financial information. Keep them private and store them securely.