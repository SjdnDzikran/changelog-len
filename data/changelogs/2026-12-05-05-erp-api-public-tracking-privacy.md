---
date: "2026-12-05"
title: "Hide prices and internal details from public AWB tracking"
repo: erp-len-api
product:
  - backend
additions: 369
deletions: 4
---

Anyone can track an AWB by its number without logging in, and AWB numbers run in sequence, so the public tracking pages were returning far more data than they display. This change locks public tracking down to only what the tracking page actually shows.

- **No more public pricing data:** Shipment prices, insurance fees and payment details are now excluded from anonymous tracking; they remain fully visible to logged-in staff and in the LeN app
- **Internal operations stay internal:** Courier assignments, booking numbers, manifest and DRS numbers are no longer sent to anonymous callers
- **Staff identities protected:** Public status histories no longer include the names or account details of the staff who entered each status
- **Customers still see what matters:** Route, status, sender and recipient, and the goods description all remain on the public tracking pages exactly as before
