---
date: "2026-12-05"
title: "Keep staff logged in when sessions expire mid-use"
repo: erp-len-api
product:
  - backend
additions: 202
deletions: 1
---

Follow-up to the account security release: users whose login session was issued before the signing key change got a raw server error instead of being sent to the login page.

- **Graceful session expiry:** Refreshing a session signed with the previous key now returns a clear "your session has ended, please log in again" message, so the OMS and the LeN app send users to the login page instead of showing an error screen
- **No error screens:** Malformed or tampered login tokens are likewise rejected with the friendly message rather than a server failure
- **Normal logins unaffected:** Refreshing a valid session still issues new tokens exactly as before
