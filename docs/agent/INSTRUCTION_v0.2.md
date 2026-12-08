# Instruction v0.2 — Form Peminjaman Folder

## Tujuan
Build the first working Tracer Log Tebet slice: a form to record folder borrowing using fictional data only.

## Fields
- `record_code` — folder number; required.
- `date_borrowed` — borrowing date; required.
- `unit_poli` — unit/poli; required.
- `borrower_name` — borrower's name; required.
- `notes` — additional notes; optional.

## Behavior
- When a record is saved, set `status` automatically to `Dipinjam`. Do not show an editable status field in the new-record form.
- Do not save a record if any required field is blank. Show a clear validation message identifying the missing required field(s).
- Persist saved records so they remain available after the page is reloaded.
- Use fictional names and folder numbers only.
- After a successful save, show this message using the saved values:
  `Folder 000123 dicatat dipinjam Poli Umum, 7 Desember 2026.`

## Acceptance checks
1. Enter a fictional record with all required fields and save it.
2. Confirm the record appears in the application and its status is `Dipinjam`.
3. Reload the page and confirm the record remains.
4. Leave each required field blank in turn; confirm saving is blocked and a clear message appears.
5. Confirm notes can be left blank.
