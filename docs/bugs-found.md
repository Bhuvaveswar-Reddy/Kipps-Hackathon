# Issues found in Kipps while building

Written up for Kipps as emails (the send-template bug, and the 401 result with interview questions).

1. **`/send-template/` endpoint.** A JSON body returns HTTP 500 "Unsupported media type" instead of a 4xx. A string `parameters` value crashes with `'str' object has no attribute 'items'`. Empty parameters returns Meta error #132000. Workaround: send through campaign webhooks.
2. **Campaign webhook says `accepted` without delivering** when the campaign is "Not Started" or outside the 9 AM–8 PM window.
3. **Meta error 131042** until billing currency was INR with a ₹40 deposit (account setup issue, fixed).
## Positive security result
An unauthenticated POST to the campaign inbound webhook returned HTTP 401 `Authentication credentials were not provided` (2026-12-23 10:32 IST), and no message was sent.

## Other
4. **API Function cannot set headers** and does not receive the sender's phone, which forced the secret-path design.
