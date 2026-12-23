# Testing

Evidence below is what was reported from runs on 22–23 Dec 2026. Screenshots are in `screenshots/` where uploaded.

| # | Test | Result |
|---|---|---|
| 1 | Reminder dry run (`send=false`) | Output table matched expected due / overdue / skip rows |
| 2 | Live send to two test contacts | Each contact stamped with the correct `last_reminder` |
| 3 | Immediate second run | Both contacts deduped, nothing sent |
| 4 | Due and overdue campaigns | Both delivered; confirmed in the completed-deliveries table, 22 Dec ~9:57–10:01 PM IST |
| 5 | Claim from real WhatsApp | n8n executions #71 (22:45 IST) and #72 (22:57 IST) set `fee_status=verification_pending`, `stage=payment_claim_review`, `payment_proof` |
| 6 | Reminder dry run after claims | Both claim contacts skipped |
| 7 | Contact cleanup | 7 contacts before and after, no duplicates |
| 8 | Schedule trigger | Fired at 09:30 IST with `send=false` and the correct `run_date` |
| 9 | No-auth POST to campaign webhook | HTTP 401, no message sent (2026-12-23 10:32:18 IST) |
| 10 | Tenglish/English chat, 23 Dec 11:02–11:33 | ~20 messages; see notes below |

## Chat test notes
- Fee due date, holiday and timing questions were answered. [VERIFY: answers match the sample knowledge base.]
- A leave message got "I have noted… will return tomorrow", inconsistent with the sent date.
- A sick-child pickup message got a reply saying staff would be alerted. [VERIFY: alert delivery was not observed.]
- A rude message ("stop spamming") produced an escalation.
- Duplicate sends at 11:29 and 11:32 and "Unsupported message / edit" entries are test noise.

## Not tested
Real parents, more than 100 contacts, the delivery receipt written back into Kipps, bot silence after handoff.
