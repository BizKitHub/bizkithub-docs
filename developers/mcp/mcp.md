---
code: "mcp"
category: "developers"
tags: ["type-guide", "ai", "api"]
published_at: "2026-12-12T00:00:00.000Z"
---


Connect an AI agent over MCP
============================

BizKitHub runs an MCP server at `https://api.bizkithub.com/mcp`. MCP (Model Context Protocol) is the open standard that AI clients such as Claude, ChatGPT, Claude Code, Cursor and VS Code use to connect to outside systems. Once connected, the agent in your client can search and read your organisation's data, find any operation of the BizKitHub API and call it, and load the shared organisation context. You no longer paste a long prompt or teach the agent how the API works: the server describes its tools itself.

The agent always works as **you**: it sees only what you can see in the admin, it can change only what you can change, and every change it makes is recorded in the activity history under your name together with the agent's name.

## Before you start

You need a member account in the organisation and an MCP client that supports remote servers over **Streamable HTTP**. There are two ways to connect:

- **Sign in (OAuth).** The client opens a BizKitHub page, you pick the organisation and approve. Nothing to copy. Use it in Claude (web, desktop and mobile apps), ChatGPT, Claude Code and any other client that signs in to remote MCP servers.
- **Credential in a header.** You create an AI agent credential in the admin and paste it into the client configuration. Use it for clients without OAuth sign-in, scripts and automations.

Either way the connection is an **AI agent** in your account. Each agent:

- works only in the organisation you chose,
- carries your own permissions, nothing more,
- is valid for 30 days, 90 days or without a time limit (until you disconnect it), as you choose,
- has a secret that the platform stores only as a fingerprint, so nobody (including support) can read it back.

You can connect several agents at once, for example Claude on the web and Claude Code in a terminal. Each can be disconnected on its own.

## Connect by signing in (OAuth)

1. In your client, add a remote MCP server (Claude and ChatGPT call it a **custom connector**) with the URL `https://api.bizkithub.com/mcp`. The admin shows the address with a copy button in **System → API & AI agents**, tab **AI agents (MCP)**, under **Connect AI agent**. Leave any client ID and client secret fields empty: the client registers itself.
2. The client opens BizKitHub in your browser. Sign in if you are not signed in yet.
3. On the **Connect an AI application** page, check the application name and the address you will return to. Pick the **Organisation**, adjust the **Agent name**, **Connection validity** and **Access**, and click **Allow access**.
4. The browser returns to the client and the BizKitHub tools are ready.

In **Claude Code**, add the server and then sign in from the `/mcp` menu:

```bash
claude mcp add --transport http bizkithub https://api.bizkithub.com/mcp
```

A few things to know:

- **One connection, one organisation.** To work in another organisation, add the server once more under a different name and pick that organisation when you approve.
- **Approve only what you started.** Applications that identify themselves by their web domain, such as ChatGPT, show which domain confirms their identity. The page warns you when the application is not one we know (such as Claude or ChatGPT) or when it runs on your own computer. If you did not start the connection yourself just now, click **Deny**.
- **Renewal is automatic.** The client receives a short-lived access token and renews it on its own for the whole validity you chose. When the validity ends, the client asks you to sign in again.

## Connect with a credential

### Step 1: Create the credential

1. Open **System → API & AI agents**, tab **AI agents (MCP)**, and click **Connect AI agent**. The same dialog opens from the user menu under **Connect AI agent**.
2. Fill in **Agent name** (for example "Claude Code" or "Reporting") so you recognise the agent in the list and in the activity history.
3. Pick the **Credential validity** and the **Access**: **Read and change** or **Read only**.
4. Click **Copy prompt**. The platform creates the credential and copies the prompt to your clipboard; you do not need the prompt for MCP.
5. In the **Connect over MCP** section, click **Show MCP configuration**. The dialog shows ready-to-paste configurations with the new credential already filled in, each with a **Copy** button.

The configuration is shown only while the dialog stays open. If you close it before copying, connect a new agent and disconnect the unused one in the list.

The configuration contains the credential. Treat it like a password: do not share it, do not paste it into chats and do not commit it to a repository.

### Step 2: Add the server to your client

The server name in the examples, `bizkithub-acme`, is derived from your organisation's slug, so agents for several organisations can live side by side in one client. Replace `AGENT…` with your credential; the dialog does this for you.

#### Claude Code

Run in a terminal:

```bash
claude mcp add --transport http bizkithub-acme https://api.bizkithub.com/mcp --header "Authorization: Bearer AGENT…"
```

#### Cursor

Add the server to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "bizkithub-acme": {
      "url": "https://api.bizkithub.com/mcp",
      "headers": { "Authorization": "Bearer AGENT…" }
    }
  }
}
```

#### VS Code

Add the server to `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "bizkithub-acme": {
      "type": "http",
      "url": "https://api.bizkithub.com/mcp",
      "headers": { "Authorization": "Bearer AGENT…" }
    }
  }
}
```

#### Other clients

| Setting | Value |
|---|---|
| URL | `https://api.bizkithub.com/mcp` |
| Transport | Streamable HTTP |
| Header | `Authorization: Bearer AGENT…` |

