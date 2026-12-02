---
date: "2026-12-02"
title: "Launch a new WhatsApp notification management page"
repo: erp-len-ui
product:
  - web
additions: 4586
deletions: 950
---

WhatsApp notification settings moved from a hidden tab into their own dedicated page, rebuilt around a live chat preview.

- **Dedicated settings page:** WhatsApp notifications now live on their own "Notifikasi WhatsApp" page under a new Pengaturan (Settings) section in the menu, instead of being buried as a tab inside company settings
- **Live chat preview:** Every message is previewed exactly as it will appear in WhatsApp, with bold, italic, and strikethrough formatting rendered for real, and sample data filled in so staff can see the final message before saving
- **Gateway status at a glance:** A status card at the top shows whether the WhatsApp gateway is connected and which phone number messages come from, with the exact reason displayed when messages cannot go out (waiting for QR scan, session stopped, unreachable)
- **Test send:** Staff can send a real test message with sample data to any number or WhatsApp group before committing changes, with instant delivery feedback and a confirmation that saved settings were not altered
- **Pick groups from a list:** Recipients can be chosen from the WhatsApp groups the sender account actually belongs to, searchable by name, instead of pasting group IDs manually
- **Delivery history tab:** A new "Riwayat pengiriman" tab lists all messages sent in the last 90 days with status badges, lets admins open the exact message content, and resend failed messages with one click
