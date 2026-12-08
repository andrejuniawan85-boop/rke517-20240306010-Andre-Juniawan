# Instruction v0.3 — Cari dan Catat Pengembalian Folder

## Tujuan
Extend the Tracer Log Tebet app with a borrowing list, search, editing, and return recording. Use fictional data only.

## List
- Show newest records first.
- Each row shows folder number, unit/poli, borrowing date, and status.
- Keep separate borrowing records separate, even when their folder number or borrower name is the same.

## Search
- Search by partial folder number or status.
- Matching is case-insensitive.
- If there is no match, show the exact message:
  `Tidak ada folder "0012". Periksa nomornya.`
  Replace `0012` with the user's search text.

## Edit and return
- Editing an entry opens its existing values in the form.
- Cancel closes editing without changing the saved record.
- The Back action returns to the list and preserves the current search text.
- Provide a `Catat kembali` action for a borrowed record.
- On return, change status from `Dipinjam` to `Kembali` and save `return_date` automatically.
- After a successful return, show the exact confirmation pattern:
  `Folder 000123 kembali dari Poli Umum. Dipinjam → Kembali.`
  Use the actual folder number and unit/poli from the record.

## Required test data and checks
- Use at least three fictional records.
- Include two records with the same folder number or the same borrower name.
- Test partial folder-number search and lowercase search text.
- Test searching by status.
- Confirm each row shows both folder number and unit/poli.
- Confirm Edit opens a prefilled form.
- Confirm Cancel makes no changes.
- Confirm Back preserves the search.
- Confirm the return confirmation shows the old and new status, and the list updates.
- Test two borrowing records with the same folder number: return one and verify the other can remain `Dipinjam`.
- Do not add a delete feature in v0.3.

## Five UI states to demonstrate
1. Empty list.
2. Search results.
3. No-match result.
4. Saved or updated record (show old → new status for a return).
5. Not-saved state with validation feedback.
