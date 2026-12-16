---
date: "2026-12-16"
title: "ePermit and gate console rebuilt for laptops and phones"
repo: ui-wms
product:
  - web
additions: 2085
deletions: 595
---

The public visit request form, the gate console ("Pos Jaga"), and the admin settings were redesigned to work equally well on laptops and phones, with clearer step-by-step settings.

- **Responsive request form:** The three-step visit request now uses a two-column layout on wide screens and adapts to short laptop screens and narrow phones, with a live appointment summary next to the action buttons
- **Clearer progress steps:** The request form's steps are now numbered circles with labels and checkmarks, instead of a plain progress bar
- **Settings split into tabs:** Admin settings are now organized into Lokasi, Jadwal, Tim, and Sistem tabs; only the visible tab's edits are saved, preventing accidental overwrites from other tabs
- **Health badge:** A readiness pill in settings shows at a glance how many of the five system services (encryption, photo storage, email, WhatsApp, link address) are configured, and warns about failed notifications from any tab
- **Per-tab gating:** Site active/inactive now controls both the public form and officer shifts in one switch
- **Safer gate shifts:** The gate console cancels pending requests and wipes visitor data (photos, ID numbers, drafts) when a shift ends, so the next officer never sees the previous one's data
- **Better PIN entry:** The officer PIN uses six individual digit boxes with a hidden input, keeping keyboard and paste support
- **Visible WhatsApp key status:** A saved gateway key is shown masked with its last four characters and an explicit "Ganti kunci" flow, instead of a blank password field
- **Live login animation:** The login page's warehouse floor now shows an ePermit checkpoint with a scanning QR pass animation before the inbound dock
