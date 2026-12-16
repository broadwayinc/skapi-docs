# Conditions and Placeholders

A ticket's **condition** says what an incoming request must look like. When it fails, the consumption stops before any action runs, and the answer names the first thing that did not match. While it runs, it can also **capture** values from the request into **placeholders** for the actions to use.

The condition is one object. Every key is optional, and an empty condition passes every request:

```ts
{
    event?: { type: "record_created", table: string } | { type: "user_created" } | { type: "email_received" }, // run on an event instead of on a request; see Event
    return200?: boolean,                 // answer 200 even when the consumption fails (webhook friendly)
    method?: "GET" | "POST",             // absent = both allowed
    signature?:  { secretName, header, algorithm?, encoding?, separator?, parts?, signed?, timestamp?, tolerance?, secret_encoding?, secret_prefix? }, // an HMAC of the request
    ip?:         { operator, value: string | string[] },
    user_agent?: { operator, value: string | string[] },
    headers?: [ { key, operator, value } ],                                  // key = header name, matched case-insensitively
    body?:    [ { key, operator?, value?, setValueWhenMatch?, placeholder? } ], // rows against the POST body; key = a path in it ("data" is the old name, still accepted)
    params?:  [ { key, operator?, value?, setValueWhenMatch?, placeholder? } ], // rows against the query string, on GET and POST
    user?:    [ { key, operator, value } ],                                  // consumeTicket() with auth: true only: the consumer's attributes
    record_access?: string               // consumeTicket() with auth: true only: a record the consumer must own or have been granted
}
```

