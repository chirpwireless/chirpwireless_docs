---
description: Rename your Chirp home, tell Chirp what kind of home it is, or hand ownership to someone else. Only the home owner can change these settings.
---

# How do I change my home settings in Chirp?
Home Settings is where you rename your Chirp home, tell Chirp what kind of home it is, and, if needed, hand ownership to someone else. Only the home owner sees this option.

## Where do I find home settings?
If you are the owner, **Organization settings** appears in the sidebar under **Settings** and in the user menu that opens when you click your avatar or name in the bottom-left corner. Click it to open the **Organization settings** page.

If you do not see this option, you are not the current owner.

The page starts with two fields, your home's name and the current owner, and a **Save changes** button. Below them sits the **What do you have?** section, which describes your home to Chirp.

## How do I rename my home?
Edit the **Organization name** field and click **Save changes**. The new name appears everywhere — in the user menu, member lists, and the [Activity Log](../reports/audit-trail.md) (under **Records & Reports** > **Audit Trail**), which also keeps the old and the new name of the change.

## How do I tell Chirp what kind of home I have?

Chirp works better when it knows what it is looking after. A one-bedroom city apartment, a family house with a garden and a holiday rental you manage from far away need different sensors and different automations. The **What do you have?** section on the **Organization settings** page stores that answer for your home, and the AI assistant reads it before it suggests a solution, sensors or automations to you. That way you are not asked about your home again in every chat.

To set it:

1. Open **Settings** → **Organization settings**.
2. Scroll to **What do you have?**.
3. Pick the closest match in **Industry**. **Not set** clears the answer.
4. If a second list, **Type within the industry (optional)**, appears, pick a narrower type to be more precise, or leave it on **Industry only**.
5. Click **Save**. A short "Saved" message confirms the change.

<figure><img src="../.gitbook/assets/chirp-home-type-field.jpg" alt="The Organization settings page in Chirp with the What do you have? section, the Industry field set to Apartment, the note that members see this setting, and the Save button below"><figcaption><p>Tell Chirp once what kind of home it is, and the assistant uses it in every chat.</p></figcaption></figure>

A few things to know:

- **Only the owner can change it.** The **Organization settings** page is open to the home owner only.
- **Nothing else changes.** Your installed solutions, sensors, dashboards and data stay exactly as they are when you change the answer.
- **The assistant can fill it in for you.** If the field is empty and you ask the assistant something like "What could I automate here?", it asks you once what kind of home you have. When you are allowed to change home settings, it saves your answer here; otherwise it uses the answer only in that chat and tells you that the owner can set it. See [What It Knows](../ai-assistant/what-it-knows.md).
- If the lists do not load, the section shows "We couldn't load the options." with a **Retry** button. If saving fails, you see "We couldn't save the change. Please try again." with **Retry**.

## How do I transfer ownership of my home?
Ownership transfer is a two-step process: you initiate it, and the new owner must accept.

### Starting the Transfer

1. Open the **Organization settings** page.
2. Click the **Organization owner** dropdown, which lists every current member of your home.
3. Select the person you want to make the new owner. The helper text reads: *"Only one user can be Organization owner."*
4. Click **Save changes** and confirm with **Yes, transfer**.
5. Sign in again. Chirp asks for this so that nobody can hand over your home from a computer you left unlocked.

The AI assistant cannot transfer the ownership for you; it can be done only on this page.

Chirp sends an ownership transfer invitation to the selected person. The invitation is valid for **24 hours**. A success screen confirms with two messages and a **Got it** button to dismiss:

> *"We sent an invitation letter to the specified email."*
>
> *"Your access will be updated to Editor once the new owner logs into the platform."*

Until the new owner accepts, you remain the owner with full control.

### What Happens After Acceptance

Despite the "Editor" message shown in the dialog, your actual access is broader than the Editor label suggests. Once the new owner accepts:

- **You keep full editing access** to every section of Chirp — Dashboards, Devices, Rules, Connectors, Subscription, member management, and everything else.
- **The Activity Log** (under **Records & Reports** > **Audit Trail**) becomes view-only for you. This is the only section where your access changes.
- **The Organization settings menu item** moves to the new owner. You will no longer see it in your user menu.
- **The new owner** gets automatic access across the home, with the Activity Log limited to view-only.

The previous owner remains a member of the home and is not removed.

### Constraints

- **Only the current owner can initiate a transfer.** No one else sees the settings page.
- **The target must already be a member of your home.** You cannot transfer ownership to someone who has not joined yet.
- **One active transfer at a time.** If a transfer invitation is already pending, you cannot start another until it expires or is accepted.
- **24-hour expiration.** The invitation lapses after 24 hours without an answer, and ownership stays with you.
- **Always exactly one owner.** There is no co-ownership.
