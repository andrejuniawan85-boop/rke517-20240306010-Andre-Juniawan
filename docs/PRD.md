# Mini-PRD: Tracer Log Tebet

**User and setting:** Medical records officer at Puskesmas Tebet.

**The routine today:** Staff record folder borrowing and return details by hand in a paper logbook during clinic hours. When a unit asks for a folder or checks its status, staff flip through pages manually. At the end of the month, staff count entries by hand to summarize activity.

## The problem

The medical records officer at Puskesmas Tebet loses track of borrowed or returned paper folders because borrowing and returns are written only in a physical logbook without a quick status check. Checking folder status takes extra time and delays clinic requests.

## The user's routine

- **What does the user look for most?** Folder number.
- **What do they write every time?** Folder number, date borrowed, unit/poli, borrower name, and notes.
- **What goes wrong now?** Slow lookup, duplicate or unclear entries, and manual effort to check folder status.
- **What do they count at the end of the month?** Total borrowing records and folders that are still borrowed.

## The user (one role)

Medical records officer at Puskesmas Tebet, who records and checks folder borrowing and return status daily during clinic hours.

## In v1.0 (user stories)

- **US-1:** As a medical records officer, I want to add a new fictional log entry so that daily records are stored in one place.
- **US-2:** As a medical records officer, I want to search and filter entries by folder number or status so that I can find records quickly.
- **US-3:** As a medical records officer, I want to update an entry's status when returned so that current availability stays accurate.

## Out of scope

- Multi-user accounts, role permissions, or login screens.
- Automatic WhatsApp or email notifications.
- Integration with external health information systems or SIMPUS/SATUSEHAT.

## Data list

| Field | Type | Required | Rule |
|---|---|---|---|
| `record_code` | Text | Yes | Folder number must be entered. |
| `date_borrowed` | Date | Yes | Borrowing date must be entered. |
| `unit_poli` | Text | Yes | Unit or poli name must be entered. |
| `borrower_name` | Text | Yes | Borrower's name must be entered. |
| `notes` | Text | No | Optional additional notes. |
| `status` | Text | Yes | Automatically starts as "Dipinjam". When returned, it changes to "Kembali". Cannot be typed manually. |
| `return_date` | Date | No | Saved automatically as the return date when the folder is returned; remains empty while the folder is borrowed. |

## Checks for v1.0 (Situation → Action → Result)

- **C-1:** Fictional entries exist in the list → User filters by `record_code` or status → Only matching fictional entries are shown.
- **C-2:** User submits a new entry with a missing required field → User clicks Save → The entry is blocked and a clear validation message appears.
- **C-3:** Multiple fictional entries exist → User selects a month and opens the monthly summary → "Total entries" counts all borrowing records whose `date_borrowed` falls within the selected month; "Still borrowed" counts only those same monthly records whose status is `Dipinjam`.
- **C-4:** An existing borrowing record has status `Dipinjam` → Staff records that the folder has been returned → The record's status changes to `Kembali` and `return_date` is saved as the return date.

## How I will know it helped

The officer can find an entry's status and check monthly counts in under a minute without flipping through paper pages or counting manually.

## Data safety for the project

Use fictional names and folder numbers for development, screenshots, and demonstrations. Do not enter real patient information or other personal data.
