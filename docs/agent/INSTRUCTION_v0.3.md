# Agent Instruction — v0.3 Daftar, Pencarian, Edit, dan Pengembalian

## Goal
Build the next independent Tracer Log Tebet slice: manage existing folder-borrowing records.

## List
- Show newest records first.
- Each record shows folder number, unit/poli, borrowing date, and status.
- Use fictional records only for demonstrations.

## Search
- Match a partial folder number or status, case-insensitively.
- If nothing matches, show exactly: `Tidak ada folder "0012". Periksa nomornya.` Replace 0012 with the user's search text.

## Edit
- Open the selected record with its current values filled in.
- Save applies edits.
- Cancel closes the editor without changing any data.
- Returning to the list preserves the current search.

## Return
- “Catat kembali” changes status from `Dipinjam` to `Kembali` and stores `return_date`.
- Confirm using the message: `Folder 000123 kembali dari Poli Umum. Dipinjam → Kembali.` Use the actual folder number and unit/poli.

## Acceptance check
1. Create at least three fictional records, including two with the same borrower name or folder number.
2. Search with lowercase text and a partial folder number.
3. Verify each row shows folder number and unit/poli.
4. Open an edit form prefilled; cancel and confirm nothing changed.
5. Return one borrowed record; confirm the old-to-new status message and return date.
6. Verify another record remains `Dipinjam`.
7. Verify the no-match message and that the search remains after returning to the list.
8. No delete feature in v0.3.
