---
code: "conversations-overview"
category: "communication"
tags: ["type-overview", "conversations", "ai", "api"]
published_at: "2026-11-24T00:00:00.000Z"
---


Conversations
=============

The **Conversations** module is the archive of every AI and customer chat thread in your organisation. Each thread keeps its messages in order, together with the author role, token usage and any problem flags. Threads come from three places: the AI assistant in the administration, chat widgets or apps that you connect through the public API, and threads an operator creates by hand.

Use the module to read what customers asked your chatbot, to find questions it could not answer, and to measure how much AI usage each thread consumed. Team chat between colleagues is a separate module and never appears here; see [Team chat](/team-chat-overview).

## When you would use it

- Review the questions customers asked the chatbot on your website during the last week.
- Find threads the chatbot flagged as unanswered, so you can see which questions your website or bot does not cover yet.
- Open every thread of one customer from the contact filter before you reply to a complaint.
- Record a chat from another system (for example a mobile app) through the API so all customer conversations live in one place.
- Check how many tokens a long thread used before you change the size of your AI plan.

## Where to find it in the admin

Open **Communication → Conversations**. The list refreshes every 10 seconds, so a thread that is in progress on your website appears without a manual reload. Click a thread title to open its detail.

## Core concepts

### Conversation kinds

| Kind | Label in the admin | What it holds |
|---|---|---|
| AI | `AI chat` | A thread between a person and the AI assistant. Each question is followed by the assistant's answer. |
| External | `External` | A thread recorded by an outside system, for example a chat widget that already has its own answering logic. BizKitHub stores the messages but does not answer them. |

### Source

The **Source** column tells you where a thread came from. Threads started from the AI assistant in the administration show `admin`. Threads created through the public API show `api` unless the integration sends its own short label (up to 32 characters, for example `web-widget` or `mobile-app`). Use distinct source labels per channel so you can filter and compare them later.

### Message roles

Every message carries a role, shown as a small label above the message bubble:

| Role | Label | Meaning |
|---|---|---|
| `user` | User | The person asking, typically a customer or a website visitor. |
| `member` | Operator | A member of your organisation writing into the thread. |
| `assistant` | Agent | The answer of the AI assistant or of your own bot. |
| `system` | System | An instruction or notice that is part of the thread but not written by a person. |
| `tool` | Tool | The output of a tool the assistant used while answering. |

Messages from the user and from operators are aligned to the right; all other roles are aligned to the left. Message text is rendered as Markdown, so lists, links and code blocks keep their formatting.

### Problem flags

A conversation can be marked as **problematic**. This is how a chatbot reports that it could not answer a question. There are two levels:

- **Problematic conversation.** The whole thread is flagged. The list shows a red icon and a red title. The flag can be set and cleared again, for example when a later answer resolves the question.
- **Problematic message.** One single answer is flagged. The list shows an amber warning icon next to the title, and the message itself is framed in red with a `Problematic message` badge. A message flag is permanent and cannot be removed.

