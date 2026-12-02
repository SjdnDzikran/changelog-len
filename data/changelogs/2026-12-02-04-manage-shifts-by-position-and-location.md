---
date: "2026-12-02"
title: "Manage work shifts by position and location"
repo: len-attendance
product:
  - backend
additions: 1754
deletions: 897
---

Shift assignments are now defined per combination of position and work location, replacing the old single list per position.

- **Location-aware shift rules:** Administrators now define which shifts each position works at each location, so a Security guard at the head office and one at a warehouse can have different shift options without creating separate positions
- **Smarter starting shifts:** New employees automatically start on the default shift for their position at their location; when no rule exists yet, they start on the shift most of their new colleagues at that location work, so they can clock in from day one
- **Safer shift switching:** Employees who may pick their own shift now see only the shifts that apply to their position at their own location, no longer including shifts that belong to other branches
- **Clearer shift overview:** The admin shift screen now shows, for every position and location, how many employees work each shift, how many have no shift, and how many are on an exception shift granted individually
- **Protected shift cleanup:** Shifts that are part of a rule can no longer be deleted accidentally, and removing a location no longer fails because of leftover configuration
- **Existing data carried over:** Current shift arrangements were migrated automatically, and defaults were chosen based on what each team actually works today, so nothing changed for employees unless it was intended