A ticket with [`event`](#event) is not called at all: it runs when a record is created in a table, or when a user is created, and its `body` and `user` rows read that record or that user.

## The Condition in the Dashboard

Open a ticket on the **Tickets** page and scroll to **Condition**. Every key of the object above is one part of the form, and a part you leave empty is not checked.

![The Condition section of a ticket in the dashboard: Signature with its secret key, header, algorithm and encoding, the Allowed IPs and User agent matchers, a Headers row, three Body rows with capture only and placeholder fields, and the Query string, User and Record access parts](/screenshots/tickets-conditions.webp)

*The Condition section of a payment webhook ticket. The Body rows check the event type, capture the order id and the buyer as placeholders, and require a positive amount.*

- **Signature**: pick the **Secret key** that holds the sender's signing secret (a key from the Secret Keys page; **None** turns the check off), type the **Signature header** the sender writes, and pick the **Algorithm** and the **Signature encoding**. **[Show advanced]** opens the header separator, header parts, signed payload template, timestamp template, tolerance, secret encoding and secret prefix. See [Signature](#signature).
- **Allowed IPs** and **User agent**: one operator and a list of values. **[+ Add another]** adds a value, and the part passes when any value matches.
- **Headers**: one row per header name, with an operator, a value type and a value. Every header listed must match.
- **Body** and **Query string**: the `body` and `params` rows. A row is a key path, an operator, a value type and a value. Choosing **capture only** as the operator makes a [capture-only row](#match-rows-and-capture-rows); a match row can also carry **replace with** (`setValueWhenMatch`) and a **placeholder** name. **[+ Add row]** adds a row. On a GET ticket the Body part collapses, because a GET has no body.
- **User**: rows against the consumer's account, such as `access_group`, read on `consumeTicket()` calls with `auth: true`.
- **Record access**: the id of a record the consumer must own or be granted, checked on `consumeTicket()` calls with `auth: true`.

A ticket whose **Runs on** (in the **Ticket** section) is an event shows only **Body** and **User** here: the other parts read a request, and an event has none. See [Event](#event).

The operator list reads differently with the value type: on text, `>=` is **starts with** and `<=` is **ends with**; on a number they are **at least** and **at most**. A `${ }` typed into a row value is compared as text, never filled in, and the form says so under the row.

## How Each Part Decides

The parts are evaluated in this order: `method`, `signature`, `ip`, `user_agent`, `headers`, `body`, `params`, `user`, `record_access`. The **first part that fails** stops the consumption and is the one reported; the parts after it are not evaluated. A part that is empty or absent is not checked.

| part | passes when | empty or absent |
|---|---|---|
| `method` | the request uses that method | both methods pass |
| `signature` | the HMAC verifies | no signature check |
| `ip` | the caller's IP address matches **any** listed value | every address passes |
| `user_agent` | the caller's user agent matches **any** listed value | not checked |
| `headers` | **every** header listed is sent and matches | not checked |
| `body` | **every** key listed in the POST body passes | not checked |
| `params` | **every** key listed in the query string passes | not checked |
| `user` | **every** key listed passes, read from the consumer's account (`consumeTicket()` with `auth: true`) | not checked |
| `record_access` | the consumer (`consumeTicket()` with `auth: true`) owns the record or holds a grant on it | not checked |

`headers`, `body`, `params` and `user` share one rule for their rows, described below: rows on the same key are alternatives, every different key must pass, and a missing field is a mismatch.

`return200` never decides whether a ticket fails. It only changes the HTTP status a failure is answered with. See [`return200` and `method`](#return200-and-method).

:::warning `user` and `record_access` work only with `consumeTicket()` and `auth: true`
They read the account of the user who consumes the ticket, so they only pass for an app user of this project calling [`consumeTicket()`](/api-reference/tickets/README.md#consumeticket) with `auth: true`, the one call that carries a user. A third-party webhook has no session, and neither has a call made any other way: a ticket that uses either of them **always fails for webhooks**, with `AUTH_REQUIRED`.
:::

## Operators and Rows

`operator` is one of `=`, `!=`, `>`, `>=`, `<`, `<=`. The word forms `eq`, `ne`, `gt`, `gte`, `lt`, `lte` are accepted and stored as the symbols.

| operator | on two strings | on two numbers | anything else |
|---|---|---|---|
| `=` | the same text | the same number | the same value, compared strictly |
| `!=` | different text | a different number | a different value, compared strictly |
| `>=` | **starts with** | greater than or equal | never passes |
| `<=` | **ends with** | less than or equal | never passes |
| `>` | after, in character order | greater than | never passes |
| `<` | before, in character order | less than | never passes |

- `=` and `!=` compare strictly, as JavaScript's `===` does: the number `1` is not the text `"1"`, and `true` is not `1`.
- The ordering operators compare two strings or two numbers. A string against a number, a boolean, `null` or a missing field never passes, and is never an error.
- A field the request does not carry fails every operator, `!=` included, unless the row compares with `null` or `undefined` (see [below](#null-and-undefined)).
- `value` may be a list. With `=` and the ordering operators the row passes when **any** member matches. With `!=` it passes when the field is **none** of them. See [Lists, objects and arrays](#lists-objects-and-arrays).

```json
"ip": { "operator": "!=", "value": ["203.0.113.7", "198.51.100.23"] }
```

This one lets every address through except those two.

### Rows on the same key

Rows in `headers`, `body`, `params` and `user` combine by key. Rows with the **same** `key` are alternatives: one of them matching satisfies that key. Rows with **different** keys must all be satisfied.

```json
"body": [
  {
    "key": "type",
    "operator": "=",
    "value": "payment.completed"
  },
  {
    "key": "type",
    "operator": "=",
    "value": "payment.captured"
  },
  {
    "key": "amount",
    "operator": ">",
    "value": 100
  }
]
```

Here `type` may be either event, **and** `amount` must be above `100` as well. A body without `amount` fails on `amount`: a field that is not there does not match.

When a key is not satisfied, the answer is `CONDITION_FAILED` with the part in `detail.field` and every key that failed in `detail.keys`, such as `{ "field": "body", "keys": ["amount"] }`.

**Rows run in order, and every one of them is read.** On one key, the first match row that matches wins: its `setValueWhenMatch` replaces the value, in the data itself wherever the field's parent is there, and its `placeholder` captures the result. That is how rows give a missing field a default: `{ "key": "coupon", "operator": "=", "setValueWhenMatch": "none" }` matches a body without `coupon` (see [Null and undefined](#null-and-undefined)) and makes it read as `"coupon": "none"`, and a second row on the same key, `{ "key": "coupon", "operator": "!=" }`, lets a body that has a `coupon` through as it is. When even the parent is missing, such as `list[0][record_id]` of an empty `list`, only the placeholder gets the replacement. The remaining match rows on that key are **skipped without being evaluated**, so nothing is re-checked against the replaced value; the log marks them `skipped`. A later row on another key whose path runs through the replaced field reads the replacement, and so do the actions that follow. A capture-only row (a `placeholder` and no `operator`) is never skipped: it fills its placeholder whenever its path exists, and never fails. At the ticket's condition, keys and values are literal: `${...}` inside a row is plain text, never a reference. In a [Check answer action](/tickets/actions.md#cond-check-answer) the key stays literal, but `value` and `setValueWhenMatch` may reference the answer and the pool.

### Lists, objects and arrays

A row's `value` can be any JSON value. On the dashboard, pick the **JSON** type to enter one. How it is compared depends on its shape.

**A list at the top of `value` is a set of alternatives, not a value to compare.** The field is compared with each member on its own:

| row | passes when the field is |
|---|---|
| `status = ["paid", "complete"]` | `"paid"` or `"complete"` |
| `status != ["paid", "complete"]` | neither of them |
| `code >= ["ch_", "pi_"]` | text starting with `ch_` or with `pi_` |

**An object is compared whole.** `=` passes only when the field is an object with exactly the same keys, and every value is the same, compared strictly and all the way down. A field with an extra key, a missing key, or `1` where the row has `"1"` does not match. `!=` passes for any other value, and fails on a missing field like every operator. The ordering operators never pass on an object.

```json
"body": [
  {
    "key": "metadata",
    "operator": "=",
    "value": {
      "plan": "pro",
      "seats": 5
    }
  }
]
```

This passes for `{ "plan": "pro", "seats": 5 }` and for nothing else, not `{ "plan": "pro", "seats": "5" }` and not `{ "plan": "pro", "seats": 5, "trial": true }`. To check one value inside an object, write a row for its path instead, such as `metadata[plan] = "pro"`.

**To compare with a whole array, put it inside a list.** A top-level list is always read as alternatives, so `[1, 2]` means "`1` or `2`". Wrap the array to make it the one alternative: `[[1, 2]]` passes only when the field is the array `[1, 2]`, with the same members in the same order. `[[1, 2], [2, 1]]` accepts either order.

```json
"body": [
  {
    "key": "tags",
    "operator": "=",
    "value": [
      [
        "a",
        "b"
      ]
    ]
  }
]
```

**A list and rows on the same key.** For `=` and the ordering operators, one row with a list passes for the same requests as one row per member, since [rows on the same key](#rows-on-the-same-key) are alternatives too. They differ in two ways:

- **`!=`**: `status != ["paid", "complete"]` means none of them. Two rows, `status != "paid"` and `status != "complete"`, are alternatives, so every status passes one of them, and `"paid"` gets through. To exclude several values, use one row with a list.
- **Replacements and placeholders**: `setValueWhenMatch` and `placeholder` belong to a row. A list row gives every member the same replacement. Separate rows give each value its own, since the first row that matches sets its replacement, which makes a lookup table:

```json
"body": [
  {
    "key": "price",
    "operator": "=",
    "value": "price_basic",
    "setValueWhenMatch": 2,
    "placeholder": "GROUP"
  },
  {
    "key": "price",
    "operator": "=",
    "value": "price_pro",
    "setValueWhenMatch": 3,
    "placeholder": "GROUP"
  }
]
```

`${placeholder[GROUP]}` is `2` for the basic price and `3` for the pro price, and any other price fails the condition.

A list may hold `null` as a member, such as `[null, "none"]`. It cannot hold `undefined`, which JSON has no way to write: a row that checks for a missing field has no `value` key (see [Null and undefined](#null-and-undefined)). `ip` and `user_agent` lists must hold text only, or the ticket is refused when you register. A header's value is always text, so in a `headers` row only text members can match.

### Null and undefined

Rows of `body` and `params`, and the `response` rows of a [Check answer in a Then chain](/tickets/actions.md#then-on-every-action), can also compare with `null` and `undefined`, with their strict JavaScript meaning. A field that is not in the request is `undefined`, never `null`.

| row | passes when |
|---|---|
| `key = null` | the field is there and is `null` |
| `key != null` | anything else, a missing field included |
| `key = undefined` | the field is missing: "must be absent" |
| `key != undefined` | the field is there, `null` included: "must exist" |
| `>`, `>=`, `<`, `<=` with `null` or `undefined` | never |

In JSON, `null` is written as `"value": null`, and may also be a member of a value list, such as `[null, "none"]`. JSON has no `undefined`: a row with an `operator` and **no `value` key** compares with `undefined`, which is exactly what a JavaScript object with `value: undefined` becomes when it is sent. An `undefined` row takes a single value, never a list.

```json
"body": [
  {
    "key": "coupon",
    "operator": "="
  },
  {
    "key": "customer[email]",
    "operator": "!="
  }
]
```

The first row passes only when the body has no `coupon`. The second passes only when `customer[email]` is there. On the dashboard every value has an explicit type (text, number, true/false, null, undefined), so an `undefined` row never comes from a field left blank.

`= undefined` and `!= null` are the only rows a missing field can pass, because that is what they ask for. Against any other value a missing field is a mismatch, `!=` included.

`headers` and `user` rows always compare with a value: a row with `null`, or with no `value`, is refused when you register. `ip` and `user_agent` are not rows: a `null` or missing `value` there means no check, exactly like an empty list (see [IP, User Agent and Headers](#ip-user-agent-and-headers)).

## `return200` and `method`

`return200: true` answers HTTP 200 even when the consumption fails. The body still carries the error, so a caller that reads it knows what happened, but a webhook sender that retries on non-2xx answers stops retrying. It covers every failure raised once the ticket has been read, `TICKET_EXPIRED`, `TICKET_EXHAUSTED`, `USER_LIMIT_REACHED` and `ISSUER_CANNOT_CONSUME` included. `TICKET_DISABLED` and `EVENT_ONLY` are answered 400 whatever `return200` says, and `INTERNAL_ERROR` is always answered with 500. With `return200` a failed `signature` is also logged, so a wrong signing secret shows in the Log tab. See [`return200`](/tickets/errors.md#return200).

`method` restricts the ticket to GET or POST. A request with the other method is refused with `METHOD_NOT_ALLOWED` and `detail: { expected, received }`. When absent, both are allowed.

## Signature

`signature` verifies an HMAC that the sender computed over the request with a secret it shares with you. It is checked before anything else, over the **raw body as received**, never over a parsed or re-serialized copy. Every field is plain data, so any sender that signs with HMAC-SHA256, HMAC-SHA1 or HMAC-SHA512 can be described.

```json
"signature": {
  "secretName": "webhook_secret",
  "header": "x-signature",
  "separator": ",",
  "parts": [
    "t=${timestamp}",
    "v1=${signature}"
  ],
  "signed": "${timestamp}.${body}",
  "timestamp": "${timestamp}"
}
```

This one reads a header such as `x-signature: t=1757721600,v1=<hex>`, signs `<timestamp>.<raw body>` with HMAC-SHA256, and refuses a timestamp more than 300 seconds away from now.

On the dashboard, pick the key under **Secret key** and type the **Signature header**; `separator`, `parts` (one pattern per line), `signed`, `timestamp`, `tolerance`, `secret_encoding` and `secret_prefix` are under **Show advanced**. Leave Secret key at **None** and the header blank for no signature check.

| field | default | meaning |
|---|---|---|
| `secretName` | required | The **name** of a Secret Key of your project, never the secret itself. Save the sender's signing secret on the dashboard's **Secret Keys** page, the same store [`forwardRequest()`](/api-bridge/client-secret-request.md#registering-secret-keys) resolves `$CLIENT_SECRET` from, and write its name here. |
| `header` | required | The request header that carries the signature, matched case-insensitively. Up to 256 characters. |
| `algorithm` | `"sha256"` | The HMAC hash: `"sha256"`, `"sha1"` or `"sha512"`. |
| `encoding` | `"hex"` | How the signature in the header is written: `"hex"` or `"base64"`. |
| `separator` | none | Splits the header value into items, and each item is trimmed. 1 to 8 characters; a single space is allowed. Without it, the whole header value is one item. |
| `parts` | `["${signature}"]` | The patterns each item is matched against. See [Header parts](#header-parts). Up to 10 patterns of up to 256 characters each. |
| `signed` | `"${body}"` | A template of the bytes the sender signed. See [Tokens](#tokens). Up to 512 characters. |
| `timestamp` | none | A template that resolves to a unix time: seconds, or milliseconds when the number is above 10^12. Without it, no time check is made. Up to 512 characters. |
| `tolerance` | `300` | How many seconds the timestamp may be away from now, 1 to 86400. Only used with `timestamp`. |
| `secret_encoding` | `"raw"` | How the stored secret becomes the HMAC key: `"raw"` uses its text as is, `"base64"` and `"hex"` decode it. |
| `secret_prefix` | none | Text removed from the start of the stored secret before it is decoded. Up to 64 characters. |

### Header parts

Each pattern in `parts` is literal text with at most **one** capture, `${name}`, where the name uses letters, digits and `_`. Each header item is tried against the patterns in order, and the first pattern whose literal text before and after the capture fits the item captures the rest of it. Literal text is compared exactly, case included. An item that matches no pattern is ignored.

- `${signature}` captures a signature to compare. Several items may carry one, as happens while a sender rotates its secret; the request passes when any one of them matches.
- Any other name, such as `${timestamp}` or `${id}`, becomes a token for `signed` and `timestamp`. When several items capture the same name, the first one wins. `body` and `method` are built-in tokens and cannot be capture names.
- At least one pattern must capture `${signature}`. A request whose header yields no signature fails.

With `"separator": ","` and `"parts": ["t=${timestamp}", "v1=${signature}"]`, the header `t=1757721600,v1=5f2b,v1=9c0d` yields the token `timestamp` = `1757721600` and the two signature candidates `5f2b` and `9c0d`.

### Tokens

`signed` and `timestamp` are literal text in which these tokens are replaced:

| token | value |
|---|---|
| `${body}` | the raw request body, byte for byte as received |
| `${method}` | the HTTP method, upper case |
| `${header:Name}` | the value of the request header `Name`, matched case-insensitively. An absent header fails the verification |
| `${name}` | a capture from `parts` (not `${signature}`) |

Everything else is copied as is. A token that is none of these is refused when you register. These tokens belong to `signed` and `timestamp` only: they are not the [references](#templating) that actions use.

### How verification works

1. When `timestamp` is set, it is resolved and must be a whole number within `tolerance` seconds of now.
2. `signed` is resolved into the bytes to sign.
3. The key is the stored secret with `secret_prefix` removed, decoded according to `secret_encoding`.
4. The HMAC of the signed bytes is computed with `algorithm` and compared, in constant time, with every `${signature}` candidate decoded according to `encoding`. One match passes.

Anything that goes wrong on the way is a plain mismatch, never a server error: a missing header, no signature candidate, a timestamp that is not a number or is out of tolerance, a secret that does not decode, a candidate that is not valid hex or base64, or a `secretName` that names no key. They all fail the same way: `CONDITION_FAILED` with `detail: { "field": "signature" }`.

The key must exist when you register: a `secretName` that names no Secret Key is refused with `INVALID_PARAMETER`. If the key is deleted later, the condition fails on every consumption instead.

### Describing a sender

Look up three things in the sender's documentation: which header carries the signature and how its value is laid out, which bytes are signed, and how the signing secret is given to you. Each answer maps to the fields above. Some common shapes:

A header carrying `t=<timestamp>,v1=<hex>` pairs over `<timestamp>.<body>`:

```json
{
  "secretName": "webhook_secret",
  "header": "x-signature",
  "separator": ",",
  "parts": [
    "t=${timestamp}",
    "v1=${signature}"
  ],
  "signed": "${timestamp}.${body}",
  "timestamp": "${timestamp}"
}
```

The hex HMAC of the body, after a `sha256=` prefix:

```json
{ "secretName": "webhook_secret", "header": "x-signature-256", "parts": ["sha256=${signature}"] }
```

The base64 HMAC of the body, alone in the header:

```json
{ "secretName": "webhook_secret", "header": "x-hmac-sha256", "encoding": "base64" }
```

`v0=<hex>` over `v0:<timestamp>:<body>`, with the timestamp in a header of its own:

```json
{
  "secretName": "webhook_secret",
  "header": "x-request-signature",
  "parts": [
    "v0=${signature}"
  ],
  "signed": "v0:${header:X-Request-Timestamp}:${body}",
  "timestamp": "${header:X-Request-Timestamp}"
}
```

Space-separated `v1,<base64>` items over `<id>.<timestamp>.<body>`, with the id and the timestamp in headers of their own and a base64 secret that starts with a fixed prefix:

```json
{
  "secretName": "webhook_secret",
  "header": "x-signature",
  "separator": " ",
  "parts": [
    "v1,${signature}"
  ],
  "signed": "${header:X-Id}.${header:X-Timestamp}.${body}",
  "timestamp": "${header:X-Timestamp}",
  "encoding": "base64",
  "secret_encoding": "base64",
  "secret_prefix": "key_"
}
```

Public-key signatures (RSA, ECDSA, Ed25519) are not supported: this condition only verifies an HMAC made with a shared secret.

### Where a signature secret may be sent

The ticket never sends it: the verifier reads the signature secret on the server, so its **Destinations** do not restrict what the ticket calls. Each call a ticket makes is held only to the Destinations of the Secret Key that call carries itself, named by a `request` action's `secretName`. See [Sending a Secret Key](/tickets/actions.md#sending-a-secret-key).

The signing secret is still a [Secret Key](/api-bridge/client-secret-request.md#registering-secret-keys) like any other: `forwardRequest()` can send it to its Destinations, and to any URL when it has none, so anyone who can call `forwardRequest()` with it could learn it and forge events. Give it a Destination that receives nothing, such as `https://never.invalid`. The signature check does not read Destinations, so the ticket still verifies.

:::warning
`headers`, `ip` and `user_agent` rows are **not authentication**. Anyone can send any header, and addresses and user agents are trivially forged or shared. Use them to filter noise. Use `signature`, or `consumeTicket()` with `auth: true` and `user` rows, to decide who gets to run your actions.
:::

## IP, User Agent and Headers

`ip` and `user_agent` each take one `operator` and a `value` or list of values, all text. The part passes when the caller matches **any** listed value, and with `!=` when it is **none** of them. A `value` that is an empty list, `""`, `null` or missing is no check: every caller passes, and registration drops the part. With `>=` meaning starts with and `<=` meaning ends with, an address range or a user-agent family is one row:

```json
"ip": {
  "operator": ">=",
  "value": [
    "203.0.113.",
    "198.51.100."
  ]
},
"user_agent": {
  "operator": ">=",
  "value": "MyService/"
}
```

`headers` rows match request headers. `key` is the header name, compared case-insensitively, so `X-Source` and `x-source` rows are the same key. **Every** header listed must be sent and match; rows on the same header are alternatives, and a header the request does not carry fails its key.

```json
"headers": [ { "key": "x-webhook-source", "operator": "=", "value": "inventory" } ]
```

Header rows always compare with a value, and capture nothing. An action that needs a header's value reads it as `${headers[<name>]}` (see [References](#references)).

A mismatch is `CONDITION_FAILED` with `field` set to `"ip"`, `"user_agent"` or `"headers"`; for headers, `detail.keys` lists the header names that did not match.

## Body and Params

`body` rows read the POST body and `params` rows read the query string. The query string is read on **both** methods, so a POST ticket can check a token or an id in its URL as well as its body.

A GET request has no body. Registering `body` rows on a ticket whose `method` is `GET` is refused with `"condition.body": a GET request has no body. Use "params" for the query string.`, and on a ticket that allows both methods, the body of a GET request is `{}`, so every `body` row fails for it.

A row's `key` is a **path** into that data, written without `${ }`: `id` is the body's `id`, and `order[id]` the body's `order.id` (see [Row Keys](#row-keys)). It is never templated, and neither is its `value`, which is a literal. A key that is not a path is refused when you register.

### Match rows and capture rows

A row with an `operator` is a **match row**. It compares the field at `key` with its `value`, or with `undefined` when it has no `value` (see [Null and undefined](#null-and-undefined)). Match rows follow [the key rule](#rows-on-the-same-key): every key that has one must be satisfied. A path that does not exist in the request reads as `undefined`: it passes only a row that asks for a missing field, `= undefined` (an `=` row with no `value`) or `!= null`, and fails every other row (see [Null and undefined](#null-and-undefined)). A key that is not satisfied raises `CONDITION_FAILED` with `field: "body"` (or `"params"`) and that key in `detail.keys`.

A row with a `placeholder` and no `operator` is a **capture-only row**. It never passes or fails anything, and captures the field whenever it is there. When the path is missing, the placeholder simply stays unset.

Two more keys turn a match row into more than a check:

- `setValueWhenMatch`: when the row matches, the field at `key` is **replaced** by this value in the request before anything else reads it, so an action reading `${body[...]}` sees the replacement. `null` replaces nothing.
- `placeholder`: a name. When the row matches, the field (after any replacement) is stored under that name for the actions to read. A match row that does **not** match captures nothing.

### How the rows are read

Every row is read, in order, before the part decides, so every capture is filled:

1. For each key, the **first** match row that matches wins. Its `setValueWhenMatch` applies and its `placeholder` captures. Later match rows on that key are skipped.
2. A match row that does not match captures nothing.
3. A capture-only row captures the field as it is at that point, after any replacement an earlier row made.

Then every key that has match rows and no matching one fails the part.

```json
"body": [
  {
    "key": "type",
    "operator": "=",
    "value": "payment.completed"
  },
  {
    "key": "payment[metadata][user_id]",
    "placeholder": "BUYER"
  },
  {
    "key": "payment[method]",
    "operator": "=",
    "value": "card",
    "setValueWhenMatch": "Card payment"
  }
]
```

The first row is a match row: `type` must be `payment.completed`. The second captures the buyer's user id as `BUYER` and never fails. The third is a match row too, so `payment[method]` must be `card`, and when it is, it is rewritten to `"Card payment"`, which is what `${body[payment][method]}` then reads.

### Lookup tables

Because the first matching row of a key wins, and a row that does not match captures nothing, several rows on one key can map a value to another:

```json
"body": [
  {
    "key": "plan",
    "operator": "=",
    "value": "basic",
    "setValueWhenMatch": 2,
    "placeholder": "GROUP"
  },
  {
    "key": "plan",
    "operator": "=",
    "value": [
      "pro",
      "team"
    ],
    "setValueWhenMatch": 3,
    "placeholder": "GROUP"
  },
  {
    "key": "plan",
    "operator": "!=",
    "value": null,
    "setValueWhenMatch": 1,
    "placeholder": "GROUP"
  }
]
```

`basic` captures `GROUP` = `2`, and `pro` or `team` capture `3`. The last row is the catch-all: every other plan, and a body without one, captures `1`, so this key never fails the ticket (only a `plan` that is `null` would). Leave the catch-all out, and a plan you did not list fails the ticket with `CONDITION_FAILED` and `keys: ["plan"]`.

An action reads the result as `${placeholder[GROUP]}`, for instance `{ "act": "set_access_group", "exe": { "group": "${placeholder[GROUP]}", "user_id": "${placeholder[BUYER]}" } }`. The replacement also rewrites `plan` in the request, so `${body[plan]}` reads the number as well.

## User

:::warning `consumeTicket()` with `auth: true` only
`user` rows read the account of the consumer, so they only pass for an app user of this project calling [`consumeTicket()`](/api-reference/tickets/README.md#consumeticket) with `auth: true`. That is the one call that carries a user; a call made any other way, [`forwardRequest()`](/api-bridge/client-secret-request.md#calling-a-ticket) included, has none. A third-party webhook has no session: a ticket with `user` rows always fails for webhooks, with `AUTH_REQUIRED`.
:::

```json
"user": [
  {
    "key": "email_verified",
    "operator": "=",
    "value": true
  },
  {
    "key": "access_group",
    "operator": ">=",
    "value": 2
  }
]
```

The keys are the consumer's [`UserProfile`](/api-reference/data-types/README.md#userprofile) attributes (`user_id`, `email`, `name`, `locale`, `email_verified`, `email_public` and so on; the verified and public flags are booleans), plus `access_group` as a number and `timestamp` (the approval time in milliseconds, taken from the account's `approved` attribute). Two more, `records` (how many records the user uploaded) and `subscribers`, are looked up only when a row names them. The profile attributes and `access_group` are read from the caller's sign-in token as it was last refreshed, not from the live account: a change made since then, such as a new access group, is seen once the token is refreshed, which `getProfile({ refreshToken: true })` does.

`user` rows follow [the key rule](#rows-on-the-same-key), and an attribute the account does not have is a mismatch. They always compare with a value, and capture nothing: an action reads an attribute as `${user[<key>]}`, and all of them as `${user}`.

## Record Access

:::warning `consumeTicket()` with `auth: true` only
`record_access` checks the consumer's account, so it only passes for an app user of this project calling [`consumeTicket()`](/api-reference/tickets/README.md#consumeticket) with `auth: true`. That is the one call that carries a user; a call made any other way, [`forwardRequest()`](/api-bridge/client-secret-request.md#calling-a-ticket) included, has none. A third-party webhook has no session: a ticket with `record_access` always fails for webhooks, with `AUTH_REQUIRED`.
:::

`record_access` names a record id. The consumer must be the record's uploader, or have been granted private access to it with [`grantPrivateRecordAccess()`](/database/access-restrictions.md#grant-private-access). A consumer who is neither fails with `CONDITION_FAILED` and `field: "record_access"`.

```json
"record_access": "9x2K4mQ1pL8vB3nR6tW5yZ0cA7dF"
```

The id is a literal, never templated: a `${...}` written there is plain text, not a reference, so the record id must be exactly that text; the dashboard warns when the field holds one. An action reads the id as `${record_access}`.

## Event

`event` makes a ticket run on something that happens in your project, instead of on a request. Such a ticket has **no endpoint**. Nothing calls it: it runs by itself, a moment after each event that passes its condition.

```json
"condition": {
  "event": { "type": "record_created", "table": "orders" },
  "body": [
    { "key": "data[status]", "operator": "=", "value": "paid" }
  ]
}
```

| `type` | the ticket runs | also needs |
|---|---|---|
| `record_created` | once for each record created in the table, however it was created: by [`postRecord()`](/api-reference/database/README.md#postrecord) in your app, by another ticket's `post_record`, or by an AI agent through the MCP server. Updating or deleting a record runs nothing | `table`: the table's name, written out as the app writes it in `postRecord()`. Never a reference |
| `user_created` | once for each new account of the project, when it first appears among the project's users: at the account's **first login**, or when an admin creates it. An account that signed up and has not logged in yet has not run it. Anonymous accounts run it too | nothing: `table` is refused |
| `email_received` | once for each e-mail that comes to your project's email alias, `<alias>@mail.skapi.com`. See [An e-mail to your project](#an-e-mail-to-your-project) | the project's email alias. Nothing in the condition: `table` is refused |

A ticket has one event. To react to two tables, register two tickets.

On the dashboard, pick the event in **Runs on**, in the **Ticket** section: **A request to its endpoint** (every ticket without an event), **A record is created**, which shows a **Table** field, **A user is created**, or **An e-mail comes to the project's alias**. The form then hides the parts that read a request, and the **Endpoints** section keeps only the Dry run URL.

### How an event ticket runs

- **After the fact, and on its own.** The run starts a moment after the record or the user exists. It never slows down or fails the `postRecord()` or the login that caused it, and it cannot undo it.
- **Only when the condition passes.** `body` rows read the record or the user, and `user` rows the user behind it ([What an event run reads](#what-an-event-run-reads)). An event that does not pass runs nothing, costs nothing and is **not logged**. Use `body` rows to pick the records you mean, such as `data[status]` `=` `paid`.
- **As a queued run.** Each run counts as one of the plan's [queued ticket runs](/introduction/plans.md#queued-ticket-runs) for the month, like a run a Respond leaves for later. On Trial and Standard, an event that arrives when the month's runs are used up is not run, and the Log tab shows it as a failed row with `QUOTA_EXCEEDED`. Importing 10,000 records into a watched table is 10,000 runs.
- **Remaining, Expires and Enabled work as on any ticket.** Each run takes one from **Remaining** (`count`); at `0`, after **Expires**, or while the ticket is switched off, events start nothing and nothing is logged. A burst of events arriving together can start a few more runs than the count had left.
- **Concurrency works too.** With a [Concurrency](/tickets/introduction.md#one-at-a-time-concurrency) setting, an event that finds every slot taken waits in the ticket's line and runs in its turn (**Wait in line**), or is not run and is logged as a failed row with `TICKET_BUSY` (**Refuse**). Concurrency `1` runs the events of a ticket one at a time, in the order they arrived.
- **Live within a minute.** A new event ticket, or one whose table you changed, starts seeing events within 60 seconds of the save.
- **It cannot be called.** A request to its POST or GET URL, or a `consumeTicket()` call, is refused with `EVENT_ONLY` (HTTP 400): otherwise anyone could make up an event. The [dry run](/tickets/introduction.md#dry-run) URL still works: POST a sample record or user to it as JSON to try the `body` rows. `user` rows always fail there, because that URL takes no sign-in.
- **Its kind is fixed.** A ticket registered with an event cannot be saved without one, and a ticket registered without cannot get one. Registration refuses with `A ticket cannot change between running on an event ("condition.event") and running on a request. Delete the ticket and register it again.` The table and the event type can change.

### What an event run reads

| reference | `record_created` | `user_created` |
|---|---|---|
| `${body}`, `body` rows | the record, as `postRecord()` resolves with it | the new user's profile |
| `${params}` | `{ event, event_id, time }`, plus one flag when the record's `data` was left out | `{ event, event_id, time }` |
| `${user}`, `user` rows | the user who uploaded the record | the new user |
| `${method}` | the text `EVENT` | the text `EVENT` |
| `${ip}`, `${user_agent}` | empty text: there is no caller | empty text |
| `${headers[name]}` | there are no headers: a reference to one fails the action with `PATH_NOT_FOUND` | the same |
| `${ticket}`, `${placeholder[NAME]}`, `${response}`, `${error}` | as in any run | as in any run |

**The record.** `${body}` of a `record_created` run is a [`RecordData`](/api-reference/data-types/README.md#recorddata), so a `body` row keyed `data[status]` reads the record's own data and `table[name]` its table:

```json
{
  "record_id": "9x2K4mQ1pL8vB3nR6tW5yZ0cA7dF",
  "user_id": "5b0f9c2e-7d31-4a8e-9f6b-2c4d1e8a7b30",
  "uploaded": 1796973665000,
  "updated": 1796973665000,
  "readonly": false,
  "table": {
    "name": "orders",
    "access_group": "authorized",
    "subscription": {
      "is_subscription_record": false,
      "upload_to_feed": false,
      "notify_subscribers": false,
      "feed_referencing_records": false,
      "notify_referencing_records": false
    }
  },
  "referenced_count": 0,
  "source": {
    "referencing_limit": null,
    "prevent_multiple_referencing": false,
    "can_remove_referencing_records": false,
    "can_modify_referencing_records": false,
    "only_granted_can_reference": false
  },
  "ip": "203.0.113.7",
  "bin": {},
  "unique_id": "order-7",
  "index": { "name": "total", "value": 5 },
  "reference": "8w1J3lP0oK7uA2mQ5sV4xY9bZ6cE",
  "tags": ["web"],
  "data": { "status": "paid", "total": 5 }
}
```

`unique_id`, `index`, `tags`, `reference` and `data` are there when the record has them. Three kinds of record arrive with `"data": null`, and `${params}` says which:

| the record | `data` | flag in `${params}` |
|---|---|---|
| a **private** record (`table.access_group` is `"private"`) | `null`: the event does not carry it; read it as its uploader with a `get_records`, as below | `data_private: true` |
| a record whose data is over 32 KB, which Skapi keeps as a file ([Large Record Data](/database/create.md#large-record-data)) | `null` | `data_offloaded: true` |
| a record whose data could not travel with the event, when it could not be read again | `null` | `data_omitted: true` |

A `body` row on `data[...]` does not match such a record, so the ticket does not run for it. To run anyway, leave `data` out of the rows and read the record afterwards with a [`get_records`](/tickets/actions.md#getr-read-records) (`"record_id": "${body[record_id]}"`, and `"user_id": "${body[user_id]}"` for a private one). Data the app [encrypted](/database/encryption.md) is unreadable to a ticket in every case.

**The user.** `${body}` of a `user_created` run always has these nine keys:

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

`email` and `name` are `""` when the account has none. `anonymous` is `true` for an [anonymous account](/authentication/anonymous-login.md), so a `body` row `anonymous` `=` `false` keeps those out.

**`${user}` and `user` rows** read the same attributes a signed-in call gives them ([User](#user)): for a record, the account that uploaded it; for a user event, the new user. A record the project owner uploaded (from the dashboard, the MCP server, or a `post_record` without `user_id`) has no such user: a `user` row never matches it, so the ticket does not run for that record, and `${user[...]}` in an action fails with `AUTH_REQUIRED`. Actions that default to "the signed-in caller" (`set_access_group`, `grant_record_access`) take this user.

### What registration refuses next to an event

There is no request, so the parts that read one are refused when they hold a value:

- `method`, `signature`, `ip`, `user_agent`, `headers`, `params`, `record_access` and `return200`, with `"condition.<part>" is not allowed on a ticket that runs on an event ("condition.event"): there is no request to check. Use "body" rows (the record or the user) and "user" rows.`
- `limit_per_user`, with `"limit_per_user" is not allowed on a ticket that runs on an event ("condition.event"): no user calls it.`

`body` rows, `user` rows, `count`, `time_to_live`, `concurrency`, `when_full` and `enabled` all stay.

A ticket that runs on `record_created` must never create a record itself, or it could start itself again, directly or through another ticket. So three things are refused in its actions, at any depth, Then chains and error chains included:

- a `post_record`: `"actions[0]": a Post record (pstr) is not allowed in a ticket that runs on record_created: the record it posts could start the ticket again.`
- a `request` to a ticket URL of the same project (`/tp/`, `/tg/`, `/tpa/` and the long forms), even after a Respond: `"actions[0].exe.url" calls a ticket of this project, which is not allowed in a ticket that runs on record_created: the called ticket could post a record that starts this one again.` A URL that only turns out to be one when its references are filled in fails the action when it runs, with `REQUEST_FAILED`.
- a `request` whose scheme or host is a reference: `"actions[0].exe.url": in a ticket that runs on record_created the URL host must be written out: no placeholder in the scheme or host.`

A `user_created` ticket may do all three: a record cannot create a user, so the chain ends.

### Things to know about events

- **Not exactly once.** Skapi recognises a repeated delivery of the same event and runs it once, but this is not a promise: in rare cases a run happens twice, and in rarer ones, when something fails on Skapi's side between the write and the run, it does not happen at all. Make every action safe to repeat, and do not rest something that must never be missed on an event alone.
- **No order.** Two records created close together may run in either order. `${body[uploaded]}` and `${params[time]}` let the receiver tell which came first.
- **Files come later.** `postRecord()` with files creates the record first and attaches the files after, so a `record_created` run usually sees `bin` empty.
- **Creation only.** There is no event for a record updated or deleted, or for a user verified or deleted.
- **A Respond answers nobody.** Use one only for its [`resume`](/tickets/actions.md#after-the-answer-resume), to do the rest later.
- **Who can start it.** Anyone who may post into the table starts the ticket, with data of their choosing. `table` is a name, and a table of that name in **any access group** counts, a public one included: add a `body` row on `table[access_group]` to keep the ticket to one of them. An anonymous account or a sign-up that has not confirmed its e-mail can post too: add a `user` row `email_verified` `=` `true` to keep them out (a record the project owner posts then does not start it either). Check what matters in `body` rows, and send an e-mail with `"user_id": "${body[user_id]}"`, never to an address read from `${body[data][...]}`. See [Who chooses the address](/tickets/actions.md#mail-send-an-e-mail).

### An e-mail to your project

A ticket with `"event": { "type": "email_received" }` runs once for each e-mail sent to your project's **email alias**, the address your project sends from: `<alias>@mail.skapi.com`. Register the alias in your project's `Settings` page. A project without one receives nothing: registering the ticket works, but no e-mail reaches it.

`${body}` is the e-mail:

```json
{
  "from_address": "ada@example.com",
  "from_name": "Ada",
  "to": "shop@mail.skapi.com",
  "cc": "",
  "subject": "Where is my order?",
  "text": "Hello, my order 1234 has not arrived.",
  "date": "2026-12-13T10:00:00.000Z",
  "message_id": "<a1b2c3@example.com>",
  "in_reply_to": "",
  "references": "",
  "attachments": [{ "name": "invoice.pdf", "size": 52311, "type": "application/pdf" }],
  "spf": "PASS",
  "dkim": "PASS",
  "dmarc": "PASS",
  "envelope_from": "bounce-7@mail.example.com"
}
```

- `text` is the whole text of the e-mail, never cut. An e-mail with only an HTML part gets its text made from the HTML. `to` and `cc` list the addresses, separated by commas. `attachments` gives each file's name, size in bytes and type; the files themselves are not kept.
- `spf`, `dkim` and `dmarc` are the results of the sender checks the receiving mail server ran, as text: `PASS`, `FAIL`, `GRAY` (no result either way, such as a domain that publishes no policy) or `PROCESSING_FAILED`, and `null` when the server gave none. `envelope_from` is the address the sending server gave in the SMTP envelope (`MAIL FROM`), where bounces go; it often differs from `from_address`, and is `""` when there is none.
- `${params}` is `{ event, event_id, time }`; `event_id` is the e-mail's own ID on Skapi, the same on a repeated delivery. There is no `${user}`: a `user` row never matches an e-mail.
- **Anyone can write to the alias.** Add a `body` row on `from_address` to keep the ticket to the senders you mean; it compares letters exactly, so `Ada@Example.com` does not end with `@example.com`. `from_address` is the address the e-mail says it is from, and a sender can write any address there: the row keeps out honest strangers, not someone who pretends to be a sender you mean, and a reply to `${body[from_address]}` can reach a person who never wrote. Each e-mail that passes the condition is one [queued run](/introduction/plans.md#queued-ticket-runs).
- **Keeping out a forged sender.** DMARC is the check that the `From` address belongs to the server that sent the e-mail. A row on `dmarc` keeps out an e-mail whose `From` fails it:

  ```json
  "body": [
    { "key": "from_address", "operator": "<=", "value": "@example.com" },
    { "key": "dmarc", "operator": "!=", "value": "FAIL" }
  ]
  ```

  `"operator": "=", "value": "PASS"` is stricter: it also keeps out a domain that publishes no DMARC policy (`GRAY`). An e-mail another mailbox forwards to the alias passes DMARC only when the forward leaves its DKIM signature intact, so look at `dmarc` in the Log tab for a forwarded e-mail before you add the row.
- **What is dropped before any ticket.** Spam and viruses (an e-mail that fails its sender's SPF, DKIM or DMARC check is not dropped for that alone, so an e-mail another mailbox forwards still arrives; it is also why `from_address` can be forged, and why `spf`, `dkim` and `dmarc` are there for your rows); an e-mail whose `From` address is at `mail.skapi.com`, which keeps a ticket from answering its own e-mails; and an e-mail a program wrote by itself, such as an out-of-office reply or a mailing list (an `Auto-Submitted` header other than `no`, or `Precedence` `bulk`, `junk` or `list`). Nothing is answered to the sender.
- **The e-mail is not stored.** Skapi hands it to the tickets and deletes it. The run's log keeps what the run read, cut when long, as for every ticket.
- **To answer in the same conversation,** send a custom template whose subject is `Re: ${subject}` to `${body[from_address]}`, with `"placeholders": { "subject": "${body[subject]}" }` and `"in_reply_to": "${body[message_id]}"`. The answer carries `Auto-Submitted: auto-replied`, so a sender's own autoresponder does not answer it back. See [Send e-mail](/tickets/actions.md#mail-send-an-e-mail).

See [When a Record Is Created](/tickets/examples.md#when-a-record-is-created), [When a User Signs Up](/tickets/examples.md#when-a-user-signs-up) and [Answering E-mails Sent to Your Project](/tickets/examples.md#answering-e-mails-sent-to-your-project).

## Row Keys

A condition row's `key` says where the row looks, **relative to its own list**, and is written without `${ }`. It is never templated.

| list | `key` | reads |
|---|---|---|
| `body` | `type` | the request body's `type` |
| `body` | `payment[metadata][user_id]` | the body's `payment`, then its `metadata`, then its `user_id` |
| `body` | `items[0][price]` | the `price` of the first element of the body's `items` list |
| `params` | `code` | the query string's `code` |
| `headers` | `x-webhook-source` | that request header, whatever its case |
| `user` | `email_verified` | that attribute of the consumer, on `consumeTicket()` with `auth: true` |
| `response` of a [Check answer in a Then chain](/tickets/actions.md#then-on-every-action) | `body[status]` | the response of the action whose Then chain holds the Check answer, here a request's response: its body's `status`. `status` and `headers[content-type]` read the rest of a response; `""` is the whole answer as text |

A key of a `body` or `params` row is a root segment followed by zero or more bracketed segments. Segments are literal keys, with no escaping and no reserved names: a `body` row keyed `ticket[id]` or `placeholder[x]` reads the body's own `ticket` or `placeholder` key. A segment that is all digits indexes a list when the value is a list, and is a key when the value is an object. The root segment may hold letters, digits, `_`, `.` and `-` (`[A-Za-z0-9_][A-Za-z0-9_.\-]*`); a key that does not fit is refused when you register. A `headers` key is the header name, and a `user` key the attribute name.

Only action values use `${ }` [references](#templating). A row key never does, and neither does a row's `value` or `setValueWhenMatch`: both are literals.

## Placeholders

The **placeholder pool** is where captures go. It starts empty, every capture-only row and every matching row with a `placeholder` adds to it (the rows of a Check answer included), and every action can read it as `${placeholder[NAME]}`. A name must match `^[A-Za-z_][A-Za-z0-9_]*$`. Keys after the name read into a captured object or list: `${placeholder[ORDER][id]}`.

Reading a name that was never captured raises `PLACEHOLDER_MISSING` with `detail: { "placeholder": "NAME" }`. A capture-only row whose path was missing, or a match row that did not match, leaves the name unset, so the error surfaces at the action that needs the value, not at the row.

When rows on different keys capture into one name, the last row that captured wins: a row whose path is missing, or a match row that did not match, leaves an earlier capture as it is.

An action can read the request itself with `${body[...]}`, so a placeholder is for three things:

- a value a row **chose or rewrote**, such as the result of a [lookup table](#lookup-tables);
- a value from a `request` action's **response** that an action outside that `request` needs: `${response}` exists only in the Then chain of the action that produced it, while the pool is shared by the whole consumption;
- **readability**: `${placeholder[BUYER]}` says more than `${body[payment][metadata][user_id]}` when the same value is used in several actions.

At the end of a consumption the pool is written to the log row, so the Log tab shows what was captured.

## Templating

Action values are templated right before the action runs. **Only text inside `${ }` is a reference**, and everything outside it is used exactly as written, whatever it looks like: `orders`, `order[id]` and a URL with brackets are all plain text. That is what keeps ordinary text from being read as a reference by accident, and it is why every reference starts with its root: a key of the request body can never be hidden behind a reference name.

On the dashboard you rarely type one yourself: the **`${ }`** button next to an action field opens a picker. Choose what to read, type a key when it takes one, and **Insert** writes the reference.

### References

| reference | reads |
|---|---|
| `${body}` | the whole request body: the parsed JSON, or the text of a body that is not JSON. `{}` on a GET, which has no body |
| `${body[key]}`, `${body[k1][k2]}` | a key of the request body: `${body[id]}` is the body's `id`, `${body[payment][id]}` its `payment.id` |
| `${params}`, `${params[key]}` | the query string, whole or one key, on GET and POST |
| `${headers[name]}` | a request header, the name matched case-insensitively. `authorization` and `cookie` read `<redacted>` |
| `${placeholder[NAME]}` | a value a condition row [captured](#placeholders) |
| `${user}`, `${user[key]}` | the consumer's attributes, the ones [`user` rows](#user) read. `consumeTicket()` with `auth: true` only |
| `${ip}`, `${user_agent}`, `${method}` | the caller's IP address, its user agent, and the HTTP method |
| `${record_access}` | the record id the condition's [`record_access`](#record-access) names. `consumeTicket()` with `auth: true` only |
| `${response}`, `${response[key]}` | the response of the action whose Then chain this is: the record a `post_record` posted, the records a `get_records` read (`${response[list][0][record_id]}`), the response of a `request` (`${response[status]}`, `${response[headers][content-type]}`, `${response[body][key]}`), the converted value of a [`convert`](/tickets/actions.md#conv-convert-a-value), the `{ result }` of a [`calculate`](/tickets/actions.md#calc-calculate-with-numbers), the SUCCESS text of a grant or a send. Only in that action's Then chain (`actions`). See [Then on every action](/tickets/actions.md#then-on-every-action) |
| `${error}`, `${error[key]}` | in an `err` chain, the failure it handles: `code`, `message`, `detail`, `action`, `path`. See [Error chains](/tickets/actions.md#error-chains-with-error) |
| `${ticket}`, `${ticket[key]}` | this consumption: `id`, `service`, `owner`, `consume_id`, `timestamp` and `hash`. `timestamp` is the time the call arrived, in milliseconds; in a run that goes on later (after a Respond, or after waiting in line) it is still that call's time, not the time the run started. `${ticket[now]}` is the time the value is filled in, in milliseconds: when the action that reads it runs, so in a run that goes on later it is that run's own time |
| `${CLIENT_SECRET}` | reserved: the value of a Secret Key, only in the `headers`, `data` and `params` values of a `request` action that names a `secretName`. See [Sending a Secret Key](/tickets/actions.md#sending-a-secret-key) |

`${body}` is always the request the ticket received, at every depth: in a `request` action's nested actions and in `err` chains as well. The answer of a `request` is `${response}`.

The root always comes first. A body with a `data` key of its own, as many webhook events have (`{ "data": { "object": { "id": "evt_1" } } }`), reads as `${body[data][object][id]}`: `body` is the root, `data` is the body's own key.

### JSON parsed for you {#json-parsed-for-you}

Four values are JSON-parsed for you before any row or action reads them. Each is parsed when it is JSON text, and kept as its text when it is not, without an error:

| value | reads as |
|---|---|
| the request body, `${body}` | the parsed JSON of a POST body, or its text when it is not JSON. `{}` on a GET |
| each query string value, `${params[key]}` | the value parsed on its own: `?qty=2` reads `2`, a number, and `?code=LAUNCH24` reads `"LAUNCH24"` |
| the response body of a [`request`](/tickets/actions.md#req-http-request-with-its-own-condition-and-chain), `${response[body]}` | the parsed JSON of the answer, or its text when it is not JSON |
| the answer of [`post_record`](/tickets/actions.md#pstr-post-a-record), [`get_records`](/tickets/actions.md#getr-read-records) and [`grant_record_access`](/tickets/actions.md#acsr-grant-private-access-to-a-record), `${response}` | the parsed answer: the record posted, the records read, the SUCCESS text of the grant |

Parsing happens once, on the value as a whole. Text **inside** a parsed value stays text: when a body field or a response field holds JSON as a string, as the answer of an AI model often does (`{ "text": "{\"category\": \"billing\"}" }`), `${response[body][text]}` is that string. Parse it with a [`convert`](/tickets/actions.md#conv-convert-a-value) to `value_from_json`, then read its fields as `${response[category]}`.

A `value_from_json` convert only parses text. A value that is already parsed, such as `${body}`, `${body[order]}` or `${response[body]}` of a JSON answer, is answered as it is, never parsed again, so a convert placed on one changes nothing and does not fail.

### How a value is filled in

1. A string that is **exactly one** `${...}` becomes the value **with its type kept**: a number, a boolean, an object, a list or `null`.
2. Inside longer text, each `${...}` is replaced by the value as text: a string as it is, and `null`, `true`, `false`, numbers, objects and lists as compact JSON.
3. `$${...}` writes a literal `${...}`. Spaces just inside the braces are ignored, so `${ body[id] }` is `${body[id]}`.
4. Templating runs once. A value that arrives in the request is never read again, so a body field holding the text `${CLIENT_SECRET}` stays that text.
5. Only values are templated, never object keys.

| action value | request body | becomes |
|---|---|---|
| `"${body[payment][amount_total]}"` | `{ "payment": { "amount_total": 4200 } }` | `4200`, a number |
| `"${body[type]}"` | `{ "type": "payment.completed" }` | `"payment.completed"` |
| `"order-${body[payment][id]}"` | `{ "payment": { "id": "pay_a1B2c3" } }` | `"order-pay_a1B2c3"` |
| `"items: ${body[items]}"` | `{ "items": [1, 2] }` | `"items: [1,2]"` |
| `"${body}"` | `{ "a": 1 }` | `{ "a": 1 }`, the whole body |
| `"orders"` | anything | `"orders"`: text outside `${ }` is literal |
| `"data[type]"` | anything | `"data[type]"`: without `${ }` it is not a reference |
| `"$${price}"` | anything | `"${price}"` |

Which keys of each action are templated is listed under [What is Templated](/tickets/actions.md#what-is-templated).

### What registration refuses

Inside `${ }`, only the forms in the table above are accepted. Registering anything else is refused with `INVALID_PARAMETER`, a message that says where it was found, and the list of valid forms:

- a root that does not exist, such as `${id}` or `${code}`: write `${body[id]}` or `${params[code]}`;
- keys under a root that takes none, such as `${ip[x]}`;
- a root that is only read with a key, `${placeholder}` or `${headers}`, and `${headers[a][b]}`;
- a bracketed root such as `${[ip]}`, broken brackets such as `${body[id}`, and an empty `${}`;
- a placeholder name that is not a name, such as `${placeholder[1x]}`.

```
"actions[0].exe.data.order": "${id}" is not a valid reference. Use one of: ${body}, ${body[key]}, ${params}, ${params[key]}, ${headers[name]}, ${placeholder[NAME]}, ${user}, ${user[key]}, ${ip}, ${user_agent}, ${method}, ${record_access}, ${response}, ${response[key]}, ${error}, ${error[key]}, ${ticket}, ${ticket[key]} and ${CLIENT_SECRET}.
```

A reference written where it can never resolve is refused as well: `${response}` outside an action's Then chain, `${error}` outside an `err` chain, and `${record_access}` when the condition names no record. So is `${CLIENT_SECRET}` anywhere but where [Sending a Secret Key](/tickets/actions.md#sending-a-secret-key) allows it.

### When a reference does not resolve

A reference is resolved when its action runs, and one that does not resolve fails that action **before it does anything**:

| case | code | detail |
|---|---|---|
| the key is not there, such as `${body[coupon]}` on a body without `coupon`, or `${response[body][id]}` on a response whose body has no `id` | `PATH_NOT_FOUND` | `{ "path": "body[coupon]" }`, the reference without `${ }` |
| a placeholder that was never captured | `PLACEHOLDER_MISSING` | `{ "placeholder": "NAME" }` |
| `${user}` or `${user[key]}` on a call that is not `consumeTicket()` with `auth: true` | `AUTH_REQUIRED` | |

The failure is the action's: its `err` chain runs, the consumption stops, and it is answered with `stage: "action"` (400, or 200 with `return200`) and logged. See [How a Chain Runs](/tickets/actions.md#how-a-chain-runs).
