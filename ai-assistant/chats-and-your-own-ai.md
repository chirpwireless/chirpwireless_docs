---
description: Start a new chat, find past conversations, see how many requests you have left, and connect your own AI key in Chirp.
---

# Your chats and your own AI

The Chirp AI Assistant works with you on sensor setup and home automation. Open it using **AI Chat** in the sidebar. From there you can start a new conversation, reopen an earlier one, check your remaining monthly requests, or connect your own AI provider.

## Starting a fresh chat

Tap **New Chat** at the top of the assistant to begin a clean conversation. The Assistant remembers what you've been talking about *within* a chat, which is great for refining ("make that 10 minutes instead") — so when you switch to something unrelated, like asking about the garden after sorting out the bedroom, start a new chat so it doesn't mix the two up.

## Finding past chats

**Chat history**, also at the top, lists the conversations saved for your account, with the newest first. Each one is named after what you talked about; a brand-new one shows as **Untitled chat**. Tap any entry to reopen it and carry on. Your chats are saved between visits. Haven't chatted yet? You'll see **No conversations yet**.

## Deleting a chat

In Chat history, **Delete conversation** requests removal of that conversation. There is no undo in the interface, so save anything you need first. Account closure and copies already sent to an AI provider need separate handling; [Your Privacy](your-privacy.md) explains how to request it.

## How many requests you have

Your Chirp plan includes a set number of Assistant requests each month, and higher plans include more. You'll always see how many you have left right above the message box.

When you run out, the Assistant lets you know you've reached your limit — but everything else in Chirp keeps working exactly as before. You can still check on your home, get your alerts, and control your devices as usual. To keep chatting with the Assistant, move up to a plan with more requests, or connect your own AI key (below), which doesn't count against the monthly number.

## Using your own AI key

Connect your own provider when you want to use a particular model or pay the provider directly. Chats that use your connection do not count against the Assistant requests included with your Chirp plan.

Chirp connects to three providers: **OpenAI**, **Anthropic** and **OpenRouter**. Each one is reached at its official address, which Chirp fills in for you, so there is no address to type and nothing to get wrong. Your key only ever travels to the provider you picked. Need a model from another company? OpenRouter offers models from many of them behind one key.

Before you start, create an API key in your provider's account. An API key is a long secret code that lets Chirp use your account with that provider; the provider bills you for what the assistant uses.

To connect:

1. Open **AI Chat**, then tap **Connect your AI**.
2. Under **Provider**, choose **OpenAI**, **Anthropic** or **OpenRouter**.
3. Enter the **API Key** supplied by the provider. Chirp keeps it private and masks it in the form.
4. Enter the provider's exact **Model ID**, or choose one of the suggestions.
5. Tap **Check connectivity**. Continue only when the panel reports **Connected**.
6. Tap **Save**.

<figure><img src="../.gitbook/assets/chirp-connect-your-ai.jpg" alt="The Connect your AI panel in Chirp with the Provider list open showing OpenAI, Anthropic and OpenRouter, and the API Key and Model ID fields below"><figcaption><p>Pick one of the three providers, paste your key and check the connection.</p></figcaption></figure>

After you save, the panel shows **Connected** with your model name, and the key field says "API key is saved and hidden. Enter it again to update the connection." To stop using your own key, open **Connect your AI** again, tap **Disconnect** and confirm under **Disconnect your AI?**. Chirp deletes the saved key and disconnects your model.

### Spelling the model name

Chirp sends the Model ID to your provider exactly as entered, so it must match the provider's catalog letter for letter. OpenRouter puts the company first, for example `anthropic/claude-sonnet-4-6`, while OpenAI and Anthropic use the plain model name.

### Did you connect Ollama or your own server before?

Earlier versions of Chirp also accepted Ollama (a tool for running AI models on your own computer or server) and other servers at an address you typed in. Chirp now connects only to the three providers above, at their official addresses, so your key can't be sent anywhere else. Those older connections stopped working. Had one of those set up? Then the panel warns: "This setting uses an address or provider that is no longer supported. Choose OpenAI, Anthropic or OpenRouter and save again.", and the chat shows **AI connection needs to be updated**. Open **Connect your AI**, pick one of the three providers, enter its key and save.

### If it will not connect

**Check connectivity** sends a real request to the provider. If the panel reports **Not connected**, use its message to correct the problem:

| Message | What to do |
|---|---|
| the provider rejected the API key | Copy a valid key from the selected provider. |
| the provider denied this key access to the model | Choose a model included in your provider plan or update the plan. |
| the provider does not serve this model | Correct the Model ID. |
| this model has been retired by the provider | Choose a current model. |
| the provider refused the request for billing reasons | Check billing and spending limits with the provider. |
| the provider is rate limiting this key | Wait, then check the connection again. |
| could not reach AI provider | The provider did not answer. Wait a moment and check again; if it keeps failing, look at the provider's status page. |

## Where to go next

* [Talking to Your Home](talking-to-your-home.md) — ask the Assistant about your sensors
* [Let the Assistant Set It Up](let-ai-set-it-up.md) — have it build automations and alerts
* [Your Privacy](your-privacy.md) — what the Assistant can and can't see
