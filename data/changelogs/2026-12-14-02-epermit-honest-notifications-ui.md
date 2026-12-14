---
date: "2026-12-14"
title: "ePermit screens now show the real delivery status of every message"
repo: ui-wms
product:
  - web
additions: 202
deletions: 47
---

The vendor request form, tracking page, approval inbox, and gate post screen all claimed notifications were sent on WhatsApp or email, even when those channels were switched off. They now state only what was actually delivered.

- **Accurate confirmation messages:** After approving, requesting changes, or rejecting, staff see exactly how the vendor was notified (WhatsApp, email, or a note that no automatic message was sent and the vendor should check the permit status page)
- **Delivery hints that match reality:** The vendor request form only promises WhatsApp or email delivery when those channels are active; otherwise it points the vendor to their personal permit status page
- **Gate officers see refusal reasons:** The gate post screen shows the approver's rejection reason or fix note, so officers can explain a refusal directly to the guest
- **Instant menu badge updates:** The waiting-permits badge on the Gates & Permits menu refreshes immediately after a decision, instead of waiting for the next periodic check
- **Clearer walk-in handling:** Walk-in guests can only be approved or rejected in the inbox, and the officer sees whether any approver was actually notified after logging a walk-in
- **Settings tidy-up:** The Messages row on the ePermit settings page now uses the full width and counts messages that were not sent because their channel was off
