# WhatsApp fee reminders and parent support for a local tuition centre

Kipps.AI Agentic AI Hackathon, Season 2 · Customer Support track
Builder: Karnati Bhuvaneswar Reddy · Timezone: Asia/Kolkata

**Demo video:** https://drive.google.com/drive/folders/187iDVWQNlm-Fo2syV7u4dHVFs5fplfWw?usp=sharing

Things I could not verify are stated as such in the text and in [docs/limitations.md](docs/limitations.md).

## Problem
A tuition centre with about 80 students gets 30–35 parent WhatsApp messages a week, bunched at 6–8 PM and answered 1–2 hours late. 10–12 families pay 7–10 days late every month, and 3–4 parents a month say "I already paid" with nothing on record to check. Reminders are manual, so a parent who had already paid at night was reminded the next morning.

Numbers come from one interview with the centre owner. They are not measured data.

## What it does
1. **Answers parents on WhatsApp**, in English or Telugu-English written in Latin script, from a knowledge base (fees, timings, holidays). The knowledge base is **sample data**, not the centre's real policy.
2. **Sends fee reminders** from Kipps Contacts, once per due date, using two approved WhatsApp templates (`fee_due_reminder`, `fee_overdue_reminder`).
3. **Handles "I already paid"**: the contact moves to `verification_pending` and gets the `needs_human` tag. The bot says staff will check. It never says "verified" or "recorded".
4. **Hands off to a human** for fee talk, discounts, complaints and rude messages. The owner said: "Fee talk, discount, bad marks/behavior. Never bot." The owner never replied about whether automated fee reminders are acceptable, so that approval is still open.

## How Kipps is used
| Kipps feature | Use |
|---|---|
| Contacts (CRM) | System of record. Custom fields: `stage`, `fee_status`, `fee_due_date`, `student_list`, `payment_proof`, `last_reminder`, `fee_amount`. Tag `needs_human`. |
| WhatsApp Business + Agent | Parent conversations, answers from the knowledge base |
| API Function `record_payment_claim` | Agent calls it when a parent claims payment; it posts to the n8n claim workflow |
| Campaigns + WhatsApp Template node | Two campaigns, one per template, each with an inbound webhook that n8n calls |
| Inbox | Human takeover (MANUAL reply mode) |
| Contacts API | n8n reads contacts and writes `stage`, `fee_status`, `last_reminder`, tags |

n8n Cloud runs the logic Kipps does not: the date rules, dedupe and skip rules.

## Architecture
![architecture](docs/architecture.png)

Source: `docs/architecture.mmd`. Details: [docs/architecture.md](docs/architecture.md).

## Reminder rules
- Runs daily at 09:30 IST. Due reminder 0–2 days before `fee_due_date`; overdue reminder 5 or more days after it.
- Dedupe key: `due_<due-date>` or `overdue_<due-date>`, stored in `last_reminder`. A second run the same day sends nothing.
- Skips contacts with `fee_status=paid`, `verification_pending`, the `needs_human` tag, or a handoff stage. This is the fix for the parent who paid at night and was reminded.
- Contacts with missing fee fields are marked `needs_attention`.
- A `send` switch in Config defaults to **false** (dry run). Live sends need `send=true`.

## Repo layout
```
README.md
docs/architecture.md, architecture.png, architecture.mmd
docs/testing.md          what was tested and what was not
docs/limitations.md      known gaps
docs/bugs-found.md       Kipps issues found while building
docs/ai-use.md           AI disclosure
docs/screenshots/        evidence images
workflows/reminder_workflow.sanitized.json
workflows/fee_claim_workflow.sanitized.json
```

## Run it yourself
1. In n8n, import both JSON files from `workflows/`.
2. Create an HTTP Header Auth credential with header `Authorization` and value `Api-Key <your Kipps key>`. Select it on the HTTP nodes. Do not commit it.
3. Replace placeholders: `<CAMPAIGN_ID_DUE>`, `<CAMPAIGN_ID_OVERDUE>` (your two Kipps campaign webhook ids), `<CLAIM_WEBHOOK_PATH_SECRET>` (a long random string), `<CREDENTIAL_ID>`, `<INSTANCE_ID>`, `<WORKFLOW_ID>`, `<WEBHOOK_ID>` (n8n regenerates the last four on import).
4. Create the Contacts custom fields listed above.
5. Run the Reminder Workflow manually with `send=false`. Read the output table. Set `send=true` only for test contacts.

## Screenshots
| | |
|---|---|
| Reminder Workflow | ![](docs/screenshots/reminder-workflow-canvas.png) |
| Fee_Claim workflow | ![](docs/screenshots/fee-claim-workflow-canvas.png) |
| Contacts custom fields | ![](docs/screenshots/contacts-custom-fields.png) |
| `record_payment_claim` function (URL redacted) | ![](docs/screenshots/record-payment-claim-function.png) |
| Function attributes | ![](docs/screenshots/record-payment-claim-attributes.png) |
| Tenglish handoff chat | ![](docs/screenshots/tenglish-handoff-chat.png) |
| Reminder received on WhatsApp (22 Dec, 9:59 PM) | ![](docs/screenshots/reminder-received-whatsapp.png) |

## Tested
See [docs/testing.md](docs/testing.md). Summary: reminder dry run, live send to two test contacts, dedupe on rerun, claim path from real WhatsApp (two executions), 09:30 IST schedule with `send=false`, and a no-auth POST to the campaign webhook returning HTTP 401.

## Known limitations
See [docs/limitations.md](docs/limitations.md). The main ones: "accepted" by Kipps is not "delivered"; the claim webhook is public behind a secret path; only the first 100 contacts are read; testing used friends playing parents and sample knowledge.

## AI use
Claude (Anthropic) wrote this README, the repo structure and the sanitized workflow exports. AI also helped with some difficult tasks (n8n code, test messages, planning). Details in [docs/ai-use.md](docs/ai-use.md).
