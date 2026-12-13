# Office Admin Agent

An AI office administrator that runs in **Claude Code**. It learns your company's
regulations and workflows from files you fill in. It can then:

- ✅ **Check** requests and documents against your rules, citing the rule each time
- 🔄 **Run** workflows: opening cases, routing approvals, drafting notices
- 🗂️ **Maintain paperwork**: case folders, a master register, overdue follow-ups, audits

## How it works

```
You teach it                     It uses what it learned
─────────────                    ───────────────────────
knowledge/01 company profile ┐
knowledge/02 regulations      ├──►  /admin-check     → PASS / FAIL with rule IDs
knowledge/03 roles & limits   │     /admin-run       → opens & advances cases
knowledge/04 workflows        │     /admin-paperwork → register audit & reminders
knowledge/05 templates        ┘                │
                                               ▼
                                 records/register.csv + records/cases/<REF>/
```

The agent only follows rules written in `knowledge/`. It never makes up a rule or approves
anything itself, and it marks every assumption it makes.

## Step-by-step learning path

| Step | You provide | Time |
|---|---|---|
| 1. Company profile | Basic facts, departments, document numbering | ~15 min |
| 2. Regulations | Your policies, one checkable rule per line (or drop in the policy PDFs) | ~1 hr |
| 3. Roles & authority | Approval matrix: who signs what, up to which amount | ~30 min |
| 4. Workflows | One process at a time (start with your most common one) | ~30 min each |
| 5. Templates & samples | Blank forms + a correctly filled example of each | ~10 min each |
| 6. Test run | A fake request, run from start to finish | ~20 min |

Track progress in [`LEARNING-PROGRESS.md`](LEARNING-PROGRESS.md).

## Getting started

1. Open this repo in Claude Code.
2. Type **`/admin-learn`**. The agent will interview you for Step 1 and fill in the files.
   (Or edit the `knowledge/` files directly: replace each `[FILL IN]`.)
3. Repeat `/admin-learn` for each step.
4. Once Step 6 passes, use it day to day:
   - `/admin-check inbox/some-form.pdf`
   - `/admin-run new leave request from Sales, see inbox/leave.pdf`
   - `/admin-run LV-2026-004 approved by HR Manager today, email attached`
   - `/admin-paperwork`

## ⚠️ Privacy

This is a Git repository. Anything you commit is stored in its history, so be careful
what you put in it. Use fake data in samples, and think twice before committing real case
files with personal data. If you will store real cases, make sure the repository stays
**private**, or keep `records/cases/` outside Git (add it to `.gitignore`).
