---
date: "2026-11-30"
title: "New positions let employees switch their own shift by default"
repo: len-attendance
product:
  - backend
  - web
additions: 92
deletions: 21
---

Follow-up to the shift switching feature: the default now favors employee flexibility.

- **Shift switching is on by default:** Every newly created position allows its employees to switch shifts, instead of requiring an admin to enable it afterwards
- **Existing positions unlocked:** All previously created positions were switched on in one go; admins can still turn it off per position
- **Safer editing:** Leaving the shift option untouched when renaming a position now keeps its current setting instead of silently flipping it off
