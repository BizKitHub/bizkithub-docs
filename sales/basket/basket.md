---
id: "oGcZlCTB5LEn2959"
category: "sales/basket"
tags: ["type-overview"]
published_at: "2026-04-24T06:57:25.427Z"
---


Basket
======

The **Carts** page (`/cart`) shows the shopping carts of your e-shop: goods a customer has picked but not yet ordered. A cart sits between the catalogue and the order. It records the purchase intent before a binding order exists, and when the order is placed, its content moves into the order and the cart is emptied.

The most useful thing a cart gives you is a second chance at a lost sale. When the customer's e-mail is known, BizKitHub can send **abandoned cart reminders**: e-mails with the items left in the cart and a link that restores it, by default 2 hours and 24 hours after the customer stopped shopping.

## What you see on the Carts page

The header shows cart statistics: all carts, carts with items, carts with a known customer, carts active in the last 24 hours and 7 days, abandoned carts (with items, untouched for 14 days or more) and the potential revenue, the value of goods in all carts.

Below it is the **Abandoned cart reminders** panel with the reminder settings and their results for the last 30 days. The list of carts follows. You can filter it by content (with items, empty), by customer (with customer, anonymous) and by the date of the last change, and search by the cart identifier or the customer's name and e-mail.

The cart detail shows the items with prices, applied vouchers, the customer (when known), the chosen delivery and payment, the customer's note, the location of the visitor and every reminder sent for the cart. A reminder that led to an order shows the order number.

## Anonymous carts and carts with a customer

A cart is **anonymous** until the platform knows who the customer is. That happens in two ways:

- the customer is signed in to the shop and the shop sends their identity when adding a product to the cart;
- the customer types their e-mail in the checkout and the shop sends it with the **Set cart customer** endpoint (see below).

The cart is then linked to the customer's contact in your CRM. If no contact with that e-mail exists yet, it is created. An existing contact is linked as it is; the cart never changes the customer's name or phone.

Only carts with a customer can get reminders. If every cart on your Carts page is anonymous, your shop does not send the customer yet.

## Abandoned cart reminders

### How reminders work

A cart gets a reminder when all of this is true:

1. The reminders are turned on for your organisation.
2. The cart has items and its customer is known.
3. The customer has not changed the cart for the set time (by default 2 hours for the first reminder and 24 hours for the second).
4. The customer has not placed any order since their last change in the cart.
5. The customer has not unsubscribed from your bulk e-mails.
6. The cart value reaches the minimum you set, if any.

Every change in the cart (adding a product, changing a quantity, choosing delivery or payment, entering the e-mail) restarts the clock. When the customer places the order, the cart is emptied and no further reminder is sent.

Some rules protect your customers from too many e-mails:

- A cart gets at most 3 reminders, one per configured time.
- One customer gets at most one cart reminder in 20 hours, even with several carts.
- A reminder that could not be sent within 24 hours of its time is skipped. Turning the reminders on therefore never mails carts that were abandoned long ago; only carts abandoned from now on get them.

Every reminder carries an unsubscribe link. A customer who unsubscribes stops getting reminders and all other bulk e-mails from you.

### Turning reminders on

Open **Carts** and find the **Abandoned cart reminders** panel.

1. Fill in **Cart restore link**: the address in your shop that restores a cart. Write `{cartId}` where the cart identifier belongs, for example `https://www.example.com/cart?restore={cartId}`. The button in the e-mail leads there. Your shop must read the identifier from the address, store it as the visitor's cart (usually the same cookie the shop already uses) and show the cart.
2. Set **When to send**: up to 3 times after the last cart change, separated by commas. Units are `m` (minutes), `h` (hours) and `d` (days), at least 30 minutes, each longer than the one before. The default is `2h,24h`.
3. Optionally set **Minimum cart value**, in the cart currency including VAT. `0` means any cart with items.
4. Turn on **Send reminders**.

The reminders cannot be turned on without the restore link, so no e-mail ever goes out with a broken button. Changing the settings needs the permission to manage settings or e-mail templates, and every change is recorded in the activity log.

### The e-mail

