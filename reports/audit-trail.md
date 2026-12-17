---
description: "See who changed what in your Chirp home: sensors, automations, alerts, members and AI actions, with the old and new value, who did it and how. Entries are kept for 12 months and nobody can edit them."
---

# How do I see who changed what in my Chirp home?

A home is rarely run by one person. Your partner tweaks the heating automation, your teenager renames the garage sensor, the cleaner at your holiday rental switches off the leak alert while mopping, a tenant asks the AI assistant to delete a sensor that "looked broken". A week later something behaves differently and nobody remembers touching it.

The Activity Log, the **Audit Trail** page under **Records & Reports**, answers that question for you. Chirp writes an entry for almost every change made in your home: sensors and connections, dashboards and widgets, automations and triggers, alerts, members and their permissions, API keys (passwords that other apps and scripts use to reach your home), Key Vault (where your sensors' join codes are kept), billing and the AI assistant. Each entry says who did it, whether it was a person, an API key or an AI agent, what exactly changed from what to what, and whether it worked. Nobody can edit or delete an entry, not even the home owner, and entries are kept for 12 months.

If you manage a rental, share a holiday home with family, or let an AI assistant help run things, this is the page to open when you want a straight answer instead of a guess.

<figure><img src="../.gitbook/assets/chirp-activity-log.jpg" alt="The Chirp Audit Trail page under Records and Reports, with the filter row above a table of entries showing Time, Actor, Event, Object, Result and Channel"><figcaption><p>Every recorded change in your home, newest first.</p></figcaption></figure>

## Where do I find the Activity Log?

1. Open the sidebar and expand **Records & Reports**.
2. Click **Audit Trail**. The page title shows your home's name followed by **/ Audit Trail**.

The log always shows the home you are currently in. If you belong to several homes, [switch homes](../account/switching-organizations.md) first; the page resets and shows the other home's entries. Old bookmarks to the previous address still work and bring you to the same page.

The menu item only appears if your permissions include the Audit Trail (see [Who can see the Activity Log?](#who-can-see-the-activity-log)).

## What does the Activity Log record?

The rule is simple: every action that changes something in your home is recorded. Looking at things is not. Each entry belongs to an area, and the areas below are the ones you will meet most often in a home. You also find them as choices in the **Domain** filter.

| Area in the log | Examples of what you will find |
|---|---|
| **Devices and resources** | A sensor added, renamed, moved to another room or deleted; a connection created; a dashboard or widget changed; a public dashboard link shared; a Key Vault entry saved; a solution installed |
| **Organization** | A member invited or removed, an invitation withdrawn, permissions changed, home settings edited, ownership handed over |
| **Alarms** | An alert created, edited, switched off or cleared |
| **Rules** | An automation created, edited, published, stopped or moved to the trash |
| **Rule execution** | An automation that ran and sent a command to a device |
| **Triggers** | A trigger created, changed or deleted |
| **Device commands** | A command sent to a device |
| **Data sending** | A test message sent from a practice sensor, a message sent down to an MQTT device |
| **AI assistant** | Changes to the AI assistant's setup for your home, such as connecting your own AI key |
| **Billing** | A plan or payment method changed |
| **Files** | A photo or file uploaded or removed |

A few details worth knowing:

- **Refused attempts count too.** If someone tries to delete a sensor without the permission to do so, the entry still shows up, with the result **Denied**.
- **One read is recorded on purpose:** opening the list of key pairs in Key Vault, because those codes let a sensor join your network.
- **Automatic consequences are recorded:** commands that an automation sends and SMS notifications that go out.
- **Secrets are never written to the log.** A changed password or key shows that it changed, not its value.
- **Your own account stays yours.** Changing your password or editing your profile is not written into any home's log, because it belongs to you, not to a home.

### What is not recorded?

- Sensor readings and normal data coming in from your devices.
- Simply viewing pages, dashboards or charts.
- Cameras, camera recordings and videowalls. Changes there do not appear in the Activity Log yet.

## How do I read the table?

Entries are listed newest first, in the order Chirp recorded them. Scroll down and more entries load automatically, 50 at a time. Shortly after the page opens, Chirp checks once more for fresh entries on its own. That way the heating schedule your partner changed just now shows up without you reloading.

| Column | What it shows |
|---|---|
| **Time** | Date and time the entry was recorded, for example `14.03.2027 19:42:07`. |
| **Actor** | Who did it: the person's email address, or an API key, AI agent or automatic process. |
| **Event** | A plain sentence such as "Removed user anna@example.com from the organization". |
| **Object** | What was touched, written as type and name, for example "Device · Basement leak sensor". |
| **Result** | **Success**, **Denied** (not allowed) or **Error** (allowed, but it failed). |
| **Channel** | How the action reached Chirp: the web app, the AI assistant, an API key and so on. See [Was it a person or the AI assistant?](#was-it-a-person-or-the-ai-assistant) |

The Actor keeps the email address the person had at the moment of the action. If they later change their address or leave your home, older entries still tell you who it was.

A small warning icon next to an event, with the tooltip **Identity not confirmed by the user's sign-in**, means the request did not carry the person's own sign-in. Look at that entry a little more closely when you investigate.

## How do I see exactly what changed?

Click any row to expand it.

1. Under **Changes**, every edited field gets its own line, with the old value marked **was** and the new one marked **now**. Renamed the "Kitchen" sensor to "Kitchen sink leak"? You see both names. Raised the humidity alert from 60 to 70? You see both numbers. A lengthy value appears cut short: **Show more** reveals all of it, **Show less** hides the rest again.
2. Below the changes you find the details of the request:
   - **Verified by** — how Chirp confirmed who made the request (table below).
   - **Occurred at** and **Recorded at** — the moment of the change, and the moment the log stored it. Normally both show the same second.
   - **Request ID** — a reference number. Quote it when you contact support about a specific change.
   - **Error code** — shown when the result is **Error**.

<figure><img src="../.gitbook/assets/chirp-activity-log-row-details.jpg" alt="An expanded Audit Trail entry for a changed home setting, showing the Changes list with the new value, and the Verified by, Occurred at, Recorded at and Request ID fields"><figcaption><p>Expand a row to see the old value, the new value and how the request was verified.</p></figcaption></figure>

Sometimes a short note appears in the expanded row:

| Note | What it means |
|---|---|
| "changed, value not recorded" | The field changed, but its value is private (for example a password), so only the fact of the change is kept. |
| "Changes not saved: they did not fit the record limit" | The change was so large that the field-by-field list was left out. The entry itself is still there. |
| "Some values were truncated when recorded" | One or more very long values were shortened. |
| "Recorded asynchronously: there is no credential on this path" | Chirp carried out the action in the background, so no sign-in is attached to it. |

**Verified by** tells you how the identity behind an action was proven:

| Value | Meaning |
|---|---|
| **User sign-in** | The person was signed in to Chirp. |
| **Token issued by the platform for the user** | Chirp issued a pass on the person's behalf, for an app or assistant acting for them. |
| **Platform internal token** | One part of Chirp asked another part to do it. |
| **Webhook signature** | An outside service, such as the payment provider, sent a signed message. |
| **No credential** | Nothing proved an identity, for example a visitor using a public dashboard link. |

## Was it a person or the AI assistant?

The **Channel** column answers that. Each entry carries one of these channels, and you can filter by any of them:

| Channel | Where the action came from |
|---|---|
| **Web** | Someone clicking in the Chirp web app. |
| **Public API** | A script or integration using an API key. |
| **AI assistant** | The built-in AI assistant's own records, such as its setup. |
| **AI assistant action** | A change the built-in AI assistant made for someone in chat. |
| **Third-party MCP agent** | An outside AI app, such as Claude, ChatGPT, Grok or Cursor, connected to your home through MCP (the standard AI apps use to plug into other apps). |
| **Admin panel** | Chirp's support tools. |
| **Public link** | A visitor using a public dashboard link you shared. |
| **External system** | An outside service reporting back, such as the payment provider. |
| **Service** | Chirp doing something on its own, such as an automation sending a command or an SMS going out. |
| **Unknown** | The source could not be identified. |

The **Actor** side uses matching types: **User**, **Integration**, **AI agent**, **Public link**, **External system**, **Service**, **Platform staff** and **Unknown**. So when your daughter asks the assistant to turn off all the alerts in the guest room, the log shows her email as the actor and **AI assistant action** as the channel. You know it was her, and you know the assistant did the clicking.

## How do I find a specific change?

The filters sit above the table, in this order. Combine as many as you like.

| Filter | How it works |
|---|---|
| **Filter by actor** | Type the start of an email address, or pick a member from the list. |
| **Domain** | Pick one or more areas, such as **Alarms** or **Rules**. |
| **Action** | Pick one or more specific actions, grouped by area. Type any words in any order to search, for example "sensor delete". |
| **Object type** | Limit to one kind of thing, such as devices or automations. |
| **Object ID** | Paste the ID of one sensor, automation or other item to see its whole history. |
| **Channel** | Pick one or more channels. |
| **Result** | **Success**, **Denied**, **Error**. |
| **Date range** | Click the date button and choose a start and an end day. |

**Example: "Who deleted the bathroom sensor?"**

1. Open **Records & Reports** → **Audit Trail**.
2. Open the **Action** filter. At the top, under **Quick choices**, select **Everything deleted**. This picks every delete action at once, from sensors and dashboards to automations and members.
3. Optional: click the **Date range** button and choose the days when the sensor disappeared.
4. Look for the entry whose **Object** is the bathroom sensor. The **Actor** and **Channel** tell you who deleted it and whether they used the web app or the AI assistant.

<figure><img src="../.gitbook/assets/chirp-activity-log-everything-deleted.jpg" alt="The Action filter of the Chirp Activity Log opened, with the Quick choices group and its Everything deleted option at the top"><figcaption><p>One click under Quick choices shows every deletion in your home.</p></figcaption></figure>

**Example: "What has the cleaner changed this month?"** Pick the cleaner in **Filter by actor**, set the **Date range** to this month, and you have the full list.

If nothing matches, the page says "No records match the filters" with a **Reset filters** button. A brand-new home with no activity yet shows "No records yet".

## How long are entries kept, and can anyone change them?

- **Kept for 12 months.** Entries are removed automatically once they are a year old, on every plan. You do not need to do anything.
- **Nobody can edit or delete an entry.** There is no edit or delete button for anyone, the home owner included, and Chirp only ever adds entries. The only way an entry disappears is by reaching the end of the 12 months.
- **Entries outlive the people in them.** If a member leaves your home or deletes their account, the entries about what they did stay in your home's log until they age out, with the email address they used at the time.

## Who can see the Activity Log?

Access is a permission of its own, set for each member under **Household Members**. It has only two levels:

- **View** — the member sees the **Audit Trail** item and every entry of the home.
- **No access** — the item is hidden.

There is no Edit level, because nobody can change the log. New members are invited with **No access** by default, so a guest or a cleaner does not see the history unless you choose to show it. The home owner has **View**. To change someone's access, see [Managing Access](../account/managing-access.md).

The Activity Log is part of every Chirp plan, including Free. It is hidden only if your home has no active subscription at all.

## What can't the Activity Log do yet?

- **Export.** There is no download button. To keep a copy, narrow the list with the filters and take a screenshot, or read the log through the [public API](../api/public-rest-api.md).
- **Show where a sign-in came from.** The table does not show IP addresses or browser details.
- **Cameras.** Camera and video changes are not recorded yet.

## What do the error messages mean?

| Message | What to do |
|---|---|
| "You have no access to this organization's audit log" | Your permission for the Audit Trail is **No access**. Ask the home owner or an admin to set it to **View**. |
| "Invalid filter: …" | One filter value can't be used, often a mistyped **Object ID**. Correct it or click **Reset filters**. |
| "The audit log is temporarily unavailable" | Click **Retry**. If it keeps happening, try again in a few minutes. |
