# Learning Progress

The agent learns in 6 steps. Do them in order, because each step builds on the one before it.
Run `/admin-learn` in Claude Code and it will interview you for the next unfinished step,
or edit the files yourself.

| Step | Topic | File(s) | Status |
|---|---|---|---|
| 1 | Company profile | `knowledge/01-company-profile.md` | NOT STARTED |
| 2 | Regulations & policies | `knowledge/02-regulations.md` | NOT STARTED |
| 3 | Roles & approval authority | `knowledge/03-roles-and-authority.md` | NOT STARTED |
| 4 | Workflows (one at a time) | `knowledge/04-workflows/` | NOT STARTED |
| 5 | Document templates & samples | `knowledge/05-document-templates/` | NOT STARTED |
| 6 | Test run & sign-off | `records/cases/` (a test case) | NOT STARTED |

Status values: `NOT STARTED` → `IN PROGRESS` → `DONE`

## What each step teaches the agent

1. **Company profile:** who you are, your departments, fiscal year, and how documents are numbered.
2. **Regulations:** the rules it checks against. Each rule gets an ID so it can be cited.
3. **Roles & authority:** who may approve what, and the amount limits.
4. **Workflows:** the step-by-step process for each kind of request
   (e.g. purchase request, leave request, expense claim, contract review).
5. **Templates & samples:** the actual forms, plus a correctly filled example of each,
   so the agent knows what "good" looks like.
6. **Test run:** run a realistic test case from start to finish, fix any gaps, then sign off.

## Workflows taught so far

| Code | Workflow | File | Template linked? | Tested? |
|---|---|---|---|---|
| PR | Purchase Request (SAMPLE, replace with yours) | `04-workflows/purchase-request.SAMPLE.md` | no | no |
