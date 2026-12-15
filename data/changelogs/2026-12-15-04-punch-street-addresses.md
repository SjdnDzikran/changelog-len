---
date: "2026-12-15"
title: "Show the street address behind every punch"
repo: len-attendance
product:
  - backend
additions: 1019
deletions: 39
---

Check-ins and check-outs now come with the street address where they happened.

- **Automatic address lookup:** each punch's coordinates are converted into a street address in the background, in Indonesian by default, and reused for every punch made at the same spot so daily office punches are looked up once
- **Visible everywhere:** employees see the address for their own day on their attendance card, and admins see it in the attendance record drawer alongside the existing distance-from-office figure and map
- **Works out of the box:** uses the free public OpenStreetMap address service with no key needed, respects its fair-use limits by design, and can be pointed at a self-hosted service or switched off entirely
- **Resilient:** failed lookups retry automatically with increasing backoff, so an outage only delays an address rather than losing it
