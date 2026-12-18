---
date: "2026-12-18"
title: "Notification bell redesigned around Seen vs Read"
repo: erp-len-ui
product:
  - web
additions: 140
deletions: 71
---

The TMS web notification bell now behaves like modern social apps, keeping users in control of what counts as "read".

- **Badge clears on open, dots stay:** Opening the bell clears the red new-notification badge instantly, but each item keeps its unread marker until it is individually clicked or cleared with the new "Tandai semua dibaca" button. Previously the bell wiped all notifications as read whenever it was closed.
- **Clear counts:** The popover now shows both how many notifications are genuinely new and how many are still unread, with badges capped at "99+" so large numbers stay readable.
- **"Lihat semua notifikasi" moved to the footer** so the top action is the one people actually need: clearing unread items.
