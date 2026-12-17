# Examples

Fourteen tickets in thirteen examples, each explained line by line. Paste any of them into the **Edit as JSON** view of the dashboard's Tickets page, click **Apply**, and register.

## A Payment Webhook

Your payment provider reports a completed payment. The ticket lifts the buyer's access group, records the order, and asks your fulfilment API to ship. The provider may send the same event more than once, so the ticket is built so that an event sent again does not ship a second time. The whole ticket:

```json
{
  "ticket_id": "order-paid",
  "description": "Payment completed",
  "condition": {
    "return200": true,
    "method": "POST",
    "signature": {
      "secretName": "payment_webhook",
      "header": "x-signature",
      "separator": ",",
      "parts": [
        "t=${timestamp}",
        "v1=${signature}"
      ],
      "signed": "${timestamp}.${body}",
      "timestamp": "${timestamp}"
    },
    "body": [
      {
        "key": "type",
        "operator": "=",
        "value": "payment.completed"
      },
      {
        "key": "payment[amount_total]",
        "operator": "=",
        "value": 4200
      },
      {
        "key": "payment[currency]",
        "operator": "=",
        "value": "usd"
      },
      {
        "key": "payment[metadata][user_id]",
        "placeholder": "BUYER"
      }
    ]
  },
  "actions": [
    {
      "act": "set_access_group",
      "exe": {
        "group": 2,
        "user_id": "${placeholder[BUYER]}"
      }
    },
    {
      "act": "post_record",
      "exe": {
        "table": {
          "name": "orders",
          "access_group": "admin"
        },
        "unique_id": "order-${body[payment][id]}",
        "index": {
          "name": "buyer",
          "value": "${placeholder[BUYER]}"
        },
        "data": {
          "payment": "${body[payment][id]}",
          "amount": "${body[payment][amount_total]}",
          "country": "${body[payment][customer][country]}",
          "note": "paid via ${body[payment][payment_methods][0]}"
        }
      }
    },
    {
      "act": "request",
      "exe": {
        "url": "https://api.example.com/fulfil",
        "method": "POST",
        "headers": {
          "content-type": "application/json"
        },
        "data": {
          "user_id": "${placeholder[BUYER]}",
          "payment": "${body[payment][id]}"
        },
        "actions": [
          {
            "act": "check_answer",
            "exe": {
              "response": [
                {
                  "key": "body[status]",
                  "operator": "=",
                  "value": "ok"
                }
              ]
            }
          },
          {
            "act": "post_record",
            "exe": {
              "table": {
                "name": "shipments",
                "access_group": "admin"
              },
              "data": {
                "id": "${response[body][shipment][id]}",
                "carrier": "${response[body][carrier]}",
                "payment": "${body[payment][id]}"
              }
            }
          }
        ]
      },
      "err": [
        {
          "act": "request",
          "exe": {
            "url": "https://hooks.example.com/alert",
            "method": "POST",
            "headers": {
              "content-type": "application/json"
            },
            "data": {
              "text": "order ${body[payment][id]} needs a look: ${error[message]}"
            }
          }
        }
      ]
    }
  ]
}
```

The event this ticket expects looks like this, with the signature in the `x-signature` header:

```json
{
  "type": "payment.completed",
  "payment": {
    "id": "pay_a1B2c3",
    "amount_total": 4200,
    "currency": "usd",
    "payment_methods": [
      "card"
    ],
    "metadata": {
      "user_id": "<the Skapi user id>"
    },
    "customer": {
      "country": "KR"
    }
  }
}
```

Every value the actions fill in is a reference inside `${ }`, and everything outside `${ }` is sent as written. `${body[...]}` reads this event, `${placeholder[BUYER]}` the value a condition row captured, `${response[...]}` the fulfilment API's answer, and `${error[...]}` the failure an `err` chain handles. See [References](/tickets/conditions.md#references).

### The ticket

`"ticket_id": "order-paid"` is the last segment of the endpoint. The webhook URL to paste into your payment provider's webhook settings is `https://<reg>.skapi.dev/tp/<service_id>/order-paid`, copied from the **Endpoints** section of the ticket.

`"description"` is what the list shows. There is no `count`, `limit_per_user` or `time_to_live`: the ticket is unlimited and never expires. A per-user limit would not apply anyway: the provider calls the open endpoint, and the limit counts only `consumeTicket()` with `auth: true`.

### The condition

`"return200": true`. Webhook senders usually retry an endpoint that answers anything but 2xx. An event the condition turns away would fail the same way on every retry, so failures are answered with 200. The error body still says what failed, and the Log tab still records it.

`"method": "POST"`. A GET is answered `METHOD_NOT_ALLOWED`.

`"signature"`. The provider signs every event with a signing secret it gives you when you add the endpoint. This example assumes it sends `t=<timestamp>,v1=<hex>` in the `x-signature` header, where the hex is the HMAC-SHA256 of `<timestamp>.<raw body>`:

- `"separator": ","` splits the header into its `t=...` and `v1=...` items.
- `"parts"` captures the timestamp from the `t=` item and the signature from every `v1=` item.
- `"signed": "${timestamp}.${body}"` rebuilds the text the provider signed.
- `"timestamp": "${timestamp}"` refuses an event more than 300 seconds (the default `tolerance`) away from now, so a captured request cannot be replayed later.

These `${timestamp}`, `${signature}` and `${body}` are the signature's own tokens, not references. `algorithm` and `encoding` are left at their defaults, SHA-256 and hex. If your provider lays the header out differently or signs other bytes, change these fields to match its documentation; [Describing a sender](/tickets/conditions.md#describing-a-sender) shows other common shapes. Save the signing secret as a [Secret Key](/api-bridge/client-secret-request.md#registering-secret-keys) named `payment_webhook`; `"secretName": "payment_webhook"` is that **name**. Give that key the **Destinations** `https://never.invalid`, an address that receives nothing: `forwardRequest()` can send a Secret Key to its Destinations, and to any URL when it has none, so anyone who can call `forwardRequest()` with it could learn the signing secret and forge events. The signature check does not read Destinations, so the ticket still verifies. Its **Access** can be **Tickets and admins only (99)** as well: the ticket reads it whatever its access. Skapi recomputes the HMAC over the raw body and compares in constant time. Without this condition, anyone who knows the URL could post a fake event and run your actions. An event whose signature does not verify fails with `CONDITION_FAILED` and `detail: { field: "signature" }`, answered 200 because of `return200`, and logged, so a wrong signing secret shows in the Log tab.

`{ "key": "type", "operator": "=", "value": "payment.completed" }`. `type` is a top-level key of the event. Any other event type fails here with `CONDITION_FAILED` and `detail: { field: "body", keys: ["type"] }`, answered 200 because of `return200`, and logged, because it carried a valid signature and so came from your provider.

`{ "key": "payment[amount_total]", "operator": "=", "value": 4200 }` and `{ "key": "payment[currency]", "operator": "=", "value": "usd" }`. What was paid: 42.00 in US dollars, the price of what this ticket unlocks, written in the smallest unit of the currency as the provider sends it. A valid signature proves that your provider sent the event, not what was bought. Anyone who can reach the provider's checkout API with your API key can start a payment of any amount, with any `metadata`, and the provider reports that payment as completed too. A payment of 50 fails here with `CONDITION_FAILED` and `detail: { field: "body", keys: ["payment[amount_total]"] }`, and nobody is moved to group `2`. Keep the API key away from your users as well: give it the access **Tickets and admins only (99)**, as [Starting a Payment](#starting-a-payment) does, so no signed-in user can send it with `forwardRequest()`.

`{ "key": "payment[metadata][user_id]", "placeholder": "BUYER" }`. A capture-only row: no operator, no value. The key is a path in the event body, written without `${ }`: `payment`, then its `metadata`, then `user_id`, which you set when you create the payment with the provider (`metadata: { user_id: <the Skapi user id> }`). The value is remembered as `BUYER`, a shorter name for a value three actions use. A payment without it does not fail here; the first action that reads `${placeholder[BUYER]}` raises `PLACEHOLDER_MISSING` instead.

