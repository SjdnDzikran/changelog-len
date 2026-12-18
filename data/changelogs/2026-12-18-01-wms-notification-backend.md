---
date: "2026-12-18"
title: "Launch the WMS in-app notification system"
repo: api-wms
product:
  - backend
additions: 3399
deletions: 70
---

WMS now has its own notification system, so warehouse teams no longer need to watch each page to know when something needs their attention.

- **Live alerts for every key event:** When inbound goods are staged, verified, allocated, or have a confirmation declined; when outbound orders are requested, picked, issued, or declined; when delivery order statuses change; and when inventory adjustments, quality restrictions, and edit approvals happen, the right people at the right warehouse are notified instantly, without anyone having to refresh a page.
- **The right audience, automatically:** Each event is routed to the specific warehouse roles that need to act on it, such as pickers for new outbound requests, entry data staff for inbound confirmations, and super admins for edit approvals. Locked accounts and users who muted a category never receive them, and identical duplicate alerts are suppressed so nobody gets spammed.
- **Priority and unread sorting:** High-priority unread alerts always rise to the top of the list, so urgent items like rejected confirmations or bulk stock adjustments are seen first.
- **Safe by design:** Notification problems never interrupt or roll back warehouse operations, and old notifications are cleaned up automatically to keep the system fast.
