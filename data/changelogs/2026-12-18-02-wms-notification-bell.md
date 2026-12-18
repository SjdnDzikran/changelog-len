---
date: "2026-12-18"
title: "Add a notification bell and notification center to WMS"
repo: ui-wms
product:
  - web
additions: 3690
deletions: 18
---

WMS users now see a notification bell in the app header, backed by a full notification center, so important warehouse events reach them the moment they happen.

- **Notification bell in the header:** A bell with a red count badge shows new alerts at a glance. Opening it immediately clears the red badge, while each item keeps its own unread dot until it is actually clicked, the same behavior people know from social apps.
- **Pop-ups that never spam:** When several alerts arrive at once, they are grouped into a single summary pop-up like "3 notifikasi baru" instead of flooding the screen.
- **Multi-warehouse support:** Users assigned to more than one warehouse see alerts from all of them by default, can switch to just the active warehouse, and cross-warehouse alerts are clearly labeled with the warehouse name. Opening one from another warehouse asks for confirmation before switching over, so nobody is moved by accident.
- **Notification center page:** A dedicated page lets users filter by warehouse, read status, category (Inbound, Outbound, Delivery, Approval, and more), priority, and free-text search, plus bulk actions to mark items read or archive them.
- **Always in sync:** Notifications appear in real time, stay consistent across open browser tabs, and quietly fall back to periodic checks if the connection drops. Gate post accounts, which only handle visitor permits, don't see the bell at all.
