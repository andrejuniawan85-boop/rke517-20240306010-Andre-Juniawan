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
- Reject a save if any required field is empty or contains only whitespace.
- Show a field-specific error message for every missing required field.
- On successful save, show a confirmation containing the actual folder number, unit/poli, and borrowing date, formatted in Indonesian. Example: `Folder 000123 dicatat dipinjam Poli Umum, 7 Desember 2026.`
- Persist fictional records across page reloads using browser local storage.
- Keep the form in a single-column layout.
- The application source of truth is `app/index.html`. Do not maintain a second copy in `docs/index.html`.
- Do not add search, edit, return, login, or delete features in this slice.

## Acceptance check
1. Enter a fictional record with all required fields and save it.
2. Confirm the success message contains folder number, unit/poli, and date.
3. Confirm the record appears with status `Dipinjam`.
4. Reload the page and confirm the record remains.
5. Try submitting with each required field empty and with whitespace-only text; confirm the relevant field-specific error appears and no record is saved.
6. Check keyboard navigation and layout at 200% zoom in a browser.
