# Actions

Actions are what a ticket does once its condition passes. A ticket holds an ordered list of them, the **action chain**, and each action can carry its own **error chain** that runs when it fails.

```ts
Action = {
  act: "set_access_group" | "grant_record_access" | "post_record" | "get_records" | "request" | "send_email" | "send_newsletter" | "send_notification" | "convert" | "calculate" | "respond" | "check_answer", // or the short code
  exe: { ... },            // parameters, templated
  err?: Action[],          // error chain
  retry?: boolean          // try again on a failure (every action but conv, calc, resp and cond)
}
```

There are twelve actions:

| `act` | short code | does | answers |
|---|---|---|---|
| `set_access_group` | `acsg` | set the access group of a user | the SUCCESS text of the grant |
| `grant_record_access` | `acsr` | grant private access to a record | the SUCCESS text of the grant |
| `post_record` | `pstr` | post a record | the record |
| `get_records` | `getr` | read records | the records: `list`, `endOfList`, `startKey` |
| `request` | `req` | send an HTTP request | the response: `status`, `headers`, `body` |
| `send_email` | `mail` | send a custom e-mail to one address or one user | the SUCCESS text of the send |
| `send_newsletter` | `nlsd` | send a stored newsletter to a group | the SUCCESS text of the send |
| `send_notification` | `push` | send a push notification to users | the SUCCESS text of the send |
| `convert` | `conv` | convert a value to or from base64 or JSON text, or read form text | the converted value |
| `calculate` | `calc` | calculate with numbers, number text and dates | the result: `{ result }` |
| `respond` | `resp` | answer the caller now, then stop or go on later | |
| `check_answer` | `cond` | Check answer: rows on the enclosing action's answer | |

