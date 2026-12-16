---
date: "2026-12-16"
title: "Show today's arrivals per slot for approval staff"
repo: api-wms
product:
  - backend
additions: 937
deletions: 4
---

A new read-only "Kedatangan" (Arrivals) view gives approvers and site leads one place to see the whole day at their site, without touching decisions or gate records.

- **Day-at-a-glance board:** Every visit is shown under its booked arrival slot with how many dock places are taken ("2 of 3 places"), so approvers can see at a glance how full each slot is
- **Automatic status per guest:** Each card states where the visitor stands right now: expected, at the gate (pass scanned within the last hour), on site, done, late, waiting for a decision, absent, or cancelled, with a count per status
- **Special cases surfaced separately:** Guests logged outside slot hours, teams from a previous day never checked out, and cancelled or rejected permits appear in their own groups so they are not missed
- **Multi-day teams supported:** A survey or stock-count team spanning several days shows which day it is on, and appears as expected on upcoming days
- **Access limited to approvers:** Only users who can approve permits for that site can open the board; other users are refused, matching the approval inbox