Flags are set by the integration that records the thread, or by your [website chat assistant](#website-chat-assistant) when it does not know the answer. The AI assistant in the administration does not set them.

## Working with the conversation list

The list has these columns: **Title**, **Kind**, **Source**, **Contact**, **Model**, **Messages**, **Tokens** and **Last activity**. It is sorted by the most recent activity, 50 threads per page.

- **Search.** The full-text box matches the conversation title.
- **Filter by kind.** Choose `All`, `AI chat` or `External`.
- **Filter by contact.** The menu lists only contacts that own at least one thread, ordered by activity, with the number of threads in brackets, for example `Jane Novak (12)`.

The **Contact** column links to the contact detail when the thread was started by a logged-in customer. Anonymous threads show a dash. The **Model** column shows the identifier the integration reported for the AI that answered; it is informational only.

## Conversation detail

The detail page has two sections.

**Metadata** shows the kind, source, model, contact, external user, message count and total tokens. The **External user** field is the reference your integration used to identify an anonymous visitor (for example a session token), up to 64 characters. You can rename the thread in **Conversation title** and confirm with **Save title**. New AI threads are titled automatically after the first question, shortened to 80 characters.

**Messages** shows the full thread. Below each message you see its token count when the integration reported one. When the assistant used tools while answering, a collapsible line such as `2 tool calls` reveals the name, input and result of each call. Use it to understand why an answer looks the way it does.

At the bottom of the detail you can write a message and press **Send** (or `Ctrl+Enter`, `Cmd+Enter` on a Mac):

- In an **AI chat** thread, your text is sent as a new question and the AI assistant's answer is appended right below it.
- In an **External** thread, your text is appended as an operator message. Nothing is sent to the customer automatically; the external system decides whether to display it.

## Creating and deleting conversations

Click **New conversation**, enter a **Title**, pick the **Conversation kind** and confirm with **Create**. The admin opens the new thread so you can write the first message.

To delete a thread, use **Delete** in the row menu of the list or in the page menu of the detail. A deleted thread disappears from the list and from the API, but it is marked as removed rather than erased.

## Recording conversations through the API

Integrations use the public API with an [API key](/api-key-overview). All endpoints live under `https://api.bizkithub.com/api/v1/chat/` and are listed in the [API explorer](/swagger).

| Method and path | Purpose |
|---|---|
| `GET /chat/room` | List threads, newest activity first. Filters: `kind`, `source`, `externalUserRef`, `contactExternalId`, `q` (title search), `limit` (1 to 200, default 50), `offset`. |
| `POST /chat/room` | Create a thread. Returns its 24-character `id`. |
| `GET /chat/room/{id}` | Read a thread with all its messages. |
| `POST /chat/room/{id}/message` | Append one message. |
| `POST /chat/room/{id}/title` | Rename a thread (1 to 200 characters). |
| `POST /chat/room/{id}/problem` | Set (`true`) or clear (`false`) the conversation-level problem flag. |
| `DELETE /chat/room/{id}` | Delete a thread. |
| `POST /chat/ai-turn` | Ask the AI assistant one question; stores the question and the answer in one call. |

### Example: record a widget conversation

Create the thread first. Pass `contactExternalId` when the visitor is a logged-in customer, so the thread appears on the contact; an unknown contact ID is ignored and the thread is created without an owner.

```bash
curl -X POST "https://api.bizkithub.com/api/v1/chat/room?apiKey=YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"kind":"external","title":"Delivery question","source":"web-widget","externalUserRef":"visitor-7f3a91"}'
```

```json
{ "id": "ZUiVZuKwAaXNoT4nGUbnKR75" }
```

Then append each message as it happens. The `role` defaults to `user`.

```bash
curl -X POST "https://api.bizkithub.com/api/v1/chat/room/ZUiVZuKwAaXNoT4nGUbnKR75/message?apiKey=YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"role":"assistant","content":"I could not find the delivery time for this product.","markProblematic":true}'
```

```json
{ "state": "ok", "id": "Qm7XcR2pLk9sVb4NtY8wHe1A", "position": 2 }
```

The optional fields `inputTokens`, `outputTokens`, `model` and `toolCalls` fill the token counts, the model label and the tool-call panel in the admin.

### Example: let BizKitHub answer

`POST /chat/ai-turn` sends a `question` to the AI and returns its `answer`. Omit `roomId` to start a new thread; pass the returned `roomId` in the next call to continue it.

What the AI knows depends on the `source`. When the source has an active [website chat assistant](#website-chat-assistant), the answer follows your instructions and your knowledge base. Without one the question goes to the AI model as it is: no instructions, no knowledge base, no earlier messages and no limits.

```bash
curl -X POST "https://api.bizkithub.com/api/v1/chat/ai-turn?apiKey=YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"question":"What are your opening hours on Saturday?","source":"web-widget"}'
```

```json
{
  "roomId": "ZUiVZuKwAaXNoT4nGUbnKR75",
  "userMessageId": "Hk2LpQ9rTz4XcV7bNm1sWe3D",
  "assistantMessageId": "Pa8YtR3kLm6QwE2zXc9vBn4F",
  "answer": "On Saturdays we are open from 9:00 to 13:00.",
  "outcome": "answered",
  "answered": true,
  "grounded": true,
  "needsHuman": false,
  "knowledgeEntries": [{ "id": "Tz4XcV7bNm1sWe3DHk2LpQ9r", "question": "What are your opening hours?" }],
  "usage": { "inputTokens": 2540, "outputTokens": 82, "totalTokens": 2622, "cached": false, "model": "gemini-2.5-flash" }
}
```

Without an assistant, `outcome`, `answered`, `grounded` and `needsHuman` are `null` and `knowledgeEntries` is empty.

## Website chat assistant

An assistant turns `POST /chat/ai-turn` into a customer chat that speaks for your organisation. You set it up once in the administration, and your website sends only what the customer wrote.

### Set it up

1. Fill the [knowledge base](/knowledge-base-overview) with entries of the kind `Q/A pair`. The assistant reads only this kind. Anyone on your website can learn what these entries contain, so keep internal information in notes.
2. Open **Settings → AI → Website chat** and click **Add assistant**. You need the permission to change settings.
3. Enter the **Chat source**: the same value your website sends as `source`, for example `web-chat`.
4. Write the **Instructions**: tone, scope and rules, for example who should handle a complaint. Facts belong to the knowledge base.
5. Set the sentences for an unknown answer and for a question that is not about your organisation, and the limits.
6. Switch the assistant on and save. Try it on a separate source first, for example `web-chat-test`.

### How it finds the answer

- It searches your `Q/A pair` entries by words and by meaning, in any language, and gives the AI up to 12 best matches. A short follow-up such as "And in Brno?" is searched together with the previous question.
- It uses entries with the status `Active` and `To verify`. Drafts and archived entries are never used, and neither are entries saved from an AI chat in the administration or entries that mention a contact. To use the content of such an entry, create a new one by hand.
- It sees the last 10 messages of the thread.
- It answers in the language of the question. Send the language of your website as `locale`; it is used when the question does not show its language.
- The default model is `gemini-2.5-flash`.

With **Answer only from the knowledge base** switched on, an answer that is not based on an entry, your instructions or the `context` is replaced by your sentence for an unknown answer.

### What to send

| Field | Meaning |
|---|---|
| `question` | Exactly what the customer wrote. |
| `source` | The source of the assistant. A thread keeps the source it started with. |
| `roomId` | The thread to continue. |
| `locale` | Language of your website, for example `cs`. |
| `context` | Facts about the customer for this answer, as an object of up to 4,000 characters, for example `{"signedIn": true, "purchasedProducts": ["Starter plan"]}`. The assistant reads it, but it is not shown as the customer's message. |
| `externalUserRef` | Your identifier of the visitor. The hourly limit per visitor counts by it. |
| `customerRealIp` | IP address of the visitor. The hourly limit per IP address needs it. |

### What you get back

| `outcome` | Meaning | `needsHuman` |
|---|---|---|
| `answered` | The assistant answered. `grounded` is `true` when the answer comes from the entries in `knowledgeEntries`. | `false` |
| `unknown` | The answer is not known. `answer` holds your sentence, and the thread is marked as problematic. | `true` |
| `off_topic` | The question is not about your organisation. `answer` holds your sentence. | `false` |
| `handoff` | A person should take over: a complaint, a refund, or the customer asks for a person. | `true` |

When `needsHuman` is `true`, offer an e-mail address, a phone number or a form. `POST /support/contact-form` creates an [issue](/issue-overview) and returns its key and a public page where the customer can follow it.

Your sentences are translated into the language of the customer. A marker in square brackets, for example `[UNKNOWN]`, is returned unchanged, so your website can react to it.

### Limits

A question over a limit is refused before it is stored and before the AI is called, so it costs nothing.

| Error | HTTP | Limit |
|---|---|---|
| `PUBLIC_CHAT_QUESTION_TOO_LONG` | 400 | Length of the question. |
| `PUBLIC_CHAT_CONTEXT_TOO_LONG` | 400 | Size of `context`. |
| `PUBLIC_CHAT_ROOM_LIMIT_REACHED` | 429 | Questions in one thread. Start a new one without `roomId`. |
| `PUBLIC_CHAT_TOO_MANY_QUESTIONS` | 429 | Questions per hour of one visitor or from one IP address. |
| `PUBLIC_CHAT_MONTHLY_BUDGET_REACHED` | 429 | Spend in the calendar month (UTC). It covers the answers, not their translation into other languages. |

### Find what is missing

Open a thread and expand the tool call below an answer: it lists the entries the assistant was offered and the ones it used. Threads with an unknown answer are marked as problematic, so the list shows which entries to add to the knowledge base.

### Errors

When a thread ID does not exist in your organisation, the endpoints that take `{id}` return HTTP 200 with an error envelope instead of data:

```json
{ "state": "error", "message": "Room \"ZUiVZuKwAaXNoT4nGUbnKR75\" not found.", "code": 200 }
```

Check `state` before reading the response. A deleted thread also returns this error.

## Related

- [Team chat](/team-chat-overview): real-time chat between members of your organisation.
- [Knowledge base](/knowledge-base-overview): the entries the AI assistant in the administration and your website chat assistant answer from.
- [Contacts](/contact-overview): the customer records that own conversations.
- [API keys](/api-key-overview): how to create the key the integration uses.
