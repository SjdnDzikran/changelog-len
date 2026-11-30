---
date: "2026-11-30"
title: "Refine the WhatsApp recipient picker"
repo: len-attendance
product:
  - web
additions: 100
deletions: 35
---

Polish for the recipient picker admins use when setting up WhatsApp notifications.

- **Search by group ID too:** Finding a group no longer depends on typing its exact display name; searching by its ID works even when the name is long or full of emoji
- **Flag emojis always render correctly:** Group names containing the Indonesian flag show a real flag icon on every device, including systems that would otherwise display plain letters like "ID"
- **Clearer list:** Groups already added show a green "Added" badge, and the ones not yet added show a plus icon, so it is obvious at a glance what is still missing
- **Tidier dialog:** The search box sits at the top and the manual-entry form is separated below the list, keeping the group list easy to scroll
