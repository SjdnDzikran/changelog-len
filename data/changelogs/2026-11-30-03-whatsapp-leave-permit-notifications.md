---
date: "2026-11-30"
title: "Post leave and permit requests to WhatsApp groups"
repo: len-attendance
product:
  - backend
  - web
additions: 8323
deletions: 61
---

Leave and permit activity can now be announced automatically in WhatsApp groups, so HR and supervisors hear about requests without watching the admin panel.

- **Five notification events:** Messages go out when an employee submits a leave or permit request, when an admin approves or rejects it, and when an admin records a leave on an employee's behalf
- **Per-event setup page:** A new admin page shows each event with an on/off switch, its recipients, and a message template with `{{placeholder}}` fields (employee name, dates, approver, status) plus a WhatsApp-style preview with sample data
- **Pick recipients from real groups:** Admins choose from the WhatsApp groups the sending number is a member of, or type a specific number or group ID, and can send a test message before saving
- **Delivery never blocks the app:** Notifications are queued and sent in the background a few at a time; a failed send is retried with growing delays up to five attempts, and a delivery log shows every message's status with a one-tap resend for failures
- **Graceful without a gateway:** If no WhatsApp gateway is configured the app runs normally and the settings page simply explains that nothing will be sent
