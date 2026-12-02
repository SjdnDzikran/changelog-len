---
date: "2026-12-02"
title: "Record WhatsApp message history and centralize gateway settings"
repo: erp-len-api
product:
  - backend
additions: 3830
deletions: 266
---

The WhatsApp notification system now keeps a full delivery record and its connection settings can be managed from inside the application.

- **90-day message history:** Every WhatsApp message the system sends, including test messages, is now recorded with its recipient, related shipment or manifest number, and delivery outcome, so staff can always confirm what was actually sent without asking the IT team
- **One-click resend:** Failed messages can be resent to the original recipient with their original content, and each retry is tracked as a separate attempt so a message can never be sent twice by accident
- **Plain-language failure reasons:** When a delivery fails, the history shows a clear reason such as a rejected recipient, a rate limit, or the gateway being unreachable, instead of raw technical errors
- **Admin-managed gateway connection:** The WhatsApp gateway connection (address, session, and API key) is now stored centrally and can be updated by root administrators from the application panel, applying to all tenants at once, instead of requiring a server configuration change
- **Credentials stored securely:** The gateway API key is encrypted before it is stored and only ever displayed masked with its last four characters, and deployments now fail fast with a clear message if the encryption key is missing
