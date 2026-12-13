---
id: "XxnF99hw5Ll9GdRK"
code: "docs-migration-api-key"
category: "developers/api-key"
tags: ["type-reference"]
published_at: "2026-07-26T18:33:08.685Z"
---


API Key
=======

## What an API key is

Every request to the BizKitHub REST API is authenticated with an API key. The key identifies the calling organisation, its allowed scopes, and its rate limit tier. Without a valid key the request is rejected before any handler runs.

## Key format

Keys are 32 characters long. The first four characters are a **prefix** that indicates the key type, followed by 28 random alphanumeric characters.

| Prefix | Type | Purpose | Rate limit |
|--------|------|---------|------------|
| `PROD` | Production | Live applications and integrations | High |
| `DEV_` | Development | Local development, tests, sandboxing | Low |
| `ROOT` | System | Reserved for platform-level maintenance | Unlimited |

The full pattern is `/^(PROD|DEV_|ROOT)[a-zA-Z0-9]{28}$/`. Keys are generated with a cryptographically secure random source and are globally unique.

## Passing the key

Include the key as the `apiKey` parameter in the query string of every request, including `POST` requests with a JSON body. The API does not read the key from the body or from an `Authorization` header.

```
GET https://api.bizkithub.com/api/v1/order/list?apiKey=YOUR_API_KEY
```

## Verification pipeline

Each request is validated in the following order:

1. Presence — the key must be provided in the query string.
2. Format — must match the prefix + 28-character pattern.
3. Registry — the key must exist and be active in the organisation database.
4. Expiration: a key past its expiration date is rejected. A key with unlimited validity skips this check. Revoked keys are always rejected.
5. Rate limit — the caller must be within its per-minute quota.
6. Permission — the resolved organisation must be allowed to call the endpoint.

Only after all six checks pass does the endpoint handler execute.

## Validity

When you create a key, you choose how long it stays valid: either until a date you pick, or with no expiration. A key with no expiration works until you deactivate or delete it. You can change the validity of an existing key at any time in its detail, in both directions. Every change is recorded in the security audit, and the organisation administrators get an e-mail about it.

Keys with an expiration date trigger a reminder e-mail 30 days and again 3 days before they expire. The key list and the key detail also show when each key was last used (accurate to about 5 minutes), so you can spot keys nobody uses any more and delete them.

## Handling keys safely

- Store keys in environment variables. Never commit them to a repository.
- Use `DEV_` keys for local development so a leak cannot touch production data.
- Rotate production keys periodically and immediately if a leak is suspected.
- Always call the API over HTTPS. Plain HTTP is refused.
- Do not log the full key value in application logs or error reports.

Keys are created and rotated from the BizKitHub admin dashboard under **Systém → API klíče**.
