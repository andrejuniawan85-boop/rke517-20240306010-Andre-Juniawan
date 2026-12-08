# Roadmap

One slice per week. Each slice has a check you can run live in a 2-minute demo.
Change this file only through a pull request, and say why in the PR.

| Week | Tag | Slice (make it specific to your app) | Done when (Situation → Action → Result) | Feedback from |
|---|---|---|---|---|
| 8 | v0.1 | Launch: PRD, roadmap, repository | Files in place, buddy reviewed the launch PR | Buddy |

## Week 9 (v0.2) - Borrowing Form

- Plan: Build a borrowing form that saves one record with all required and optional fields.
- Fields: record_code, date_borrowed, unit_poli, borrower_name, notes, status, return_date.
- Status starts automatically as "Dipinjam".
- Done when: A fictional record can be saved and remains available after reloading the page.


## Week 10 (v0.3) - Find and Fix

- Plan: Build a folder list, search, and edit feature.
- List: Show newest records first with folder number, unit/poli, borrowing date, and status.
- Search: Find records by partial folder number or status.
- Edit: Change status from "Dipinjam" to "Kembali" and save the return date.
- Done when: A user can find a borrowed folder, record its return, and see the updated status in the list.

## Week 11 (`v0.4`) — Validation and status/update flow
- Plan: Add input validation rules and core status/update actions so records stay consistent.
- Done when: Invalid inputs are blocked with clear messages and status updates work in a 2-minute demo.
## Week 12 (`v0.5`) — End-of-month count / summary
- Plan: Implement the end-of-month count/summary that the user tallies at the end of the month.
- Done when: Monthly counts match the stored fictional entries and can be shown in a 2-minute demo.
## Week 13 (`v0.6`) — Checks and edge cases
- Plan: Test all v1.0 Situation -> Action -> Result checks and fix small bugs or unclear labels.
- Done when: All v1.0 checks pass with fictional test data in a 2-minute demo.
## Week 14 (`v1.0`) — Final polish and release
- Plan: Finalize the v1.0 scope, clean up documentation/notes, and prepare the final walkthrough.
- Done when: The complete v1.0 routine runs end-to-end with fictional data in a 2-minute demo.

## Change Log

- Updated v0.2 to focus on a borrowing form that saves a complete record.
- Updated v0.3 to focus on list, search, and edit features for recording folder returns.
