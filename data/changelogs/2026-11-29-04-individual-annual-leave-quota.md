---
date: "2026-11-29"
title: "Personal annual leave quota per employee"
repo: len-attendance
product:
  - backend
additions: 295
deletions: 588
---

Annual leave quotas are no longer fixed to job positions: each employee now has their own leave balance that admins can adjust individually.

- **Individual quotas:** every employee carries their own annual leave quota (hak cuti), so two people in the same position can have different entitlements; new employees start at 12 days, the statutory minimum
- **Existing balances carried over:** employees keep whatever quota their position previously granted, so nobody loses leave days in the change
- **Set from the employee profile:** admins set or adjust the quota directly on the employee record, from 0 up to a full year of days, and the running balance (quota, used, remaining) updates automatically
- **Safer approvals:** concurrent leave approvals for the same employee are still checked against the remaining balance inside one transaction, now against that employee's own quota, so the balance can never be overdrawn by a race
