# Workflow: Purchase Request — ⚠️ SAMPLE ONLY
CODE: PR
STATUS: SAMPLE (shows the format; the agent must NOT apply these rules as real ones)

> This is an illustration. Every rule ID and amount here is made up.
> Rename the file to `purchase-request.md` and replace the contents with your real process,
> or delete the file.

## 1. Purpose & trigger
- An employee needs to buy goods or services not covered by an existing contract.
- Any employee can start it.

## 2. Inputs required
| # | Document / information | Template | Mandatory? | Rule |
|---|---|---|---|---|
| 1 | Purchase Request Form | `05-document-templates/purchase-request-form.md` | Yes | PROC-01 |
| 2 | Quotations (1 if < 50,000; 3 if ≥ 50,000) | — | Yes | PROC-02 |
| 3 | Budget code | on form | Yes | FIN-01 |
| 4 | Justification if the lowest quote is not chosen | on form | Conditional | PROC-03 |

## 3. Compliance checks
| # | Check | Rule ID | If it fails |
|---|---|---|---|
| C1 | Every mandatory field on the form is filled | PROC-01 | Return to requester |
| C2 | Number of quotations meets the threshold | PROC-02 | Return to requester |
| C3 | Budget code is valid and has funds left | FIN-01 | Send to Finance to confirm |
| C4 | Approver's limit covers the total, VAT included | Approval matrix | Route to the next level |
| C5 | Requester ≠ approver | Segregation of duties | Re-route |

## 4. Steps
| Step | Who (role) | Action | Output | Time limit |
|---|---|---|---|---|
| 1 | Requester | Fill in the form, attach the quotes | PR form | — |
| 2 | Admin Agent | Assign a reference, run C1–C5, open the case | Check result | same day |
| 3 | Department Head | Approve or reject | Signed form | 2 working days |
| 4 | Finance Manager (if > 10,000) | Approve or reject | Signed form | 2 working days |
| 5 | Purchasing Officer | Issue the purchase order | PO | 3 working days |
| 6 | Admin Agent | File everything, update the register, close the case | Closed case | same day |

## 5. Branches & exceptions
- Rejected at any step → record the reason, notify the requester, set status `REJECTED`.
- Urgent purchase → needs written approval from the Managing Director (GEN-02).

## 6. Closing the case
- Complete when the PO is issued and filed.
- File: the PR form, the quotes, the approvals and the PO.
- Notify: the requester.
- Retention: default (from Step 1).
