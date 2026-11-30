---
date: "2026-11-30"
title: "Sort today's attendance by latest punch activity"
repo: len-attendance
product:
  - backend
additions: 47
deletions: 14
---

The daily attendance overview now opens in the order supervisors actually need: employees who just punched appear at the top.

- **Live activity first:** The default order puts the most recently updated attendance records at the top, so whoever just checked in or out is immediately visible without scrolling or sorting manually
- **No-punch employees sink to the bottom:** Employees with no check-in or check-out yet always sort after those who have punched, whichever direction the list is sorted, so they never hide an active punch
- **Backwards compatible:** Sorting by employee name, ID number, position, location, or scheduled time still works exactly as before; the new order only applies when no explicit sort is chosen
