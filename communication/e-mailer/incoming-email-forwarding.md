---
code: "incoming-email-forwarding"
category: "communication/e-mailer"
tags: ["type-guide", "incoming-email", "tickets"]
published_at: "2026-12-09T00:00:00.000Z"
---


Forwarding a mailbox to BizKitHub
=================================

To receive e-mail in BizKitHub, you redirect an existing mailbox to your
organisation address or to a member address on `in.bizkithub.com`. This
guide shows how to set up the redirect for the most common mail
services and how to check that it works.

Choose a **redirect at your mail hosting** whenever you can. It keeps the
original message unchanged and needs no confirmation. Forwarding set up
inside a mail client (Gmail, Outlook) works too, but each provider adds
its own confirmation step and restrictions. How addresses are routed and
processed is explained in [Incoming e-mail](/incoming-email).

## What you need before you start

- The target address. Open **Settings → E-mails → Incoming** for the
  organisation address and the member addresses, or the member detail
  for your own address. Every address has a copy button.
- Access to the settings of the mailbox you want to redirect. For a
  company Microsoft 365 or Google Workspace domain, you may need your
  administrator.
- A decision on whether you want to **keep a copy** in the original
  mailbox. All the options below allow it. BizKitHub works the same way
  with or without the copy.

## Steps

### Mail hosting or your own domain (recommended)

1. Sign in to the control panel of your mail hosting.
2. Open the settings of the mailbox or alias (for example `info@`).
3. Add a redirect, forward or copy to the BizKitHub address.
4. Save. The redirect is active immediately; no confirmation is needed.

A redirect at the hosting keeps the original sender, recipients and
headers, so the assistant sees the message exactly as the customer sent
it.

### Gmail and Google Workspace

1. In Gmail, open **Settings → See all settings → Forwarding and
   POP/IMAP**.
2. Click **Add a forwarding address** and enter the BizKitHub address.
3. Google sends a confirmation code to that address. Within about a
   minute, the message appears:
   - for a member address, in the **latest received messages** of the
     member detail;
   - for the organisation address, in **E-mails → Received**.
4. Copy the code from the message preview, enter it in Gmail and click
   **Verify**.
5. Select **Forward a copy of incoming mail to** the BizKitHub address
   and save the changes.

In Google Workspace, the administrator can disable automatic forwarding
for the whole domain. If the forwarding option is missing, ask them to
allow it.

### Microsoft 365 and Outlook

1. In Outlook on the web, open **Settings → Mail → Forwarding**.
2. Turn on **Enable forwarding** and enter the BizKitHub address.
3. Optionally select **Keep a copy of forwarded messages** and save.

In a company Microsoft 365 tenant, forwarding to external addresses is
**blocked by default**. The administrator must allow automatic external
forwarding in **Microsoft Defender → Email & collaboration → Policies →
Anti-spam policies → outbound policy**, either for the whole tenant or
for the mailboxes you redirect. Without this change, Microsoft does not
deliver the forwarded copy and sends a non-delivery report to the owner
of the redirected mailbox.

### Seznam.cz

1. Open **Settings → Rules and filters** and create a **New rule**.
2. As the condition, choose all incoming messages (or a narrower filter).
3. As the action, choose **Forward to address** and enter the BizKitHub
   address.
4. Save the rule.

## Verifying it worked

1. Send a test message from another mailbox (not from the redirected
   one) to the original address, for example `info@yourcompany.com`.
2. Wait about a minute.
3. Check **Settings → E-mails → Incoming**: the time of the last
   received message updates for the organisation, or for the member in
   the member table.
4. Open **E-mails → Received** to see the message itself. If the
   assistant assessed it as a request, a ticket is waiting in
   **Tickets**, assigned to the member when you used a member address.

## What can go wrong

| Symptom | Cause | Fix |
|---|---|---|
| Nothing arrives, the mailbox owner gets a non-delivery report from Microsoft | External forwarding is blocked in Microsoft 365. | Ask the administrator to allow automatic external forwarding in the outbound anti-spam policy. |
| Gmail shows the forwarding address as unverified | The confirmation code was not entered. | Find the confirmation message in the member detail or in **E-mails → Received** and enter the code. |
| Messages arrive in the organisation, but without an assignee | The member address contains a typo, the nickname was changed, or the member is blocked. | Copy the current address from the member detail again and update the redirect. |
| Nothing arrives at all | The organisation part of the address is misspelled. | Copy the address from **Settings → E-mails → Incoming** instead of typing it. |
| A message is in **E-mails → Received**, but there is no ticket | The assistant assessed it as spam or as not needing an answer. | Open the message and turn it into a ticket by hand. |

## Related

- [Incoming e-mail](/incoming-email): address types, routing rules and
  how messages become tickets.
- [Tickets](/issue-overview): working with the tickets created from
  e-mail.
