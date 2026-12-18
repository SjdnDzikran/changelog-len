---
date: "2026-12-18"
title: "Detail DRS page redesigned"
repo: erp-len-ui
product:
  - web
additions: 1927
deletions: 887
---

The Delivery Running Sheet (DRS) detail page has been rebuilt in the same style as the recently redesigned Detail Manifest page, making it far easier to see where a DRS stands at a glance.

- **Journey at the top:** A "Perjalanan DRS" card shows who is bringing it (courier, or the driver when there is no courier), where it's headed, and the milestones Draft, Diproses, Pengantaran, and Selesai, each with its time. A finished DRS also summarizes how its AWBs ended, such as how many were received versus returned.
- **Status history in plain language:** The history is written in Bahasa instead of technical codes, newest first, with the time gap between events, and long histories collapse to the newest few entries with a "Lihat semua" option.
- **Practical print fixes:** Cetak DRS and Cetak AWB are separate buttons that say what they're preparing and explain failures in Bahasa. Cetak AWB is disabled with a clear reason when the DRS has no AWBs, instead of ending in a server error.
- **Consistent layout and details:** Header shows the DRS number with a copy button, its status, and who created it; action buttons no longer float over the AWB list; totals, dates, times, and numbers all use Indonesian formatting; each AWB links to its detail page for users with access and gets a Kelola AWB button while the DRS is still editable.
- **Mobile friendly:** On phones, each AWB renders as a compact block instead of a wide table requiring sideways scrolling, and errors like a missing DRS offer clear messages with a retry.
