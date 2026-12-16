---
date: "2026-12-16"
title: "Readier ePermit settings with clearer WhatsApp key handling"
repo: api-wms
product:
  - backend
additions: 54
deletions: 3
---

Admin settings for ePermit now show exactly what still needs attention before go-live, and handle the WhatsApp gateway key more safely.

- **Unmapped warehouses listed:** Warehouses not yet linked to any ePermit site are flagged in settings, so none are silently left out of visit destinations
- **Fallback approver check:** Each site shows whether an admin email exists for backup approvals when no Site Lead is assigned
- **Key recognition without exposure:** Admins can recognize a saved WhatsApp gateway key from its last four characters (only for keys of sufficient length); the full key is never shown or sent back
