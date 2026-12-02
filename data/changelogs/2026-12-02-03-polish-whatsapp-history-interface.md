---
date: "2026-12-02"
title: "Polish the WhatsApp delivery history interface"
repo: erp-len-ui
product:
  - web
additions: 190
deletions: 127
---

Final refinements to the WhatsApp delivery history tab, fixing pagination behavior and button consistency.

- **Standard pager:** The history table now uses the application's standard table pager, showing "1-10 of 21" style position info and letting users pick 10, 25, or 50 rows per page instead of a bare page-number strip
- **Clearer buttons:** All action buttons (reload, view message, resend, clear filters) now use the consistent outlined style with icons used elsewhere in the app
- **Better status explanation:** The table heading now states up front that a "Terkirim" (Sent) status means the message reached the WhatsApp gateway, reducing confusion about what counts as delivered
