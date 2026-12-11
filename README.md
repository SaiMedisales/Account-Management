# Statement Manager

A small browser application for importing, searching and grouping bank statement transactions.
Transactions are shown 100 per page by default to keep the table responsive; you can choose 50 or 250 per page.

## Supported files

- Excel: `.xlsx`, `.xls`
- CSV: `.csv`
- Text-based PDF: `.pdf`

Scanned image-only PDFs are not supported.

## Organisation

- Choose a **Financial year** to show transactions for April through March. For example, `FY 2026-27` covers 1 April 2026 to 31 March 2027.
- Filter by **Date from / Date to**, **Minimum amount**, and **Maximum amount**. Amount filters use the transaction size whether it is money in or money out.
- Use the small arrow beside a table heading to search and select exact values for that column, like a spreadsheet filter. You can apply filters to several columns at once.
- Use **Clear filters** to reset the search, year, date, amount, direction, group, and column filters.
- Add a transaction to a group from the **Group** column.
- Select multiple transactions with the checkboxes, including across pages, then use the bulk-action bar to assign the same group to all selected transactions.
- Selected transactions are highlighted in blue. Open the Date, Debit, Credit, or Balance column arrow to sort ascending or descending.
- Tick transaction checkboxes to select one or more rows, including rows on different pages. Choose a group in the bulk-action bar and click **Assign group** to assign them together.
- Add an explanation in the **Remarks** column. Remarks are searchable along with descriptions.
- Choose **Excel (.xlsx)** or **PDF**, then select **Export shown** to export the transactions matching your current filters. Excel uses a save-location picker when your browser supports it; otherwise it downloads to the browser's Downloads folder. PDF opens the print dialog, where you can choose **Save as PDF** and select a save location.
- Select a group from the **Group** filter or the Groups list, then choose **Print shown** to print all matching transactions in that group across every table page.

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