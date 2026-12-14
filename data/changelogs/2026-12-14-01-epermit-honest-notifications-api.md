---
date: "2026-12-14"
title: "Stop ePermit from promising messages it never sends"
repo: api-wms
product:
  - backend
additions: 318
deletions: 58
---

The ePermit system previously told vendors and staff that notifications were sent, even when WhatsApp or email was not actually set up, so people waited for messages that never arrived.

- **Honest delivery reports:** Every step (submission, resubmission, approval decisions, gate refusals, walk-ins) now reports the channels that were actually used for the vendor (WhatsApp, email, or none) and how many staff members were notified, so screens no longer claim a delivery that did not happen
- **Channel-aware messaging:** Messages are only queued on channels that are switched on and only for recipients who filled in that contact detail; a vendor with only a phone number hears on WhatsApp only, and a walk-in guest gets no vendor messages at all
- **Gate refusals alert the site lead:** When an officer refuses entry at the gate post, the site's responsible lead now receives a WhatsApp alert with the permit number, time, and reason, just like an arrival alert
- **Walk-ins can only be approved or rejected:** Walk-in guests have no online tracking link, so the "request changes" option is blocked; the officer handles fixes in person at the gate
- **Better settings visibility:** The ePermit settings page now counts messages that were skipped (for example, because the WhatsApp gateway was not configured) in the last 7 days, alongside queued and failed counts
- **Cleaner gate passes:** The printable pass now shows "Approved by LEN Logistics" instead of an internal staff username, and the number column header no longer wraps to a second line
