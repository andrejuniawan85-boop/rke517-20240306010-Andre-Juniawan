# Roadmap

One slice per week. Each slice has a check you can run live in a 2-minute demo. Change this file only through a pull request, and say why in the PR.

| Week | Tag | Slice (make it specific to your app) | Done when (Situation → Action → Result) | Feedback from |
|---|---|---|---|---|
| 8 | v0.1 | Launch: Tracer Log Tebet project brief, PRD, roadmap, and GitHub repository | README, PRD, and roadmap are in place and describe the same project; a buddy reviews the launch PR and the repository link is ready to submit. | Buddy |
| 9 | v0.2 | Tracer Log Tebet borrowing form: enter folder number, borrowing date, unit/poli, borrower name, and optional notes. | Staff enter the required details and save a fictional borrowing record; the app assigns status "Dipinjam", displays a confirmation, and retains the record after reload. | Buddy |
| 10 | v0.3 | Tracer Log Tebet folder list: search, edit, and record returns. | Staff find a record by partial folder number or status, edit or cancel safely, and record a return with status and return date updated. | Buddy |

## v0.1 — Launch
- Establish one project name: **Tracer Log Tebet**.
- Keep the README, PRD, and roadmap aligned on the user, problem, and intended outcome.
- Keep the initial scope focused on folder borrowing, lookup, return status, and monthly counts.
- Demo check: open the repository and show the README, PRD, and roadmap; explain the problem and intended user in two minutes.
- Buddy review: request review on the launch pull request before merging.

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
| 8 December 2026 | Clarified the v0.1 launch slice for Tracer Log Tebet and aligned the repository overview, PRD, and roadmap. | Make the launch deliverables consistent and easy for a buddy to review in a short demo. |
| 8 December 2026 | Defined separate v0.2 and v0.3 Tracer Log Tebet slices. | Make each weekly deliverable specific and independently demonstrable in two minutes. |
