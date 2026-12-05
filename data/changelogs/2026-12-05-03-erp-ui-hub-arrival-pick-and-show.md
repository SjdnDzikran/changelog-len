---
date: "2026-12-05"
title: "Pick the hub on Sampai di Hub Tujuan and show it across the ERP"
repo: erp-len-ui
product:
  - web
additions: 2007
deletions: 89
---

The OMS interface for the new "Sampai di Hub Tujuan" status: staff now pick the hub a shipment reached, and that hub is visible on every operational screen customers and staff use to follow a shipment.

- **Hub field on all POD inputs:** Status Pengiriman, Input POD Status and Input POD by DRS / Manifest all gain a Hub picker that starts with the shipment's own hub; bulk fill can apply one hub to every row or leave each shipment on its own hub
- **Visible everywhere:** The hub appears in the status history (with "Hub awal" when CS changed it), the shipment summary, the tracking dialog, the live map, the TMS dashboard and the public tracking page, which shows a navy "Sampai di Hub Tujuan" step that stays current while the shipment waits at the hub
- **Not falsely delivered:** Shipments at a hub show "ARRIVED AT HUB" instead of delivered, stay filterable and printable, and edits go through the normal approval flow
- **Guided choices:** Hub lists group the shipment's own hub, hubs in the destination province and other hubs; destinations without a hub show a clear warning, and hub editors can set the missing hub right from the form
- **Old records untouched:** Previous "Sampai di Port Tujuan" entries keep their original label and status
