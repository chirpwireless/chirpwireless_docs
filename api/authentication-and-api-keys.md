---
description: Authenticate Chirp API requests with an API key, its allowed scopes, and the required matching X-Organization-Id header.
---

# Authentication & API Keys

An **API key** is a secret credential that identifies a script or integration when it calls Chirp. Its **scopes** limit what it can do, such as read device information. Each key belongs to one home's workspace, called an **organization** in the API.

Create the key in [Settings → API Keys](../settings/api-keys.md), then send it with that home's identifier on each authenticated request. Chirp checks the key, its allowed scopes, and whether the organization matches. This is API-key authentication; you do not create a separate cryptographic signature for the request.

## What a request carries

- **`X-API-Key`** — your key (format `chirp_<key>`), on every request.
- **`X-Organization-Id`** — your home; it has to match the home the key was made in. The authentication gateway requires this header. An `organizationId` query value required by a particular call is additional; it cannot replace the header.

Requests always go over a secure connection.

An API key can only make API requests. It can never be turned into a signed-in session in the Chirp app (what keeps you logged in on a phone or browser), so someone who gets hold of a key can't use it to open your account and act as you.

## Scopes keep keys narrow

A key only does what you let it. Most scopes come in a **Read** and a **Write** form; a few — like telemetry and subscription data — are read-only. Through the public API every key reads only, so a key that ends up in the wrong place can't change anything in your home: see [What the API can do](public-rest-api.md#what-the-api-can-do). You choose them when you create the key, so give a key only what it needs — a spreadsheet export only needs Read. Each call in the [API reference](https://api.chirpwireless.io/) lists the scope it requires.

## Keeping keys safe

- The full key shows **once** when you create it; after that only a short prefix is visible. Copy it into a password manager straight away.
- Use a **different key for each tool**, so you can switch one off without breaking the rest.
- If a key may have ended up somewhere it shouldn't, **revoke or rotate** it right away. Revoking switches the key off for good; rotating swaps it for a new one. A lost key can't be recovered, only replaced. Only the person who created a key can rotate it; anyone who manages members can revoke it.
- **Keys follow people.** When someone is removed from your home, their keys stop working at once, so a script a former flatmate or tenant set up can't keep reading your home's data.
- Never paste a key into a public script, a shared sheet, or version control.