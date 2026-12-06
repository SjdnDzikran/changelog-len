---
date: "2026-12-06"
title: "Same-day shift switches before check-in"
repo: len-attendance
product:
  - mobile
additions: 405
deletions: 86
---

Employees can now change their shift and have it take effect the same day, as long as they switch before checking in that morning. Previously every self-service shift switch waited until the next day, so someone who found out late they were scheduled for the wrong shift had no way to fix it in time.

- **Switch before check-in, work the new shift today:** A change made before the employee's first attendance record of the day replaces today's shift immediately, so check-in uses the correct shift and no time is lost
- **Switch after check-in still waits a day:** Once the employee has checked in, today's attendance record keeps its original shift and the change starts tomorrow, keeping already-recorded hours intact
- **Clear confirmation messages:** The app now tells the employee exactly what happened, either "applies immediately today, your check-in will use this shift" or "applies from tomorrow, today's shift stays the same", in both English and Indonesian
- **Overtime check-outs after midnight for late shifts:** Shifts ending late in the evening, such as 15:00 to 23:00, now accept a check-out past midnight within the overtime grace window, and the app displays those worked hours correctly
