---
date: "2026-12-18"
title: "Smarter notification bell for TMS"
repo: erp-len-api
product:
  - backend
additions: 320
deletions: 5
---

The TMS notification system now distinguishes between "seen" and "read", matching the behavior users already know from social apps.

- **Seen vs Read tracking:** Opening the notification bell immediately clears the red "new" badge, while unread dots on individual notifications stay until each one is opened or explicitly cleared. Before, closing the bell wiped everything as read, so users lost track of which notifications they had actually looked at.
- **Works across tabs:** When the bell is opened in one browser tab, the badge clears everywhere at once.
- **Safe rollout:** The system falls back to previous behavior automatically if the underlying data isn't set up yet, so nothing breaks during the transition.
