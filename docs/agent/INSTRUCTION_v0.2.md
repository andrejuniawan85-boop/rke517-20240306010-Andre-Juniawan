# Agent Instruction — v0.2 Form Peminjaman

## Goal
Build the first working Tracer Log Tebet slice: a form to record a folder borrowing.

## Fields
- Folder number (`record_code`) — required text.
- Borrowing date (`date_borrowed`) — required date.
- Unit/poli (`unit_poli`) — required text.
- Borrower name (`borrower_name`) — required text.
- Notes (`notes`) — optional text.
- Status (`status`) — automatically set to `Dipinjam`; never entered manually.

## Behavior
- Reject a save if any required field is empty and explain which fields need attention.
- On successful save, show: `Folder 000123 dicatat dipinjam Poli Umum, 7 Desember 2026.` Use the actual saved values in the message.
- Persist fictional records across page reloads.
- Do not add search, edit, return, login, or delete features in this slice.

## Acceptance check
1. Enter a fictional record with all required fields.
2. Save and confirm the record appears with status `Dipinjam`.
3. Reload the page and confirm the record remains.
4. Try saving with a required field empty and confirm the save is blocked.
