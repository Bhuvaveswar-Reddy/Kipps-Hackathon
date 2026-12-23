# Architecture

![architecture](architecture.png)

**Two flows, one CRM.** Kipps Contacts is the single source of truth. n8n reads and writes it through the Contacts API.

## Reminder Workflow (n8n)
Schedule 09:30 IST → Config (`send` switch, campaign URLs) → Get Kipps Contacts (page_size=100) → Normalize & Route (Code node: date maths, skip rules, dedupe key) → Send Gate → Trigger Campaign Webhook (due or overdue) → Delivery Check (allowlist of accepted rows) → Update Stage (writes `stage=fee_reminder_sent`, `last_reminder`).

## Fee_Claim workflow (n8n)
Webhook (secret path) → Code (normalize payload) → Lookup Contact → Match Contact (last 10 digits of phone plus case-insensitive student name against `student_list`; rows with no `fee_status` are ignored because WhatsApp creates duplicate contacts) → If match → Mark Verification Pending (`fee_status`, `stage=payment_claim_review`, `payment_proof`) → Tag Needs Human (tags merged, not overwritten). No match: nothing is written.

## Why a separate n8n layer
Kipps campaigns send templates but do not decide who should get one. The date window, dedupe and "do not remind someone who says they paid" rules live in n8n.
