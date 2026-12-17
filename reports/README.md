---
description: See who changed what in your Chirp home, and keep your sensors' join codes safe in an encrypted vault.
---

# Records & Reports

Two things worth keeping a proper record of: who changed what in your household, and the codes your sensors need to get onto your network.

- [Activity Log](audit-trail.md) — Who changed what in your home: sensors, automations, alerts, members, API keys and AI assistant actions, with the old and new value of every change. Kept for 12 months, and nobody can edit it.
- [Key Vault](key-vault.md) — An encrypted home for your sensors' DevEUI and AppKey pairs.

The activity log is found in the sidebar under **Records & Reports > Audit Trail**. Only household members with the Audit Trail permission can view it.

**Key Vault** sits alongside it in the sidebar under **Records & Reports**. Every LoRaWAN sensor ships with a DevEUI and an AppKey — usually on a sticker that stops being easy to reach the moment the sensor goes on the wall. Save the pair to the vault and you can get it back whenever a sensor needs re-adding after a reset, a move, or a swap. It's encrypted, it belongs to your home rather than to one person, and it has its own permission, so you decide who can open it. See [Key Vault](key-vault.md).
