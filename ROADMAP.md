# Roadmap

One slice per week. Each slice has a check that can be demonstrated live in about 2 minutes.
Changes to this roadmap are proposed through a pull request.

| Week | Tag | Slice | Done when (Situation → Action → Result) | Feedback from |
|---|---|---|---|---|
| 8 | v0.1 | Launch: PRD, roadmap, repository | Project documents are in place and the launch work has been reviewed. | Buddy |
| 9 | v0.2 | Borrowing form and record storage | A staff member can enter all required borrowing details, save a fictional record, and see it remain after reloading the page. | Buddy |
| 10 | v0.3 | List, search, edit, and return | A staff member can find a folder by partial folder number or status, edit an entry, and record its return with a return date. | Buddy |

## v0.2 — Form and core entry
- Form fields: folder number (record_code), borrowing date (date_borrowed), unit/poli (unit_poli), borrower name (borrower_name), and optional notes.
- Status is assigned automatically as `Dipinjam`; the user cannot type it manually.
- Required fields are validated before saving.
- Done when: a fictional record can be saved, survives a page reload, and displays the specified success message.

## v0.3 — Find and record a return
- Show records newest first with folder number, unit/poli, borrowing date, and status.
- Search by partial folder number or status, without case sensitivity.
- Allow editing an existing entry and cancelling without changing it.
- “Catat kembali” changes `Dipinjam` to `Kembali` and saves `return_date`.
- Done when: the five required states (empty list, results, no match, saved/updated, and validation failure) can be demonstrated with fictional test data.

## Change log
| Date | What changed in the plan | Why |
|---|---|---|
| 8 December 2026 | Replaced the broad Week 9–14 plan with focused v0.2 and v0.3 slices. | Align the roadmap with the requested revision and the Tracer Log Tebet workflow. |
