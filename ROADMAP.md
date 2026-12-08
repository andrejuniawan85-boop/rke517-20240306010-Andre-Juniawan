# Roadmap

One slice per week. Each slice has a check you can run live in a 2-minute demo. Change this file only through a pull request, and say why in the PR.

| Week | Tag | Slice (make it specific to your app) | Done when (Situation → Action → Result) | Feedback from |
|---|---|---|---|---|
| 8 | v0.1 | Launch: PRD, roadmap, repository | Project files are in place and the launch PR has been reviewed by a buddy. | Buddy |
| 9 | v0.2 | Tracer Log Tebet borrowing form: enter folder number, borrowing date, unit/poli, borrower name, and optional notes; save the record. | When staff fill in all required borrowing details, they can save a fictional folder record; the app assigns status "Dipinjam", shows the confirmation message, and keeps the record after reload. | Buddy |
| 10 | v0.3 | Tracer Log Tebet folder list: view, search, edit, and record folder returns. | When staff need a folder, they can find it by a partial folder number or status, open and edit its details, cancel without changing it, or record its return; the list shows the updated status and return date. | Buddy |

## v0.2 — Borrowing form and record storage
- Required fields: folder number (`record_code`), borrowing date (`date_borrowed`), unit/poli (`unit_poli`), and borrower name (`borrower_name`).
- Optional field: notes.
- Status is assigned automatically as `Dipinjam`; it is not typed by the user.
- A saved fictional record must remain available after the page is reloaded.
- Demo check: save one record and show its confirmation message and saved status.

## v0.3 — List, search, edit, and return
- Show the newest records first, including folder number, unit/poli, borrowing date, and status.
- Search using part of a folder number or a status; matching is not case-sensitive.
- Editing opens the existing values. Cancel leaves the record unchanged, and going back keeps the search.
- “Catat kembali” changes status from `Dipinjam` to `Kembali` and saves the return date.
- Demo check: show search results, a no-match state, an edit/cancel, and a returned folder.

## Change log
| Date | What changed in the plan | Why |
|---|---|---|
| 8 December 2026 | Replaced the broad Week 9–14 plan with focused v0.2 and v0.3 Tracer Log Tebet slices. | Make each weekly deliverable specific to the app and verifiable in a short live demo, as requested in the roadmap instructions. |
