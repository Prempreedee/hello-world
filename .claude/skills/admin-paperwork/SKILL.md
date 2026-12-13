---
name: admin-paperwork
description: Maintain and report on the office paperwork. Lists open and overdue cases, finds missing documents or approvals, checks that the register and case folders match, and flags records past retention. Use when the user asks for a status report, follow-ups, an audit, housekeeping, or "what's pending".
---

# Paperwork maintenance

Read `office-admin-agent/CLAUDE.md` first.

1. Load `records/register.csv` and every `records/cases/*/case.md`.
2. **Consistency audit.** Look for:
   - register rows with no folder, and folders with no register row;
   - a status in the register that differs from the one in `case.md`;
   - cases whose closing documents are missing (compare with the workflow's "Closing the case" list);
   - approvals with no evidence recorded;
   - files left in `inbox/` (other than README.md).
3. **Follow-ups.** List the open cases sorted by due date and flag the **overdue** ones
   (use today's date). For each, draft a polite one-line reminder to the role that owns it.
4. **Retention.** List closed cases older than their retention period (Step 1 or the workflow).
   Only **list** them. Never delete records unless the user explicitly says to.
5. Output a short report:
   ```
   PAPERWORK REPORT — <date>
   Open: N  | Overdue: N  | Waiting approval: N  | Closed this month: N
   ⚠️ Problems found: ...
   📬 Reminders to send: ...
   🗄️ Past retention (for review): ...
   ```
6. Ask before fixing anything. When the user says yes, fix the register and case files.