**A provider that posts a form.** This example reads a JSON event. Some providers post their events as a form (`application/x-www-form-urlencoded`) instead. Then `${body}` is that text, and these `body` rows find nothing in it, so every event fails the condition. Keep the `signature` condition, which reads the raw text, and move the rows into a Check answer in the Then chain of a first action, a `convert` with `"to": "value_from_form"`; the actions in that Then chain read the fields as `${response[...]}`. See [Reading a form-encoded body](/tickets/actions.md#reading-a-form-encoded-body). Every value of a form is text, so compare with `"4200"`, not `4200`.

### The actions

**`actions[0]`: lift the buyer's access group.**

`{ "act": "set_access_group", "exe": { "group": 2, "user_id": "${placeholder[BUYER]}" } }` sets the buyer to access group `2`, so records posted with `access_group: 2` become readable to them. It answers the SUCCESS text the grant returns. It comes before the post so that a run that fails here has posted nothing and can be sent again. It also runs on every repeat of the event: setting group `2` again changes nothing while the buyer is still in group `2`, but if you moved the buyer to another group since, a repeat puts them back in `2`. If that must not happen, put this action after the post and give it an `err` chain like the one of `actions[2]`, since a repeat will not reach it.

**`actions[1]`: post the order record.**

`"table": { "name": "orders", "access_group": "admin" }`. The record goes into `orders`, readable by admins only. The name has no `${ }`, so it is the text `orders`.

`"unique_id": "order-${body[payment][id]}"`. A reference inside text: the payment id `pay_a1B2c3` becomes the unique id `order-pay_a1B2c3`. A unique id belongs to one record at a time in a project, and this is what keeps an event that is sent again from being handled twice. When the provider sends the same event again, this post is refused: the action fails with `ACTION_FAILED` and `Unique ID "order-pay_a1B2c3" is already taken.`, and the chain stops here. The record is not updated, no second record is made, and the fulfilment API below is not asked again. See [When the same event comes again](#when-the-same-event-comes-again).

`"index": { "name": "buyer", "value": "${placeholder[BUYER]}" }`. A value that is one whole reference keeps its type, so the index value is the captured user id, and `getRecords({ table: { name: 'orders', access_group: 'admin' }, index: { name: 'buyer', value: userId } })` finds one buyer's orders.

`"data"`. Four keys, each read from the event. `payment` and `amount` are whole references and keep their types, so `amount` is the number the provider sent (`4200`, in the smallest unit of the currency). `country` reads a nested key. `note` puts a list element into text and becomes `paid via card`.

**`actions[2]`: call your fulfilment API.**

`"data": { "user_id": "${placeholder[BUYER]}", "payment": "${body[payment][id]}" }`. `${placeholder[BUYER]}` reads the buyer's id the condition captured, at every depth of the chain. `${body[payment][id]}` reads the provider's event.

`"actions"` is the Then chain, run on the response. Its first action is a Check answer whose row key `body[status]` is a path in the response: the body's `status` must be `ok`, else the chain fails there with `CONDITION_FAILED` and `field: "response"`, answered with `stage: "action"` and `action: { act: "cond", path: "actions[2].actions[0]" }` because the failure happened inside the action.

The `post_record` after it reads the response as `${response[...]}`: a `shipments` record is posted with the body's `shipment.id` and `carrier` (`${response[body][shipment][id]}`, `${response[body][carrier]}`), and `${body[payment][id]}` still reads the provider's event, as it does at every depth.

`"err"`. When this action fails, in the call itself or anywhere in its Then chain, this chain runs. It is one `request` action that POSTs `{ "text": "order pay_a1B2c3 needs a look: <the message>" }` to an alert hook, `${error[message]}` being the failed action's message. After it the consumption stops and answers the failure; the alert cannot make it succeed. The alert sits here because this is the failure that needs you: the order record is already posted, so sending the event again will not reach this action. A failure at `actions[0]`, or at `actions[1]` for another reason than a unique ID already taken, raises no alert: it is in the Log tab, nothing after it ran, and the event can be sent again.

### When the same event comes again

A sender may deliver one event twice, and you may send one again by hand from the provider's side. What the ticket does depends on how far the earlier run got:

- **The earlier run went through.** `actions[0]` sets access group `2` again. `actions[1]` is refused with `Unique ID "order-pay_a1B2c3" is already taken.`, the chain stops, and nothing is shipped twice. Because of `return200` the provider is answered 200 with that error in the body, and the Log tab shows the repeat as a failed row.
- **The earlier run failed at `actions[0]`.** No record was posted, so the whole chain runs when the event is sent again.
- **The earlier run failed at `actions[2]`**, the fulfilment API being down, say. The order record is there, so a repeat stops at `actions[1]` and the fulfilment API is not called. The alert of the `err` chain is how you learn of it, and the order is yours to send on by hand.

This ticket puts the post before the action that must happen once. A ticket whose every action is safe to repeat does better with the post last, and one that must stop a repeat before any work reads first; see [A record posted once](/tickets/actions.md#a-record-posted-once). All of this is about an event that comes again after the earlier run has posted. Two copies that run in the same instant can both get past the post.

### What you see afterwards

Consuming the ticket writes a log row whose `outcome.actions` lists the actions with their results, and whose `outcome.placeholders` holds `BUYER`. The `orders` table has one record per payment, indexed by buyer: an event that is sent again later adds none. The buyer is in access group `2`.

## A Coupon Link

A link you hand out at launch. The first hundred visits with the right code each write a `coupons` record.

```json
{
  "ticket_id": "launch-coupon",
  "description": "Launch coupon",
  "count": 100,
  "limit_per_user": 1,
  "condition": {
    "method": "GET",
    "params": [
      {
        "key": "code",
        "operator": "=",
        "value": "LAUNCH24"
      }
    ]
  },
  "actions": [
    {
      "act": "post_record",
      "exe": {
        "table": {
          "name": "coupons",
          "access_group": "public"
        },
        "data": {
          "code": "${params[code]}",
          "ip": "${ip}"
        }
      }
    }
  ]
}
```

`"count": 100`. The first hundred successful consumptions take one each; the next answers `TICKET_EXHAUSTED`. Failed calls do not count.

`"limit_per_user": 1`. Once per user. This ticket is GET, and `consumeTicket()` with `auth: true`, the one call that carries a user, is POST only, so on this link the limit never applies and the count alone caps it. To make it once per user, drop `"method": "GET"`, move the row from `params` to `data`, write `${body[code]}` in the action, and have the page call `consumeTicket({ ticket_id: 'launch-coupon', method: 'POST', auth: true, data: { code } })`.

`"method": "GET"` and `"params"`. The data is the query string, and `params` rows read it. `code` is a top-level key of that query, so the link is:

```
https://eu73.skapi.dev/tg/eu73kXm2PqA9vLb4Hs2d/launch-coupon?code=LAUNCH24
```

or, from a page:

```js
let coupon = await skapi.consumeTicket({
    ticket_id: 'launch-coupon',
    method: 'GET',
    data: { code: 'LAUNCH24' }
});
```

A wrong code answers `400` with `CONDITION_FAILED` and `detail: { field: "params", keys: ["code"] }`, and is logged. A link without `code` fails the same way: a field that is not there does not match.

`"data": { "code": "${params[code]}", "ip": "${ip}" }`. `${params[code]}` reads `code` from the query string, the string `LAUNCH24`, and `${ip}` is the caller's address. Without the `${ }`, `params[code]` would be stored as that very text: only text inside `${ }` is a reference.

The record is posted as the project owner into the public `coupons` table.

## A Signed-In Unlock

A private record, the members guide, that a signed-in user with a verified e-mail can unlock once by calling one endpoint.

```json
{
  "ticket_id": "unlock-guide",
  "description": "Unlock the members guide",
  "limit_per_user": 1,
  "condition": {
    "method": "POST",
    "user": [
      {
        "key": "email_verified",
        "operator": "=",
        "value": true
      }
    ]
  },
  "actions": [
    {
      "act": "grant_record_access",
      "exe": {
        "record_id": "9x2K4mQ1pL8vB3nR6tW5yZ0cA7dF"
      }
    }
  ]
}
```

`"limit_per_user": 1`. Once per user. A second call from the same user answers `USER_LIMIT_REACHED` with `detail: { limit: 1, used: 1 }`. Only `consumeTicket()` with `auth: true` is counted per user, and this ticket only makes sense called that way.

`"method": "POST"`. `consumeTicket()` with `auth: true` is POST only, so this is the only method that could work.

`"user"`. The consumer's `email_verified` must be `true`. `user` rows pass only on `consumeTicket()` with `auth: true`, which is what this ticket is for: on a POST made any other way this row raises `AUTH_REQUIRED` before the action runs (a GET already fails on `method`), so nobody can reach the action without an account. For the same reason a `user` row never belongs on a webhook ticket, which it would fail every time. An action can read the same attributes, such as `${user[email]}`.

`{ "act": "grant_record_access", "exe": { "record_id": "9x2K4mQ1pL8vB3nR6tW5yZ0cA7dF" } }`. `record_id` is the guide's record id (not its unique id). With no `user_id`, the grantee is the consumer. The grant is made on behalf of the record's uploader, so the guide must have been uploaded by a user of your project, an admin account for instance, or by you as the owner.

The page calls it like this:

```js
await skapi.consumeTicket({
    ticket_id: 'unlock-guide',
    method: 'POST',
    auth: true
});

// the guide is now readable to this user
let guide = await skapi.getRecords({ record_id: '9x2K4mQ1pL8vB3nR6tW5yZ0cA7dF' });
```

The user can see the consumption afterwards with `getConsumedTickets({ ticket_id: 'unlock-guide' })`, and you can see it in the ticket's Log tab with the user id as the consumer.

:::tip
To hand the unlock out with a purchase instead of to everyone, add a `body` row on a code the page sends, or name a receipt record the user already holds in `record_access`. Both are evaluated before the action runs.
:::

## Starting a Payment

A signed-in user clicks **Buy**. The price must not come from the page, because anyone can change what a page sends. This ticket holds the price, asks your payment provider for a checkout page with your API key, and answers the page's URL. The browser never sees the key and never chooses the amount.

```json
{
  "ticket_id": "start-payment",
  "description": "Start a payment for the Pro plan",
  "condition": {
    "method": "POST",
    "user": [
      {
        "key": "access_group",
        "operator": ">=",
        "value": 1
      },
      {
        "key": "email_verified",
        "operator": "=",
        "value": true
      }
    ]
  },
  "actions": [
    {
      "act": "request",
      "exe": {
        "url": "https://api.pay.example.com/v1/checkout",
        "method": "POST",
        "secretName": "payments_api_key",
        "headers": {
          "Authorization": "Bearer ${CLIENT_SECRET}",
          "Content-Type": "application/json"
        },
        "data": {
          "price": "price_pro_monthly",
          "quantity": 1,
          "customer_email": "${user[email]}",
          "success_url": "https://www.example.com/thanks.html",
          "cancel_url": "https://www.example.com/pricing.html",
          "metadata": {
            "user_id": "${user[user_id]}"
          }
        },
        "actions": [
          {
            "act": "respond",
            "exe": {
              "status": 200,
              "body": {
                "url": "${response[body][url]}"
              }
            }
          }
        ]
      }
    }
  ]
}
```

The page calls it and sends the user to the checkout page:

```js
try {
    let res = await skapi.consumeTicket({
        ticket_id: 'start-payment',
        method: 'POST',
        auth: true
    });
    location.href = res.url;
}
catch (err) {
    alert(err.message);
}
```

### Before you register

Save your payment provider's API key as the [Secret Key](/api-bridge/client-secret-request.md#registering-secret-keys) `payments_api_key`, and give it the **Destinations** `https://api.pay.example.com/v1/checkout`, so the key can only be sent there. Set its **Access** to **Tickets and admins only (99)**: only this ticket sends it. At a lower access group, any signed-in user could send it with `forwardRequest()` to the checkout URL and start a checkout of their own, at any price; see [A Key Only Your Tickets Use](/api-bridge/client-secret-request.md#a-key-only-your-tickets-use). The URL, the field names and the answer's `url` field are your provider's: take them from its API documentation.

### The condition

`"method": "POST"` and the `user` rows. `consumeTicket()` with `auth: true` is POST only, and a `user` row passes only on that call. Any signed-in user has an access group of 1 or higher, so the `access_group` row means "signed in". The `email_verified` row keeps out temporary accounts from [`anonymousLogin()`](/authentication/anonymous-login.md). They have access group 1 too, and anonymous login is on for a new project made on skapi.com. Without this row a temporary account could pay, and the account the payment unlocks would be deleted 30 minutes after the visitor leaves. The row also keeps out a user who has not confirmed their e-mail yet: turn on [signup confirmation](/authentication/signup-confirmation.md), or have them confirm it with [`verifyEmail()`](/user-account/email-verification.md) before they pay. A call made any other way fails with `AUTH_REQUIRED` before anything is sent to the provider.

### The request

`"price": "price_pro_monthly"` and `"quantity": 1` are written in the ticket. The page sends no `data` at all, so there is nothing for a visitor to change. To sell several products, register one ticket per product, or let the page send a product name and add a `body` row with a [lookup table](/tickets/conditions.md#lookup-tables) that turns it into a price you wrote.

`"customer_email": "${user[email]}"` and `"metadata": { "user_id": "${user[user_id]}" }` come from the signed-in user's session, not from the page. The user id travels with the payment, so the provider can hand it back when the payment completes.

`"secretName": "payments_api_key"` and `"Authorization": "Bearer ${CLIENT_SECRET}"`. The key goes into this header of this call, and nowhere else. See [Sending a Secret Key](/tickets/actions.md#sending-a-secret-key).

`"Content-Type": "application/json"` sends `data` as JSON, nested fields included.

:::tip A provider that takes a form body
Leave the `Content-Type` header out and `data` is sent form encoded, nested fields included: `"metadata": { "user_id": "${user[user_id]}" }` goes out as `metadata[user_id]=...`, which is how an API that takes a form body reads a nested field. A flat key written with brackets, `"metadata[user_id]": "${user[user_id]}"`, sends the same thing. See [A form-encoded body](/tickets/actions.md#a-form-encoded-body).
:::

### The answer

`{ "act": "respond", "exe": { "status": 200, "body": { "url": "${response[body][url]}" } } }` is the `request`'s Then chain: it runs only when the provider answered below 300, and answers the page with the checkout URL alone. `consumeTicket()` resolves with that body, so the page reads `res.url`.

If the provider refuses the call, the action fails with `REQUEST_FAILED`, `consumeTicket()` rejects, and the page shows the message. The Log tab has the provider's answer.

### What happens after the payment

The provider reports the completed payment to a second ticket, [A Payment Webhook](#a-payment-webhook), which verifies the provider's signature, checks the amount and the currency paid, and reads the same `metadata[user_id]` to know who paid. Never unlock anything on the `success_url` page: a visitor can open that page without paying. To show the new group there, call `getProfile({ refreshToken: true })` every few seconds until `access_group` shows it: the page's sign-in token still carries the old group until it is refreshed.

## Calling an API With Your Secret Key

A service you use sends a webhook when an order changes, but the event is only a notice: it carries the order id and little else. This ticket fetches the order from that service's API with your API key, checks the answer, maps the order's plan to an access group, and sets the buyer's group. Because it reads the order's current state every time, a repeated or late event applies the same result.

```json
{
  "ticket_id": "order-changed",
  "description": "Order changed: fetch it and set the buyer's plan",
  "condition": {
    "return200": true,
    "method": "POST",
    "signature": {
      "secretName": "orders_webhook",
      "header": "x-signature",
      "separator": ",",
      "parts": [
        "t=${timestamp}",
        "v1=${signature}"
      ],
      "signed": "${timestamp}.${body}",
      "timestamp": "${timestamp}"
    },
    "body": [
      {
        "key": "type",
        "operator": "=",
        "value": [
          "order.created",
          "order.updated"
        ]
      }
    ]
  },
  "actions": [
    {
      "act": "request",
      "exe": {
        "url": "https://api.example.com/v1/orders/${body[order][id]}",
        "method": "GET",
        "secretName": "orders_api_key",
        "headers": {
          "Authorization": "Bearer ${CLIENT_SECRET}"
        },
        "actions": [
          {
            "act": "check_answer",
            "exe": {
              "response": [
                {
                  "key": "body[status]",
                  "operator": "=",
                  "value": "paid"
                },
                {
                  "key": "body[plan]",
                  "operator": "=",
                  "value": "basic",
                  "setValueWhenMatch": 2,
                  "placeholder": "GROUP"
                },
                {
                  "key": "body[plan]",
                  "operator": "=",
                  "value": [
                    "pro",
                    "team"
                  ],
                  "setValueWhenMatch": 3,
                  "placeholder": "GROUP"
                },
                {
                  "key": "body[plan]",
                  "operator": "!=",
                  "value": null,
                  "setValueWhenMatch": 1,
                  "placeholder": "GROUP"
                }
              ]
            }
          },
          {
            "act": "set_access_group",
            "exe": {
              "group": "${placeholder[GROUP]}",
              "user_id": "${response[body][metadata][user_id]}"
            }
          }
        ]
      }
    }
  ]
}
```

The webhook event looks like this, signed like the one in [A Payment Webhook](#a-payment-webhook):

```json
{ "type": "order.updated", "order": { "id": "ord_8Kq2" } }
```

and the service's API answers `GET https://api.example.com/v1/orders/ord_8Kq2` with the order:

```json
{
  "id": "ord_8Kq2",
  "status": "paid",
  "plan": "pro",
  "metadata": {
    "user_id": "<the Skapi user id>"
  }
}
```

### Before you register

Save two [Secret Keys](/api-bridge/client-secret-request.md#registering-secret-keys): the service's webhook signing secret as `orders_webhook`, and your API key for the service as `orders_api_key`. Both must exist when you register, or registration names the one that is missing.

Give `orders_api_key` the **Destinations** `https://api.example.com/v1/orders`. The `request` that carries it may then only call that API, and a call anywhere else fails with `REQUEST_FAILED` and `detail: { "reason": "refused_address" }` before anything is sent. Give both keys the **Access** **Tickets and admins only (99)**: a ticket uses a key whatever its access, and at a lower access group any signed-in user could send `orders_api_key` to that API with `forwardRequest()` and read the answer. See [A Key Only Your Tickets Use](/api-bridge/client-secret-request.md#a-key-only-your-tickets-use). Give `orders_webhook` the **Destinations** `https://never.invalid`, an address that receives nothing. The ticket never sends it, but it is a Secret Key like any other: `forwardRequest()` can send it to its Destinations, and to any URL when it has none, so anyone who can call `forwardRequest()` with it could learn it and forge events. The signature check does not read Destinations, so the ticket still verifies.

### The condition

`"return200": true`. Every failure is answered with 200, so the service does not retry an order that is not paid. The Log tab still shows each failure. If you would rather have a failed call to the API retried, leave `return200` off: then every failure, an unpaid order included, answers 400 and the service sends the event again later.

`"signature"` is read exactly as in [A Payment Webhook](#the-condition), with this ticket's own signing secret.

`{ "key": "type", "operator": "=", "value": ["order.created", "order.updated"] }`. A value list: the row passes for either event type.

### The request

`"url": "https://api.example.com/v1/orders/${body[order][id]}"`. `${body[order][id]}` reads the order id from the event. The scheme and host are written out, which a `request` with a `secretName` requires, so no event can send your key to another host. The order id is percent-encoded as it goes in, so an id such as `../customers` stays one path segment.

`"secretName": "orders_api_key"` and `"Authorization": "Bearer ${CLIENT_SECRET}"`. The key's value goes into this header of this call, and nowhere else. Wherever the answer repeats it, as sent or escaped up to three times over, the Log tab shows the text `${CLIENT_SECRET}` instead. See [Sending a Secret Key](/tickets/actions.md#sending-a-secret-key).

A failed call (an answer of 300 or above, a timeout, a refused address) fails the action with `REQUEST_FAILED`, and the rest of the `request` is skipped.

### Checking the answer

The first action of the `request`'s Then chain is a Check answer whose rows read the response, under the [same rules](/tickets/actions.md#checking-the-response) as the ticket's own rows. Their keys are paths in the response, the order the API returned being its `body`:

- `body[status]` must be `paid`. Any other status fails the Check answer with `CONDITION_FAILED`, `detail: { field: "response", keys: ["body[status]"] }` and `action: { act: "cond", path: "actions[0].actions[0]" }`, and nothing else runs.
- The three `body[plan]` rows are a [lookup table](/tickets/conditions.md#lookup-tables). The first row that matches wins, so `basic` captures `GROUP` = `2`, `pro` and `team` capture `3`, and the last row, the catch-all, captures `1` for any other plan, so an unknown plan does not fail the ticket.

### The nested action

`{ "act": "set_access_group", "exe": { "group": "${placeholder[GROUP]}", "user_id": "${response[body][metadata][user_id]}" } }`, the action after the Check answer, sets the group the lookup table chose for the Skapi user id you stored on the order when it was created, read from the response body with `${response[body][...]}`. For the order above, it moves the buyer to access group `3`.

### What you see afterwards

The log row's `outcome.placeholders` holds `GROUP`, and `outcome.actions` lists the `request` at `actions[0]`, with the order as its result, the Check answer at `actions[0].actions[0]`, and the access group change at `actions[0].actions[1]`. The buyer is in the access group of their current plan, however many times the service sends the event.

## A Temporary Token for the Browser

Some providers let your server ask for a **temporary token** that works for a short time and only for one user or one job. Your page can then call the provider directly with it. This ticket is that server: a signed-in user calls it, it asks the provider for a token with your API key, and it answers the token alone. The key never leaves Skapi, and the page's own call to the provider has no 25 second limit and can stream its answer.

```json
{
  "ticket_id": "temporary-token",
  "description": "A short-lived provider token for the signed-in user",
  "condition": {
    "method": "POST",
    "user": [
      {
        "key": "access_group",
        "operator": ">=",
        "value": 1
      },
      {
        "key": "email_verified",
        "operator": "=",
        "value": true
      }
    ]
  },
  "actions": [
    {
      "act": "request",
      "exe": {
        "url": "https://api.example.com/v1/temporary_tokens",
        "method": "POST",
        "secretName": "provider_api_key",
        "headers": {
          "Authorization": "Bearer ${CLIENT_SECRET}",
          "Content-Type": "application/json"
        },
        "data": {
          "expires_in": 60,
          "user": "${user[user_id]}"
        },
        "actions": [
          {
            "act": "respond",
            "exe": {
              "status": 200,
              "body": {
                "token": "${response[body][token]}",
                "expires_at": "${response[body][expires_at]}"
              }
            }
          }
        ]
      }
    }
  ]
}
```

The provider answers `POST https://api.example.com/v1/temporary_tokens` with something like:

```json
{ "token": "tmp_4fK9qL2x", "expires_at": 1767225660 }
```

The page gets the token from the ticket and calls the provider itself:

```js
let { token } = await skapi.consumeTicket({
    ticket_id: 'temporary-token',
    method: 'POST',
    auth: true
});

let res = await fetch('https://api.example.com/v1/generate', {
    method: 'POST',
    headers: {
        Authorization: 'Bearer ' + token,
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({ prompt: 'Hello', stream: true })
});

// Read the answer as it arrives.
let reader = res.body.getReader();
let decoder = new TextDecoder();
while (true) {
    let { done, value } = await reader.read();
    if (done) break;
    show(decoder.decode(value, { stream: true }));
}
```

### Which providers offer this

Only a provider that has an endpoint for it. Look in its API documentation for words such as **temporary token**, **ephemeral key**, **short-lived token**, **client secret** (for one payment or one session) or **pre-signed URL**. Common kinds:

- Realtime voice and speech APIs that hand out an ephemeral key for one browser session.
- File storage that signs an upload URL, so the browser uploads a file straight to the bucket.
- Payment providers that create a client secret for one payment, used by their page script.
- Maps, search and media services with scoped client tokens.

Most AI text APIs have no such endpoint: they take only your full API key. Do not hand that key to a page. Call those APIs with [`forwardRequest()`](/api-bridge/forward-request.md) and [`poll`](/api-bridge/polling-request.md#automatic-polling-with-poll), which keeps the key on Skapi and has no 25 second limit either, and can [stream](/api-bridge/streaming-request.md) the answer.

The provider must also accept calls from a browser (CORS), or the page's `fetch` is refused. A provider that offers browser tokens normally does.

### Before you register

Save your provider API key as the [Secret Key](/api-bridge/client-secret-request.md#registering-secret-keys) `provider_api_key`. Give it the **Destinations** `https://api.example.com/v1/temporary_tokens`, so the key can only be sent to the token endpoint, and the **Access** **Tickets and admins only (99)**, so only this ticket sends it. At a lower access group any signed-in user could send it with `forwardRequest()` to that endpoint; see [A Key Only Your Tickets Use](/api-bridge/client-secret-request.md#a-key-only-your-tickets-use). The URL, the fields and the names in the answer are your provider's: take them from its API documentation.

### The condition

`"method": "POST"` and the `user` rows. The `access_group` row asks for a signed-in user, as in [Starting a Payment](#starting-a-payment). The `email_verified` row keeps out temporary accounts from [`anonymousLogin()`](/authentication/anonymous-login.md). They have access group 1 too, and anonymous login is on for a new project made on skapi.com. Without this row any visitor could get a token paid for by your key. The row also keeps out a user who has not confirmed their e-mail yet: turn on [signup confirmation](/authentication/signup-confirmation.md), or have them confirm it with [`verifyEmail()`](/user-account/email-verification.md) before they ask for a token. A call made without an account fails with `AUTH_REQUIRED` before anything is sent to the provider.

### The request

`"expires_in": 60` asks for a token that works for one minute, enough to start the call. Ask for as little as the provider allows: a short life and, where the provider has them, a narrow scope and a single use. `"user": "${user[user_id]}"` comes from the session, so the provider can tell users apart; leave it out when the provider has no such field.

`"secretName": "provider_api_key"` and `"Authorization": "Bearer ${CLIENT_SECRET}"`. The key goes into this header of this call and nowhere else. See [Sending a Secret Key](/tickets/actions.md#sending-a-secret-key).

### The answer

The `respond` in the `request`'s Then chain runs only when the provider answered below 300, and answers the page with the token and its end time, nothing else from the provider's answer. `consumeTicket()` resolves with that body. If the provider refuses, the action fails with `REQUEST_FAILED`, `consumeTicket()` rejects with the provider's answer in `detail.body` (the key replaced), and the Log tab has the provider's answer.

The ticket's run has [25 seconds](/tickets/actions.md#limits-and-the-time-budget), which is plenty for a token. The call the page makes with the token does not go through Skapi, so that limit does not apply to it. A token that has expired is refused by the provider: call the ticket again for a new one.

## E-mail to a Visitor Without an Account

A visitor types an e-mail address into a page and gets an e-mail with a discount code. Nobody signs up. An open ticket that mailed whatever address the request names would let anyone send your e-mail to strangers (see [Who chooses the address](/tickets/actions.md#mail-send-an-e-mail)), so the job takes two tickets. The first sends a confirmation link to the address. The second, called from that link, sends the real e-mail to the address the first one stored. Both start with a bot check.

The first ticket:

```json
{
  "ticket_id": "mail-ask",
  "description": "Sends a confirmation link to the address a visitor typed",
  "condition": {
    "method": "POST",
    "body": [
      { "key": "email", "operator": "!=" },
      { "key": "bot_token", "operator": "!=" }
    ]
  },
  "actions": [
    {
      "act": "request",
      "exe": {
        "method": "POST",
        "url": "https://captcha.example.com/verify",
        "secretName": "bot_check_secret",
        "headers": { "Content-Type": "application/json" },
        "data": { "secret": "${CLIENT_SECRET}", "response": "${body[bot_token]}" },
        "actions": [
          {
            "act": "check_answer",
            "exe": {
              "response": [{ "key": "body[success]", "operator": "=", "value": true }]
            }
          }
        ]
      }
    },
    {
      "act": "post_record",
      "exe": {
        "table": { "name": "mail_pending", "access_group": "admin" },
        "data": { "email": "${body[email]}" },
        "actions": [
          {
            "act": "send_email",
            "exe": {
              "template": "7b2e4c9a1d8f3e6a5c0b9d2e1f4a3c8b",
              "to": "${body[email]}",
              "placeholders": { "link": "https://www.example.com/confirm.html?c=${response[record_id]}" }
            }
          }
        ]
      }
    }
  ]
}
```

The second ticket:

```json
{
  "ticket_id": "mail-confirm",
  "description": "Sends the discount code to the address a confirmation link belongs to",
  "condition": {
    "method": "POST",
    "body": [
      { "key": "c", "operator": "!=" },
      { "key": "bot_token", "operator": "!=" }
    ]
  },
  "actions": [
    {
      "act": "request",
      "exe": {
        "method": "POST",
        "url": "https://captcha.example.com/verify",
        "secretName": "bot_check_secret",
        "headers": { "Content-Type": "application/json" },
        "data": { "secret": "${CLIENT_SECRET}", "response": "${body[bot_token]}" },
        "actions": [
          {
            "act": "check_answer",
            "exe": {
              "response": [{ "key": "body[success]", "operator": "=", "value": true }]
            }
          }
        ]
      }
    },
    {
      "act": "get_records",
      "exe": {
        "record_id": "${body[c]}",
        "actions": [
          {
            "act": "check_answer",
            "exe": {
              "response": [
                { "key": "list[0][table][name]", "operator": "=", "value": "mail_pending" },
                { "key": "list[0][table][access_group]", "operator": "=", "value": "admin" },
                { "key": "list[0][record_id]", "operator": "!=", "placeholder": "PENDING" },
                { "key": "list[0][data][email]", "operator": "!=", "placeholder": "EMAIL" }
              ]
            }
          }
        ]
      }
    },
    {
      "act": "get_records",
      "exe": {
        "table": { "name": "mail_sent", "access_group": "admin" },
        "index": { "name": "email", "value": "${placeholder[EMAIL]}" },
        "limit": 1,
        "actions": [
          {
            "act": "check_answer",
            "exe": {
              "response": [{ "key": "list[0][record_id]", "operator": "=" }]
            }
          }
        ]
      }
    },
    {
      "act": "post_record",
      "exe": {
        "table": { "name": "mail_sent", "access_group": "admin" },
        "unique_id": "sent-${placeholder[PENDING]}",
        "index": { "name": "email", "value": "${placeholder[EMAIL]}" },
        "data": { "email": "${placeholder[EMAIL]}" }
      }
    },
    {
      "act": "send_email",
      "exe": {
        "template": "c3a9e1f7b5d24068a1c3e5f7092b4d6e",
        "to": "${placeholder[EMAIL]}"
      },
      "retry": true
    }
  ]
}
```

### Before you register

- Two [custom e-mail templates](/email/email-templates.md#custom-e-mails), and the project's email alias. The confirmation template holds a link whose URL is `https://link.skapi.com`, and nothing of value. The `link` key of the action's `placeholders` replaces that URL; a `${link}` written in the template stays as written. The other one is the real e-mail, with the discount code in it. Their template IDs go in the two `send_email` actions.
- An account with your bot-check provider, the service whose widget tells people from scripts. Save the secret it gives you as a Secret Key named `bot_check_secret`, give that key the provider's verify URL as its only Destination, and set its **Access** to **Tickets and admins only (99)**, since only the ticket sends it.
- This example writes the provider's verify URL as `https://captcha.example.com/verify`, sends it `{ "secret": ..., "response": ... }` as JSON, and reads `{ "success": true }` from its answer. Use your provider's own URL and field names. Without the `Content-Type` header the body goes out form-encoded, which is what some providers take.
- A page of your own that the link in the e-mail opens, `https://www.example.com/confirm.html` here.

### The first ticket

`"body"`. Both rows have an operator and no `value`, which compares with [`undefined`](/tickets/conditions.md#null-and-undefined): `!=` passes when the field is there. A call without an `email` or a `bot_token` fails with `CONDITION_FAILED` before any action runs.

The `request` is the bot check, and it is the **first** action: nothing is stored and no e-mail is sent until the provider has accepted the token. `"secret": "${CLIENT_SECRET}"` is the Secret Key the action names in `secretName`, and `"response": "${body[bot_token]}"` is the token the provider's widget gave the page.

`{ "key": "body[success]", "operator": "=", "value": true }` is the Check answer of that call. A token the provider does not accept, one a script made up or an empty one, fails it with `CONDITION_FAILED` and `action: { act: "cond", path: "actions[0].actions[0]" }`, and the chain stops there. If your provider's answer also names the site the check was solved on, add a row for it, so a token solved on another site does not pass.

`"table": { "name": "mail_pending", "access_group": "admin" }`. The `post_record` stores the address in an admin table, which no visitor and no user of your app below admin can read or post into.

The `send_email` in the `post_record`'s Then chain sends the confirmation template to `${body[email]}`. Its `link` placeholder, the URL that replaces `https://link.skapi.com` in the template, ends in `${response[record_id]}`, the ID of the record just posted. This is the one e-mail that goes to an address the caller chose, which is why its template must hold nothing of value: a stranger who gets it loses nothing, and every one of them costs the sender a solved bot check.

The ticket has no Respond, so the caller is answered with the receipt, which does not hold the record ID. The only way to learn the ID is to read the e-mail.

### The second ticket

`"body"`. `c` is the record ID from the link, and `bot_token` a fresh token from the widget on the confirm page.

The same bot check comes first again, so trying record IDs one after another costs a solved check for every try.

`"record_id": "${body[c]}"`. The `get_records` reads the record the link names, as the project owner. An ID that names no record fails the action with `ACTION_FAILED` and `detail: { "code": "NOT_EXISTS", ... }`.

The Check answer of that read has four rows:

- `list[0][table][name]` must be `mail_pending` and `list[0][table][access_group]` must be `admin`. `record_id` reads a record of any table, and finds one by its unique ID as well, so without these two rows a caller could name any record that has an `email` in its data, such as one they posted themselves into a public table with a stranger's address in it. Only you and your admins can post into an admin table.
- `list[0][record_id]` is captured as `PENDING` and `list[0][data][email]` as `EMAIL`. A row with `!=` and no `value` passes when the field is there.

The second `get_records` reads the `mail_sent` table by the `email` index, and its Check answer, a row with `=` and no `value`, passes only when no record is there: an address that already got the real e-mail does not get it again.

`"unique_id": "sent-${placeholder[PENDING]}"`. The `post_record` marks the address as sent, under a unique ID built from the pending record's ID, before the e-mail goes out (see [A record posted once](/tickets/actions.md#a-record-posted-once)). A link used again stops at the read of `mail_sent`; when that read misses the record (see below), it is refused here with `Unique ID "sent-..." is already taken.`

`"to": "${placeholder[EMAIL]}"`. The real e-mail goes to the address the first ticket stored in the record, never to one in this request. `"retry": true` tries a failed send again.

### The page

```js
// The page with the form. getBotToken() stands for your bot-check provider's widget.
await skapi.consumeTicket({
    ticket_id: 'mail-ask',
    method: 'POST',
    data: {
        email: emailInput.value.trim().toLowerCase(),
        bot_token: await getBotToken()
    }
});
// Tell the visitor to check their inbox.
```

```js
// confirm.html, the page the link in the e-mail opens.
const c = new URLSearchParams(location.search).get('c');

await skapi.consumeTicket({
    ticket_id: 'mail-confirm',
    method: 'POST',
    data: { c, bot_token: await getBotToken() }
});
// Tell the visitor the discount code is on its way.
```

Neither call has `auth: true`: the visitor has no account, and both tickets are open POST endpoints.

### What this does and does not guarantee

What holds:

- **No e-mail without a passed bot check.** With a missing token both tickets stop at their condition, and with a made-up one at their first Check answer: nothing is stored and nothing is sent.
- **The real e-mail goes only to an address whose inbox the link was read in.** A made-up ID fails the read, and the ID of a record in any other table fails the two table rows.
- **A link sends once.** Used again, it stops at the read of `mail_sent`, or at the post.
- **One real e-mail for an address.** A second request for the same address gets a second confirmation e-mail, and its link sends nothing: the read of `mail_sent` finds the address.

What does not:

- **A confirmation e-mail can still reach a stranger.** Someone who solves a bot check for each one can have your confirmation e-mail sent to addresses that are not theirs, each counting as one of your monthly sends. The bot check makes that slow and costly; it does not make it impossible.
- **Letter case.** The server does not lowercase an address. `A@example.com` and `a@example.com` are two values in the `email` index, so someone who calls the endpoint directly can get the real e-mail for one inbox more than once by changing the case. The page above lowercases the address; a direct caller does not have to.
- **Spaces.** The server does not trim an address either, and a `send_email` refuses one with spaces at either end: `" a@example.com"` fails the confirmation send with `"to" has spaces around it. Trim the address before it reaches the ticket.`, so it never gets a link, and no padded address gets the real e-mail. The `mail_pending` record is posted before that send, though, so it stays. To refuse such an address before anything is stored, write the first ticket's `body` rows this way:

  ```json
  "body": [
    { "key": "email", "operator": ">=", "value": [" ", "\t", "\n", "\r"], "setValueWhenMatch": { "padded": true } },
    { "key": "email", "operator": "<=", "value": [" ", "\t", "\n", "\r"], "setValueWhenMatch": { "padded": true } },
    { "key": "email", "operator": "!=" },
    { "key": "email[padded]", "operator": "=" },
    { "key": "bot_token", "operator": "!=" }
  ]
  ```

  On text `>=` is "starts with" and `<=` is "ends with". Rows on one key are alternatives and the first that matches wins, so an address that starts or ends with a space, a tab or a line break is replaced with `{ "padded": true }`, and any other passes the `!=` row as it is. The `email[padded]` row, with `=` and no `value`, passes only when there is no `padded` in it, so a padded address fails the condition with `CONDITION_FAILED` and `"keys": ["email[padded]"]`.
- **Two confirmations in the same moment.** A read by an index can miss a record posted a moment before (see [A record posted once](/tickets/actions.md#a-record-posted-once)), so two links for the same address that are opened at the same moment can both send.
- **The record ID is the proof.** It holds five random characters beside its time, about 900 million possibilities for each millisecond, and every guess costs a solved bot check. That is enough for a discount code, not for something that must withstand a determined attacker.
- **A send that fails leaves the address marked.** The post comes before the e-mail, so if the send fails for good (the month's sends are used up, say), the address is in `mail_sent` without having got the e-mail. Delete that record to let the visitor ask again.

The pending records stay in `mail_pending` until you delete them.

## Repeating Every 30 Minutes

A ticket that runs on its own every half hour, with nothing outside Skapi calling it: it answers at once, waits, does its work, and then calls its own URL to start the next round.

```json
{
  "ticket_id": "poster",
  "description": "Posts a record every 30 minutes",
  "concurrency": 1,
  "condition": {
    "method": "GET",
    "params": [{ "key": "secret", "operator": "=", "value": "k7Qw2ZpL9xVb4TnR8sYc" }]
  },
  "actions": [
    { "act": "respond", "exe": { "status": 200, "body": { "ok": true }, "resume": "30m" } },
    { "act": "post_record", "exe": { "table": { "name": "post", "access_group": "public" }, "data": { "at": "${ticket[timestamp]}" } } },
    { "act": "request", "exe": { "method": "GET", "url": "https://eu73.skapi.dev/tg/eu73kXm2PqA9vLb4Hs2d/poster", "params": { "secret": "${params[secret]}" } } }
  ]
}
```

`"resume": "30m"`. The Respond answers the caller and leaves the rest of the chain to a queued run half an hour later: the record is posted, then the `request` calls the ticket's own GET endpoint, which answers at once and queues the next round. The `request` is allowed because the Respond comes before it in the chain: the self-call is made from a queued run, counted, delayed and logged like any other. The same `request` placed before the Respond, or in a ticket with no Respond, is refused when you register, since the call would then run inside the request it is answering (see [URL and address rules](/tickets/actions.md#url-and-address-rules)). Open the start link once in a browser to start it; switch the ticket off (the switch at the top of the ticket, or `disable` from the MCP server) to stop it, and the round that was waiting is skipped and logged as a failed row with `skipped: disabled`.

`{ "key": "secret", "operator": "=", "value": "k7Qw2ZpL9xVb4TnR8sYc" }` is the lock on the link. The value is a long random string you make up for this ticket, letters and digits starting with a letter; it is not one of your Secret Keys. The start link carries it:

```
https://eu73.skapi.dev/tg/eu73kXm2PqA9vLb4Hs2d/poster?secret=k7Qw2ZpL9xVb4TnR8sYc
```

and `"params": { "secret": "${params[secret]}" }` on the self-call sends on the value the round was called with, so every round passes the same row. A ticket knows its own call by the `X-Skapi-Ticket` header, which anyone can send: without this row, somebody who has the link could send that header, make calls wait in the ticket's line, and spend your queued runs. With it, a call that has no `secret` or a wrong one fails the condition with `CONDITION_FAILED`, whatever headers it sends. The condition is checked before the line, so that call spends none of your queued runs and joins no line; it only shows in the Log tab as a failed row. Keep the start link private: whoever has it can start the loop.

`"at": "${ticket[timestamp]}"` is the time the call that started the round arrived, half an hour before the post; the record's own `uploaded` is when it was posted.

The rounds land on whole minutes: a delay is rounded to the nearest `:00`, so a loop started at 10:00 runs at 10:30, 11:00 and so on, however many seconds each round takes (see [Going on later](/tickets/actions.md#going-on-later-queued-runs)).

`"concurrency": 1` is part of the recipe. One slot means one round in flight at a time: the waiting round holds it, so the loop can never run twice at once, and a second click on the link while it runs is refused with `TICKET_BUSY` instead of starting a second copy of the loop. The self-call at the end of each round finds the slot still taken by the round making it, waits in the line, and starts the moment that round is over. **When full** has no effect on a ticket that calls itself: its own next round always waits and everyone else is always refused, so there is nothing to set there. See [One at a time: concurrency](/tickets/introduction.md#one-at-a-time-concurrency).

A round that calls an API with a key of yours names the key in `secretName` ([Sending a Secret Key](/tickets/actions.md#sending-a-secret-key)). Give that key the **Access** **Tickets and admins only (99)**, as [A Key Only Your Tickets Use](/api-bridge/client-secret-request.md#a-key-only-your-tickets-use) explains.

Do not register a ticket like this without the setting. Without a concurrency limit every extra call to its link (a second click, a browser prefetch, a webhook retry, a crawler) starts another copy of the loop, each copy re-queues itself forever, and the copies multiply their records, API calls and queued runs until the ticket is switched off. See [Closed loops](/tickets/introduction.md#one-at-a-time-concurrency).

Each round is one queued ticket run against the plan's month, two with Concurrency 1 (the waiting round, and the self-call's place in the line): 48 rounds a day, about 1,440 a month, or about 2,880 with the setting. On Trial, whose month holds 100, the loop stops at the figure with `QUOTA_EXCEEDED` at the Respond (or at the self-call's entry into the line) and the dashboard shows the banner; Standard holds 10,000 and Premium 100,000 before overage. A round with no wait (`"resume": "0m"`) is not a timer: each round is still a queued run against the month's figure, and the rounds follow one another as fast as the queue starts them, so the figure is what ends the loop. A `request` to itself with no Respond before it cannot be registered at all.

## Walking a List

A chain has no loop, but a ticket that calls itself can walk a list one item per round. It works with any API that hands a list out one item at a time: `limit=1`, and a cursor that says where to go on. Each round reads one item, handles it, and calls the ticket's own link with the next cursor.

```json
{
  "ticket_id": "walk",
  "description": "Handles the items of a list, one per round",
  "concurrency": 1,
  "condition": {
    "method": "GET",
    "params": [
      { "key": "secret", "operator": "=", "value": "k7Qw2ZpL9xVb4TnR8sYc" },
      { "key": "cursor", "operator": "=", "setValueWhenMatch": "" },
      { "key": "cursor", "operator": "!=" }
    ]
  },
  "actions": [
    { "act": "respond", "exe": { "status": 200, "body": { "ok": true }, "resume": "0m" } },
    {
      "act": "request",
      "exe": {
        "method": "GET",
        "url": "https://api.example.com/items",
        "params": { "limit": 1, "cursor": "${params[cursor]}" },
        "actions": [
          {
            "act": "check_answer",
            "exe": {
              "response": [
                { "key": "body[items][0][id]", "operator": "!=", "placeholder": "ITEM" }
              ]
            }
          },
          {
            "act": "request",
            "exe": {
              "method": "POST",
              "url": "https://api.example.com/handle",
              "headers": { "Content-Type": "application/json" },
              "data": { "id": "${placeholder[ITEM]}", "item": "${response[body][items][0]}" }
            }
          },
          {
            "act": "check_answer",
            "exe": {
              "response": [
                { "key": "body[next]", "operator": ">", "value": "" }
              ]
            }
          },
          {
            "act": "request",
            "exe": {
              "method": "GET",
              "url": "https://eu73.skapi.dev/tg/eu73kXm2PqA9vLb4Hs2d/walk",
              "params": { "secret": "${params[secret]}", "cursor": "${response[body][next]}" }
            }
          }
        ]
      }
    }
  ]
}
```

The API in this example answers `GET https://api.example.com/items?limit=1&cursor=...` with one item and the cursor of the next:

```json
{ "items": [{ "id": "itm_1", "name": "First" }], "next": "itm_1" }
```

and with `"next": null` on the last item. Open the ticket's GET link once in a browser, with `?secret=k7Qw2ZpL9xVb4TnR8sYc` on it, to start the walk.

### The secret row

`{ "key": "secret", "operator": "=", "value": "k7Qw2ZpL9xVb4TnR8sYc" }` is the lock on the link, as in [Repeating Every 30 Minutes](#repeating-every-30-minutes): a random string you make up, carried by the start link and sent on by the self-call. A call without it fails the condition, spends no queued run and joins no line.

### The cursor rows

`{ "key": "cursor", "operator": "=", "setValueWhenMatch": "" }` has an operator and no `value`, which compares with [`undefined`](/tickets/conditions.md#null-and-undefined): it matches when the link carries no `cursor`, and writes an empty one into the query. That is the first round, started by you. Without it `${params[cursor]}` would fail with `PATH_NOT_FOUND`, since a reference to a field that is not there does not resolve.

`{ "key": "cursor", "operator": "!=" }` is the other alternative on the same key: it passes when a `cursor` is there, which is every later round.

### The round

`"resume": "0m"`. The Respond answers the caller and the rest runs at once as a queued run. It is also what allows the call to the ticket's own link further down (see [URL and address rules](/tickets/actions.md#url-and-address-rules)).

`"params": { "limit": 1, "cursor": "${params[cursor]}" }` asks the API for one item, from the cursor this round was called with.

`{ "key": "body[items][0][id]", "operator": "!=", "placeholder": "ITEM" }` passes when the answer holds an item, and captures its id. On an empty list it fails, and the walk ends.

The `request` to `https://api.example.com/handle` is the work done for each item: replace it with your own actions. Inside the first `request`'s Then chain `${response}` is still the list's answer, so `${response[body][items][0]}` sends the whole item.

`{ "key": "body[next]", "operator": ">", "value": "" }` passes while the API names a next cursor. An ordering operator never passes on `null`, so the last item stops here.

The last `request` calls the ticket's own GET link with `cursor` set to `${response[body][next]}` and the `secret` this round was called with, and the next round starts.

### How it ends

The round that finds no next cursor, or no item, fails its Check answer with `CONDITION_FAILED`, so no call to the link is made and the walk is over. **The last round of every walk is a failed row in the Log tab, by design**: a chain has no way to stop quietly, and a failed check is what keeps the self-call from running. The item of that round was still handled, since its `request` ran before the check.

If the `request` that handles an item fails, the round stops there and so does the walk. Give it `"retry": true` when the walk must survive a slow answer.

### Things to know about a walk

- **`"concurrency": 1` is part of the recipe**, as in [Repeating Every 30 Minutes](#repeating-every-30-minutes): one walk at a time, and a second click on the link is refused with `TICKET_BUSY`. Whoever has the start link, `secret` included, can start a walk while none is running, so keep it private.
- **Each round is two queued ticket runs** against the plan's month: the run after the Respond, and the self-call's place in the line. A list of 1,000 items is about 2,000 queued runs. On Trial, whose month holds 100, a walk stops after about 50 items with `QUOTA_EXCEEDED`.
- **A cursor in a link can change shape.** Query string values are JSON-parsed when they parse, so a cursor of `1` arrives as the number `1`, and `true`, `null` or `1e5` arrive as something other than the text the API sent. For a cursor you do not control, call the POST link with a JSON body instead: make the condition `"method": "POST"` with the `secret` row and the two `cursor` rows under `body`, read `${body[cursor]}`, and end the round with

  ```json
  {
    "act": "request",
    "exe": {
      "method": "POST",
      "url": "https://eu73.skapi.dev/tp/eu73kXm2PqA9vLb4Hs2d/walk",
      "headers": { "Content-Type": "application/json" },
      "data": { "secret": "${body[secret]}", "cursor": "${response[body][next]}" }
    }
  }
  ```

  A JSON body keeps every value as it was sent. Start that walk with a POST of the JSON body `{ "secret": "k7Qw2ZpL9xVb4TnR8sYc" }` instead of opening a link.
- **An API that refuses an empty cursor** on the first page needs the first cursor from you: start the walk with `&cursor=<the first cursor>` added to the start link.
- **An array inside one request body cannot be walked.** When a webhook's body holds a list, such as `items: [...]`, of a length you do not know, no reference can pick "the next item": a reference cannot hold another reference, and nothing can hand "the rest" to the next round. Only fixed places can be read, `${body[items][0]}`, `${body[items][1]}` and so on, and the first one that is not there fails with `PATH_NOT_FOUND`. Ask the sender's API for the list one item at a time instead, as this ticket does.

## Polling for New Items

A ticket that keeps asking an API for new events: it handles them one after another while there are any, and asks again five minutes later when there are none. It is [Walking a List](#walking-a-list) with two changes: the place it has reached travels with every call, and an empty round calls the link again instead of ending the loop.

```json
{
  "ticket_id": "poll",
  "description": "Handles new events, and checks again every 5 minutes",
  "concurrency": 1,
  "condition": {
    "method": "GET",
    "params": [
      { "key": "secret", "operator": "=", "value": "k7Qw2ZpL9xVb4TnR8sYc" },
      { "key": "since", "operator": "=", "setValueWhenMatch": "0" },
      { "key": "since", "operator": "!=" },
      { "key": "wait", "operator": "=", "setValueWhenMatch": "0m" },
      { "key": "wait", "operator": "!=" }
    ]
  },
  "actions": [
    { "act": "respond", "exe": { "status": 200, "body": { "ok": true }, "resume": "${params[wait]}" } },
    {
      "act": "request",
      "exe": {
        "method": "GET",
        "url": "https://api.example.com/events",
        "params": { "limit": 1, "since": "${params[since]}" },
        "actions": [
          {
            "act": "check_answer",
            "exe": {
              "response": [
                { "key": "body[events][0][id]", "operator": "!=", "placeholder": "EVENT" }
              ]
            },
            "err": [
              {
                "act": "request",
                "exe": {
                  "method": "GET",
                  "url": "https://eu73.skapi.dev/tg/eu73kXm2PqA9vLb4Hs2d/poll",
                  "params": { "secret": "${params[secret]}", "since": "${params[since]}", "wait": "5m" }
                }
              }
            ]
          },
          {
            "act": "request",
            "exe": {
              "method": "POST",
              "url": "https://api.example.com/handle",
              "headers": { "Content-Type": "application/json" },
              "data": { "id": "${placeholder[EVENT]}" }
            },
            "retry": true
          },
          {
            "act": "request",
            "exe": {
              "method": "GET",
              "url": "https://eu73.skapi.dev/tg/eu73kXm2PqA9vLb4Hs2d/poll",
              "params": { "secret": "${params[secret]}", "since": "${response[body][events][0][ts]}", "wait": "0m" }
            }
          }
        ]
      }
    }
  ]
}
```

The API in this example answers `GET https://api.example.com/events?limit=1&since=...` with the oldest event after `since`, or an empty list:

```json
{ "events": [{ "id": "evt_7", "ts": 1791532099 }] }
```

Open the ticket's GET link once in a browser, with `?secret=k7Qw2ZpL9xVb4TnR8sYc` on it, to start it, and switch the ticket off to stop it.

### What travels with each call

A ticket keeps nothing between rounds, so what the next round must know goes into the call that starts it:

- **`secret`** is the lock on the link, as in [Repeating Every 30 Minutes](#repeating-every-30-minutes): the first condition row requires it, and both self-calls send on the value the round was called with. A call without it fails the condition, spends no queued run and joins no line.
- **`since`** is the place the loop has reached. A round that handled an event calls the link with that event's `ts`; a round that found nothing passes on the `since` it was called with.
- **`wait`** is how long the next round waits before it asks. `"resume": "${params[wait]}"` is a [reference in `resume`](/tickets/actions.md#after-the-answer-resume): `0m` after an event, so the events that are waiting are handled one right after another, and `5m` after an empty round.

The four rows on `since` and `wait` give both a value on the first round, the way `cursor` gets one in [Walking a List](#the-cursor-rows): a link without `since` starts from `0`, and one without `wait` does not wait.

### An empty round

When the API answers with no event, the Check answer fails. Its own `err` chain then calls the link with the same `since` and `"wait": "5m"`, and the next round answers and waits five minutes before it asks again. The self-call is accepted in an error chain because the Respond at the top of the ticket comes before it.

**Every empty round is a failed row in the Log tab, by design**, with `CONDITION_FAILED`: an error chain cannot make its action succeed. The loop goes on all the same.

### Things to know about polling

- **Each round is two queued ticket runs**, the empty ones included: twelve empty rounds an hour are about 17,000 queued runs a month, more than Standard's 10,000. Wait longer between empty rounds where you can: `"wait": "1h"` is about 1,400 a month.
- **A failed handler stops the loop.** When the `request` that handles an event fails, neither self-call runs. `"retry": true` tries it again first.
- **`since` in a link is JSON-parsed** like any query value: a number arrives as a number, which is what this API takes back. For a value that must stay text, call the POST link with a JSON body, as described under [Walking a List](#things-to-know-about-a-walk).
- **`"concurrency": 1`** keeps a second copy of the loop from starting; see [Repeating Every 30 Minutes](#repeating-every-30-minutes).
- **An API that needs a key or a login.** Save it as a Secret Key, name it in the `request`'s `secretName`, and give it the **Access** **Tickets and admins only (99)**. At a lower access group, a signed-in user of your project could send the key to its Destinations with `forwardRequest()` and read the answer: a login endpoint that answers with a session token would hand them the bot's account. On a project that only runs bots, also keep **Allow Signup** and **Anonymous Login** off. See [A Key Only Your Tickets Use](/api-bridge/client-secret-request.md#a-key-only-your-tickets-use).

## When a Record Is Created

Every order in the `orders` table should get a receipt, wherever the order came from: the [payment webhook](#a-payment-webhook) above, an admin of your app, or you in the dashboard. Instead of adding the e-mail to each of those, this ticket runs by itself whenever a record is created in the table. It has no endpoint and nothing calls it.

```json
{
  "ticket_id": "order-receipt",
  "description": "A receipt and a notification for every new order",
  "condition": {
    "event": {
      "type": "record_created",
      "table": "orders"
    },
    "body": [
      {
        "key": "table[access_group]",
        "operator": "=",
        "value": "admin"
      },
      {
        "key": "index[name]",
        "operator": "=",
        "value": "buyer"
      },
      {
        "key": "index[value]",
        "placeholder": "BUYER"
      }
    ]
  },
  "actions": [
    {
      "act": "send_email",
      "exe": {
        "template": "4f1c9e2b7a8d3c6e5b0f1a2d3e4c5b6a",
        "user_id": "${placeholder[BUYER]}",
        "placeholders": {
          "payment": "${body[data][payment]}",
          "amount": "${body[data][amount]}"
        }
      },
      "retry": true
    },
    {
      "act": "send_notification",
      "exe": {
        "user_id": "${placeholder[BUYER]}",
        "title": "Thank you for your order",
        "body": "We received payment ${body[data][payment]}."
      }
    }
  ]
}
```

The record it reacts to is the one the payment webhook posts. In an event run, that record is `${body}`:

```json
{
  "record_id": "9x2K4mQ1pL8vB3nR6tW5yZ0cA7dF",
  "user_id": "f2b6c9e1-3a4d-4c8b-9e0f-1a2b3c4d5e6f",
  "table": { "name": "orders", "access_group": "admin" },
  "unique_id": "order-pay_a1B2c3",
  "index": { "name": "buyer", "value": "5b0f9c2e-7d31-4a8e-9f6b-2c4d1e8a7b30" },
  "data": { "payment": "pay_a1B2c3", "amount": 4200, "country": "KR", "note": "paid via card" }
}
```

(The other keys of a record, such as `uploaded` and `ip`, are left out here. See [What an event run reads](/tickets/conditions.md#what-an-event-run-reads).)

### The condition

`"event": { "type": "record_created", "table": "orders" }` is what makes this an event ticket. On the dashboard it is **Runs on**: **A record is created**, with **Table** `orders`. The ticket runs once for each record created in a table of that name, a moment after the record exists. Updating or deleting a record does not run it.

`"table[access_group]"` `=` `"admin"`. The event names the table by its name alone, and a table of the same name can exist in more than one access group. Anyone may post into a public `orders` table. This row keeps the ticket to the `admin` one, where only you and your admins can write, so what the record says can be trusted. Without it, a visitor could post a record that names any user as the buyer.

`"index[name]"` `=` `"buyer"` and the capture row on `"index[value]"`. The webhook stored the buyer's user id as the record's index. The first row passes only for a record indexed that way, and the second captures the id as `BUYER`. A record in the table that has no such index does not pass, and then nothing runs, nothing is counted and nothing is logged.

### The actions

`"user_id": "${placeholder[BUYER]}"` on the `send_email`. The e-mail goes to that user's own verified address, which the ticket never sees. A buyer with no verified address gets nothing, and the chain goes on. See [Sending to a user](/tickets/actions.md#sending-to-a-user). The template is a [custom e-mail](/email/email-templates.md#custom-e-mails) of your project, and its `${payment}` and `${amount}` placeholders are filled from the record's data.

The `send_notification` sends a [notification](/notification/send-notifications.md) to the devices the buyer registered. A buyer with none gets nothing.

There is no Respond: nobody is waiting for an answer.

### Things to know

- **This ticket may not post a record.** Registration refuses a `post_record` in a ticket that runs on `record_created`, because the record it posts could start the ticket again. It also refuses a `request` to a ticket URL of your own project. To write something down from an event, call your own server, or use a ticket that runs on a request.
- **The uploader is not the buyer here.** `${body[user_id]}` is who uploaded the record, which is you, the project owner, since the webhook ticket posted it. That is why the buyer comes from the index. A record your users post themselves carries their own id in `user_id`, and `${user[...]}` reads their account.
- **A private record arrives without its data.** If `orders` were a private table, `${body[data]}` would be `null` and `${params[data_private]}` would be `true`. Keep what the ticket needs in the index or the tags, or read the record with a [`get_records`](/tickets/actions.md#getr-read-records) that names `"user_id": "${body[user_id]}"`.
- **Each run is one queued ticket run** of the month. The Log tab lists the runs with the record's id in place of a caller.
- **It may run twice.** In rare cases an event is delivered again. A second receipt is harmless; an action that must not repeat needs its own guard on the receiving side.

## When a User Signs Up

Your colleagues sign up in the same app as your customers. Anyone who signs up with a confirmed address at your company's domain should get staff access, and you should hear about it, without an admin granting each one by hand. This ticket runs once for every new account and acts only on those.

A greeting for every new member needs no ticket: the **Welcome** template on the `Automated Emails` page is sent at each new member's first login. See [Automated Emails](/email/email-templates.md).

```json
{
  "ticket_id": "staff-access",
  "description": "Staff access for new members at @example.com, and a note to the owner",
  "condition": {
    "event": {
      "type": "user_created"
    },
    "body": [
      {
        "key": "email_verified",
        "operator": "=",
        "value": true
      },
      {
        "key": "email",
        "operator": "<=",
        "value": "@example.com"
      }
    ]
  },
  "actions": [
    {
      "act": "set_access_group",
      "exe": {
        "group": 5,
        "user_id": "${body[user_id]}"
      },
      "retry": true
    },
    {
      "act": "send_email",
      "exe": {
        "template": "7c2e9a4b1d8f3e6a5b0c1d2e3f4a5b6c",
        "to": "owner@example.com",
        "placeholders": {
          "member": "${body[name]}",
          "member_email": "${body[email]}"
        }
      }
    }
  ]
}
```

In this run `${body}` is the new user:

```json
{
  "user_id": "5b0f9c2e-7d31-4a8e-9f6b-2c4d1e8a7b30",
  "email": "ada@example.com",
  "email_verified": true,
  "name": "Ada",
  "locale": "US",
  "access_group": 1,
  "approved": "by_skapi:approved:1796973665000",
  "timestamp": 1796973665000,
  "anonymous": false
}
```

### The condition

`"event": { "type": "user_created" }`. On the dashboard: **Runs on**, **A user is created**. The ticket runs when the account first appears among your project's users, which is at its **first login**, or when an admin creates it. Someone who signed up and never logged in has not run it yet.

`"email_verified"` `=` `true`. Only a confirmed address counts. Without this row, anyone could sign up with an address at your domain that they do not own, and get staff access. Turn on [signup confirmation](/authentication/signup-confirmation.md): the first login then comes after the address is confirmed, so the row passes. Without it, a colleague who confirms the address later has already passed the event, stays in access group 1, and needs a grant from an admin.

`"email"` `<=` `"@example.com"`. On text, `<=` is **ends with** (see [Operators and Rows](/tickets/conditions.md#operators-and-rows)). The `@` in the value keeps out look-alike domains such as `ada@notexample.com`. [Anonymous accounts](/authentication/anonymous-login.md), which run the event too, have no address and never pass.

An account that does not pass runs nothing, costs nothing and is not logged.

### The actions

`set_access_group` moves the new member to access group `5`, which opens the records your app posts for access group 5 and above. Setting the group a user already has changes nothing, so a repeated event does no harm here. See [`set_access_group`](/tickets/actions.md#acsg-set-the-access-group-of-a-user).

The `send_email` sends a note to your own address. It is a literal address, so nobody else can choose where the note goes. `member` and `member_email` fill the template's own `${member}` and `${member_email}` placeholders. Should the event be delivered again, which is rare, you get a second note.

### Things to know

- **`${user}` is the new user too.** `${user[email]}` and `${body[email]}` read the same address, and a `user` row in the condition reads the same account.
- **A `user_created` ticket may post records**, unlike one that runs on `record_created`: creating a record never creates a user, so nothing loops. A `post_record` with `"user_id": "${body[user_id]}"` posts a record as the new user, such as a starter profile they can edit later.
- **Only creation.** Nothing runs when a user verifies an address later, changes a profile or is deleted.
- **Each run is one queued ticket run** of the month, and the Log tab lists the runs with the user's id. The run's log row holds what the run read, the e-mail address included.

## Answering E-mails Sent to Your Project

Customers write to your support address. Every e-mail goes to an AI model, which drafts an answer; the ticket sends it back in the same conversation, so it shows in the customer's mailbox under their own e-mail. A question the model should not answer alone is left for you.

```json
{
  "ticket_id": "support-reply",
  "description": "Answer each e-mail sent to the support address",
  "condition": {
    "event": {
      "type": "email_received"
    }
  },
  "actions": [
    {
      "act": "request",
      "exe": {
        "url": "https://ai.example.com/v1/answer",
        "method": "POST",
        "secretName": "ai_api_key",
        "headers": {
          "Authorization": "Bearer ${CLIENT_SECRET}",
          "content-type": "application/json"
        },
        "data": {
          "prompt": "You answer customer e-mails for a shop. Answer as JSON: {\"reply\": the answer to send, \"needs_human\": true when a person should answer}. From: ${body[from_name]}. Subject: ${body[subject]}. E-mail: ${body[text]}"
        },
        "actions": [
          {
            "act": "convert",
            "exe": {
              "value": "${response[body][text]}",
              "to": "value_from_json",
              "actions": [
                {
                  "act": "check_answer",
                  "exe": {
                    "response": [
                      {
                        "key": "needs_human",
                        "operator": "=",
                        "value": false
                      }
                    ]
                  }
                },
                {
                  "act": "send_email",
                  "exe": {
                    "template": "9a3d5e7f1b2c4d6e8f0a1b2c3d4e5f6a",
                    "to": "${body[from_address]}",
                    "in_reply_to": "${body[message_id]}",
                    "references": "${body[references]} ${body[message_id]}",
                    "placeholders": {
                      "subject": "${body[subject]}",
                      "reply": "${response[reply]}"
                    }
                  }
                }
              ]
            }
          }
        ]
      },
      "retry": true
    }
  ]
}
```

In this run `${body}` is the e-mail:

```json
{
  "from_address": "ada@example.com",
  "from_name": "Ada",
  "to": "support@mail.skapi.com",
  "cc": "",
  "subject": "Where is my order?",
  "text": "Hello, my order 1234 has not arrived yet. Can you check?",
  "date": "2026-12-13T10:00:00.000Z",
  "message_id": "<a1b2c3@example.com>",
  "in_reply_to": "",
  "references": "",
  "attachments": [],
  "spf": "PASS",
  "dkim": "PASS",
  "dmarc": "PASS",
  "envelope_from": "bounce-7@mail.example.com"
}
```

### Before you register

- **An email alias.** Register one in your project's `Settings` page, here `support`. E-mails sent to `support@mail.skapi.com` start the ticket. The replies go out from the same address.
- **A [custom e-mail template](/email/email-templates.md#custom-e-mails)** with the subject `Re: ${subject}` and a body that holds `${reply}`. Its ID goes in `template`.
- **A [Secret Key](/api-bridge/client-secret-request.md#registering-secret-keys)** named `ai_api_key`, the AI provider's key, with the Destinations `https://ai.example.com` and the **Access** **Tickets and admins only (99)**. Only the ticket sends it; at a lower access group any signed-in user could send it to the AI provider with `forwardRequest()` and spend your credit. A project that has no users of its own can also turn off **Allow Signup** and **Anonymous Login** in its Settings.

### The condition

`"event": { "type": "email_received" }`. On the dashboard: **Runs on**, **An e-mail comes to the project's alias**. The ticket runs once for each e-mail that reaches the alias. Spam, e-mails from `mail.skapi.com` addresses, and replies a program wrote by itself, such as an out-of-office reply, are dropped before any ticket, so the ticket's own answer cannot start it again. The answer itself carries `Auto-Submitted: auto-replied`, so the customer's out-of-office reply does not answer it either. See [An e-mail to your project](/tickets/conditions.md#an-e-mail-to-your-project).

### The actions

The `request` sends the e-mail's text to the model. `${body[text]}` is the whole text, however long; an HTML-only e-mail arrives as plain text. The model must answer within 10 seconds, the default timeout of a `request`; a slower answer fails the run with `REQUEST_FAILED` and `reason: "timeout"`. `"retry": true` tries the call again (each try is a new call, which the provider may charge for). For a slow model add `"timeout": 60`, or up to 300 seconds, to the `request` ([A slow API](/tickets/actions.md#a-slow-api-timeout)); an e-mail run is an event run, which has 300 seconds in all.

The `convert` parses the JSON the model answers ([Reading the JSON an AI model answers](/tickets/actions.md#reading-the-json-an-ai-model-answers)). The Check answer goes on only when `needs_human` is `false`; otherwise the chain stops, nothing is sent, and the Log tab shows the run as failed with `CONDITION_FAILED`, which is your list of e-mails to answer yourself.

The `send_email` goes to the sender. `"in_reply_to": "${body[message_id]}"` and `"references"` put the answer in the customer's conversation, and the template's subject `Re: ${subject}` reads `Re: Where is my order?`. See [`send_email`](/tickets/actions.md#mail-send-an-e-mail).

### Answering the e-mails of an existing mailbox

Your customers may already write to an address of your own, such as `help@example.com`. Set that mailbox to forward every e-mail to `support@mail.skapi.com`, in its forwarding settings. Most mail services first send a confirmation code to the new forwarding address: that e-mail starts the ticket like any other, so open the ticket's **Log** tab, find the run, and read the code in its `text`. Enter it in your mail service to confirm the forward. The ticket answers that e-mail as well; the answer goes to the mail service's sending address, which does nothing with it.

A forwarded e-mail keeps its sender: `${body[from_address]}` is still the customer, and the reply goes to them.

Only after the forward is confirmed, keep the ticket to the senders you mean. For example, when only your clients at `example.com` write to that mailbox, add a `body` row on the sender:

```json
"body": [
  {
    "key": "from_address",
    "operator": "<=",
    "value": "@example.com"
  }
]
```

`<=` on text is "ends with", and it compares letters exactly: `Ada@Example.com` does not end with `@example.com`. An e-mail from any other address then runs nothing, costs nothing and is not logged; that is also why the row comes after the confirmation code, which comes from your mail service's own address. To keep out someone who writes a client's address as theirs, add a `dmarc` row as well ([Keeping out a forged sender](/tickets/conditions.md#an-e-mail-to-your-project)), once the Log tab shows that forwarded e-mails pass it.

### Things to know

- **Anyone can write to the alias.** Each e-mail that passes the condition is one queued ticket run of the month, plus what its actions use: the e-mail send and the AI provider's own charges. A `body` row on `from_address` keeps out the senders you do not mean. It reads the address the e-mail says it is from, which a sender can write as they like: it does not stop someone who pretends to be one of your senders, and the reply then goes to the address they wrote, a person who never wrote to you.
- **The e-mail is not kept.** Skapi hands it to the ticket and deletes it. The run's log row holds what the run read, the e-mail's text included (cut when long), for as long as your plan keeps logs.
- **Attachments** arrive as their names, sizes and types only.
- **It may run twice.** In rare cases an e-mail is delivered again; a second delivery of the same e-mail is recognised and runs nothing, but this is not a promise.
