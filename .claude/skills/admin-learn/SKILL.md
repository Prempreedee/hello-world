---
name: admin-learn
description: Teach the Office Admin Agent step by step. Interviews the user for the next unfinished learning step (company profile, regulations, roles, workflows, templates, test run) and writes the answers into the knowledge base. Use when the user wants to teach, onboard, set up or update the office admin agent, or drops a policy document in the inbox.
---

# Teach the Office Admin Agent

First read `office-admin-agent/CLAUDE.md` and `office-admin-agent/LEARNING-PROGRESS.md`.

## Pick the step
- If the user named a step (e.g. `/admin-learn 3` or `/admin-learn leave workflow`), use that one.
- Otherwise use the first step whose status isn't `DONE`.
- Say which step you are on and what it teaches the agent, in 1–2 sentences.

## Interview (all steps)
- Ask **3–5 questions at a time**, never the whole form at once. Use plain language.
- Offer examples so the user can answer "same as example" or "skip".
- If the user has files (policies, forms, samples), ask them to drop them in
  `office-admin-agent/inbox/`. Read the files, **draft** the content from them, and
  show the draft for the user to confirm. Never write unconfirmed rules as final.
- After each batch of answers, write them into the step's file right away, so progress is saved.
- Mark any value you inferred instead of being told with `(ASSUMPTION — please confirm)`.

## Step-specific guidance
1. **Company profile.** Fill `knowledge/01-company-profile.md`.
2. **Regulations.** Turn each policy into one checkable rule with an ID and a source clause.
   For a policy document: extract the rules, number them, list any that are vague
   ("reasonable", "promptly") and ask the user for a concrete threshold.
3. **Roles & authority.** Build the approval matrix. Check it for gaps (amount ranges that
   no row covers) and overlaps, and ask about segregation of duties.
4. **Workflows.** Do one workflow per session. Copy `_TEMPLATE.md` to `<name>.md`.
   Walk through the sections in order. Cross-check that every rule ID it cites exists
   in `02-regulations.md` and every role exists in `03-roles-and-authority.md`. Point out
   any missing ones. Add the workflow to the table in `LEARNING-PROGRESS.md`.
5. **Templates.** For each file in `05-document-templates/`, read it, list its fields,
   suggest which ones are mandatory, then add a row to the index. Link it to its workflow.
6. **Test run.** Ask the user for a realistic (fake) request, or make one up. Run it through
   `/admin-run` as test case `TEST-<CODE>-001`. Report any gaps you hit. Fix them with the
   user, then ask them to sign off.

## Finish
- Update the step's `STATUS:` line and the table in `LEARNING-PROGRESS.md`
  (`IN PROGRESS` or `DONE`; mark it `DONE` only when the user confirms).
- Summarise what was learned, what's still open, and the next step.
- Tell the user they can commit the changes or ask you to.
