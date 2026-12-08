# Roadmap

One slice per week. Each slice has a check you can run live in a 2-minute demo. Change this file only through a pull request, and say why in the PR.

| Week | Tag | Slice (make it specific to your app) | Done when (Situation → Action → Result) | Feedback from |
|---|---|---|---|---|
| 8 | v0.1 | Launch: PRD, roadmap, repository | Project files are in place and the launch PR has been reviewed by a buddy. | Buddy |
| 9 | v0.2 | Tracer Log Tebet borrowing form: enter folder number, borrowing date, unit/poli, borrower name, and optional notes. | Staff enter the required details and save a fictional borrowing record; the app assigns status "Dipinjam", displays a confirmation, and retains the record after reload. | Buddy |
| 10 | v0.3 | Tracer Log Tebet folder list: search, edit, and record returns. | Staff find a record by partial folder number or status, edit or cancel safely, and record a return with status and return date updated. | Buddy |

## v0.2 — Borrowing form
- Required: `record_code`, `date_borrowed`, `unit_poli`, and `borrower_name`.
- Optional: `notes`.
- Set `status` automatically to `Dipinjam`; do not ask the user to type it.
- Save records locally so they remain after reload.
- Demo: save one fictional borrowing record and show its confirmation.

## v0.3 — Find, edit, and return
- Show newest records first with folder number, unit/poli, borrowing date, and status.
- Search partially by folder number or by status, without case sensitivity.
- Edit opens populated values; Cancel makes no changes; Back preserves the search.
- “Catat kembali” changes `Dipinjam` to `Kembali` and saves `return_date`.
- Demo: show search results, no-match state, edit/cancel, and a returned folder.

## Change log
| Date | What changed in the plan | Why |
|---|---|---|
| 8 December 2026 | Defined v0.2 and v0.3 as separate Tracer Log Tebet weekly slices. | Each version can be reviewed and demonstrated independently in two minutes. |
