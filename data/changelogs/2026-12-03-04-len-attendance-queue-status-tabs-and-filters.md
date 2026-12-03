---
date: "2026-12-03"
title: "Reworked filters and status tabs on admin approval queues"
repo: len-attendance
product:
  - web
additions: 804
deletions: 201
---

The admin queues for leave, overtime, visit, and work report approvals got a simpler, faster filtering experience.

- **Status tabs with a waiting count:** Pending, Approved, and Rejected are now tabs at the top of each queue, and the Pending tab always shows how many requests are waiting for a decision, whichever tab is open
- **Filters that show what they filter:** Date, Employee, and Location filters now sit as buttons in the toolbar showing their picked value (for example "Employee: Budi Santoso"), each with its own ✕ to clear just that filter
- **Friendlier date ranges:** A picked range reads the way people write it, like "1–30 Nov 2026", instead of raw date codes
- **Old visit links still work:** Links that filtered visits by a single day now open as that day's range on the same date filter
- **Cleaner toolbar:** The separate "Add filter" menu is gone; every filter is directly visible, and the export button lives on the same row as the tabs
