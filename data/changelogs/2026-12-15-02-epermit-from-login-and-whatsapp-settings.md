---
date: "2026-12-15"
title: "Open ePermit straight from the sign-in page"
repo: ui-wms
product:
  - web
additions: 626
deletions: 169
---

WMS version 5.29.0 puts the ePermit form one click from the login page and gives WhatsApp its own management page.

- **Visitor entry without an account:** partners and guests see an "Ajukan izin masuk gudang" link on the sign-in page that opens the public ePermit form directly, no WMS login needed. The link only appears when the ePermit pilot is active, and staff sign-in is never blocked if the check fails
- **Animated gate scene:** the desktop login page gained a warehouse gate with a lifting barrier arm and a clearance badge, joining the existing truck and warehouse floor animation
- **Dedicated WhatsApp settings:** WhatsApp configuration moved out of the crowded ePermit settings page into its own Gerbang & Permit page with a live status indicator, clearer API key rules when the gateway address changes, and a safe test-message flow that only reaches a number you type in
- **Simplified gate console:** the gate officer's account now shows only the gate console, without profile menus or warehouse switching, on both the menu and the header
