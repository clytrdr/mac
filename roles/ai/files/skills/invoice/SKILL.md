---
name: invoice
description: Rename invoice and credit card statement PDFs and upload them to Google Drive with the gdrive CLI.
---

## Google Drive setup

This skill uses the `gdrive` CLI from the `gdrive` skill. Before running any `gdrive` command, read the `gdrive` skill and run its setup script once so `gdrive` is on `PATH`. After setup, run bare `gdrive`.

If `gdrive` needs sign-in, follow the authentication steps in the `gdrive` skill. Do not install plugins, extensions, or accounts without explicit approval. If `gdrive` is not available in the current environment, continue with local renaming and skip the Google Drive steps.

## Read and classify

List only `.pdf` files in the current directory. Do not search subdirectories. If none exist, report that and stop.

Read each PDF with an available PDF reader or local read-only text extractor. For image-only PDFs without OCR, ask the user for the missing information.

- **Invoice:** A vendor bill or receipt for a purchase, with one or grouped line items. Common labels: `Invoice`, `請求書`, `領収書`, `Receipt`.
- **Statement:** A monthly credit card statement from an issuer, listing multiple transactions. Common labels: `ご利用明細`, `ご請求明細`, `Statement`, `明細書`.

Ask the user about unclear document types or required fields. Do not guess.

## Check past filenames

Before proposing new filenames, read existing filenames in Google Drive so new names match past conventions.

1. Find the `invoice` folder:
   ```bash
   gdrive readonly search --name-exact "invoice" --type folder
   ```
2. List the folder tree:
   ```bash
   gdrive readonly tree <invoice_folder_id>
   ```
3. Reuse the exact `company`, `service`, and `issuer` values from past filenames for the same vendor or card issuer.
4. If past files use more than one name for the same vendor or service, use the most recent consistent name and note the difference when asking for rename approval.

If `gdrive` is not available, skip this section and tell the user that past filenames were not checked.

## Filenames

Use lowercase ASCII letters, digits, hyphens, and underscores. Separate fields with `_` and words with `-`. The filename without `.pdf` must match `^[a-z0-9_-]+$`.

### Invoice: `{date}_{company}_{service}_{price}yen_{tax}pct.pdf`

| Field | Value |
|---|---|
| `date` | Invoice date as `YYYYMMDD` |
| `company` | Vendor name in lowercase English or Romaji |
| `service` | Short product or service name in lowercase English |
| `price` | Total charged in JPY, digits only, without commas or decimals |
| `tax` | Consumption tax rate as an integer, such as `10` for 10% |

For non-JPY invoices, show the original currency and amount. Ask for the JPY amount from the card statement or offer `xxxx` as a placeholder. Use the user's choice.

Example: `20260301_aws_cloud-hosting_15000yen_10pct.pdf`.

### Statement: `{month}_{issuer}.pdf`

- `month`: Closing or issue month as `YYYYMM`, not the payment due month.
- `issuer`: Short common name in lowercase, such as `amex`, `mitsui`, `jcb`, or `rakuten`.

Example: `202602_amex.pdf`.

## Rename

Validate filenames and check local collisions. Show every proposal as `original_name -> new_name`. Ask for confirmation and wait for explicit approval. Rename only approved files with exact absolute source and destination paths, without globs or unresolved variables.

Never change file contents or delete files. Keep every local file after upload.

## Google Drive upload

Use `invoice/{YYYY}/{MM}` as the target folder. Take the year and month from the new filename. Both `20260731_...pdf` and `202607_amex.pdf` go to `invoice/2026/07`.

If `gdrive` is not available, stop here. Keep the local files and tell the user the target folder for each file.

### Find or create the folder

1. Find `invoice`, then its `YYYY` child, then its `MM` child. Limit child searches to the parent folder ID:
   ```bash
   gdrive readonly search --parent-id <parent_id> --name-exact "<name>" --type folder
   ```
2. If `YYYY` or `MM` is missing, ask the user before creating it. With approval, create the folder:
   ```bash
   gdrive mutate mkdir "<name>" --parent <parent_id>
   ```
3. Check the target `MM` folder for the exact filename:
   ```bash
   gdrive readonly search --parent-id <mm_folder_id> --name-exact "<filename>"
   ```
   If the file already exists, stop and ask before uploading that file. Never overwrite a file without explicit approval.

### Upload

1. Show each local file and its target folder (`invoice/{YYYY}/{MM}`). Ask once for approval before the first upload. One approval can cover all files shown.
2. Upload each approved file with its exact absolute path:
   ```bash
   gdrive mutate upload "<absolute_path>" --parent <mm_folder_id>
   ```
3. Do not run `gdrive mutate upload` again if a command times out or returns an unclear error. Go to "Verify" first.

### Verify

Check the target folder with `gdrive readonly ls <mm_folder_id> --json`. Confirm that each uploaded filename appears once and that its byte size matches the local file size. If verification fails, check once more before reporting the error. Do not upload the file again when the result is unclear.

Report each rename and its upload status: completed, skipped, or left for manual upload.
