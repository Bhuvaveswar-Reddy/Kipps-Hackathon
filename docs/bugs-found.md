# Issues found in Kipps while building

Reported or drafted for Kipps; see the email thread. [VERIFY: confirm both emails were sent.]

1. **`/send-template/` endpoint.** A JSON body returns HTTP 500 "Unsupported media type" instead of a 4xx. A string `parameters` value crashes with `'str' object has no attribute 'items'`. Empty parameters returns Meta error #132000. Workaround: send through campaign webhooks.
2. **Campaign webhook says `accepted` without delivering** when the campaign is "Not Started" or outside the 9 AM–8 PM window.
3. **Meta error 131042** until billing currency was INR with a ₹40 deposit (account setup issue, fixed).
4. **API Function cannot set headers** and does not receive the sender's phone, which forced the secret-path design.