Reminders use the e-mail template **Abandoned cart reminder**. BizKitHub ships it in Czech, Slovak, English, German, Polish and Italian. The customer gets the language of your shop, as sent in the checkout, otherwise the language of their contact. You can change the text under **E-mails → Templates**; the panel on the Carts page links straight to it.

The template can use these variables:

| Variable | Content |
|---|---|
| `{{ cartItemsHtml }}` | Table of the cart items with image, name, variant, quantity and price (at most 6 lines, then "and N more items"). |
| `{{ cartTotal }}` | Cart total including VAT, in the cart currency. |
| `{{ cartItemCount }}` | Number of cart lines. |
| `{{ cartRecoveryLink }}` | Your restore link with the cart identifier filled in. |
| `{{ cartReminderStep }}` | Which reminder this is: 1, 2 or 3. For different text in the second reminder use `{{ if cartReminderStep == 2 }}…{{ /if }}`. |
| `{{ firstName }}` | The customer's first name, if known. Often empty, so do not build the greeting around it. |
| `{{ unsubscribeLink }}` | One-click unsubscribe link. |
| `{{ organisationName }}` | Your organisation name. |

If you remove the unsubscribe link from your version of the template, the platform adds a standard unsubscribe footer to every reminder anyway. Prices in the e-mail are the prices stored in the cart when the reminder was sent.

### Results

The panel shows the last 30 days:

- **Sent**: the number of reminder e-mails.
- **Carts reminded**: the number of carts that got at least one reminder.
- **Recovered orders**: orders created from a reminded cart within 7 days of a reminder.
- **Recovered value**: the cart value of those orders, in the most common currency of your reminders.

The order log of a recovered order also notes that it followed a reminder.

## Integration for your shop

Your shop talks to carts through the public cart API (`/api/v1/cart/*`): `detail`, `buy`, `change-quantity`, `set-delivery`, `set-payment`, `set-packeta-branch` and `set-customer`. The full reference with request and response shapes is in the API explorer.

### Set cart customer

`POST /api/v1/cart/set-customer` links the customer to the cart. Call it as soon as the customer fills in their e-mail in the checkout, when the e-mail field loses focus. Do not wait for the order to be submitted; a customer who leaves at the payment step is exactly the one the reminder is for.

```json
{
  "cartId": "b411056d304d9y6mHe2SoMFBL2Apxfnb",
  "email": "jana.novakova@example.com",
  "firstName": "Jana",
  "lastName": "Nováková",
  "phone": "+420777123456",
  "locale": "cs"
}
```

- `cartId` and `email` are required. An invalid e-mail returns `400`.
- `firstName`, `lastName` and `phone` are used only when a new contact is created.
- For privacy, the cart detail then returns the e-mail but not the name or ID of the linked contact: the e-mail may belong to an existing customer, and whoever holds the cart identifier must not learn who that is.
- `locale` is the language of your shop; the reminder is written in it.
- Calling the endpoint again with another e-mail links the cart to that customer instead (the customer corrected a typo) and starts the reminders from the beginning.
- Like the other cart endpoints, it accepts `customerRealIp` when you call it from your server.

The response is `{ "success": true }`.

### Restoring the cart from the link

The button in the reminder leads to your restore link with the cart identifier. Your shop should:

1. read the identifier from the address;
2. store it as the visitor's cart identifier, the same way as after the first `buy` call;
3. load the cart with `GET /api/v1/cart/detail?cartId=…` and show it, ideally on the checkout page.

The cart identifier works as the key to the cart: anyone who has it can see and change the cart. Do not print it on pages that other people can see.

## Frequently asked questions

**Why are all my carts anonymous?** Your shop does not send the customer. Add the `set-customer` call to your checkout. Signed-in customers are linked only if the shop sends their identity with `buy`.

**I turned the reminders on, but nothing was sent.** Reminders go only to carts abandoned after you turned them on, with a known customer and items. Check that the shop sends `set-customer` (the cart list should show carts with a customer) and wait for the first delay to pass.

**Does a customer who already ordered get a reminder?** No. Placing an order empties the cart, and a customer who ordered after their last cart change is skipped even when the order came through another cart.

**Can I send a reminder by hand?** Not at the moment. Reminders are sent only automatically by the rules above.
