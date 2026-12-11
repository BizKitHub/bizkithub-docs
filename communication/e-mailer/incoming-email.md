---
code: "incoming-email"
category: "communication/e-mailer"
tags: ["type-concept", "incoming-email", "tickets", "members"]
published_at: "2026-12-09T00:00:00.000Z"
---


Incoming e-mail
===============

BizKitHub receives e-mail on behalf of your organisation. You do not
connect a mail server, an inbound-mail provider or an API key. You
redirect an existing mailbox (for example `info@yourcompany.com`) to an
address that BizKitHub gives you, and every message that arrives there
is stored, assessed and turned into a ticket automatically.

Every organisation has one shared address, and every member of the
organisation has a personal one. The address a message arrives at
decides who handles it: mail to the organisation address goes to the
whole team and the assistant picks an assignee, mail to a member's
address is assigned to that member. This article explains both address
types, the rules behind them and what happens to a message from the
moment it arrives until a ticket exists.

## The two address types

All addresses live on the receiving domain `in.bizkithub.com`. The
domain only receives mail. BizKitHub never sends from it, so it never
appears as a sender in your customers' inboxes.

| Address | Format | Who gets the ticket |
|---|---|---|
| Organisation address | `{organisation-slug}@in.bizkithub.com` | The organisation. The assistant picks the assignee from the members' settings. |
| Member address | `{nickname}.{organisation-slug}@in.bizkithub.com` | The member. They become the assignee and the assistant does not reassign the ticket. |

The **organisation slug** is the short identifier of your organisation
(for example `bandzone`). The **nickname** identifies a member within
the organisation (for example `jan.kler`). A member address therefore
looks like `jan.kler.bandzone@in.bizkithub.com`.

Use the organisation address for shared mailboxes such as `info@`,
`support@` or `billing@`. Use member addresses for personal work
mailboxes, so a customer who writes to a specific person keeps talking
to that person.

### Where to find the addresses

- **Settings → E-mails → Incoming** shows the organisation address and
  a table of every active member's address, with the time of the last
  received message and the number of messages in the last 30 days.
- **Member detail** (Settings → Team, open a member) shows the member's
  own address with a copy button, the organisation address, and the
  latest messages received on the member address.
- **Contact detail** shows the member address in the identity section
  when the contact is an active member of the organisation.

## How an address is read

BizKitHub reads the part before `@` by these rules:

- **Case does not matter.** `Jan.Kler.Bandzone@…` and
  `jan.kler.bandzone@…` are the same address.
- **Plus tags are ignored.** `bandzone+web@in.bizkithub.com` is
  delivered as if it were `bandzone@in.bizkithub.com`. You can use plus
  tags to tell your own redirects apart without creating new addresses.
- **The last dot separates the nickname from the organisation slug.**
  Organisation slugs never contain a dot, so `jan.kler.bandzone` is read
  as nickname `jan.kler` and organisation `bandzone`. Without a dot, the
  whole local part is the organisation slug.
- **The address is matched against the delivery recipient**, not
  against the visible `To` header. A redirected message usually keeps
  the original `To: info@yourcompany.com`, and blind copies (`Bcc`) have
  no visible recipient at all. Both are still delivered correctly,
  because the delivery recipient is the BizKitHub address.

### Reserved names

Some names are reserved for BizKitHub itself and are never routed to a
customer organisation, whether they appear as the nickname or as the
organisation slug: `test`, `postmaster`, `hostmaster`, `webmaster`,
`abuse`, `security`, `noreply`, `no-reply`, `mailer-daemon`, `bounce`,
`admin`, `root`, `info`, `support`, `bizkithub` and `bkh`. No member can
choose one of them as a nickname.

### Addresses that do not match

| Situation | Result |
|---|---|
| The organisation slug does not exist, or the organisation is suspended | The message is not delivered to any organisation. |
| The organisation exists, the nickname does not (typo, renamed nickname, blocked member) | The message is delivered to the organisation without an assignee, exactly like mail to the organisation address. |
| One message is addressed to several addresses of the same organisation | The organisation receives it once. A member address wins over the organisation address. |
| One message is addressed to several organisations | Each organisation receives its own copy. |

## Member nicknames

Every active member has a nickname. BizKitHub assigns it automatically
when the member joins, and also the first time an address is displayed
for a member who does not have one yet.

The default nickname is built from the member's first and last name,
lower-case and without diacritics: *Jan Klér* becomes `jan.kler`. A
member without a name gets the part of their e-mail address before `@`.
When the nickname is already taken in the organisation, a number is
appended: `jan.kler-2`, `jan.kler-3`.

A nickname must follow these rules:

- 2 to 32 characters;
- lower-case letters `a`–`z`, digits, dot `.` and hyphen `-`;
- unique within the organisation (two organisations can both have a
  `jan.kler`);
