---
date: "2026-11-30"
title: "Let security staff switch their own shift"
repo: len-attendance
product:
  - backend
  - web
additions: 1098
deletions: 149
---

Rotating staff like security guards can now pick which of their assigned shifts is active, straight from the schedule page, without asking an admin.

- **Employee self-service shift switching:** A guard on both a day and a night shift sees a "Your shift" choice on the schedule page and taps the shift they want to work; the change applies from their next check-in
- **Admin controls per position:** Each position gets an "Employees choose their own shift" toggle in the admin panel, with a badge in the positions list showing whether shift switching is on
- **Safe by default:** Only positions the admin marked may switch, and only among shifts the admin already assigned, so an employee can never invent a schedule; switching always leaves exactly one active shift
- **Security starts enabled:** Existing positions named Security, Satpam, or Keamanan get shift switching turned on automatically, since those roles rotate
