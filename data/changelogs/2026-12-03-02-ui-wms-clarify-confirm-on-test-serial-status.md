---
date: "2026-12-03"
title: "Clearer serial number status on Confirm on test"
repo: ui-wms
product:
  - web
additions: 218
deletions: 50
---

The Confirm on test page now explains exactly what is wrong with each serial number and what to do about it.

- **QI status on the badge:** Serial numbers held in Quality Inspection now show a clock icon with the inspection reference number (for example "QI #9057") right on the label, so operators instantly know the unit is waiting on an inspection, not mislabeled
- **Explains replacement:** When a serial can be swapped, the page says so in plain words: pick the unit that is actually on the rack via Ganti S/N, and it replaces the old serial on the document so the process can continue
- **Faster page loads:** The delivery order number now comes with the item list itself instead of a separate request, and an unused unit-catalogue lookup was removed, so the page opens with fewer round trips
- **Loading state:** While serials are being checked, the status banner shows "Memeriksa S/N…" instead of jumping to a conclusion too early
- **Clearer warnings:** The Resolve confirmation now states plainly that unregistered serials will be registered on approval and that the step cannot be undone