`act` takes the readable name or the short code: both spellings are accepted, also mixed in one ticket, and a ticket saved with short codes keeps working. The stored ticket keeps the short code, and the dashboard and the MCP server show the readable name. Only the dashboard and the MCP server accept the readable names: anything that talks to the backend directly reads and writes the short codes, and [`getTickets()`](/api-reference/tickets/README.md#gettickets), the [log](/tickets/errors.md#the-log-row) and the `action.act` of an [error body](/tickets/errors.md#the-error-body) give back the short code.

Every action that answers something can run a **Then chain** on that answer. Inside the Then chain, `${response}` is the response of the call the Then chain belongs to, and a Check answer placed in it checks that response; see [Then on every action](#then-on-every-action).

## Actions in the Dashboard

The **Actions** section of a ticket is the chain as cards, one per action, in the order they run.

![The Actions section of a ticket: a Post record card with its fields, and its open Then chain holding a Check answer card whose Response row captures the posted record's id as ORDER_RECORD, and a Set access group card with Retry under it](/screenshots/tickets-actions.webp)

*The first action of a payment webhook's chain. It posts the order; in its Then chain a Check answer reads the record posted and captures its id, and a Set access group lifts the buyer's access group.*

- The select at the top of a card picks the action: **Post record** (`post_record`), **Read records** (`get_records`), **HTTP request** (`request`), **Set access group** (`set_access_group`), **Grant record access** (`grant_record_access`), **Send e-mail** (`send_email`), **Send newsletter** (`send_newsletter`), **Send notification** (`send_notification`), **Convert** (`convert`), **Calculate** (`calculate`), **Respond** (`respond`) or **Check answer** (`check_answer`). The arrows reorder cards, the cross removes one, and **+ Add action** appends one. The label on the card, such as `actions[0]`, is the path the log and the error body use for it.
- Each field is one key of `exe`. The **${ }** button next to a field writes a reference for you, and **[Show every reference]** at the top of the section lists every root and what it reads.
- **[Show advanced (JSON)]** holds the keys a card groups together, such as a `post_record`'s reference, readonly, source and subscription. **[Show other fields (JSON)]** holds keys the card has no control for; they are merged into the action on save.
- **[Show then]** on every card but a Respond's and a Check answer's holds the card's Then chain, which reads the card's own response as `${response}` and `${response[...]}`. To check that response, add a **Check answer** card inside it: one list of **Response** rows, keys paths in the response.
- **Retry** on the cards of the actions that can be tried again (all but Convert, Calculate, Respond and Check answer) is `retry: true`: the action is tried again on a failure.
- **[Show on error]** opens the card's error chain, labelled **On error** with its level. It is a chain like any other, and its cards read the failure as `${error[...]}`.
- The line under the section title counts the actions used of the fifty a ticket may hold, and nesting stops at eight levels.

## How a Chain Runs

A chain runs when its ticket is consumed, or, on a ticket with an [`event`](/tickets/conditions.md#event), a moment after each event that passes the condition. Everything on this page applies to both. In an event run `${body}` is the record or the user the event is about instead of a request body, nobody waits for an answer, so a Respond is only useful for its [`resume`](#after-the-answer-resume), and a ticket that runs when a record is created may not hold a `post_record` ([What registration refuses](/tickets/conditions.md#what-registration-refuses-next-to-an-event)).

Actions run in order. Each action but `respond` and `check_answer` produces an **answer**, its response, read inside that action's own Then chain as `${response}` and `${response[...]}`, or captured into a placeholder by a Check answer placed there ([Then on every action](#then-on-every-action)). When the chain ends, the consumer is answered the receipt, unless a [Respond](#resp-answer-the-caller) action answered earlier.

When an action raises, its `err` chain runs (with `${error[...]}` set, and `${body}` still the request the ticket received), and then the whole consumption **stops** and that error is answered. An `err` action that itself raises runs its own `err` chain and stops the error chain; the error originally reported is unchanged. Nothing is rolled back; an action with `retry` is [tried again](#retrying-an-action) first.

On a failure the count is not consumed, the per-user counter is not incremented, and a log row with `fail: true` is written. Actions that ran before the failure stay applied. The one exception is a failure answered by a Respond in an error chain: the consumer got an answer, so the count is consumed and the per-user counter moves, and the failure is still in the log.

:::warning No rollback
There is no rollback. When the second action fails, the record the first one posted stays posted, and the sender may retry the whole request. Make every ticket safe to repeat:

- Give a `post_record` action a `unique_id` built from something unique in the request, such as `order-${body[payment][id]}`. A unique ID belongs to one record at a time: when the request comes again, that post is **refused** with `Unique ID "order-pay_a1B2c3" is already taken.` and the chain stops there. The record is not updated and no second one is made. Where the post sits in the chain decides what a repeated request does; see [A record posted once](#a-record-posted-once).
- Turn on `return200` for webhooks that retry on non-2xx answers, so a consumption that was refused on purpose (an event type you do not handle, say, or a repeat stopped at the post) is not retried for days.
:::

### Limits and the time budget

- At most **50 actions** in the whole tree of a ticket, error chains and nested chains included, nested at most **8** deep. The dashboard enforces both while you edit.
- A run a caller waits on (a call to the ticket's URL or a `consumeTicket()` call that runs at once) must finish within **25 seconds** of the request. A run nobody waits on has **300 seconds**: the run of an [event](/tickets/conditions.md#event) ticket, a call that waited in the ticket's [line](/tickets/introduction.md#one-at-a-time-concurrency), and the rest of a chain after a Respond (a [queued run](#going-on-later-queued-runs)). Before each action and each HTTP call the engine checks what is left; when the budget is gone, the consumption fails with `TIMEOUT` for the action about to run, that action's `err` chain is skipped, and the failure is logged.
- Each HTTP call of a `request` action has a **10 second** timeout, or the `request`'s own [`timeout`](#a-slow-api-timeout) of 1 to 300 seconds, and never waits longer than the run's 25 or 300 seconds have left. A call that takes longer is answered as `REQUEST_FAILED` with `reason: "timeout"`.
- A `request` that calls a ticket waits until that ticket answers: at the end of its run, or at a Respond. Past its timeout the calling action fails with `REQUEST_FAILED` and `reason: "timeout"`, while the called ticket keeps running.

## What is Templated

An action's parameters are templated right before it runs, by the rules in [Templating](/tickets/conditions.md#templating): only text inside `${ }` is a reference, such as `${body[payment][id]}` or `${placeholder[BUYER]}`, and everything else is used as written. Which keys are templated:

| action | templated keys |
|---|---|
| `request` | `url`, `headers`, `data`, `params` |
| `set_access_group`, `grant_record_access`, `post_record`, `get_records` | every key of `exe` but `condition` and `actions` |
| `send_email` | `to`, `user_id`, `placeholders`, `in_reply_to`, `references`, `reply_to` |
| `send_notification` | `user_id`, `title`, `body` |
| `convert` | `value`; `to` is written out |
| `calculate` | `values`; `op` is written out |
| `respond` | `status`, `body`, `resume` |
| `send_newsletter` | nothing: the group and the newsletter ID are written out |
| `check_answer` | nothing: its parts are rows, compared as written |

A `request` action's `method` is one of the [seven methods](#req-http-request-with-its-own-condition-and-chain), `secretName` is the literal name of a Secret Key and `timeout` a number written out; none of them holds a reference. The `actions` of a Then chain are templated when each of them runs, where `${response}` reads the answer, and the rows of a Check answer are literal wherever it sits. Two things apply to a `request` only: a value interpolated into its `url` is [percent-encoded](#url-and-address-rules), and `${CLIENT_SECRET}` resolves in its `headers`, `data` and `params` values when it names a Secret Key (see [Sending a Secret Key](#sending-a-secret-key)).

Templating only touches string **values**, never object keys. `"amount": "${body[payment][amount_total]}"` becomes the number the request carried; `"table": "orders"` stays the text `orders`.

## `set_access_group` (short code `acsg`): set the access group of a user {#acsg-set-the-access-group-of-a-user}

```ts
exe: { group: number (1..99) | "admin", user_id?: string, actions?: Action[] }   // actions: the Then chain, reading the SUCCESS text as ${response}
```

The target is `user_id`, or the consumer when `user_id` is absent (on a call that is not `consumeTicket()` with `auth: true`, that raises `AUTH_REQUIRED`). `"admin"` is access group `99`.

The same guards apply as to [`grantAccess()`](/api-reference/admin/README.md#grantaccess): the target must be a user of this project, confirmed and not suspended, and the project owner cannot be a target. A refusal is `ACTION_FAILED`, with the operation's own `code` and `message` in `detail`.

Answers the text the grant returns, `SUCCESS: Access has been granted to the user.`, which a Then chain reads as `${response}`, and a Check answer in it with the empty key.

```json
{ "act": "set_access_group", "exe": { "group": 2, "user_id": "${placeholder[BUYER]}" } }
```

`group` may be a reference too, such as `${placeholder[GROUP]}` filled by a [lookup table](/tickets/conditions.md#lookup-tables).

## `grant_record_access` (short code `acsr`): grant private access to a record {#acsr-grant-private-access-to-a-record}

```ts
exe: { record_id: string, user_id?: string | string[], actions?: Action[] }   // actions: the Then chain, reading the SUCCESS text as ${response}
```

The targets are `user_id` (one id or a list; on the dashboard, ids separated by commas), or the consumer. `record_id` must be a record id, not a unique id.

The grant is made on behalf of the record's uploader, so the rules of [`grantPrivateRecordAccess()`](/api-reference/database/README.md#grantprivateaccess) apply: a grantee must be an approved user or an invitation, and the project owner cannot be a grantee. The uploader must be a user of the project or the project owner; a record uploaded anonymously fails with `ACTION_FAILED` and `Record uploader is not a user.`. When none of the targets could be granted, the action fails with `No eligible user.`.

Answers the text the grant returns, such as `SUCCESS: Granted 1 user to private access of record: <record id>`.

```json
{ "act": "grant_record_access", "exe": { "record_id": "9x2K4mQ1pL8vB3nR6tW5yZ0cA7dF" } }
```

## `post_record` (short code `pstr`): post a record {#pstr-post-a-record}

Posts one record to the project's database, the way [`postRecord()`](/api-reference/database/README.md#postrecord) does from the SDK: the same keys, limits and errors. Two keys are the ticket's own: `user_id`, which decides who posts the record ([Who posts the record](#who-posts-the-record)), and `actions`, the Then chain every action has ([Then on every action](#then-on-every-action)). The full type is the `post_record` member of [`TicketAction`](/api-reference/tickets/README.md#ticketaction).

A ticket that runs when a record is created (`"event": { "type": "record_created", ... }`) cannot hold a `post_record`, at any depth: the record it posts could start the ticket again. See [What registration refuses next to an event](/tickets/conditions.md#what-registration-refuses-next-to-an-event).

```ts
{
  act: "post_record" | "pstr",
  exe: {
    table: {                                  // required; a plain name such as "orders" also works
      name: string;                           // required
      access_group?: "public" | "authorized" | "admin" | "private" | number; // 0 to 99
      subscription?: {
        is_subscription_record?: boolean;
        upload_to_feed?: boolean;
        notify_subscribers?: boolean;
        feed_referencing_records?: boolean;
        notify_referencing_records?: boolean;
      } | null;
    } | string;
    data?: any;                               // the record's data: any JSON
    index?: { name: string; value: string | number | boolean };
    tags?: string[];
    unique_id?: string;
    record_id?: string;                       // update this record instead of creating one
    reference?: string | null;                // a record ID or unique ID
    notification?: { title: string; body: string }; // the text of the push notification notify_subscribers sends
    readonly?: boolean;
    source?: {
      referencing_limit?: number | null;
      prevent_multiple_referencing?: boolean;
      can_remove_referencing_records?: boolean;
      can_modify_referencing_records?: boolean;
      only_granted_can_reference?: boolean;
      allow_granted_to_grant_others?: boolean;
      referencing_index_restrictions?: {
        name: string;
        value?: string | number | boolean;
        range?: string | number | boolean;
        condition?: "=" | "!=" | ">" | ">=" | "<" | "<=";
      }[] | null;
    };
    user_id?: string;                         // a user ID: post as this user. Absent: the project owner
    actions?: TicketAction[];                 // the Then chain: reads the record as ${response}
  };
  err?: TicketAction[];                       // error chain
  retry?: boolean;                            // try again on a failure
}
```

The record is described the way `postRecord()` takes it:

- **Where it goes.** `table` is the table, as `{ "name": "orders", "access_group": "admin" }` or a plain name such as `"orders"`, which is read as `{ "name": "orders" }`. `access_group` is who can read the record: `"public"`, `"authorized"`, `"admin"`, `"private"` or a number from 0 to 99; left out, the record is public on a create and unchanged on an update, and `"private"` needs `user_id`. `table.subscription` holds the subscription flags, needs `user_id`, and `null` clears them on an update. See [Creating Records](/database/create.md), [Access Restrictions](/database/access-restrictions.md) and [Subscription options](/database/subscription.md#subscription-options-overview).
- **What it holds.** `data` is the record's data, any JSON. `index` is one `{ "name", "value" }` pair to query the record by, the value text, a number or a boolean. `tags` is a list of tags; on an update it replaces the record's tags. See [Indexing](/database/indexing.md) and [Tags](/database/tags.md).
- **Which record.** `unique_id` is a name of your own for the record, and one record in the project can have it at a time: a post with a unique ID that a record already has is refused, and never updates that record ([A record posted once](#a-record-posted-once)). `record_id` updates a record instead of creating one, and takes the record's ID or its unique ID. See [Unique ID](/database/unique-id.md) and [Updating Records](/database/update-record.md).
- **Relations and flags.** `reference` is the record ID or unique ID of a record this one refers to, `source` the rules for the records that reference this one, and `readonly: true` makes the record read-only, which needs `user_id`. See [Referencing](/database/referencing.md), [Reference source settings](/database/referencing.md#reference-source-settings-in-postrecord) and [Readonly Record](/database/update-record.md#readonly-record).
- **The notification.** `notification`, as `{ "title": "...", "body": "..." }`, is the text of the push notification the uploader's subscribers get when the record is created with `table.subscription.notify_subscribers`. Both are needed, together at most 3072 bytes. Without it subscribers see a default text, and it is ignored on an update. See [Notifications](/database/subscription.md#notifications).
- **Who posts it.** `user_id`, a user ID or a reference that gives one; see [Who posts the record](#who-posts-the-record).
- **Then.** `actions`, a chain run after the post, reading the record as `${response}`; a Check answer in it reads the record's fields, such as `record_id`.

On the dashboard the card has a field for each of these: **Table**, **Access group** (with **Access group #** under Authorized), **Data**, **Index name** and **Index value**, **Tags**, **Unique ID**, **Record ID** and **Post as user**; `reference`, `readonly`, `source` and `subscription` sit under **Show advanced (JSON)**. See [On the dashboard](#on-the-dashboard).

Every value may hold references, such as `${body[order][id]}` or `${placeholder[BUYER]}`, filled in right before the action runs ([What is Templated](#what-is-templated)). A value that is one whole reference keeps its type, so `"value": "${placeholder[AMOUNT]}"` can put a number in the index.

Any other key is refused when the ticket is registered, with `Unknown key "<key>" in "actions[0].exe".`. That includes the `postRecord()` options a ticket does not take: `remove_bin`, `reference_private_key` and `progress`. A ticket cannot attach files to a record.

### Example

A payment webhook saving the order as a record of the buyer, under a unique ID built from the payment's own id:

```json
{
  "act": "post_record",
  "exe": {
    "table": {
      "name": "orders",
      "access_group": "authorized"
    },
    "unique_id": "order-${body[payment][id]}",
    "index": {
      "name": "buyer",
      "value": "${placeholder[BUYER]}"
    },
    "data": {
      "payment": "${body[payment][id]}",
      "amount": "${body[payment][amount_total]}"
    },
    "user_id": "${placeholder[BUYER]}"
  }
}
```

### A record posted once

A `unique_id` belongs to one record at a time in a project. The first post creates the record. A later post that would create a record with the same `unique_id` is refused, whatever table it names and whoever posts it: the action fails with `ACTION_FAILED` and the `detail` below, and the record that has the ID is left as it is.

```json
{ "code": "INVALID_REQUEST", "message": "Unique ID \"order-pay_a1B2c3\" is already taken." }
```

So a `unique_id` built from the sender's own id for the event or the object, as above, keeps a request that comes again from making a second record. Once that record is deleted the ID is free again, and the same request then runs as a first one. See [Unique ID](/database/unique-id.md). What it does not do:

- **It does not update the record.** To update, name the record in `record_id`, by its record ID or its unique ID. A `record_id` that no record has fails the action with code `NOT_EXISTS` and `Record "order-pay_a1B2c3" does not exists.`, so there is no single action that creates the record the first time and updates it after.
- **It does not let the chain go on.** The refusal is a failure like any other: the `err` chain of the `post_record` runs and [the consumption stops](#how-a-chain-runs). An `err` chain cannot hand the run back to the chain it came from. `retry` does not change it either: the post is tried again and refused on every try.
- **It does not stop two copies that run at the same moment.** The refusal is sure for a request that comes after the first post is done. When two posts with the same `unique_id` land in the same instant, both can go through and leave two records with that unique ID. A unique ID guards against a request that comes again later, not against two copies that run together.

That makes the place of the post in the chain the thing to decide. A repeated request does one of three things:

- **The post before the work that must happen once.** A repeat stops at the post, and nothing after it runs a second time. Put the actions that are safe to repeat before the post. A `set_access_group` is one only when setting that group again is always right: it sets the group on every repeat, also after you changed it by hand. A run that failed after the post is not finished by sending the request again, since the repeat stops at the post too; give those later actions an `err` chain that tells you. [A Payment Webhook](/tickets/examples.md#a-payment-webhook) is built this way.
- **The post last.** A request that failed on the way has posted nothing, so sending it again runs the whole chain and finishes it. Every action before the post runs on every repeat, also when the earlier request went through, and that repeat then fails at the post. Use it when every action before the post is safe to repeat.
- **A read first, the post last.** A [`get_records`](#getr-read-records) at the top of the chain reads the table by an index that holds the same id, and a Check answer in its Then chain passes only when no record is there:

```json
{
  "act": "get_records",
  "exe": {
    "table": { "name": "orders", "access_group": "admin" },
    "index": { "name": "payment", "value": "${body[payment][id]}" },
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
}
```

The row has an operator and no `value`, which reads "there is no first record" ([Null and undefined](/tickets/conditions.md#null-and-undefined)). The `post_record` at the end of the chain carries that same `index` and the `unique_id`. A repeat of a request that went through fails at the Check answer with `CONDITION_FAILED` before any work, and a request that failed before the post runs whole when it is sent again. Read by an index, not by `unique_id`: a `get_records` by a unique ID that no record has fails the action, so the first request would stop there. The read can miss a record posted a moment before, so two copies of one request that arrive together may both pass it and both do the work, and the post at the end does not always stop the second one, as said above.

In all three, a repeat that is stopped is a failed consumption, answered 400. A sender that retries on that answer keeps sending the request: turn on [`return200`](/tickets/conditions.md#return200-and-method), or put a [Respond](#resp-answer-the-caller) in the `err` chain of the action that stops the repeat.

### Who posts the record

- **Without `user_id`**, the project owner posts it. The project owner is not a user of the project, so a record it creates cannot be private, read-only or carry subscription settings (see [What Project Owners Cannot Do](/admin/intro.md#what-project-owners-cannot-do)); the post is refused and the action fails with `ACTION_FAILED`. The exception is an update of another user's record (`record_id`), which the project owner may make read-only or whose subscription settings it may change.
- **With `user_id`**, that user posts it and the record is theirs. Write `${user[user_id]}` for the consumer of a `consumeTicket()` call with `auth: true` (see [User](/tickets/conditions.md#user)), or a placeholder a condition row captured, such as `${placeholder[BUYER]}`. Once its references are filled in, the value must be:
  - a user ID, which is a UUID such as `8f3a2c1e-4b5d-4e6f-9a7b-1c2d3e4f5a6b`. Anything else, an empty value included, fails with `ACTION_FAILED`, code `INVALID_PARAMETER` and `Post as user ("user_id") is not a valid user ID (UUID).`
  - not the project owner's own ID, which fails with `Post as user cannot be the project owner. Leave it empty to post as the project owner.`
  - The post follows that user's access group, as their own `postRecord()` would: a record above it fails with `User has no access to this group.`, unless it references a record the user was granted and stays at or below that record's access group (see [Access Restrictions](/database/access-restrictions.md)). To keep a record out of the user's reach, post it without `user_id`.
  - a user of this project who is active, otherwise the action fails with `User does not exist.` or `User is not active.`

Any other refusal of the post fails the action with `ACTION_FAILED`, with the operation's `code` and `message` in `detail`.

### On the dashboard

- **Access group** is **Public**, **Authorized**, **Private** or **Admin**, as on the Database page; under **Authorized** an **Access group #** from 1 to 99 narrows the record to that group (blank is 1). It starts at **Public** and is always saved with the action. An action saved without one opens as **Public**.
- **Show advanced (JSON)** takes `reference`, `readonly`, `source` and `subscription` only: the first three go into the post, `subscription` into the table. Saving refuses any other key, a value of the wrong type and a misspelt flag. A key the card has its own field for, such as `table` or `data`, is refused with the field to use.
- Saving refuses an action that creates a private or read-only record, or one with subscription settings, while **Post as user** is empty, and marks the field that asks for it. An action with a `record_id` is checked when it runs instead, since the project owner may keep another user's record private or make it read-only.

### What `${response}` holds

The record, as [`postRecord()`](/api-reference/database/README.md#postrecord) resolves with it: the [`RecordData`](/api-reference/data-types/README.md#recorddata) type. Records posted by a ticket are written on the server, so they are never client-side [encrypted](/database/encryption.md), even into `private`.

For the example above, the Then chain reads this as `${response}`, and a Check answer in it reads the same fields by key (the ids are made up):

```json
{
  "record_id": "Xp7kQ2m9Lr4Aab3cdk12",
  "unique_id": "order-pi_3Ns8Qw2eZvKYlo2C",
  "user_id": "5b0f9c2e-7d31-4a8e-9f6b-2c4d1e8a7b30",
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
  "index": { "name": "buyer", "value": "5b0f9c2e-7d31-4a8e-9f6b-2c4d1e8a7b30" },
  "data": { "payment": "pi_3Ns8Qw2eZvKYlo2C", "amount": 14890 },
  "uploaded": 1791532099306,
  "updated": 1791532099306,
  "readonly": false,
  "referenced_count": 0,
  "source": {
    "referencing_limit": null,
    "prevent_multiple_referencing": false,
    "can_remove_referencing_records": false,
    "can_modify_referencing_records": false,
    "only_granted_can_reference": false
  },
  "ip": "203.0.113.10",
  "bin": {}
}
```

`${response[record_id]}` is the record's id, `${response[data][amount]}` the amount it holds and `${response[table][name]}` its table; a Check answer row with the key `record_id` captures the id into a placeholder. `tags`, `reference` and `updated_by` appear when the record has them: `updated_by` is the user ID of whoever made the record's last update when that was not its uploader, for example a `post_record` that updates another user's record. `ip` carries the address only when the action posts as the record's uploader, as the project owner (no `user_id`) or as an admin in access group 99; otherwise it is an empty string, or `0.0.0.0` for a record posted by a signed-out user.

## `get_records` (short code `getr`): read records {#getr-read-records}

Reads records from the project's database, the way [`getRecords()`](/api-reference/database/README.md#getrecords) does from the SDK: the same query, the same access rules and the same errors. Two keys are the ticket's own: `user_id`, which decides who reads ([Who reads the records](#who-reads-the-records)), and `actions`, the Then chain every action has. The full type is the `get_records` member of [`TicketAction`](/api-reference/tickets/README.md#ticketaction).

```ts
{
  act: "get_records" | "getr",
  exe: {
    record_id?: string;                       // one record, by its record ID
    unique_id?: string;                       // one record, by its unique ID
    table?: {                                 // a plain name such as "orders" also works
      name: string;
      access_group?: "public" | "authorized" | "admin" | "private" | number; // 0 to 99; needed with index or tag
      subscription?: string;                  // a user ID: the subscription records of that user
    } | string;
    reference?: string;                       // the records that reference this record ID or unique ID
    index?: {
      name: string;                           // an index name, or "$uploaded", "$updated", "$referenced_count", "$user_id"
      value: string | number | boolean;
      condition?: "=" | ">" | ">=" | "<" | "<=";
      range?: string | number | boolean;
    };
    tag?: string;
    limit?: number;                           // how many records at most; default 50
    ascending?: boolean;                      // the order, as in getRecords(): with an index, by the index value; false reverses it
    startKey?: { [key: string]: any };        // the startKey of an earlier answer: read the page after it
    user_id?: string;                         // a user ID: read as this user. Absent: the project owner
    actions?: TicketAction[];                 // the Then chain: reads the answer as ${response}
  };
  err?: TicketAction[];                       // error chain
  retry?: boolean;                            // try again on a failure
}
```

The query is written the way `getRecords()` takes it, with the keys of its second argument (`limit`, `ascending`, `startKey`) beside the others:

- **Which records.** At least one of `record_id`, `unique_id`, `table` and `reference`; registration refuses an action with none, with `"actions[0].exe" needs at least one of "record_id", "unique_id", "table" or "reference".`, and when references leave all four empty the action fails with `ACTION_FAILED` and `Nothing to read: "record_id", "unique_id", "table" and "reference" are all empty once their references are filled in.` `record_id` or `unique_id` reads one record. `record_id` also finds a record by its unique ID, so when the value comes from the request on an open endpoint, a caller who can guess a unique ID reaches that record: check more than the table in the Then chain. `table` lists a table, as `{ "name": "orders", "access_group": "admin" }` or a plain name such as `"orders"`, which is read as `{ "name": "orders" }`; unlike a `post_record`, no access group is filled in for you. `reference` lists the records that reference a record. See [Fetching Records](/database/fetch.md) and [Referencing](/database/referencing.md).
- **Narrowing a table.** `index` and `tag` work as in `getRecords()`, and both need the table's `name` and `access_group`. See [Indexing](/database/indexing.md) and [Tags](/database/tags.md). A record's tags are indexed a moment after it is posted or updated, so a `tag` read can meet a record that has just lost the tag: that record is left out, and a page can hold fewer records than `limit`, even none, while `endOfList` is `false`. To take one record with a tag, read with a larger `limit`, such as `20`, and use `list[0]`, not `limit: 1`.
- **How many.** `limit`, `ascending` and `startKey`, as in [`FetchOptions`](/api-reference/data-types/README.md#fetchoptions). With an `index`, the records come in the order of the index value, lowest first; `ascending: false` reverses it.
- **Who reads.** `user_id`, a user ID or a reference that gives one; see [Who reads the records](#who-reads-the-records).
- **Then.** `actions`, a chain run after the read, reading the answer as `${response}`.

Every value may hold references, and a value that is one whole reference keeps its type, so `"limit": "${body[limit]}"` stays a number and `"startKey": "${body[startKey]}"` stays an object ([What is Templated](#what-is-templated)). Any other key is refused when the ticket is registered, with `Unknown key "<key>" in "actions[0].exe".`. A ticket has no key to open a private record with, so there is no `private_key`.

On the dashboard the **Read records** card has a field for each of these: **Record ID**, **Unique ID**, **Table**, **Access group** (with **Access group #** under Authorized), **Subscription**, **Reference**, **Index name**, **Index value**, **Index condition**, **Index range**, **Tag**, **Limit**, **Order**, **Start key** and **Read as user**.

### Example

A signed-in user asks for a download. The ticket looks for an order of that user, and grants the file's record only when one is there:

```json
{
  "act": "get_records",
  "exe": {
    "table": {
      "name": "orders",
      "access_group": "admin"
    },
    "index": {
      "name": "buyer",
      "value": "${user[user_id]}"
    },
    "limit": 1,
    "actions": [
      {
        "act": "check_answer",
        "exe": {
          "response": [
            {
              "key": "list[0][record_id]",
              "operator": "!="
            }
          ]
        }
      },
      {
        "act": "grant_record_access",
        "exe": {
          "record_id": "9x2K4mQ1pL8vB3nR6tW5yZ0cA7dF"
        }
      }
    ]
  }
}
```

The orders were posted by [A Payment Webhook](/tickets/examples.md#a-payment-webhook) into an admin table the user cannot read, with the buyer's user ID as the index. The Check answer's row has an operator and no `value`, which compares with [`undefined`](/tickets/conditions.md#null-and-undefined): it passes when the list has a first record. A user without an order fails there with `CONDITION_FAILED`, and the grant never runs.

### Who reads the records

- **Without `user_id`**, the project owner reads, and every access group is open to it. One thing is kept from the project owner: a private record of a user comes back with its `data` as `{ "__is_private__": null }`, as it does from `getRecords()`, unless the owner was given access to it. See [Private records](/admin/permissions.md#private-records).
- **With `user_id`**, that user reads, and the answer holds what their own `getRecords()` would: the records their access group opens, and their own private records. Write `${user[user_id]}` for the consumer of a `consumeTicket()` call with `auth: true`, or a placeholder a row captured. Once its references are filled in, the value must be:
  - a user ID, which is a UUID. Anything else, an empty value included, fails with `ACTION_FAILED`, code `INVALID_PARAMETER` and `Read as user ("user_id") is not a valid user ID (UUID).`
  - not the project owner's own ID, which fails with `Read as user cannot be the project owner. Leave it empty to read as the project owner.`
  - a user of this project who is active, otherwise the action fails with `User does not exist.` or `User is not active.`

Any refusal of the read itself fails the action with `ACTION_FAILED`, with the operation's `code` and `message` in `detail`, as [`getRecords()`](/api-reference/database/README.md#getrecords) would reject. A refusal that the same call would get again, such as a missing record or a query that is not valid, is not retried.

### What a read answers

What [`getRecords()`](/api-reference/database/README.md#getrecords) resolves with: the records in `list`, each a [`RecordData`](/api-reference/data-types/README.md#recorddata), `endOfList`, and `startKey`. A read by `record_id` or `unique_id` answers the same shape, with the one record in `list`.

```json
{
  "list": [
    {
      "record_id": "Xp7kQ2m9Lr4Aab3cdk12",
      "unique_id": "order-pay_a1B2c3",
      "user_id": "5b0f9c2e-7d31-4a8e-9f6b-2c4d1e8a7b30",
      "table": { "name": "orders", "access_group": "admin" },
      "index": { "name": "buyer", "value": "5b0f9c2e-7d31-4a8e-9f6b-2c4d1e8a7b30" },
      "data": { "payment": "pay_a1B2c3", "amount": 4200 },
      "uploaded": 1791532099306,
      "updated": 1791532099306
    }
  ],
  "endOfList": true,
  "startKey": "end"
}
```

`${response[list][0][data][amount]}` reads the first record's amount, `${response[list][0][user_id]}` its uploader, and a Check answer row with the key `list[0][record_id]` checks or captures its id. Each record carries the other fields a [posted record](#what-response-holds) does.

- **Nothing found is not a failure.** A `table` query that matches nothing, a table never posted to included (a misspelt name too), answers an empty `list` with `endOfList` `true`, and the chain goes on. So does a `reference` to a record that nothing references. A `reference` given as a unique ID that no record has fails the action with `NOT_EXISTS`. To stop when there is no record, put a Check answer row on `list[0][record_id]` in the Then chain, as in the example. A reference to a record that is not there, such as `${response[list][0][record_id]}` on an empty list, fails the action that reads it with `PATH_NOT_FOUND`.
- **A record named by its ID must exist.** With `record_id` or `unique_id`, a record that does not exist fails the action with `ACTION_FAILED` and `detail: { "code": "NOT_EXISTS", ... }`, and its `err` chain runs. That failure is not retried.
- **More records than one read holds.** `endOfList` is `false` and `startKey` holds the place to go on from. A chain has no loop, so the next page is read by a later run: the ticket calls its own POST link with `${response[startKey]}` in a JSON body, and that run reads with `"startKey": "${body[startKey]}"`. See [Walking a List](/tickets/examples.md#walking-a-list) for a ticket that calls itself.

## `request` (short code `req`): HTTP request with its own condition and chain {#req-http-request-with-its-own-condition-and-chain}

Sends one HTTP request from the server and can run more actions on its answer. The full type is the `request` member of [`TicketAction`](/api-reference/tickets/README.md#ticketaction).

```ts
{
  act: "request" | "req",
  exe: {
    url: string;                                     // required: http:// or https:// and a hostname; references in it are percent-encoded
    method?: "GET" | "HEAD" | "POST" | "PUT" | "PATCH" | "DELETE" | "OPTIONS"; // default "GET"; written out, never a reference
    secretName?: string;                             // a Secret Key of the project, written out; its value is ${CLIENT_SECRET} in headers, data and params
    headers?: { [name: string]: string };            // request headers, values templated; Host and X-Skapi-Ticket cannot be set
    data?: any;                                      // the request body, on POST, PUT and PATCH only: JSON with a content-type: application/json header, form encoded otherwise (nested values under bracket keys)
    params?: { [key: string]: any };                 // the query string, on every method; a value that is not text is sent as compact JSON
    timeout?: number;                                // seconds each HTTP call may take, 1 to 300, written out; default 10
    actions?: TicketAction[];                        // the Then chain, run on an answer below 300: ${response} is the response
  };
  err?: TicketAction[];                              // error chain
  retry?: boolean;                                   // try again on a failure
}
```

`url`, `headers`, `data` and `params` are templated right before the call ([What is Templated](#what-is-templated)); `method`, `secretName` and `timeout` are used as written, and each nested action is templated when it runs. On the dashboard the card has **URL**, **Method**, **Secret key**, **Headers** and **Query** (JSON objects), **Data**, the request body, shown for POST, PUT and PATCH, and **Timeout**, in seconds. Any other key is refused when the ticket is registered, with `Unknown key "<key>" in "actions[0].exe".`.

`method` is one of `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE` and `OPTIONS`. Any other name, `CONNECT` and `TRACE` included, is refused when the ticket is registered, with `"actions[0].exe.method" should be one of GET, HEAD, POST, PUT, PATCH, DELETE, OPTIONS.` `data` is sent as the body of a `POST`, a `PUT` and a `PATCH`; on the other four methods no body is sent, whatever `data` holds. The answer to a `HEAD` has no body, so its `${response[body]}` is empty text.

Every request also carries `X-Skapi-Ticket: <service_id>/<ticket_id>`, so your server can tell which ticket is calling.

A request sends text: a JSON or form-encoded body, never multipart and never a file's bytes, so where the API takes a URL send one (a hosted file's, or a temporary URL of a record file). Its headers go as written: there is no request signing (OAuth 1.0a), and no action can change a Secret Key, so a token that expires is not refreshed by a ticket. Store a long-lived token, or get a session token with one `request` and use `${response[body][token]}` in its Then chain. To use a record of the project in a request, read it first with a [`get_records`](#getr-read-records) and send what it holds from that action's Then chain.

### A form-encoded body

Without a `content-type: application/json` header, `data` is sent form encoded (`application/x-www-form-urlencoded`), which is what many APIs take in place of JSON. A plain value is one `key=value` pair. A nested value is sent under bracket keys, which is how APIs that take a form body read nested fields:

| in `data` | sent as |
|---|---|
| `"quantity": 1` | `quantity=1` |
| `"metadata": { "user_id": "u1" }` | `metadata[user_id]=u1` |
| `"items": [ { "price": "p1", "quantity": 1 } ]` | `items[0][price]=p1&items[0][quantity]=1` |
| `"metadata": { "tags": ["a", "b"] }` | `metadata[tags][0]=a&metadata[tags][1]=b` |
| `"expand": ["a", "b"]` (a list of plain values at the top) | `expand=a&expand=b` |
| `"metadata[user_id]": "u1"` (a flat key written with brackets) | `metadata[user_id]=u1` |

An object becomes `key[sub]`, at any depth. A list that holds an object or another list, and every list below the top level, becomes `key[0]`, `key[1]` and so on. A list of plain values at the top level repeats its key, so an API that wants `expand[]=a&expand[]=b` gets it from the flat key `"expand[]": ["a", "b"]`. A flat key written with brackets is sent as written, so a ticket that already spells its fields that way sends the same body as before. The brackets are percent-encoded on the wire, as every form body does it.

Three things to know:

- A whole reference keeps its type, so `"metadata": "${body[meta]}"` sends whatever object the request carried, one `metadata[...]` pair for each of its fields. Name the fields yourself (`"metadata": { "user_id": "${body[meta][user_id]}" }`) when the caller should not choose them.
- A form body may nest **32 levels** deep. One nested deeper, and a `data` that is a list instead of an object, is not sent: the action fails with `REQUEST_FAILED`, `detail: { "reason": "connection" }`, before anything is dialled, and a `retry` does not try it again.
- `true`, `false` and `null` are sent as the text `True`, `False` and `None`, and an empty object or list sends nothing. Send text (`"true"`) where the API expects it.

`params` is different: a nested value in the query string is sent as compact JSON, not under bracket keys. Where the API takes JSON, send JSON.

A `request` may call a ticket URL of this project, that is a URL with `/tp/<service_id>/`, `/tg/<service_id>/` or `/tpa/<service_id>/`, only after a [Respond](#resp-answer-the-caller) on its chain path: a Respond earlier in the same chain, one inside an earlier action's Then chain (that chain always runs with its action), or one in an ancestor chain before the branch. A Respond in an error chain, or in a later action, does not count. Anywhere else, registration refuses the ticket with `"actions[...].exe.url" calls a ticket of this project before any Respond action: the call would run inside the request it is answering, and a ticket that calls itself this way loops with no queue. Put a Respond action before it, so the call runs as a queued run.` Without the Respond the call is made while the original request is still being answered, so a ticket that calls itself recurses with no queue, no delay and no log row between calls; after a Respond the rest of the chain is a [queued run](#going-on-later-queued-runs), which is counted, delayed or scheduled, and logged. The dashboard shows the same warning under the **URL** field and refuses the save. See [URL and address rules](#url-and-address-rules). A ticket that runs when a record is created may not call a ticket URL of its own project at all, Respond or not; see [What registration refuses next to an event](/tickets/conditions.md#what-registration-refuses-next-to-an-event).

### Headers

`headers` are sent as written, their values templated. Two headers are the engine's own, and a ticket cannot set either: registration refuses them whatever their case or surrounding spaces.

- **`Host`** is always the host of the `url`: `"actions[0].exe.headers.host": the "Host" header cannot be set: it is always the host of the URL.`
- **`X-Skapi-Ticket`** is added to every call: `"actions[0].exe.headers.X-Skapi-Ticket": the "X-Skapi-Ticket" header cannot be set: Skapi adds it to every request a ticket sends.` A copy in a ticket saved before this rule is dropped from the call.

A header name must be ASCII, with no `:`, line break or NUL. A header value cannot hold a line break, NUL or a character outside Latin-1. What you write is checked when you register, so a header that could never be sent is refused before it is saved:

- a name: `"actions[0].exe.headers.X-Näme": the "X-Näme" header cannot be sent: a header name is ASCII, without ":", line breaks or NUL.`
- the text of a value outside its `${...}` references (a `$${...}` counts as the `${...}` it writes): `"actions[0].exe.headers.X-Name": the "X-Name" header cannot be sent: a header value cannot hold line breaks, NUL or characters outside Latin-1 (send such values in the body).` The message never quotes the value.

What a reference fills in is known only when the call is made, and a value read from the request easily breaks the rule (a customer name in Korean, say). Such a call fails with `REQUEST_FAILED` and `detail: { "reason": "invalid_header", "header": "<name>" }` before anything is sent, with the same rule in its message: `The "X-Name" header of the request to "api.example.com" cannot be sent: a header value cannot hold line breaks, NUL or characters outside Latin-1 (send such values in the body).` Send such values in the body.

### A slow API: `timeout`

Each HTTP call waits **10 seconds** for its answer. An API that takes longer, such as an AI model writing a long answer, needs `timeout`: the seconds each call of this `request` may take, a number from 1 to 300, written out.

```json
{
  "act": "request",
  "exe": {
    "url": "https://ai.example.com/v1/answer",
    "method": "POST",
    "headers": { "content-type": "application/json" },
    "data": { "prompt": "${body[text]}" },
    "timeout": 20
  },
  "retry": true
}
```

- The whole run still has its [time budget](#limits-and-the-time-budget), and a call never waits longer than the run has left. A run a caller waits on has 25 seconds: a call with `"timeout": 20` that starts 10 seconds into it waits at most 15. A run in the background (an event run, a call that waited in line, the rest after a Respond) has 300 seconds, so a call that needs more than 25 belongs there: put a [Respond](#resp-answer-the-caller) with a `resume` before it, and the caller gets its answer while the call goes on in a queued run. Each queued run counts toward the month's queued ticket runs; see [Going on later](#going-on-later-queued-runs).
- A call that takes longer fails with `REQUEST_FAILED` and `detail: { "reason": "timeout" }`. With `retry: true` it is tried again while the budget holds the pause and a second more, each try with what is left: in a run a caller waits on, `"timeout": 20` gives a first try of 20 seconds and a second of about 4, and the default of 10 gives tries of 10, 10 and about 2.
- Registration refuses anything else, a reference included: `"actions[0].exe.timeout" should be a number of seconds from 1 to 300, written out: how long each HTTP call of this request may take. A run a caller waits on has 25 seconds in all, a run in the background (an event, a queued run, the rest after a Respond) 300, and a call never waits longer than the run has left.`

### Failures and the answer

A status of 300 or above, a refused address, a connection error or a timeout raises `REQUEST_FAILED`, with `detail: { status, body }` or `detail: { reason }`. `body` is the parsed answer, or, when its text is longer than 4 KB, the first 4 KB of that text (compact JSON for a JSON answer). Redirects are never followed: a 3xx is a failure. The Then chain runs only on an answer below 300.

Answers the **whole response**: `status`, `headers` (names in lowercase) and the parsed `body`. The Then chain reads it as `${response}`:

```json
{
  "status": 200,
  "headers": { "content-type": "application/json", "x-request-id": "7f3a2c1e" },
  "body": { "status": "ok", "shipment": { "id": "shp_9x4c" }, "carrier": "dhl" }
}
```

`${response[body][carrier]}` reads `dhl`, `${response[status]}` the status and `${response[headers][content-type]}` a header. A body that is not JSON is its text under `body`. A ticket saved before 2026-10-09 keeps answering the body alone until it is saved again; see [A request's answer was its body](/deprecated/deprecated.md#a-request-s-answer-was-its-body).

```json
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
  }
}
```

The Check answer's row reads the response: its key `body[status]` is the body's `status`. The `post_record` after it runs only when the row passes; inside it, `${response[body][shipment][id]}` and `${response[body][carrier]}` read the body, while `${body[payment][id]}` still reads the request the ticket received.

### Checking the response

The response is checked by a [Check answer](#cond-check-answer) placed in the `request`'s Then chain. Its rows read the whole response, whatever its shape:

- a key is a path in the response: `status` the HTTP status, `headers[content-type]` a header (names in lowercase), `body[status]` or `body[shipment][id]` a field of the parsed body, and `""` the whole response as text. Rows follow [the key rule](/tickets/conditions.md#rows-on-the-same-key) of the ticket's own `body` rows: every key listed must pass, rows on the same key are alternatives, and a missing field is a mismatch.
- [`null` and `undefined`](/tickets/conditions.md#null-and-undefined), captures, `setValueWhenMatch` and [lookup tables](/tickets/conditions.md#lookup-tables) work the same way. A replacement lands in the response, so the actions after the Check answer read it as `${response[...]}`, and captures land in the shared placeholder pool.

The rest of the chain runs after it, reading the answer as `${response}`. It may hold any action, another `request` with a Secret Key of its own included, whose own Then chain reads its answer as `${response}`. A failure anywhere inside, in the HTTP call or in the Then chain, is the failure of this `request` action: its `err` chain runs, and `${error[path]}` names the innermost action that failed. It is answered with `stage: "action"` and, in `action`, the innermost action that failed (this `request` for its HTTP call, the Check answer for a response that does not pass, the nested action for anything else), never as a bare condition failure, and is always logged.

### Sending a Secret Key

A `request` can send one of your project's [Secret Keys](/api-bridge/client-secret-request.md#registering-secret-keys), such as the API key of the service it calls, without the key ever being written into the ticket. Name the key in `secretName` (on the dashboard, the **Secret key** select of an HTTP request action), and write `${CLIENT_SECRET}` where its value goes:

```json
{
  "act": "request",
  "exe": {
    "url": "https://api.example.com/v1/orders/${body[order][id]}",
    "method": "GET",
    "secretName": "orders_api_key",
    "headers": {
      "Authorization": "Bearer ${CLIENT_SECRET}"
    }
  }
}
```

- **`secretName`** is the literal name of a Secret Key, never templated. It must exist when you register; otherwise registration is refused with `"actions[0].exe.secretName": no secret key named "orders_api_key" in Secret Keys.`
- **`${CLIENT_SECRET}`** is replaced by that key's value, in the **values** of this same `request`'s `headers`, `data` and `params`, and nowhere else. Write it with braces: the bare `$CLIENT_SECRET` of `forwardRequest()` is plain text in a ticket.
- **Where it is refused.** Registration refuses `${CLIENT_SECRET}` in the `url`, in a header name or any other key, in a `request` without `secretName`, in every other action, and in condition rows. Each refusal says where it was found and why.
- **A written-out host.** With `secretName` set, the URL's scheme and host must be written out, with no reference before the path, so a request can never choose where the key goes: `https://api.example.com/v1/orders/${body[order][id]}` is accepted, `https://${placeholder[HOST]}/v1/orders` is refused.
- **Nothing in the request can reach it.** The key is read on the server when the action runs. A request that sends a field called `CLIENT_SECRET`, or the text `${CLIENT_SECRET}` in a value that ends up in the call, sends exactly that text: templating runs once and never expands a value it has just filled in.
- **Never shown back.** Before the response is checked, handed to the nested actions, written to the log, or put into a `REQUEST_FAILED` error, the key's value is replaced by the text `${CLIENT_SECRET}` wherever it is found: in the body, in the response headers, and in the text of a connection error. A copy is found as sent, and escaped up to three times over. Each time it is escaped, any of these notations may be used, mixed character by character: percent-encoding (hex in either case, and `%uXXXX`), backslash escapes (`\uXXXX`, `\u{...}`, `\xXX`, `\/` and the other short escapes), and HTML character references (`&#x2F;`, `&#47;`, `&sol;`). So a key percent-encoded twice inside a redirect link, or written with `&#37;2F` for its `/`, is still found. There are two limits. A copy escaped four times over is not found. And a copy is not guaranteed to be found when one round of escaping escapes only part of an escape the round before it wrote, and the part it leaves as written still reads as an escape on its own: that part is then decoded one round too early, as another character. For a character outside ASCII, the escape is the whole run of `%XX` bytes that writes it. For example, `%&#68;0%BA` is the `%D0%BA` of `к` with only its first `D` escaped, so `%BA` is read alone; `&#3&#x32;&#X3B;` is the `&#32;` of a space with only `2;` escaped, so `&#3` is read alone, since a reference without its `;` is accepted. Percent-encoding, backslash escaping and HTML escaping, each applied to the whole text, never split an escape this way. A space and a `+` count as the same character. When the text right before a copy runs into it as the start of an escape (`5%` before a copy that begins with `ab`), the replacement starts where that escape starts. All of this happens before a long error `body` is cut to 4 KB, and a cut that would end partway into a copy of the key, or partway into an escape, drops that part. The call itself is never logged.
- **Long answers.** An answer of any size is searched whole and passed on whole: nothing is cut, so a JSON body of any size still parses, and a Check answer, `${response}` and the log read all of it. A body longer than 131,072 characters is searched that many characters at a time, and a copy that runs from one stretch into the next is found as if the body were read at once. While it searches, the call checks the run's [time budget](#limits-and-the-time-budget) (25 or 300 seconds) about every 131,072 characters. When the budget runs out while the answer is being searched, the action fails with `REQUEST_FAILED`, `detail: { "reason": "timeout" }` and the message `The request to "<host>" timed out.`, and nothing of the answer is passed on. Only the answer to a `request` that names a `secretName` is searched, so no other call can fail this way.
- **Missing key.** When the key no longer exists in Secret Keys, the action fails with `REQUEST_FAILED` and `detail: { "reason": "secret_missing", "secretName": "orders_api_key" }`, and nothing is sent.
- **Access** does not apply. A ticket reads the key on the server, on your behalf, so the key's access group, which says which users may send it with `forwardRequest()`, plays no part: a ticket can use any key of your project. That also means a key a ticket uses is not kept for tickets: any user who reaches its access group can send it with `forwardRequest()` to its Destinations and read the answer. A key that only your tickets use should have the access **Tickets and admins only (99)**. See [A Key Only Your Tickets Use](/api-bridge/client-secret-request.md#a-key-only-your-tickets-use).

Each call is held to the **Destinations** of the key it carries, the per-key allowlist described under [Restricting Where a Key Can Be Sent](/api-bridge/client-secret-request.md#restricting-where-a-key-can-be-sent). A key with no destinations may be sent anywhere a ticket can call. A call that carries no key is not restricted by any key. A refused call fails with `REQUEST_FAILED` and `detail: { "reason": "refused_address" }` before the address is resolved or dialled. The list is read with the key itself, from a lookup held for at most 60 seconds, so narrowing a key's Destinations takes effect within a minute.

:::tip
Give every key a ticket sends Destinations that cover only the API it is for, such as `https://api.example.com/v1/orders`. Then no edit to the ticket, and nothing a request carries, can send it anywhere else.
:::

### URL and address rules

Registration validates the shape of the URL; consumption vets the address on every call.

- The URL must start with `http://` or `https://` written out, followed by a hostname: no IP literal, no userinfo (`user@` or `user:password@` before the host). A URL that is one whole reference, such as `${placeholder[URL]}`, is refused.
- A value interpolated into the URL with `${...}` is **percent-encoded** as one piece, `/`, `?`, `#`, `&` and `=` included, so a value from the request cannot add path segments or query parameters. A value that is `.` or `..` is refused with `REQUEST_FAILED` and `reason: "refused_address"`.
- The URL is sent the way a browser sends it. A tab or line break anywhere in it is removed, not encoded: `/a<tab>b` goes out as `/ab`. So are spaces and control characters up to U+001F before the scheme. A hostname outside ASCII is IDNA-encoded: `https://bücher.example/` calls `xn--bcher-kva.example`. In the path and query, a space, any other control character and every character outside ASCII is percent-encoded as UTF-8: `/a b/é` goes out as `/a%20b/%C3%A9`. Text that is already percent-encoded is sent as written. Every rule below reads the encoded hostname, so a name that only looks different, such as one written in fullwidth letters, is judged as the host it reaches.
- A Secret Key's Destinations are compared with the URL as sent, so list what is sent: a hostname outside ASCII in its encoded form (`https://xn--bcher-kva.example`), and a path outside ASCII percent-encoded with uppercase hex, as the engine writes it (`https://api.example.com/caf%C3%A9`, not `/café`, which can never match). A path your URL already writes percent-encoded is compared as you wrote it.
- Registration refuses a hostname that cannot be encoded, such as `bü..x`, or that holds a character standing for `/`, `?`, `#`, `@` or `:` once normalized, such as the fullwidth `／` of `ex／ample.com`, with `"actions[0].exe.url": URL has an invalid hostname.` It refuses a hostname that is an IP address once encoded, such as `１２７.０.０.１` in fullwidth digits or `8.8.8.8.` with a trailing dot, and any `[` or `]` in the host, with `"actions[0].exe.url": URL must use a hostname, not an IP address.` A call made from a stored URL is refused the same way, with `REQUEST_FAILED` and `reason: "refused_address"`.
- The engine resolves the host and refuses loopback, link-local (`169.254/16`, `fe80::/10`), private (`10/8`, `172.16/12`, `192.168/16`, `fc00::/7`), unspecified and IPv4-mapped forms of those.
- A ticket may call a ticket URL (`*.skapi.dev`): another ticket of any project, or itself, which is how a chain repeats (see [Repeating Every 30 Minutes](/tickets/examples.md#repeating-every-30-minutes)). A call to a ticket URL of **this** project (a URL with `/tp/<service_id>/`, `/tg/<service_id>/` or `/tpa/<service_id>/`) must come after a Respond on its chain path: a Respond earlier in the same chain, inside an earlier action's Then chain, or in an ancestor chain before the branch; one in an error chain or in a later action does not count. Otherwise registration refuses it with `"actions[...].exe.url" calls a ticket of this project before any Respond action: the call would run inside the request it is answering, and a ticket that calls itself this way loops with no queue. Put a Respond action before it, so the call runs as a queued run.` Without the Respond the call is made while the original request is still being answered, so a self-calling ticket recurses with no queue, no delay and no log row between calls; after a Respond the rest runs as a queued run, counted, delayed or scheduled, and logged. The dashboard shows the same warning under the **URL** field and refuses the save. The raw API gateway hosts (`*.execute-api.*.amazonaws.com`) stay refused. A call to a ticket of another project has no such rule: a loop with no wait in it ends when the call's 10-second timeout fails it with `REQUEST_FAILED`, and a loop that waits (a Respond with `resume`) is bounded by the plan's queued ticket runs.
- The connection is pinned to the vetted address. Redirects are never followed; a 3xx is `REQUEST_FAILED` with its status.
- A call that carries a Secret Key must be on that key's Destinations, when it has any. See [Sending a Secret Key](#sending-a-secret-key).
- Every request carries `X-Skapi-Ticket: <service_id>/<ticket_id>`.

A refused address is `REQUEST_FAILED` with `reason: "refused_address"`.

## `send_email` (short code `mail`): send an e-mail {#mail-send-an-e-mail}

```ts
exe: {
  template: string;                                  // the template ID of a custom e-mail template, written out
  to?: string;                                       // one e-mail address, templated: "${user[email]}"
  user_id?: string;                                  // or a user ID, templated: the e-mail goes to that user's own verified address
  placeholders?: { [name: string]: string | number | boolean }; // values for the template's own ${name} placeholders, templated
  in_reply_to?: string;                              // a message ID, templated: the e-mail answers that e-mail, in its conversation
  references?: string;                               // message IDs separated by spaces, templated; in_reply_to's ID when not given
  reply_to?: string;                                 // one e-mail address, templated: the Reply-To; the project's e-mail address when not given
  actions?: TicketAction[];                          // the Then chain, reading the SUCCESS text as ${response}
}
```

Sends one e-mail from the project's email alias: the custom template `template` names, with its subject, to the address `to` resolves to, or to the user `user_id` names. An action has exactly one of `to` and `user_id`. Registration refuses one that has both with `"actions[0].exe" takes "to" or "user_id", not both.`, and one that has neither. Custom templates are the **Custom** tab of the `Automated Emails` page: a template sent to that tab's address like any other, identified by its **template ID** rather than set in use. See [Custom e-mails](/email/email-templates.md#custom-e-mails).

- **The project needs an email alias.** The e-mail goes out from the alias, never from the project ID. Register it on the project's `Settings` page. The e-mail's From is `<alias>@mail.skapi.com` under the project's name, and the action cannot change it. Its Reply-To is the project's e-mail address, the project owner's, so a reply goes to the owner's inbox, unless `reply_to` names another address. On a project that has none the action fails with `ACTION_FAILED`, code `INVALID_REQUEST` and `Register an email alias first. A ticket sends its e-mails from the project's alias: set one on the project's Settings page.`, whichever of `to` and `user_id` it has. It fails before the template is read or the user looked up: nothing is sent, counted or skipped, it is not retried, and its `err` chain runs. A newly registered alias reaches a ticket within a minute.
- **`template`** is the template ID, written out, never a reference, and the template must be on the Custom tab when the ticket is registered; otherwise registration is refused with `"actions[0].exe.template": no custom e-mail template with this ID. Send the template to the Custom address on the Automated Emails page first; its ID is in the reply and on the Custom tab.` A template deleted after registration fails the action with `ACTION_FAILED` when it runs.
- **`to`** is templated and must be one e-mail address once filled in, used as it is: letter case is kept, and nothing is trimmed. An address with spaces at either end (a space, a tab or a line break), such as `" ana@example.com"`, fails the action with `ACTION_FAILED`, code `INVALID_PARAMETER` and `"to" has spaces around it. Trim the address before it reaches the ticket.`; anything else that is not one address fails with `"to" is not an e-mail address once its references are filled in.`. Neither is retried. An address written out in the ticket is trimmed when the ticket is registered.
- **`reply_to`**, optional and templated, is the e-mail's Reply-To: one e-mail address, checked like `to` once filled in (spaces at either end fail with `"reply_to" has spaces around it. Trim the address before it reaches the ticket.`). Without it, replies go to the project's e-mail address. Use it when replies belong in another inbox, such as `"reply_to": "help@example.com"`. Registration refuses an empty value and a value written out that is not one address.
- **`user_id`** is templated and names a user of this project in place of an address; see [Sending to a user](#sending-to-a-user).
- **`in_reply_to`** and **`references`**, both optional and templated, make the e-mail a reply in a conversation: they set its `In-Reply-To` and `References` headers, which mail programs use to show it under the e-mail it answers. `in_reply_to` is one message ID, such as `<a1b2c3@example.com>` (the brackets may be left out), and `references` is message IDs separated by spaces; without `references`, it is the `in_reply_to` ID. An empty value sets nothing. Once filled in, `in_reply_to` gives its first message ID and `references` every one, in `<id>` form, and what is not a message ID is left out: a value with none sets no header, and the e-mail is still sent. A value written out without a reference is checked when the ticket is registered. In a ticket that runs on an [e-mail to your project](/tickets/conditions.md#an-e-mail-to-your-project), use `"in_reply_to": "${body[message_id]}"` and `"references": "${body[references]} ${body[message_id]}"`, with a template whose subject is `Re: ${subject}` and `"placeholders": { "subject": "${body[subject]}" }`. See [Answering E-mails Sent to Your Project](/tickets/examples.md#answering-e-mails-sent-to-your-project).
- **`placeholders`** fills the template's own placeholders: a key is a placeholder's name as written in the template without `${ }`, and its value is templated. `${service_name}` and `${email}`, the recipient, are filled in by default, and with `user_id` so is `${name}`, the user's name. A key of the same name overrides them. The key `link` is the exception to the naming: its value replaces the link placeholder `https://link.skapi.com` wherever the template has it (as a link's URL or as text), and a `${link}` in the template stays as written. Up to 30, names of letters, digits and `_`, values text, numbers or booleans. A value is inserted as text, never as markup.
- **Marked as sent by a program.** Every e-mail a `send_email` sends carries the header `Auto-Submitted: auto-replied` when it answers an e-mail (its `in_reply_to` is not empty once filled in, or the ticket runs on an [e-mail to your project](/tickets/conditions.md#an-e-mail-to-your-project)), and `Auto-Submitted: auto-generated` otherwise ([RFC 3834](https://www.rfc-editor.org/rfc/rfc3834)). An out-of-office reply or another program that answers mail by itself does not answer such an e-mail, so a ticket that answers e-mails does not end up in a loop with one.
- Counts as **one e-mail send** of the project's month, like a newsletter to one subscriber: the plan's monthly sends, the Trial owner cap and the complaint shutoff apply, and a refusal fails the action with `QUOTA_EXCEEDED` (`detail: { "field": "emlsd" }`), its `err` chain running. See [Sending limits](/email/newsletters.md#sending-limits).
- Once the e-mail is queued the action is done: should counting the send fail afterwards, the action still answers SUCCESS, its log row carries a `warning`, and Skapi is told. A retry never sends an e-mail twice.

With `to`, answers the text `SUCCESS: E-mail sent to <address>.`, which a Then chain reads as `${response}`. With `user_id` the answer never holds the address; see [Sending to a user](#sending-to-a-user).

```json
{
  "act": "send_email",
  "exe": {
    "template": "4f1c9e2b7a8d3c6e5b0f1a2d3e4c5b6a",
    "to": "${user[email]}",
    "placeholders": { "name": "${user[name]}", "order": "${body[order][id]}" }
  }
}
```

:::warning Who chooses the address
`to` is filled in from the request, so think about who can call the ticket. With `"to": "${body[email]}"` on an open POST or GET endpoint, anyone who has the link can send your template to any address, as many times as they like. Each one is sent from your project's address and counts toward your monthly sends.

Use one of these instead:

- `"to": "${user[email]}"` on a ticket the app calls with `consumeTicket()` and `auth: true`. The address is the signed-in user's own. Add a `user` row `email_verified` `=` `true` to the condition, so an account with an unconfirmed address cannot use it.
- `"user_id"` in place of `to`: the e-mail goes to that user's own verified address, and to no other. On a ticket that runs on an [event](/tickets/conditions.md#event) this is the form to use: `"user_id": "${body[user_id]}"` is the record's uploader, or the new user. An address read from the record (`"to": "${body[data][email]}"`) is chosen by whoever posts the record.
- A literal address, such as your own, for a notice that always goes to the same person.
- A `body` condition row that fixes the address, for example `{ "key": "email", "operator": "=", "value": "billing@example.com" }` or a value list, when the caller must name one of a few known addresses.
- A webhook ticket with a `signature` condition, when the address comes from a sender you trust.
- For a visitor with no account, a confirmation e-mail to `${body[email]}` on an open ticket whose **first** action is a bot check and whose template holds nothing of value; the real e-mail is then sent by a second ticket to the address stored in a record, never to one in the request. See [E-mail to a Visitor Without an Account](/tickets/examples.md#e-mail-to-a-visitor-without-an-account).
:::

![The Actions section of a ticket: a Send e-mail card with a Template ID field, a To field reading ${user[email]} and placeholder rows; under it a Send newsletter card with a Group select and a Newsletter ID field](/screenshots/tickets-mail-actions.webp)

*A Send e-mail card names a template of the Custom tab by its ID and the recipient with a reference; a Send newsletter card picks a group and names one of its stored newsletters by ID.*

On the dashboard the **Send e-mail** card has **Template ID**, copied from the Template ID column of the Custom tab, **Send to**, which picks **An address** or **A user** and shows **To** or **User ID**, **In reply to** and **References**, **Reply to**, and **Placeholders** as name and value rows.

### Sending to a user

`user_id` sends the e-mail to a user of the project without the ticket ever holding their address. It is for a run that knows who the user is but has no session of theirs: a payment webhook that carries the buyer's user ID, or a record's uploader read with a [`get_records`](#getr-read-records).

```json
{
  "act": "send_email",
  "exe": {
    "template": "4f1c9e2b7a8d3c6e5b0f1a2d3e4c5b6a",
    "user_id": "${body[payment][metadata][user_id]}",
    "placeholders": { "order": "${body[payment][id]}" }
  }
}
```

- **The value** must be a user ID (a UUID) once its references are filled in. Anything else fails the action with `ACTION_FAILED`, code `INVALID_PARAMETER` and `"user_id" is not a valid user ID (UUID) once its references are filled in.`, and is not retried. A value written out without a reference is checked when the ticket is registered.
- **The address** is the one on the user's account, and the e-mail is sent only when that address is verified.
- **When there is nothing to send to**, no e-mail is sent and the action still succeeds: the chain goes on, and no send is counted. That is the case when the ID names no user of this project, when the user has no e-mail address, and when the address is not verified. The answer is then `SUCCESS: No e-mail sent. The user has no verified e-mail address.`, and the action's log row carries `skipped`, which is `no_user`, `no_email` or `unverified`.
- **A suspended user** is sent to like any other.
- **`${name}`** in the template is the user's name, or empty when the account has none. `"placeholders": { "name": "..." }` overrides it, as it does `${service_name}` and `${email}`.
- **The address stays out of sight.** A sent e-mail answers `SUCCESS: E-mail sent to the user.`. Neither `${response}` nor the log holds the address.

To go on only when the e-mail went out, check the answer in the Then chain: `{ "key": "", "operator": ">=", "value": "SUCCESS: E-mail sent" }` passes for a sent e-mail and fails for a skipped one.

:::tip
Do not answer the caller with this action's `${response}`. The two texts differ, so a Respond that returns it tells the caller whether that user has a verified e-mail address.
:::

## `send_newsletter` (short code `nlsd`): send a newsletter {#nlsd-send-a-newsletter}

```ts
exe: {
  group: "public" | "authorized" | number | string;  // the list: public, authorized, 2 to 99, or a named group; written out
  newsletter: string;                                // the newsletter ID of a newsletter stored under that group; written out
  actions?: TicketAction[];                          // the Then chain, reading the SUCCESS text as ${response}
}
```

Sends a **stored** newsletter of the group to every subscriber of the group, the way a newsletter e-mailed to the group's address goes out: one copy each, from the project's email alias, with the unsubscribe link at the bottom. The newsletter may be one that went out before, or one saved with the group's **Save without sending** address; see [Saving a newsletter without sending it](/email/newsletters.md#saving-a-newsletter-without-sending-it).

- **The project needs an email alias**, as for [`send_email`](#mail-send-an-e-mail). On a project that has none the action fails with `ACTION_FAILED`, code `INVALID_REQUEST` and the same message, before anything is sent or counted, and is not retried.
- **`group`** and **`newsletter`** are written out, never references. The newsletter must be stored under that group when the ticket is registered; otherwise registration is refused with `"actions[0].exe.newsletter": no newsletter with this ID is stored under this group. Its ID is on the Newsletters page.` A newsletter deleted after registration fails the action with `ACTION_FAILED` when it runs.
- Counts **one e-mail send per subscriber**, under the same limits as an e-mailed newsletter; past them the action fails with `QUOTA_EXCEEDED` (`detail: { "field": "emlsd" }`) before anything is sent. The 15 minute wait between e-mailed newsletters does not apply.
- The newsletter's row is marked sent: its **Not sent** mark goes, and [`getNewsletters()`](/api-reference/email/README.md#getnewsletters) returns the time in `sent`. Once the newsletter is queued the action is done: should marking the row fail afterwards, the action still answers SUCCESS, its log row carries a `warning` and the row keeps its mark until the next send, and Skapi is told. A retry never sends a newsletter twice.

Answers the text `SUCCESS: Newsletter sent to the subscribers of <group>.`, where the group is `public`, `authorized`, `group <n>` or the group's name.

```json
{ "act": "send_newsletter", "exe": { "group": "promo", "newsletter": "msg-1" } }
```

On the dashboard the **Send newsletter** card has a **Group** select and a **Newsletter ID** field. Copy the ID from the **Newsletter ID** column of the `Newsletters` page, under the group's tab; a group may hold hundreds of newsletters, so there is no list to pick from.

## `send_notification` (short code `push`): send a push notification {#push-send-a-push-notification}

```ts
exe: {
  user_id: string | string[];                        // one user ID or a list of them, templated
  title: string;                                     // the notification's title, templated
  body: string;                                      // the notification's text, templated
  actions?: TicketAction[];                          // the Then chain, reading the SUCCESS text as ${response}
}
```

Sends a push notification to users of the project, the kind [`pushNotification()`](/api-reference/realtime/README.md#pushnotification) sends: it reaches every device the user registered with [`subscribeNotification()`](/api-reference/realtime/README.md#subscribenotification), whether or not the app is open. See [Notifications](/notification/send-notifications.md) for the service worker and the device registration the app needs.

- **`user_id`** is one user ID, a list of them, or a reference that gives either, such as `${user[user_id]}` or `${placeholder[BUYER]}`. Each user gets the notification on all of their devices. Once its references are filled in, every value must be a user ID (a UUID); anything else, an empty value included, fails the action with `ACTION_FAILED`, code `INVALID_PARAMETER` and `"user_id" is not a user ID (UUID) or a list of user IDs once its references are filled in.`, and is not retried. A value written out without a reference is checked when the ticket is registered.
- **`title`** and **`body`** are templated text, and both are needed: `"body": "Order ${body[order][id]} has shipped."`.
- The notification is handed to the queue that delivers push notifications, and the action is done: it answers the text `SUCCESS: Notification queued.`. There is no delivery receipt. A user with no registered device gets nothing, and so does an ID that names no user of this project, or a project whose app has never set up notifications; none of these is a failure.
- The service worker receives `title` and `body` with `sender`, the project ID, and `sender_type: "service"`, both set by the server. See [Trusting the Sender](/realtime/trust.md#push-notifications).

```json
{
  "act": "send_notification",
  "exe": {
    "user_id": "${placeholder[BUYER]}",
    "title": "Payment received",
    "body": "Order ${body[payment][id]} is on its way."
  }
}
```

On the dashboard the **Send notification** card has **User IDs**, separated by commas, **Title** and **Body**.

:::tip Notifying subscribers
To notify everyone who subscribed to a user, post a record as that user with `table.subscription.notify_subscribers`, in a [`post_record`](#pstr-post-a-record) with `user_id`, and write the text they see in its `notification`. See [Notifications from Records](/notification/send-notifications.md#notifications-from-records).
:::

## `convert` (short code `conv`): convert a value {#conv-convert-a-value}

```ts
exe: {
  value: any;                                        // the value to convert, any JSON, templated
  to: "base64" | "base64url" | "text_from_base64" | "text_from_base64url" | "value_from_json" | "json_text" | "value_from_form";  // written out
  actions?: TicketAction[];                          // the Then chain, reading the converted value as ${response}
}
```

Turns one value into another form: base64 text, the text a base64 value holds, the value a JSON text holds, JSON text, or the object a form text holds. It answers the converted value, which its Then chain reads as `${response}`, and as `${response[key]}` when the answer is an object or a list.

- **`value`** is any JSON and is templated. A value that is one whole reference keeps its type, so `"${response[body]}"` can be an object; text with a reference inside it is text. It is required, and `null` counts as a value.
- **`to`** names the conversion and is written out, never a reference:

| `to` | answers |
|---|---|
| `base64` | the value as UTF-8 text, in standard base64 with `=` padding. A value that is not text (an object, a list, a number, `true`, `false` or `null`) is written as compact JSON text first, the way a reference inside text writes it. |
| `base64url` | the same in the URL-safe alphabet (`-` and `_` instead of `+` and `/`), without padding. |
| `text_from_base64` | the text a base64 value holds. The padding may be left out, and spaces and line breaks are ignored. The decoded bytes must be UTF-8 text. |
| `text_from_base64url` | the same for the URL-safe alphabet. Padding is accepted too. |
| `value_from_json` | the value a JSON text holds: an object, a list, text, a number, `true`, `false` or `null`. Only text is parsed: a value that is already parsed (an object, a list, a number, `true`, `false` or `null`), such as `${body}` or `${response[body]}`, is answered as it is. See [JSON parsed for you](/tickets/conditions.md#json-parsed-for-you). |
| `json_text` | the value as compact JSON text, with no spaces between items. Text becomes a quoted JSON string. |
| `value_from_form` | the object a form text (`application/x-www-form-urlencoded`) holds, such as the body of a form-encoded webhook. The value must be text. See [Reading a form-encoded body](#reading-a-form-encoded-body). |

A value that cannot be converted fails the action with `ACTION_FAILED` and code `INVALID_PARAMETER`, and the action is never retried, since the same value fails the same way. The message names the conversion and says what was wrong, but never shows the value, which may be private:

```
Convert "text_from_base64": the value is not base64.
Convert "text_from_base64": the decoded value is not UTF-8 text.
Convert "text_from_base64": the value is not text, so it is not base64.
Convert "value_from_json": the value is not JSON text.
Convert "value_from_json": the JSON text is nested too deeply to read.
Convert "base64": the value holds characters that cannot be written as UTF-8 text.
Convert "value_from_form": the value is not text, so it is not form text.
```

With `text_from_base64url` the messages name it and say `base64url`. `NaN` and `Infinity` are not JSON, so `value_from_json` refuses them. The `err` chain runs as it does for any action. Registration refuses `retry: true` (`"actions[0].retry": a Convert cannot be retried.`), a missing `value` (`"actions[0].exe.value" is required: the value to convert, written out or as a reference.`), a `to` that is not one of the seven (`"actions[0].exe.to" should be one of base64, base64url, text_from_base64, text_from_base64url, value_from_json, json_text, value_from_form.`) and any other key.

The converted value is the action's answer, so the [log](/tickets/errors.md) keeps it as it keeps every answer, cut to the same size: a value a `convert` decodes appears in the log row, like the response of a `request`.

### Reading the JSON an AI model answers

A model asked for JSON answers it as text inside its response. Parse that text, then read its fields:

```json
{
  "act": "request",
  "exe": {
    "url": "https://ai.example.com/v1/answer",
    "method": "POST",
    "headers": { "content-type": "application/json" },
    "data": { "prompt": "Sort this message into billing, bug or other. Answer as JSON: {\"category\": ..., \"summary\": ...}. Message: ${body[message]}" },
    "actions": [
      {
        "act": "convert",
        "exe": {
          "value": "${response[body][text]}",
          "to": "value_from_json",
          "actions": [
            {
              "act": "post_record",
              "exe": {
                "table": { "name": "inbox", "access_group": "admin" },
                "data": { "category": "${response[category]}", "summary": "${response[summary]}" }
              }
            }
          ]
        },
        "err": [
          { "act": "respond", "exe": { "status": 502, "body": { "error": "${error[message]}" } } }
        ]
      }
    ]
  }
}
```

When the model answers something that is not JSON, the `convert` fails with `Convert "value_from_json": the value is not JSON text.` and its `err` chain answers the caller. A Check answer in the `convert`'s Then chain, such as `{ "key": "category", "operator": "=", "value": "billing" }`, checks a field before anything else runs.

### Reading a form-encoded body

Some senders post their webhooks as a form (`application/x-www-form-urlencoded`) instead of JSON, as in `type=payment.completed&payment[id]=pay_a1B2c3&payment[amount]=4200`. `${body}` of such a request is that text, so a `body` row or `${body[payment][id]}` finds nothing in it. Convert it with `value_from_form`, then read its fields in the Then chain:

```json
{
  "act": "convert",
  "exe": {
    "value": "${body}",
    "to": "value_from_form",
    "actions": [
      {
        "act": "check_answer",
        "exe": {
          "response": [
            { "key": "type", "operator": "=", "value": "payment.completed" },
            { "key": "payment[id]", "placeholder": "PAYMENT" }
          ]
        }
      },
      {
        "act": "post_record",
        "exe": {
          "table": { "name": "payments", "access_group": "admin" },
          "unique_id": "payment-${placeholder[PAYMENT]}",
          "data": { "amount": "${response[payment][amount]}" }
        }
      }
    ]
  }
}
```

The `convert` answers `{ "type": "payment.completed", "payment": { "id": "pay_a1B2c3", "amount": "4200" } }`. It reads a form the way a [form-encoded `request` body](#a-form-encoded-body) is written, so a nested object or a list of objects reads back in the same shape (every value as text):

| in the form | in the answer |
|---|---|
| `quantity=1` | `"quantity": "1"`: every value is text; convert a number with a [`calculate`](#calc-calculate-with-numbers) when you need one |
| `name=Ana+Lee` and `note=50%25` | `"name": "Ana Lee"` and `"note": "50%"`: `+` is a space and `%XX` escapes are read as UTF-8 |
| `metadata[user_id]=u1` | `"metadata": { "user_id": "u1" }` |
| `items[0][price]=p1&items[1][price]=p2` | `"items": [{ "price": "p1" }, { "price": "p2" }]`: keys `0`, `1` ... in a row make a list |
| `expand=a&expand=b` | `"expand": ["a", "b"]`: a name given more than once is a list |
| `expand[]=a` | `"expand": ["a"]`: a name ending in `[]` is always a list |
| `flag` | `"flag": ""`: a name without `=` is empty text |
| `=x` | `"": "x"`: an empty name is kept as the key `""` |
| `a[b=1` and `[x]=1` | `"a[b": "1"` and `"[x]": "1"`: a name whose brackets do not close, or that starts with one, is a plain name |

A form nests at most **32 levels** deep, as a form-encoded `request` body does. Text that is not a form fails the action with `ACTION_FAILED` and code `INVALID_PARAMETER`, and the message says why, never showing the value:

```
Convert "value_from_form": the value is not form text: a "%" in it is not followed by two hexadecimal digits.
Convert "value_from_form": the value is not form text: an escape in it is not UTF-8 text.
Convert "value_from_form": a name in the form holds a value and keys under it at once.
Convert "value_from_form": a name in the form has "[]" before its end; "[]" may only end a name.
Convert "value_from_form": the form is nested deeper than 32 levels.
```

A `signature` condition reads the request's raw text, so a form-encoded webhook is checked before any convert runs. The condition's `body` rows cannot read inside a form: check its fields with a Check answer in the `convert`'s Then chain, as above.

### Encoding a value in base64

Some APIs want a value sent in base64. Here the request's `document` object is sent as the base64 of its JSON text:

```json
{
  "act": "convert",
  "exe": {
    "value": "${body[document]}",
    "to": "base64",
    "actions": [
      {
        "act": "request",
        "exe": {
          "url": "https://api.example.com/v1/documents",
          "method": "POST",
          "headers": { "content-type": "application/json" },
          "data": { "content": "${response}" }
        }
      }
    ]
  }
}
```

### On the dashboard

The **Convert** card has **Convert to** and **Value**. The value's type is picked next to it: **Reference**, **Text**, **Number**, **Boolean**, **JSON** or **null**. **Value from form text (parse)** is `value_from_form`.

## `calculate` (short code `calc`): calculate with numbers {#calc-calculate-with-numbers}

```ts
exe: {
  op: "add" | "subtract" | "multiply" | "divide" | "remainder" | "min" | "max" | "abs" | "round" | "floor" | "ceil" | "count";  // written out
  values: any;                                      // a list of values, or one value; templated
  actions?: TicketAction[];                         // the Then chain, reading { result } as ${response}
}
```

Does arithmetic on the values a ticket holds or reads: the time since a record was posted, a total from a price and a quantity, the biggest of a list, how many records a read found. It answers `{ "result": <number> }`: the number sits under the key `result`. To use the number, read `${response[result]}` in the Calculate's own Then chain; see [Reading the result](#reading-the-result).

- **`op`** is written out, never a reference:

| `op` | answers |
|---|---|
| `add` | the sum of the values; `0` when there are none |
| `subtract` | the first value minus all the others |
| `multiply` | the product of the values; `1` when there are none |
| `divide` | the first value divided by all the others |
| `remainder` | what is left after dividing the first value by the others, with the sign of the first value, as JavaScript's `%` gives it: `-7` and `3` answer `-1` |
| `min`, `max` | the smallest or the largest value |
| `abs` | one value without its sign |
| `floor`, `ceil` | one value rounded down or up to a whole number: `-1.5` floors to `-2` |
| `round` | one value rounded to a whole number, or to the number of decimal places the second value gives (`3.14159` and `2` answer `3.14`; `1234` and `-2` answer `1200`). Halves round away from zero: `2.5` is `3`, `-2.5` is `-3` |
| `count` | how many items one list holds, or how many keys one object has: `0` for an empty one. It reads no numbers; see [Counting items](#counting-items) |

  Registration also takes `+`, `-`, `*`, `/`, `%`, `sum`, `mod`, `modulo`, `minimum`, `maximum` and `ceiling`, in any case, and stores the name: `"op": "-"` is saved as `"subtract"`.

- **`values`** is a list of values, or one value. Each is written out or a reference, and a value that is one whole reference keeps its type ([What is Templated](#what-is-templated)). A list, written out or given by a reference, is spread into its members, so `{ "op": "add", "values": "${body[amounts]}" }` sums a list the request carries. For `count`, `values` is the one list or object to count.

### Counting items

`count` answers how many items a list holds, such as the records a [`get_records`](#getr-read-records) read:

```json
{
  "act": "get_records",
  "exe": {
    "table": { "name": "entries", "access_group": "admin" },
    "index": { "name": "raffle", "value": "${body[raffle]}" },
    "limit": 100,
    "actions": [
      {
        "act": "calculate",
        "exe": {
          "op": "count",
          "values": "${response[list]}",
          "actions": [
            { "act": "check_answer", "exe": { "response": [{ "key": "result", "operator": "<", "value": 100 }] } }
          ]
        }
      }
    ]
  }
}
```

- Write the reference alone, `"values": "${response[list]}"`. Inside a list, `"values": ["${response[list]}"]`, it is a list of one item, and the answer is `1`.
- An object counts its keys. Text, a number, `true`, `false` and `null` fail the action with `Calculate "count": values is text, not a list or an object, so it has no items to count.` (or `a number`, `true or false`, `null`). A value written out is checked when the ticket is registered: `"actions[0].exe.values" is text, not a list or an object, so it has no items to count.`
- A read answers one page, at most `limit` records, so the count of a long table is the count of that page; `endOfList` says whether there is more.

### Reading the result

The result is read in the Calculate's **own Then chain**: the `actions` inside its `exe`. There, `${response}` is the Calculate's whole answer, the object `{ "result": 42 }`, and `${response[result]}` is the number in it:

| you write | you get |
|---|---|
| `"${response[result]}"` | the number `42` |
| `"Total: ${response[result]}"` | the text `Total: 42` |
| `"${response}"` | the object `{ "result": 42 }` |
| `"Total: ${response}"` | the text `Total: {"result":42}` |

So wherever you want the number, write `${response[result]}`. `${response}` is not wrong, it is the whole answer, which is rarely what a field needs.

An action placed **after** the Calculate in the same list is not in its Then chain, and cannot read its result as `${response}`. There `${response}` is the answer of the action that list belongs to, and a list at the top of the ticket belongs to no action: registration refuses `${response}` there with `response is only available inside the Then chain ("actions") of an action, where it is that action's answer.` To use the result further down the ticket, capture it with a Check answer in the Calculate's Then chain and read it anywhere after as `${placeholder[NAME]}`:

```json
"actions": [
  {
    "act": "calculate",
    "exe": {
      "op": "multiply",
      "values": ["${body[price]}", "${body[quantity]}"],
      "actions": [
        { "act": "check_answer", "exe": { "response": [{ "key": "result", "placeholder": "TOTAL" }] } },
        { "act": "post_record", "exe": { "table": "orders", "data": { "total": "${response[result]}" } } }
      ]
    }
  },
  { "act": "respond", "exe": { "status": 200, "body": { "total": "${placeholder[TOTAL]}" } } }
]
```

The `post_record` sits in the Calculate's Then chain and reads `${response[result]}`. The `respond` sits after the Calculate, so it reads the number that the Check answer captured as `TOTAL`.

The caller of the ticket does not get the result on its own: a consumption answers the receipt `{ tkid, hash }`. To send the result back, answer it with a [Respond](#resp-answer-the-caller), as above. Every consumption's result is also in the ticket's log: **[Details]** on the Log tab lists each action with its answer ([The Log Row](/tickets/errors.md#the-log-row)).

A Check answer row with the key `result` compares the number as a number, as in `{ "key": "result", "operator": "<=", "value": 2000 }`. (The empty key reads an answer as text, so a number answered on its own could not be compared as one; that is why the result sits under a key.)

### How values are read

What a ticket reads comes in every shape (a webhook sends an amount as text, a form sends a number as text, a record holds a date), so each value is read loosely:

| value | reads as |
|---|---|
| a number | itself |
| `true`, `false` | `1`, `0` |
| `null`, empty text | `0` |
| text holding a number: `"42"`, `" -3.5 "`, `"1e3"`, `"1,234.50"` | that number (spaces around it are ignored, and commas between groups of three digits) |
| an ISO 8601 date or time: `"2026-12-14"`, `"2026-12-14T10:30:00Z"`, `"2026-12-14 10:30:00.250+09:00"` | milliseconds since 1970-01-01 UTC, the unit of `${ticket[now]}` and of a record's `uploaded` (a time that names no zone is read as UTC) |
| a list | each of its members, read the same way |
| an object, or any other text | not a number: the action fails |

The arithmetic is decimal, so `0.1` plus `0.2` is `0.3` and times in milliseconds stay exact. A whole result answers as a whole number (`5000`, not `5000.0`).

### When it fails

A value that cannot be read, a division by zero or a result too large fails the action with `ACTION_FAILED` and code `INVALID_PARAMETER`, and it is never retried, since the same values fail the same way. The message names the operation and where the value sits in `values`, but never shows the value, which may be private:

```
Calculate "add": values[1] is text that is not a number or a date.
Calculate "add": values[0][2] is an object, not a number.
Calculate "divide": cannot divide by zero.
Calculate "abs": it takes one value, and was given 3.
Calculate "round": it takes a value and, if you like, the number of decimal places, and was given 3.
Calculate "min": it needs at least one value, and was given none.
Calculate "multiply": the result is too large to be a number.
```

A place such as `values[0][2]` is inside a list a value gave: the third member of the first value. The `err` chain runs as it does for any action. Registration refuses `retry: true` (`"actions[0].retry": a Calculate cannot be retried.`), a missing `values` (`"actions[0].exe.values" is required: the values to calculate with, written out or as references.`), an `op` it does not know (`"actions[0].exe.op" should be one of add, subtract, multiply, divide, remainder, min, max, abs, round, floor, ceil, count.`), a value written out that does not read as a number (`"actions[0].exe.values[1]" is text that is not a number or a date.`) and any other key. How many values there are is checked when the ticket runs, since a reference can give a list.

### Example: a race time the server checks

A game that shows a leaderboard should not take a player's finish time on their word. The host's page calls a ticket when the race starts, which posts a record whose `uploaded` is the server's own time. When a player finishes, their page calls this ticket with `consumeTicket({ ticket_id: 'race-finish', method: 'POST', auth: true, data: { race, time } })`. It reads the start, works out how much time really passed on the server, and saves the result only when the reported time matches it (a 5 second countdown, and up to 2 seconds for the call to arrive):

```json
{
  "condition": {
    "body": [
      { "key": "race", "operator": ">", "value": "", "placeholder": "RACE" },
      { "key": "time", "operator": ">=", "value": 45000, "placeholder": "TIME" }
    ]
  },
  "actions": [
    {
      "act": "get_records",
      "exe": {
        "table": { "name": "race_starts", "access_group": "admin" },
        "index": { "name": "race", "value": "${placeholder[RACE]}" },
        "limit": 1,
        "actions": [
          { "act": "check_answer", "exe": { "response": [
            { "key": "list[0][record_id]", "operator": "!=", "value": null },
            { "key": "list[0][uploaded]", "placeholder": "START" }
          ] } },
          {
            "act": "calculate",
            "exe": {
              "op": "subtract",
              "values": ["${ticket[now]}", "${placeholder[START]}", 5000, "${placeholder[TIME]}"],
              "actions": [
                { "act": "check_answer", "exe": { "response": [{ "key": "result", "operator": "<=", "value": 2000 }] } },
                { "act": "check_answer", "exe": { "response": [{ "key": "result", "operator": ">=", "value": -500 }] } },
                {
                  "act": "post_record",
                  "exe": {
                    "table": { "name": "race_results", "access_group": "admin" },
                    "unique_id": "finish-${placeholder[RACE]}-${user[user_id]}",
                    "index": { "name": "race", "value": "${placeholder[RACE]}" },
                    "data": { "player": "${user[user_id]}", "time": "${placeholder[TIME]}" }
                  }
                }
              ]
            }
          }
        ]
      }
    }
  ]
}
```

- The condition refuses a time under 45 seconds, the fastest the track allows, before anything runs.
- The Check answer in the `get_records` Then chain stops when the race was never started, and captures the start time as `START`. A placeholder is how a value read deep in one chain reaches the actions after it.
- The `calculate` answers the time now, minus the start, minus the countdown, minus the reported time. A player who reports 30 seconds when 60 have passed is 30 seconds off and is refused. A player can still call too early with a time that matches, but never with a time shorter than the race really took.
- The two Check answers sit one after the other because rows on the same key are alternatives (the first that matches wins), and both limits must hold.
- The tables are at access group `admin`, so no player can write a start or a result of their own. Read the results with another ticket that answers them with a [Respond](#resp-answer-the-caller).

A `time` the page sends as text, such as `"59200"`, works the same way.

### Example: a total in cents

```json
{
  "act": "calculate",
  "exe": {
    "op": "multiply",
    "values": ["${body[price]}", "${body[quantity]}", 100],
    "actions": [
      {
        "act": "calculate",
        "exe": {
          "op": "round",
          "values": ["${response[result]}"],
          "actions": [
            { "act": "post_record", "exe": { "table": "orders", "data": { "amount": "${response[result]}" } } }
          ]
        }
      }
    ]
  }
}
```

A `price` of `"19.99"` and a `quantity` of `3` post an `amount` of `5997`. Each Then chain reads the answer of its own action, so the inner `${response[result]}` is the rounded total.

### On the dashboard

The **Calculate** card has **Operation** and **Values**. Each value is one row whose type is picked next to it: **Reference**, **Number**, **Text**, **Boolean**, **JSON** or **null**. **[+ Add value]** adds a row, and the remove icon beside a row takes it out. With **Count** the card has one value, a **Reference** or **JSON**, saved as it is rather than in a list. An operation saved as `+` or `mod` opens as its name.

## `respond` (short code `resp`): answer the caller {#resp-answer-the-caller}

```ts
exe: {
  status?: number | string;   // 100 to 599, default 200; or a reference
  body?: any;                 // any JSON, templated; absent: the receipt { tkid, hash }
  resume?: "stop" | "0m" | string | number  // what happens after the answer; default "stop"
}
```

A Respond answers the consumer **now**, with `status` and `body`, instead of the receipt the consumption would answer at its end. A webhook sender reads that body with the status you chose. [`consumeTicket()`](/api-reference/tickets/README.md#consumeticket) resolves with it when the status is below `400`; at `400` or higher it rejects, as it does for any error status. For the ticket, an error status such as `404` is an answer like any other: the consumption is not a failure, the count is consumed, and the log shows `answered 404`. A `body` cannot carry a `stage` key, since that is how a consumer tells an error from an answer; registration refuses it, and so does the action when a reference puts one there.

**One Respond per run.** A consumption is answered once, so registration refuses a second Respond on a path a first one already answered on: `"actions[2]": a Respond already answered on every path to this one; a consumption is answered once. A second Respond may only sit in an error chain of an action that runs before the first.` That one place is allowed because when such an action fails, the first Respond never runs. A Respond that finds the consumer already answered when it runs fails with `ALREADY_RESPONDED`.

**In an error chain.** A Respond in an `err` chain answers the consumer, say a `200` with a message of your own, while the failure it handles is still logged with its code: the Log tab shows `answered 200 (on error: ACTION_FAILED)`, the consumer got an answer, so the count is consumed and the per-user counter moves. With `resume`, only error chains go on afterwards; the chain the failed action sat in is over.

### After the answer: `resume`

| value | what happens |
|---|---|
| absent, or `"stop"` | the rest of the chain does not run |
| `"0m"` | the rest of the chain goes on at once, in the background |
| `"10m"`, `"2h"`, `"3d"` | it goes on after that delay, rounded to the nearest whole minute: the run starts a few seconds after that :00, so a chain that repeats keeps its grid (see [Going on later](#going-on-later-queued-runs)) |
| a number | a time in milliseconds since the epoch: it goes on at that time, to the second. A literal time in the past is refused at registration; a time a reference fills in that is already past goes on at once |
| a reference, such as `"${params[wait]}"` | filled in when the Respond runs, and read as one of the values above. A value that is none of them fails the Respond with `ACTION_FAILED` |

Anything else is refused: `"actions[0].exe.resume" should be "stop", "0m", a delay such as "10m", "2h" or "3d", or a time in milliseconds since the epoch.` A reference lets the request choose the wait, which is how a ticket waits only on the rounds that found nothing; see [Polling for New Items](/tickets/examples.md#polling-for-new-items). Every run that goes on is a **queued run**, counted against the plan's monthly figure; see [Going on later](#going-on-later-queued-runs).

A round that waits until a time it read from a record does not see the records added while it waits. A record added later for an earlier time is already past when the round wakes, and a round that reads on from its own time skips it. To run at the times your records name, wait at most until the next possible slot, such as the next half hour when a record can name any half hour, and keep one record per slot; never wait until the time of the next record found.

```json
{
  "act": "respond",
  "exe": {
    "status": 202,
    "body": { "ok": true, "order": "${body[order][id]}" },
    "resume": "0m"
  }
}
```

On the dashboard the **Respond** card has **Status**, **Body** (JSON) and **After answering**: Stop, Go on at once in the background, Go on after a delay, Go on at a time (local time, to the minute), or As a reference says.

## `check_answer` (short code `cond`): Check answer {#cond-check-answer}

```ts
exe: {
  response: Row[];   // rows on the answer of the action whose Then chain this is; key "" is the whole answer as text
}
```

A Check answer is a plain **answer checker**. It sits in the Then chain of an action, and its rows read that action's answer, whatever its shape. A key is a path in the answer: `record_id` or `table[name]` in a posted record; `status`, `headers[content-type]` or `body[shipment][id]` in a request's response; and `""` the whole answer as text, which is how the SUCCESS text of a grant or a send is checked: `{ "key": "", "operator": ">=", "value": "SUCCESS" }`. The rows work as the ticket's own `body` rows do ([Conditions and Placeholders](/tickets/conditions.md)): the same operators, the [key rule](/tickets/conditions.md#rows-on-the-same-key), [`null` and `undefined`](/tickets/conditions.md#null-and-undefined), captures into the shared placeholder pool, `setValueWhenMatch` and [lookup tables](/tickets/conditions.md#lookup-tables). The request, the caller and the pool are checked by the ticket's own condition, not by a Check answer action.

Every key listed must pass: rows on the same key are alternatives, the first that matches wins and the rest of that key are skipped unread, so nothing is re-checked against a replaced value; a row that only captures never fails.

The key is a literal path. `value` and `setValueWhenMatch` may hold `${response}`, `${response[key]}` and `${placeholder[NAME]}`, resolved right before the comparison, so a row can compare a field of the answer with a value captured earlier (`body[order_id]` equals `${placeholder[ORDER]}`) or with another field of the answer, and a replacement can be built from both; a value that is one whole reference keeps its type. Any other reference is refused when the ticket is registered: `"actions[0].exe.actions[0].exe.response[0].value": only ${response}, ${response[key]} and ${placeholder[NAME]} may be used in a Check answer row's value and setValueWhenMatch.` A row's placeholder captures the replaced value when the row has one, else the field as found. A key no row matches fails the chain **here**, with `CONDITION_FAILED`, `stage: "action"`, this action's path and `detail: { "field": "response", "keys": [...] }`; the `err` chain of the action the Then chain belongs to runs like any other failure, and the consumption stops with that error unless a Respond in the `err` chain answers. A Check answer answers nothing and produces nothing, so it has no Then chain of its own. Registration refuses a Check answer outside a Then chain (`"actions[0].exe": a Check answer only runs inside the Then chain ("actions") of an action, where its rows read that action's answer.`), one with any key but `response`, and one with no row.

```json
{ "act": "check_answer", "exe": { "response": [{ "key": "body[status]", "operator": "=", "value": "paid" }, { "key": "body[id]", "placeholder": "ORDER" }] } }
```

On the dashboard the **Check answer** card is one list of **Response** rows, and the card is offered inside Then chains only.

## What each action answers

What a Then chain reads as `${response}`, and what a Check answer in it checks, is the SDK's own answer for the operation: what [`postRecord()`](/api-reference/database/README.md#postrecord), [`getRecords()`](/api-reference/database/README.md#getrecords), [`grantAccess()`](/api-reference/admin/README.md#grantaccess) and [`grantPrivateRecordAccess()`](/api-reference/database/README.md#grantprivateaccess) resolve with, and the whole response of a request.

| action | `${response}` is | a key reads |
|---|---|---|
| `post_record` | the record, a [`RecordData`](/api-reference/data-types/README.md#recorddata) | `record_id`, `table[name]`, `data[amount]` |
| `get_records` | the records: `{ list, endOfList, startKey }`, each item of `list` a [`RecordData`](/api-reference/data-types/README.md#recorddata) | `list[0][record_id]`, `list[0][data][amount]`, `endOfList` |
| `request` | the response: `{ status, headers, body }` | `status`, `headers[content-type]`, `body[shipment][id]` |
| `set_access_group` | the text `SUCCESS: Access has been granted to the user.` | the empty key: the whole text |
| `grant_record_access` | the text `SUCCESS: Granted <n> user to private access of record: <record id>` | the empty key |
| `send_email` | with `to`, the text `SUCCESS: E-mail sent to <address>.` With `user_id`, `SUCCESS: E-mail sent to the user.`, or `SUCCESS: No e-mail sent. The user has no verified e-mail address.` when nothing was sent | the empty key |
| `send_newsletter` | the text `SUCCESS: Newsletter sent to the subscribers of <group>.` | the empty key |
| `send_notification` | the text `SUCCESS: Notification queued.` | the empty key |
| `convert` | the converted value: text, with `value_from_json` whatever the JSON holds, with `value_from_form` an object | the empty key for text; `field`, `items[0][id]` for an object or a list |
| `calculate` | the result: `{ "result": <number> }` | `result`, compared as a number |
| `respond`, `check_answer` | nothing: `${response}` inside their chains is still the enclosing action's answer | |

**A posted record** (`post_record`): the fields `postRecord()` returns, with `data` as the record holds it; see the example under [What `${response}` holds](#what-response-holds).

```json
{ "record_id": "Xp7kQ2m9Lr4Aab3cdk12", "unique_id": "order-pi_3Ns8Qw2eZvKYlo2C", "user_id": "5b0f9c2e-7d31-4a8e-9f6b-2c4d1e8a7b30", "table": { "name": "orders", "access_group": "admin", "subscription": { "...": "..." } }, "index": { "name": "buyer", "value": "5b0f9c2e-7d31-4a8e-9f6b-2c4d1e8a7b30" }, "data": { "payment": "pi_3Ns8Qw2eZvKYlo2C", "amount": 14890 }, "uploaded": 1791532099306, "updated": 1791532099306, "readonly": false, "referenced_count": 0, "source": { "...": "..." }, "ip": "203.0.113.10", "bin": {} }
```

**Records read** (`get_records`): what `getRecords()` resolves with; see [What a read answers](#what-a-read-answers).

```json
{ "list": [{ "record_id": "Xp7kQ2m9Lr4Aab3cdk12", "user_id": "5b0f9c2e-7d31-4a8e-9f6b-2c4d1e8a7b30", "table": { "name": "orders", "access_group": "admin" }, "data": { "payment": "pay_a1B2c3", "amount": 4200 }, "...": "..." }], "endOfList": true, "startKey": "end" }
```

**A response** (`request`): the status, the headers with their names in lowercase, and the body, parsed when it is JSON, its text otherwise.

```json
{ "status": 200, "headers": { "content-type": "application/json" }, "body": { "status": "ok", "shipment": { "id": "shp_9x4c" } } }
```

**A converted value** (`convert`): text for every conversion but `value_from_json`, whose answer is the value the JSON text holds (or the value itself, when it was already parsed), so `${response[category]}` reads a field of a parsed object, and `value_from_form`, whose answer is the object the form holds. See [`convert`](#conv-convert-a-value).

**A result** (`calculate`): `{ "result": 2000 }`, a number under the key `result`. See [`calculate`](#calc-calculate-with-numbers).

**A grant or a send** (`set_access_group`, `grant_record_access`, `send_email`, `send_newsletter`, `send_notification`): one line of text, so `${response}` is that text and a Check answer row reads it with the empty key, as in `{ "key": "", "operator": ">=", "value": "SUCCESS" }`.

```
SUCCESS: Access has been granted to the user.
SUCCESS: Granted 1 user to private access of record: Xp7kQ2m9Lr4Aab3cdk12
SUCCESS: E-mail sent to ana@example.com.
SUCCESS: E-mail sent to the user.
SUCCESS: Newsletter sent to the subscribers of promo.
SUCCESS: Notification queued.
```

## Then on every action

Every action that answers something takes one more key in `exe`: **`actions`**, its **Then chain**, run after the action. Inside it `${response}` and `${response[key]}` read the answer, `${body}` is still the request the ticket received, and the pool holds everything captured so far.

:::tip `${response}` is the response of the call the Then chain belongs to
In a Then chain, `${response}` is always the response of the action that holds that Then chain: the record its `post_record` posted, the response its `request` got back, the result its `calculate` worked out. It is never the response of the action placed before it in the same chain, and never the request the ticket received, which is `${body}`. A Then chain nested inside it reads its own action's response as `${response}`, so the outer response is no longer reachable there: capture what you need with a Check answer first and read it as `${placeholder[NAME]}`.
::: A failure anywhere inside is the failure of the action the chain belongs to, with the inner action's path in `action.path`; it is never retried.

To **check** the answer, put a [Check answer](#cond-check-answer) in the chain. Its rows read the answer under the rules of the ticket's own `body` rows, their keys paths in the answer, and a key of `""` the whole answer as text, which is how the SUCCESS text of a grant or a send is checked: `{ "key": "", "operator": ">=", "value": "SUCCESS" }`. Whatever shape the answer has, a record, a response or a line of text, the same rows read it. A row that captures lands in the shared placeholder pool, so a value needed further down the ticket is captured here, and a `setValueWhenMatch` lands in the answer, so the actions after it read the replacement as `${response[...]}`. A row that does not pass fails the chain there, with `CONDITION_FAILED` at the Check answer's path, and the `err` chain of the action the chain belongs to runs.

```json
{
  "act": "post_record",
  "exe": {
    "table": { "name": "orders", "access_group": "admin" },
    "unique_id": "order-${body[payment][id]}",
    "data": { "amount": "${body[payment][amount_total]}" },
    "actions": [
      {
        "act": "check_answer",
        "exe": {
          "response": [{ "key": "record_id", "placeholder": "ORDER_RECORD" }]
        }
      },
      {
        "act": "request",
        "exe": {
          "url": "https://api.example.com/notify",
          "method": "POST",
          "headers": { "content-type": "application/json" },
          "data": { "record": "${response[record_id]}", "table": "${response[table][name]}" }
        }
      }
    ]
  }
}
```

The Check answer captures the id of the record the `post_record` posted, and the `request` reads the record as `${response}`; `${placeholder[ORDER_RECORD]}` reads the same id anywhere later in the ticket, in another chain included. On the dashboard every card but a Respond's and a Check answer's has **[Show then]**, and a Check answer card is one list of **Response** rows.

## Retrying an action

`retry: true` on a `set_access_group`, `grant_record_access`, `post_record`, `get_records`, `request`, `send_email`, `send_newsletter` or `send_notification` action tries it again when it fails: up to **three more times**, with pauses of 1, 2 and 4 seconds, as long as the [time budget](#limits-and-the-time-budget) still holds the pause plus a second. What is retried is the action itself; a failure inside its Then chain, and a `TIMEOUT`, are never retried, and neither is a refusal that waiting cannot change: a project with no email alias, an address that is not an e-mail address, a `send_email` action's `user_id` that is not a user ID, a record a `get_records` names by its ID that does not exist, a template or a newsletter that no longer exists, or the month's e-mail sends used up (`QUOTA_EXCEEDED`). Those fail at once. The last failure is the one reported and the one the `err` chain runs for, once. The log row of the action carries `attempts` and `retried`, the earlier failures, so a call that succeeded on its second try reads `ok after 2 tries` in the dashboard.

A Convert, a Calculate, a Respond or a Check answer cannot be retried; registration refuses `retry: true` on each with `"actions[0].retry": a Respond cannot be retried.` (or `a Convert`, `a Calculate`). On the dashboard the eight cards of the other actions have a **Retry** checkbox.

## Going on later: queued runs

A Respond with `resume` other than `"stop"` ends the consumption for the caller and leaves the rest of the chain to a **queued run**: the actions still to run, the placeholder pool, the request and the consumer are stored, and the run starts at once (`"0m"`), after the delay, or at the time. It runs with a fresh budget of 300 seconds ([Limits and the time budget](#limits-and-the-time-budget)), by the ticket as it is stored when it starts, and writes a log row of its own: the Log tab shows the original consumption as `answered 202` with a **queued** mark, and the run as **resumed**, naming the consumption it continues and how long it waited. The run's own action rows sit under it. A run cannot answer the consumer again, since the consumer is gone: registration keeps a second Respond off that path.

What a queued run costs and what can stop it:

- Every run that goes on counts toward the plan's **queued ticket runs** for the UTC month. When the month's figure is reached the dashboard shows a banner on the project's pages, and the same two numbers are on the `Settings` page under Plan & Usage. The figures: Trial 100, Standard 10,000, Premium 100,000 and $1.00 per 1,000 past that. On Trial and Standard a Respond that would queue a run past the month's figure fails with `QUOTA_EXCEEDED` (`Queued ticket runs for this month are used up. Consider upgrading your plan.`, `detail: { field: "tkq", limit, used, month }`) before it answers; its `err` chain runs, and a Respond that stops is never affected. The **Plan & Usage** card shows the month's figure, and the Tickets page says so when it is used up. See [Plans and Limits](/introduction/plans.md#queued-ticket-runs).
- A delay is rounded to the nearest whole minute (`:00` seconds) and the run starts a few seconds after it: `"10m"` queued at 10:00:04 goes on at 10:10:00, queued at 10:00:40 at 10:11:00. That is what keeps a repeating ticket on its grid: a round that starts at 10:00:00 and takes a few seconds queues 10:30:00, not 10:30:03, so the rounds stay on the same minutes however long the loop runs (as long as a round's own work takes under 30 seconds). A fixed time starts on the second.
- Deleting the ticket drops its runs that are still waiting, when they come due; so does deleting the project. A run that cannot be started after three tries is written to the log as a failed row with `skipped`, and so is a run that comes due while its ticket is switched off, with `skipped: disabled` (see [Disabling a ticket](/tickets/introduction.md#disabling-a-ticket)).
- A `request` to a ticket URL of this project (`/tp/`, `/tg/` or `/tpa/<service_id>/`) is accepted only after a Respond on its chain path, so such a call is always made from a queued run: counted, delayed or scheduled, and logged. Registration refuses it anywhere earlier; see [URL and address rules](#url-and-address-rules).
- On a ticket with a **Concurrency** setting, a run that waits holds the consumption's slot for the whole wait: a ticket with Concurrency `1` whose chain answers with `"resume": "1d"` is full for that day, and a call made to it meanwhile waits in its line or is refused with `TICKET_BUSY`, as its **When full** says. See [One at a time: concurrency](/tickets/introduction.md#one-at-a-time-concurrency).

## Error Chains With `${error}`

An `err` chain is a normal chain that runs only when its action fails. Inside it, `${error}` and its keys describe the failure:

| reference | value |
|---|---|
| `${error[code]}` | the error code, such as `ACTION_FAILED` |
| `${error[message]}` | its one-sentence message |
| `${error[detail]}` | the code-specific detail object |
| `${error[action]}` | the `act` that failed, as its short code (`pstr` for a `post_record`) |
| `${error[path]}` | its chain path, such as `actions[2].actions[0]` |

`${body}` is still the request the ticket received, and the placeholder pool holds everything captured so far.

```json
{
  "act": "post_record",
  "exe": {
    "table": {
      "name": "orders",
      "access_group": "admin"
    },
    "data": {
      "payment": "${body[payment][id]}"
    }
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
          "text": "order record failed: ${error[message]}",
          "payment": "${body[payment][id]}"
        }
      }
    }
  ]
}
```

After the alert is sent, the consumption stops and answers the `post_record` failure, not the alert's outcome. An error chain is for telling someone, or for writing a record of the failure; it cannot make the consumption succeed. It can answer the caller, though: a [Respond](#resp-answer-the-caller) in an error chain sends a status and body of your own while the failure stays in the log.
