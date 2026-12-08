# Tracer Log Tebet

A small project to help the medical records officer at Puskesmas Tebet record and check the borrowing and return status of paper medical-record folders.

> **Project status:** v0.1 launch documentation. The working app features are planned for later weekly slices.
>
> **Demo and development data:** Use fictional names and folder numbers only. Do not enter real patient or staff personal data.

## The problem

Folder borrowing and returns are currently recorded in a paper logbook. Staff must flip through pages to find a folder or check whether it has been returned. This makes lookup slower and monthly counting more manual.

## Who will use it?

The primary user is one role: the medical records officer at Puskesmas Tebet, who records folder borrowing and checks folder status during clinic hours.

## What the project will do

The v1.0 target is to:
1. Record folder number, borrowing date, unit/poli, borrower name, and optional notes.
2. Search records by folder number or status.
3. Change a folder's status when it is returned and save the return date.
4. Show a monthly count of borrowing records and folders that are still borrowed.

## Project documents

- [Product requirements (PRD)](docs/PRD.md)
- [Weekly roadmap](ROADMAP.md)
- [Self-assessment](docs/self_assessment.md)

## Planned weekly slices

- **v0.1 — Launch:** project brief, PRD, roadmap, and repository setup.
- **v0.2 — Borrowing form:** enter and save a folder borrowing record.
- **v0.3 — Find and return:** list, search, edit, and record folder returns.

The roadmap and pull requests define the accepted scope for each slice.

## Working agreements

- Keep each weekly slice small and demonstrable.
- Make changes through pull requests and explain why in the PR description.
- Ask a buddy to review the work before merging.
- Test with fictional records only.
- Do not add login, multi-user permissions, notifications, or external health-system integrations to the initial scope.

## v0.1 launch check

- [ ] README, PRD, and roadmap are present and describe the same project.
- [ ] The launch pull request has been reviewed by a buddy.
- [ ] The repository link is ready to submit.
