---
description: How Chirp’s AI Assistant uses your home setup, device information, and guides to add sensors, build automations, and answer questions.
---

# What does the Chirp AI assistant know about my home?
Chirp's AI Assistant can work with the sensors, connections, automations, alerts, and dashboards already in your home. It also uses device information and Chirp's guides to help you choose the next step and configure it.

That means you can ask *“add another temperature sensor like the one upstairs”* or *“change who gets this alert”* without explaining your whole setup again. Readings and history then help you check how the home is behaving after setup.

## Does the assistant know my home setup?
Your selected home and your permissions determine what the assistant can inspect and change. See [Let the Assistant Set It Up](let-ai-set-it-up.md) for adding sensors, building automations, and preparing dashboards.

## Does the assistant know what kind of home I have?

Yes, once you tell Chirp. The owner can describe the home in **Settings** → **Organization settings** → **What do you have?** (see [How do I tell Chirp what kind of home I have?](../account/organization-settings.md#how-do-i-tell-chirp-what-kind-of-home-i-have)). The assistant reads that answer whenever you ask it to suggest something for your home: a ready-made solution, the sensors worth buying, or "What can I automate here?". A family house with a garden gets different ideas from a small rental flat.

If nothing is set yet, the assistant asks you once in that chat what kind of home you have, with a few options to pick from and "other". What happens to your answer depends on your permissions:

- **You can change home settings:** the assistant saves the answer to **What do you have?**, so the next chat already knows it.
- **You can't:** the assistant uses the answer only in this chat and tells you that the home owner can set it.

Plain requests such as "Show my sensors" or "What's the temperature in the bedroom?" never trigger that question; the assistant just answers.

## Does the assistant remember earlier chats?

No. Inside one chat it keeps track of everything you said, so you can refine ("make that 10 minutes instead"). A new chat starts fresh and carries nothing over from earlier conversations. Facts about your home that should last, such as what kind of home it is, live in your home's settings instead, where every chat can read them.

## Can the assistant read live sensor data?
When you read an answer, look at the timestamp too. A device that has gone quiet may only have an older value to give, and how far back history goes depends on your retention window.

Current readings from every sensor you have access to: temperature, humidity, motion, door states, air quality, and anything else your devices measure. It also knows which sensors are online, which are offline, battery levels, and when each one last reported in.

## Can the assistant look at my sensor history?
Ask about any time period and the assistant searches your stored readings. It can calculate averages, find highs and lows, count events, spot patterns, and compare different time windows. The depth of history available depends on your subscription plan.

## Does the assistant know the Chirp documentation?
The assistant searches the full Chirp knowledge base when you ask how something works. It reads your question, finds the most relevant guide, and gives you a plain-language summary along with a direct link to the page.

## Can the assistant search the web for IoT answers?
For general IoT questions that go beyond the Chirp platform — like sensor specifications, protocol details, or setup tips for a particular device brand — the assistant can search the web. This is limited to IoT-related topics only.

## What can't the assistant see?
- Data from other homes or households
- Billing details, invoices, or payment methods
- Passwords, API keys, or authentication credentials
- Admin-level settings that your account does not have permission to view
- Internal system logs