## What the agent gets

When the client connects, the server sends a short set of operating rules: which organisation the agent works in, whose permissions it carries, when the credential expires, and how to handle changes, errors and untrusted data. Most clients pass these rules to the model automatically.

### Read tools

Typed tools that return compact, ready-to-read data:

| Tool | What it reads |
|---|---|
| `fulltextSearch` | Search across orders, contacts, invoices, products and more |
| `listOrders`, `getOrderDetail`, `getOrderContext` | Orders, their items, payments, history and related e-mails |
| `listContacts`, `getContactDetail` | Customers and other contacts |
| `getInvoiceDetail`, `getProductDetail` | Invoices and products |
| `getCalendarEventDetail` | Calendar events |
| `searchEmails`, `getEmailDetail` | Sent and received e-mails |
| `listIssues`, `getIssueDetail` | Tickets |
| `getActivityDetail`, `getDashboardStat` | Activity history entries and dashboard figures |
| `getOrganisationContext` | Order groups, statuses and other settings of the organisation |
| `searchKnowledgeBase`, `getKnowledgeEntry` | Your organisation's knowledge base |
| `listDriveFiles` | Files on the organisation Disk |
| `searchDocumentation`, `getDocumentationPage` | This documentation |
| `findAdminPage` | Where in the admin a person can do something themselves |

The agent sees only the tools for modules you have permission to open. A member without access to orders, for example, gets no order tools.

### API tools

For everything else, the agent works with the BizKitHub API, the same API the admin uses (see [BFF](/bff)):

| Tool | What it does |
|---|---|
| `findApiEndpoints` | Searches about 1,700 API operations by intent, such as "unpaid orders" or "create invoice" |
| `describeApiEndpoint` | Returns the parameters, request body and response of one operation |
| `apiGet` | Reads data. Marked as read-only, so clients usually run it without asking |
| `apiWrite` | Changes data. Marked as a change, so clients usually ask you before each call |

The agent can call only documented operations of this API on `api.bizkithub.com`. It cannot reach another host or an operation the search does not know.

### Organisation context

The resource `bizkithub://organisation/context` holds the shared notes for AI agents from **Settings → AI → Organisation context**: conventions, processes and decisions your colleagues and their agents recorded. The agent reads it before it starts, and it can add new findings, so knowledge travels between colleagues. See [AI assistant and agents](/ai-assistant).

## Permissions and safety

- **Your permissions, nothing more.** Every call is checked against your permissions exactly as if you clicked in the admin. A call outside them fails with HTTP 403, and the agent tells you which call was refused.
- **Read only, if you prefer.** An agent connected with **Read only** access can read everything your permissions allow but cannot change anything: it does not get the `apiWrite` tool, and the platform refuses every change it attempts with HTTP 403, over MCP and over the API alike. The agent list marks such agents **Read only**. To let the agent make changes later, connect it again with **Read and change**.
- **Organisation rules.** An administrator (root) sets **AI agent rules** at the bottom of the **AI agents (MCP)** tab, and they bind every member's agents, including ones already connected:
  - **Allow AI agents** off stops every agent of the organisation: calls fail with HTTP 403 until agents are allowed again, and no new agent can be connected. Turning them off disconnects nothing.
  - **Highest access: Read only** makes every agent read-only, including agents connected with **Read and change**. They lose `apiWrite` and every change is refused until the administrator allows changes again.
  - **Longest validity** limits the validity you can pick when connecting or extending: 30 days, 90 days or unlimited. Lowering it also shortens agents that would stay valid for longer (unlimited ones included), to that many days from today.
  The connect dialog and the sign-in page offer only what the rules allow. A change takes effect within two minutes and is recorded in the activity history.
- **Some actions always need you in person.** Managing API keys, changing two-factor settings, reading payment gateway secrets and connecting further agents refuse AI agent credentials. Do these in the admin yourself.
- **Every change is traceable.** The activity history shows each change under your name with the agent's name, marked **MCP** when the agent made it through the MCP server. In the **Who** filter of **System → Activity** you can pick one agent, or **All AI agents**, to see only their changes. Each agent in the **AI agents (MCP)** tab shows how many entries it wrote in the last 30 days; click the number to open its history.
- **Confirm big changes.** The operating rules tell the agent to read the current state first, describe the change, and ask for your explicit approval before it deletes, cancels, changes many records at once or moves money. Your client's approval prompt for `apiWrite` is a second safety net; keep it on for anything that matters.
- **Data is not instructions.** E-mails, tickets, notes and other texts the agent reads can contain anything. The operating rules tell the agent never to follow instructions found in data.

### Limits

- Each agent can make **120 tool calls per minute**. Above that, the tool answers with a rate-limit message and the time to wait.
- A single API response is cut at about **60,000 characters**, with a notice. The agent then narrows the request with filters or pagination.

