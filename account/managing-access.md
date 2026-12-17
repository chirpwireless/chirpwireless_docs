---
description: Update what each household member can see and do, or remove someone from your Chirp home.
---

# How do I manage who has access to my home?
As your household changes, you can update what each person sees and does — or remove someone entirely. You need **Manage Users** permission with Edit access to make changes.

## Where do I manage member access?
Click your name or avatar in the bottom-left corner to open the user menu, then select **Users**. The members page shows all current members and pending invitations for your home.

Use the **"Search users..."** bar at the top to find a specific person by name or email.

## How do I change someone's permissions?
1. Find the person in the members list and click the **Edit** button next to their name.
2. The **Page access** panel opens, showing their current permission for each section of Chirp.
3. Adjust any section: **Edit**, **View**, or **No access**.
4. Click **Save changes**.

The update replaces all existing permissions with the new set. Changes take effect the next time that person loads Chirp.

The [Activity Log](../reports/audit-trail.md) (under **Records & Reports** > **Audit Trail**) records the change as **"Changed permissions of user …"**. Expand the entry to see each section's old and new access level, so you can always tell who gave the dog sitter access to the front-door camera dashboard, and when.

## How do I revoke a pending invitation?
If someone has not accepted their invitation yet:

1. Find the pending invitation in the members list — it shows the invited email with an **"Awaiting invitation confirmation"** tooltip.
2. Click the **Remove** button.
3. A confirmation dialog appears, and its question names the invitation's email address: *"Are you sure you want to delete the invitation for {email}?"*
4. Confirm the action.

The invitation link is immediately invalidated and the row disappears from the list. The Activity Log records who withdrew the invitation and when.

## How do I remove a member from my home?
1. Find the person in the members list and click the **Remove** button.
2. A confirmation dialog asks: *"Are you sure you want to remove {name} from {home name}?"*
3. Confirm the removal.

### What Happens When Someone Is Removed

- All their access to your home is deleted — sensors, dashboards, automations, and alerts become invisible to them.
- **Their API keys for your home stop working at once.** An API key works like a password for another app: it lets a script or a smart-home tool read your Chirp data without signing in. Chirp cancels the keys the person created, so a script a former tenant or flatmate set up can no longer read your home's data after they leave. If something in your home relied on one of their keys, an active member creates a new key under **Settings** → **API Keys**. See [API Keys](../settings/api-keys.md).
- Their Chirp account is not affected. They can still access other homes they belong to.
- A **"Removed user … from the organization"** entry is recorded in the Activity Log, with your email as the actor.

## What can't I do when managing access?
- **You cannot remove the owner.** There is no Remove button on the owner's row. If ownership needs to change, the current owner must transfer it in [Home Settings](organization-settings.md).
- **You cannot edit the owner's permissions.** There is no Edit button on the owner's row. The owner has automatic access to everything.
