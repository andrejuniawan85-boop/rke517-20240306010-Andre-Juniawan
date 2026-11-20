# Mini-PRD: <Tracer Log Tebet>   (Referral Log Tebet)

**User and setting:** <Medical records officer at Puskesmas Tebet>

**The routine today:** <3–4 lines: Staff record folder borrowing and return details by hand in a paper logbook during clinic hours. When a unit asks for a folder or checks its status, staff flip through pages manually. At the end of the month, staff count entries by hand to summarize activity.>
Photo of an EMPTY form, or one with every name and number covered: `docs/form_photo.jpg`

**The problem:** <The medical records officer at Puskesmas Tebet loses track of borrowed or returned paper folders because borrowing and returns are written only in a physical logbook without a quick status check, so checking folder status takes extra time and delays clinic requests.>

**The user's routine (answer from what you saw):**
- What does the user look for most? <answer: folder number or patient visit code>
- What do they write every time? <answer: folder number, entry/borrowed date, unit/poli, and status>
- What goes wrong now? <answer: slow lookup, duplicate or unclear entries, and manual effort to check status>
- What do they count at the end of the month? <answer:total records logged per day/unit and pending/open items at month end>

**The user (one role):** <who, what they do with it, how often> <Medical records officer; logs and checks folder movement and status daily during clinic hours>

## In v1.0 (3–5 user stories)
- US-1: As a medical records officer, I want to add a new fictional log entry so that daily records are stored in one place.
- US-2: As a medical records officer, I want to search and filter entries by folder number or status so that I can find records quickly.
- US-3: As a medical records officer, I want to update an entry's status when returned so that current availability stays accurate.

## Out of scope (at least 3)
- Multi-user accounts, role permissions, or login screens
- Automatic WhatsApp or email notifications
- Integration with external health information systems or SIMPUS/SATUSEHAT

## Data list
| Field | Type | Required? | Rule |
Field: (record_code, log_date, unit_name, status, notes)
Type: (text, date, select/choice, number).
Required: (yes & no)

## Checks for v1.0 (Situation → Action → Result)
- C-1: Fictional entries exist in the list → User filters by record_code or status → Only matching fictional entries are shown.
- C-2: User submits a new entry with missing required field → User clicks save → Entry is blocked and a clear validation message appears.
- C-3:Multiple fictional entries exist for the current month → User opens the monthly summary → Total entries and open count match the stored entries.
**How I will know it helped:** <The officer can find an entry's status and check monthly counts in under a minute without flipping through paper pages or counting manually.>
