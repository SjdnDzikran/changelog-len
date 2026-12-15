---
date: "2026-12-15"
title: "Move the WMS API toward its own server and lock down gate devices"
repo: api-wms
product:
  - backend
additions: 416
deletions: 43
---

WMS version 2.61.0 lays the groundwork for running the warehouse API on the company's own server instead of Azure, and closes the gate officer account's access.

- **Private pilot for ePermit:** the WMS API can now run behind the same public address on company infrastructure, with a complete runbook for staging a release, verifying it in private, switching it live, and rolling back. Azure stays available for older clients during the transition
- **Background jobs run in one place:** token cleanup, upload processing, and ePermit notifications can each be switched on or off per server, so nothing runs twice and Azure keeps its work while the new server pilots ePermit
- **Gate account locked down:** the shared gate officer phone account can only reach the gate console, its own warehouse assignment, and sign-in. Direct calls to anything else are refused, and the account can never gain approval or settings rights through role or site configuration
- **Safer WhatsApp gateway:** the ePermit WhatsApp gateway no longer follows address redirects, so the API key can never be forwarded to another host
- **Documents render correctly off Azure:** PDF documents keep the company logo and proper fonts on the Linux server
