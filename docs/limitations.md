# Known limitations

1. **Accepted is not delivered.** The campaign webhook returns `accepted` even when nothing is delivered. Messages send only 9 AM–8 PM and wait as "Not Started" until then. `last_reminder` therefore means "last reminder Kipps accepted".
2. **Claim webhook is public.** Kipps API Functions cannot send custom headers, so the claim webhook is protected only by a secret path. Anyone with the path can post a claim. The campaign webhook does require authentication (unauthenticated POST returned HTTP 401 on 2026-12-23 10:32 IST).
3. **One page of contacts.** Only the first 100 contacts are read. Fine for about 80 students, wrong beyond that.
4. **`needs_attention` is invisible.** Rows with missing fee fields appear only in the n8n execution log, not in Kipps.
5. **Midnight dates.** A manual run between 00:00 and 05:30 IST can resolve to the previous date.
6. **`fee_amount` is a family total** entered by staff. There is no per-student ledger.
7. **Sample knowledge base.** Answers about fees, timings and holidays are not the centre's real policy.
8. **Test parents were friends**, not real parents.
9. **Owner approval open.** The owner never confirmed fee reminders are acceptable ("fee talk: never bot").
10. **Handoff is not fully verified.** Not verified: where the staff alert lands, whether the bot stays silent after handoff, and the Human handovers count. A leave-message reply said "I have noted… will return tomorrow", which is inconsistent with the date it was sent.
11. **Second WhatsApp login** on the connected number triggered a 999-credit charge with no amount shown upfront. Kipps restored it. Personal WhatsApp on that number is disabled.
