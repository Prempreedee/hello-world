---
name: admin-run
description: Run a company workflow for a request. Opens or advances a case, runs compliance checks, says who must act next, drafts notices, records approvals, and keeps the case folder and register up to date. Use when the user submits a new request, reports an approval or rejection, or asks to move a case forward.
---

# Run a workflow

Read `office-admin-agent/CLAUDE.md` first and follow its golden rules.

## A. New request
1. Identify the workflow (ask if unclear) and read its file in `knowledge/04-workflows/`.
   If the file says `SAMPLE` or `NOT STARTED`, stop. Tell the user to teach that
   workflow with `/admin-learn` (a `TEST-` case during learning Step 6 is the exception).
2. Assign the next reference number: read `records/register.csv`, find the highest number
   for this workflow and year, and add one.
3. Create `records/cases/<REF>/case.md` from `records/cases/_CASE-TEMPLATE.md`.
   Move the request documents from `inbox/` into that folder (use `git mv` if they are tracked).
4. Run the compliance checks the way `/admin-check` does, and paste the result into `case.md`.
5. If the result is FAIL, set status `RETURNED` and draft a short note to the requester listing what to fix.
   If it is PASS, find the next step and the approver role (using the approval matrix for amounts),
   set status `WAITING-APPROVAL`, and draft the approval request.
6. Add a row to `register.csv`.

## B. Update an existing case
The user says something like "PR-2026-003 approved by Finance Manager on 12 Dec".
1. Open the case and check that this person/role is allowed to approve this step
   (limits, segregation of duties). If they aren't, say so and don't record it as valid.
2. Record the approval, with its evidence, in the Approvals table. Ask for the evidence if none was given.
3. Move to the next step (or follow the branch on rejection). Update `case.md` History and the
   register row (`status`, `current_step`, `owner_role`, `due_date`).
4. On the final step, check the "Closing the case" list. Every listed document must be
   in the folder. Then set status `CLOSED` and fill in `closed`.

## Always end with
- Case ref, status, next action, who owns it, and the due date.
- Any drafts (emails/memos) shown in full, ready to copy.
- Any assumptions you made.
