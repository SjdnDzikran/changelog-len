---
date: "2026-12-08"
title: "Show the settings-page company logo across the app"
repo: erp-len-ui
product:
  - web
additions: 137
deletions: 4
---

The web application now displays the company logo set on Master > Kantor > Perusahaan in its branding spots, matching the logo printed on documents and sent in emails.

- **Consistent branding:** The logo in the Channel Integration dialog, the public shipment tracking page header, and the login page artwork now follows the company settings, so one logo update covers the app, the paperwork, and the emails
- **Neatly sized in tight spots:** On the tracking header and login artwork, empty space around the uploaded logo is cropped automatically so it fits its slot at the intended size instead of appearing shrunken
- **Never breaks:** If no logo is uploaded yet or the server cannot be reached, the built-in LEN Logistics logo keeps showing, so screens never end up with a missing image
