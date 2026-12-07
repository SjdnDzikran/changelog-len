---
date: "2026-12-07"
title: "Make every hub field searchable"
repo: erp-len-ui
product:
  - web
additions: 353
deletions: 84
---

The Hub fields in the POD input screens and the "Add AWB" dialogs now use the same searchable dropdown as the Shipping Status picker, so staff can find a hub in seconds instead of scrolling through a long list.

- **Find hubs three ways:** Every hub field now lets staff search by hub code (like BDO), hub name, or the areas the hub serves, so typing an area name finds the right hub even if its code or official name is unfamiliar
- **Areas shown under each hub:** The dropdown lists the areas each hub covers beneath its name, so staff can confirm they are picking the right hub before selecting it
- **Consistent across all workflows:** The Hub column in Input POD Status and Input POD by DRS / Manifest (each row and the "fill all rows" bulk option), plus the Hub Filter when adding AWBs to Manifests and DRS, all use the same searchable picker
- **The AWB's own hub stays on top:** Each row shows its AWB's current hub first, marked "Hub AWB ini", and flags it as inactive if it has since been deactivated, so staff do not accidentally reassign a shipment away from its intended hub
- **Faster repeat searches:** Opening a filled hub field now highlights the selected name, so typing immediately starts a fresh search instead of appending to the existing selection