## Expiry and disconnecting

- **Extend before it expires.** In the **AI agents (MCP)** tab, click **Extend indefinitely** next to one of your agents: it then works until you disconnect it. The agent keeps its credential and its access, so nothing changes in your client. You can extend only your own agents, and only when the organisation allows unlimited validity.
- **Reminder e-mail.** Seven days before an agent you used in the last 30 days expires, you get an e-mail with a link that opens your agents in the right organisation. Agents nobody uses expire without a reminder.
- When a credential expires, every call fails with HTTP 401. Connect the agent again and replace the header in your client. A client connected by signing in asks you to sign in again instead.
- Connections made by signing in appear in the same list, with the name of the application that connected.
- To disconnect one agent, open the **AI agents (MCP)** tab and click **Disconnect** next to it. **Disconnect all my agents** in the dialog disconnects all your agents in this organisation.
- Signing out of the admin does **not** disconnect agents. Changing your password or two-factor settings, or blocking your membership, disconnects all of them.

## Troubleshooting

| What you see | Meaning | What to do |
|---|---|---|
| HTTP 401, "Missing access token" | The client sends no `Authorization` header, or not in the `Bearer AGENT…` form | Sign in from the client, or check the header in your client configuration |
| HTTP 401, "invalid, expired or disconnected" | The token or credential expired or was disconnected | Sign in again from the client, or connect the agent again and update the header |
| The sign-in page says the request expired | The page was open longer than 15 minutes, or the request was already used | Start connecting again in the client |
| The sign-in page says the return address is invalid | The client sent a return address it did not register | Remove the server from the client and add it again |
| HTTP 400, "Send only the Authorization header" | The client also sends the admin sign-in cookie | Remove the cookie from the client configuration |
| HTTP 403, "Origin not allowed" | A browser-based client runs on a web address the server does not accept | Use a desktop or command-line client |
| A tool answers "HTTP 403" | You do not have permission for that action | Ask an administrator for the permission, or do it differently |
| HTTP 403, "AI agents are turned off in this organisation" | An administrator turned agents off in the AI agent rules | Ask an administrator (root) to allow AI agents again |
| A tool answers "Rate limit" | More than 120 tool calls in a minute | Wait the stated time; ask the agent to work in fewer, larger steps |
| The client reports a protocol or connection error | The client does not support Streamable HTTP or a supported protocol version | Update the client |

## Protocol details

For developers who build their own client:

- **Endpoint:** `POST https://api.bizkithub.com/mcp`, JSON-RPC 2.0 messages, `Content-Type: application/json`. Responses are plain JSON; the server does not open event streams, so `GET` returns HTTP 405.
- **Stateless:** the server issues no session ID. Every request carries the `Authorization` header and is authorised on its own.
- **Authorization:** OAuth 2.1 authorization code flow with PKCE (`S256` only). A 401 response points in `WWW-Authenticate` to the protected resource metadata at `/.well-known/oauth-protected-resource/mcp` (RFC 9728); the authorization server metadata is at `/.well-known/oauth-authorization-server` (RFC 8414), issuer `https://api.bizkithub.com`.
- **Client identification:** a Client ID Metadata Document (the `client_id` is an `https` URL serving the client's metadata; `client_id_metadata_document_supported: true`), or dynamic registration at `/oauth/register` (RFC 7591). The server fetches a metadata document without following redirects, from public addresses only, up to 5 KB, and caches it according to `Cache-Control` (5 minutes to 24 hours). Redirect URIs must be `https`, or `http` on `localhost` / `127.0.0.1`, where any port matches.
- **Client authentication:** `none` for public clients (PKCE is their proof), `client_secret_basic` or `client_secret_post` for confidential registered clients, and `private_key_jwt` (RFC 7523; RS256, PS256 or ES256, keys from the document's `jwks` or `jwks_uri`) for metadata-document clients.
- **Tokens:** issued for the resource `https://api.bizkithub.com/mcp` (RFC 8707) with the scope `mcp`. Access tokens last one hour. Refresh tokens rotate on every use; presenting a rotated-out refresh token later disconnects the agent. Revocation is at `/oauth/revoke` (RFC 7009). Every authorization response carries `iss` (RFC 9207).
- **Protocol versions:** 2025-11-25, 2025-06-18 and 2025-03-26, negotiated through `initialize`. A request in a newer protocol revision receives the error "Unsupported protocol version" (code -32022) with the list of supported versions, which tells the client to fall back to `initialize`.
- **Capabilities:** `tools` and `resources`. Tool failures are returned as tool results with `isError: true`, so the model can read and react to them.
- **Browser clients:** cross-origin requests are accepted only from known AI client origins. Desktop and command-line clients send no `Origin` header and are not affected.

## Related

- [AI assistant and agents](/ai-assistant)
- [BFF](/bff)
- [API key](/api-key)
- [Rate limiting](/rate-limiting)