- not one of the [reserved names](#reserved-names).

The member can change their own nickname in the member detail. A member
with the permission to manage the team can change the nickname of any
member. After a change, **the old address stops identifying the
member**: messages sent to it still reach the organisation, but without
an assignee. Update your mailbox redirect at the same time.

A blocked member has no active address. Mail to their former address
reaches the organisation without an assignee.

## What happens to a message

Every message goes through the same steps, whichever address it was
sent to.

1. **Pick-up.** BizKitHub checks for new mail every minute, so a
   message is usually stored within about a minute of arriving. Messages
   are processed oldest first.
2. **Routing.** The delivery recipients are matched to organisations
   and members by the rules in [How an address is read](#how-an-address-is-read).
3. **Duplicate check.** A message with the same message identifier is
   stored once per organisation. This matters when a member both
   redirects their mailbox and is copied on mail to a shared mailbox,
   or when two redirects deliver the same message twice. If the second
   copy was addressed to a member and the first was not, the stored
   message is assigned to that member, as long as it has not been
   assessed yet.
4. **Storage.** The message, its headers, attachments and original
   recipients are saved to the organisation. It appears in
   **E-mails → Received**, and messages to a member address also appear
   in that member's detail.
5. **Assessment.** The assistant reads the message and decides whether
   it is spam, a request that needs an answer, or a reply to an existing
   ticket. Replies to ticket notifications are matched to their ticket
   and added to it as a comment instead of opening a new one.
6. **Ticket.** For a request, a ticket is created with the sender as the
   reporter, the attachments, a cleaned-up subject and a priority.
   - Mail to a **member address** is assigned to that member. The
     assistant keeps the assignee and only fills in the remaining
     fields.
   - Mail to the **organisation address** has no assignee yet. The
     assistant picks one based on the members' settings, the same way
     as for tickets from a contact form.

A message the assistant marks as spam or as not requiring an answer
stays in **E-mails → Received**. You can turn it into a ticket by hand
from the message detail at any time.

### Forwarding confirmation codes

Gmail and Outlook send a confirmation message to a new forwarding
target before they start forwarding. That message arrives like any
other. For a member address, the member finds it (with the code in the
preview) in the **latest received messages** of their member detail.
For the organisation address, open **E-mails → Received**. Step-by-step
instructions for each provider are in
[Forwarding a mailbox to BizKitHub](/incoming-email-forwarding).

The latest received messages of a member are visible to the member
themselves and to members with the permission to manage the team.

## Where customer answers go

Every e-mail a customer receives about a ticket (the confirmation that
the request was received, every reply from the ticket and the list of
their tickets) carries one reply address: your organisation address
`{org-slug}@in.bizkithub.com`. When the customer clicks **Reply**, the
answer comes to BizKitHub and is added to the ticket, whether or not you
have redirected your own mailbox. The assignee and the watchers of the
ticket are notified about the new answer as usual.

The sender name and sender address do not change: customers still see
your organisation (or the member, see below) as the sender, and the
delivery checks of your domain keep passing.

Automatic answers, such as an out-of-office reply, are stored on the
ticket for context but do not reopen it and do not send any
notification.

Team members who receive a copy of a reply get the same reply address.
When they answer the notification, their answer is added to the ticket
and the rest of the team is notified, but it is never sent to the
customer. To answer the customer, reply from the ticket.

## Replying on behalf of the member

Replies to customers are sent from your organisation's sender address
with your organisation's name. When you turn on **Reply to customers on
behalf of the member** in **Settings → E-mails → Incoming**, a reply
from a ticket goes out in the name of a specific person instead:

| Header | Default | On behalf of the member |
|---|---|---|
| Sender name | `Your company` | `Jan Klér \| Your company` |
| Sender address | Organisation sender address | Organisation sender address (unchanged) |
| Reply address | `{org-slug}@in.bizkithub.com` | `{org-slug}@in.bizkithub.com` (unchanged) |

The customer sees who is handling the request, and their answer is
added to the ticket like any other.

The reply is sent on behalf of the **author of the reply** when they are
an active member. Replies written by the assistant or by an automation
are sent on behalf of the **ticket assignee**. When there is no active
member to send on behalf of, the default organisation identity is used.

Team members who receive a copy of the reply keep the organisation
identity. Only an organisation administrator can change this setting.

## Own inbound-mail account (legacy)

Before the shared addresses existed, an organisation could connect its
own account with an inbound-mail provider by entering an API key. This
still works and is available under **Advanced** in
**Settings → E-mails → Incoming**, but it is not recommended for new
setups. While a key is set, the page shows a notice. To move over,
redirect your mailboxes to the addresses described above, wait until
mail arrives through them, then remove the key.

## Related articles

- [Forwarding a mailbox to BizKitHub](/incoming-email-forwarding): steps
  for hosting, Gmail, Microsoft 365 and Seznam.
- [Tickets](/issue-overview): what happens to a ticket after it is
  created.
- [Ticket classification model](/ticket-classification-model):
  priorities, statuses and issue types the assistant assigns.
- [Team](/team): members, permissions and blocking.
