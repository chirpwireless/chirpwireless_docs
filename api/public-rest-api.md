---
description: Read your Chirp home's sensors, readings, dashboards and automations from your own scripts over HTTPS with a scoped API key.
---

# REST API

The REST API is how you connect your own scripts and tools to Chirp over normal HTTPS. If you can make an authenticated web request — from Python, a shell, a spreadsheet add-on, or another home-automation platform — you can use it to read what is happening in your home.

Use the [API reference](https://api.chirpwireless.io/) for the full list of calls, their parameters, responses, and required scopes.

## What every request needs

- `X-API-Key` — a key you create in [Settings → API Keys](../settings/api-keys.md).
- `X-Organization-Id` — your home's ID; it has to match the home the key belongs to. A few calls also accept it as an `organizationId` query value instead of the header.

Everything goes over a secure (TLS) connection. Look after the key like a password — see [Authentication & API keys](authentication-and-api-keys.md).

## What the API can do

The public API is **read-only**. A key can look at everything its scopes allow, but it cannot change, create, delete or switch anything. That keeps a key that ends up in the wrong script, spreadsheet or shared folder from ever unlocking a door or switching off your heating.

Depending on the scopes you give the key, a script can read:

- **Your account:** your user profile.
- **Sensors:** the list of your sensors and their details, the data templates they use (the named readings, such as temperature in °C, that a sensor's raw values are mapped to), and how each one is set up.
- **Readings:** sensor history, raw history and when each sensor last reported. Great for a weekly spreadsheet or your own charts.
- **Commands:** the history of commands sent to your devices.
- **Connections and connectors:** how your home is connected.
- **Dashboards and widgets.**
- **Your home:** its details, members, invitations, permissions and roles, and the [Activity Log](../reports/audit-trail.md) (the **Audit Trail** page that records who changed what).
- **Subscription:** your plan details.
- **API keys:** your keys and the scopes they carry.
- **Automations:** your automation definitions.

Any API address outside this list is refused, even with a valid key.

To make changes, such as adding a sensor, switching a plug or editing an automation, use the Chirp app, ask the built-in [AI Assistant](../ai-assistant/README.md), or connect your own AI app through the [MCP server](mcp-server.md) (the way AI apps such as Claude or ChatGPT plug into Chirp), which signs in as you and asks your approval before it connects.

For typed service-to-service or on-premise setups, see [gRPC API](grpc-api.md).

## Getting started

1. Make a scoped key in [Settings → API Keys](../settings/api-keys.md) and save it somewhere safe.
2. Find the call you want in the API reference.
3. Send it with the two headers above.
4. Read the JSON that comes back. A call that would change something is refused.

There's a copy-paste starter in [Examples](examples.md).

## See also

- [gRPC API](grpc-api.md) — only if you specifically need typed clients.
- [Authentication & API keys](authentication-and-api-keys.md)
- [API Keys](../settings/api-keys.md)
