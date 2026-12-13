---
name: admin-check
description: Check a request, form or document against the company's regulations and workflow rules, and return PASS / FAIL / NEEDS INFO with cited rule IDs. Use when the user asks whether something is compliant, complete, correctly approved, or follows company policy.
---

# Compliance check

1. Read `office-admin-agent/CLAUDE.md` and follow its golden rules.
2. Find the document: use the path the user gave, or else the newest file in
   `office-admin-agent/inbox/`, or else ask the user.
3. Work out which workflow it belongs to. If that isn't obvious, state your
   `ASSUMPTION:` or ask. Read that workflow file, `02-regulations.md`,
   `03-roles-and-authority.md`, and the template/sample from `05-document-templates/`.
4. Go through **every** check in the workflow's "Compliance checks" table, then:
   - mandatory fields (from the template index) are present;
   - the amounts are within the signing approver's limit;
   - segregation-of-duties rules hold;
   - dates and time limits are met (counted in working days, per Step 1);
   - required signatures and stamps are present.
5. Output the standard `CHECK RESULT` block from `CLAUDE.md`. Cite a rule ID for every finding.
6. If the rules are missing or still placeholders, report `NEEDS INFO` and name the learning
   step to complete. Never guess the rule.
7. If the document belongs to an existing case, paste the result into that case's `case.md`
   and add a History line. Don't open a new case: `/admin-run` does that.
