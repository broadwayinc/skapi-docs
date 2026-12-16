# API Reference: Tickets

Below are the parameters and return data type references for the methods in TypeScript format.

Tickets are registered from the dashboard's **Tickets** page by the project owner, or by an AI agent through the MCP server's ticket tool. The SDK has no public register method. The fields a registration takes are listed under [Ticket fields](/tickets/introduction.md#ticket-fields); `concurrency` (`1` to `100`, or `null` for unlimited) and `when_full` (`"queue"` or `"refuse"`, `"queue"` when left out; it needs `concurrency`) are described under [One at a time: concurrency](/tickets/introduction.md#one-at-a-time-concurrency). See [Tickets](/tickets/introduction.md).

You can import the types in a TypeScript project as below:

```ts
import type {
    TicketAction,
    TicketCondition,
    TicketConditionRow,
    TicketError,
    TicketEvent,
    TicketReceipt,
} from "skapi-js";
```

## consumeTicket

```ts
consumeTicket<T = TicketReceipt>(
    params: {
        ticket_id: string; // The ticket to consume.
        method: 'GET' | 'POST'; // 'POST' sends data as the JSON body. 'GET' sends it as the query string.
        auth?: boolean; // Send the call as the logged-in user: to the /tpa/ route, with the user's id token in the Authorization header. POST only. The one call that carries a user: ${user}, the user and record_access conditions and the per-user limit see only this. forwardRequest() cannot reach that route.
        data?: { [key: string]: any }; // The request data: the JSON body of a POST, read by body rows and ${body}, or the query string of a GET, read by params rows and ${params}.
    }
): Promise<T> // The receipt below, the body a Respond action of the ticket answered, or the queued receipt of a call that waits for a concurrency slot.

type TicketReceipt = {
    ticket_id: string;  // The ticket consumed.
    consume_id: string; // Id of this consumption: base62 of the timestamp in milliseconds, followed by 4 random characters.
    user_id: string;    // The consumer. The user id with auth: true, else "<ip>(<user agent>)".
    is_test: boolean;   // Always false here: dry runs go through the check URL, which consumeTicket() never calls.
    timestamp: number;  // When the consumption happened, in milliseconds. Decoded from consume_id.
    hash: string;       // Proof string of the consumption.
    queued?: true;      // The call waited for a concurrency slot: this is the queued receipt below, and the actions run later.
    position?: number;  // With queued: the call's place in the line, 1 = next.
}

// What the endpoint answers, HTTP 202 (200 under return200), when the ticket has a concurrency
// setting and every slot is taken while it waits when full: the call has passed every check and
// counts, and its actions run when its turn comes.
{
    queued: true;
    position: number;    // The call's place in the line, 1 = next.
    consume_id: string;
    ticket_id: string;
    tkid: string;        // The log row key, as a plain success answers it.
    hash: string;        // Proof string of the consumption.
}
```

Sends the request to `https://<first 4 characters of the Service ID>.skapi.dev/` (the SDK reads the Service ID out of the Project ID given to `new Skapi()`; the two are different values, see [Endpoints](/tickets/introduction.md#endpoints)): `POST /tpa/` with `auth`, `POST /tp/` anonymous, and `GET /tg/` with `data` as the query string. A POST carries `data` as the JSON body with `Content-Type: application/json`, a GET carries it as the query string and no body; with `auth: true` the user's Skapi id token goes in the `Authorization` header, without it no `Authorization` header is sent; beside `Accept` and the SDK's own `Content-Meta` header, every other header is the browser's. The `/tpa/` route is never called by hand.

**Behavior:**
- The body is inspected whatever the HTTP status. A body with `stage` is an error, including a `200` from a ticket with `return200`, and the promise rejects with `new SkapiError(body.message, { code: body.code, cause: body })`, so `err.code`, `err.cause.stage`, `err.cause.action` and `err.cause.detail` are available. `err.cause` is a [TicketError](#ticketerror).
- A body without `stage` is a success. The promise resolves with the receipt above, or, when a [Respond](/tickets/actions.md#resp-answer-the-caller) action of the ticket answered, with the `body` it composed, as sent, when its status is below `400` (a Respond with no `body` answers the receipt). `T` names that body's type: `consumeTicket<{ ok: boolean }>(...)`.
- A Respond status of `400` or higher makes the promise reject with a `SkapiError`, as any error status does. A body with `code` or `message` gives that `code` (the status, such as `'404'`, when it has none) and that `message`. A `5xx` other than `501` rejects with `SERVER_ERROR` and the body on `err.cause`. A `429` whose body has no string `code` rejects with `RATE_LIMITED`. To hand a caller of `consumeTicket()` a refusal it can read, answer a status below `400` with a body that says so.
- A ticket with a [concurrency](/tickets/introduction.md#one-at-a-time-concurrency) setting whose slots are all taken answers, when it waits when full, the queued receipt above (`queued: true`): the promise resolves with it, and the ticket's actions run later, so no Respond body of theirs reaches the caller. When the ticket refuses when full, or calls itself and the call is not its own next round, the promise rejects with `TICKET_BUSY` (HTTP `429`, `200` under `return200`), `err.cause.detail` holding `{ concurrency, running, waiting, self_calling }`.
- `auth: true` with `method: 'GET'` throws before anything is sent.
- `SkapiError.cause` is typed `Error | TicketError`. In TypeScript, narrow it with `'stage' in err.cause` before reading the ticket keys.

#### Errors
```ts
{
    code: "INVALID_PARAMETER";
    message: "Signed-in consumption is POST only.";
}
|
{
    code: TicketError['code'];
    message: TicketError['message'];
    cause: TicketError;
}
```

See [Errors and Logs](/tickets/errors.md)

## getTickets

```ts
getTickets(
    params: {
        ticket_id?: string; // One ticket. Omit for every ticket. An id containing '#' or '@' is refused unless the caller is the project owner.
        from?: number; // A log listing only: rows from this time on, in milliseconds since the epoch.
        to?: number;   // A log listing only: rows up to this time, in milliseconds since the epoch.
    },
    fetchOptions?: FetchOptions
): Promise<DatabaseResponse<{
    ticket_id: string;
    description: string;
    count?: number;         // Remaining consumptions. Absent = unlimited.
    time_to_live?: number;  // Absolute expiry, in milliseconds since the epoch. Absent = never.
    timestamp: number;      // Registered at, in milliseconds.

    // The keys below are only returned to the project owner. A user of your project
    // always gets the five keys above and nothing else.
    limit_per_user?: number | boolean; // true = once per user, n = n times. Absent or 0 = unlimited.
    updated?: number;                  // Last registered at, in milliseconds.
    enabled?: boolean;                 // false while the owner has the ticket switched off: every call answers TICKET_DISABLED and a queued run that comes due is skipped, logged with skipped: disabled.
    queued?: number;                   // Queued runs of the ticket still waiting to come due. The dashboard's Status cell reads queued (or recursing) while this is above 0, idle otherwise.
    queued_due?: number;               // When the most recently queued run comes due, in milliseconds since the epoch.
    concurrency?: number;              // How many consumptions may be in flight at once, 1 to 100. Absent = unlimited. A self-calling ticket (a closed loop) should always have 1: while it runs, every other request gets TICKET_BUSY whatever when_full says, so one loop can never become two; without the setting every extra call starts another copy that re-queues itself forever.
    when_full?: 'queue' | 'refuse';    // What a call gets when every slot is taken: a place in the line and a 202 receipt, or TICKET_BUSY. Absent = 'queue'. Only with concurrency. No effect on a self-calling ticket: its own next round always waits, everyone else is refused.
    running?: number;                  // Consumptions in flight now: running, or waiting to go on after a Respond. Kept for every ticket (absent until its first call after the figure was introduced).
    waiting?: number;                  // Calls waiting in the ticket's line for a slot. Only with concurrency.
    self_calling?: boolean;            // true when an action of the ticket, at any depth, is a req to the ticket's own endpoint: while it is full only its own next round may wait, every other call gets TICKET_BUSY.
    condition?: TicketCondition;
    actions?: TicketAction[];          // Each act as stored: the short code (pstr, req ...), never the readable name.
    legacy?: boolean;                  // true: marked "previous rules" on the dashboard. It runs by the rules it was saved with until it is registered again.
    rules_version?: number;            // The rules the ticket was saved under: 2 = an HTTP request answers the whole response. Absent on a ticket saved before 2026-10-09, which keeps answering the body alone until it is saved again. Project owner only. See https://docs.skapi.com/deprecated/deprecated.html#a-request-s-answer-was-its-body
}[]>>
```

The user must be logged in.

A ticket with `legacy: true` keeps running by the rules it was saved with until it is registered again, which applies the current rules. Its `condition` and `actions` are returned converted to the current format. See [Tickets saved before this release](/deprecated/deprecated.md#tickets-saved-before-this-release).

The project owner may also pass `ticket_id: '#<ticket_id>#'` to read the consumption log of that ticket, and `ticket_id: '@<ticket_id>#<consume_id>#'` to read the [action rows](/tickets/errors.md#the-action-rows) of one consumption. The rows then have the shape [getConsumedTickets()](#getconsumedtickets) returns, plus `failed: true` on a failed consumption; `from` and `to` narrow either listing to a time range, each end optional. Each row carries `attempts` and, on a retried action, `retried`; a Send e-mail or Send newsletter that went out but could not be counted or marked sent carries a `warning`.

#### Errors
```ts
{
    code: "INVALID_REQUEST";
    message: "Invalid ticket id."; // A ticket_id containing '#' or '@' from a caller who is not the project owner.
}
|
{
    code: "INVALID_PARAMETER";
    message: '"to" is before "from".';
}
```

See [FetchOptions](/api-reference/data-types/README.md#fetchoptions)

See [DatabaseResponse](/api-reference/data-types/README.md#databaseresponse)

## clearTicketLog

```ts
clearTicketLog(
    params: {
        ticket_id: string; // The ticket whose log rows go.
        before?: number;   // Rows before this time, in milliseconds since the epoch. Default: now. Later than now is clipped to now.
    }
): Promise<{
    message: string;   // "SUCCESS: Clearing the log."
    ticket_id: string;
    before: number;    // The time applied.
}>
```

Deletes the ticket's consumption rows and action rows before `before`, in the background over the next minutes. The ticket itself, its remaining count and its per-user limits are unchanged. Project owner only.

#### Errors
```ts
{
    code: "INVALID_PARAMETER";
    message: '"before" should be a time in milliseconds since the epoch.';
}
```

See [Clearing the log](/tickets/errors.md#clearing-the-log)

## getConsumedTickets

```ts
getConsumedTickets(
    params: {
        ticket_id?: string; // Only consumptions of this ticket. Omit for every ticket.
    },
    fetchOptions?: FetchOptions
): Promise<DatabaseResponse<{
    ticket_id: string;
    consume_id: string;
    user_id: string;     // The caller's own user id.
    is_test: boolean;    // Always false here: dry runs go through the check URL, which is anonymous, so they are never attributed to a user.
    timestamp: number;   // When the consumption happened, in milliseconds. Decoded from consume_id.
    description: string; // The consumption log as a JSON string. JSON.parse() it; outcome.ok says whether the consumption succeeded.
}[]>>
```

Lists the caller's own consumptions, which means the consumptions made with `consumeTicket()` and `auth: true`. Anonymous consumptions are attributed to an address, not to a user, and never appear here. The user must be logged in.

See [The Log Row](/tickets/errors.md#the-log-row)

See [FetchOptions](/api-reference/data-types/README.md#fetchoptions)

See [DatabaseResponse](/api-reference/data-types/README.md#databaseresponse)

## TicketCondition

```ts
type TicketCondition = {
    event?: TicketEvent; // Run the ticket on an event of the project instead of on a request. See TicketEvent below.
    return200?: boolean; // Answer 200 even when the consumption fails (webhook friendly). Never changes whether it fails.
    method?: 'GET' | 'POST'; // Absent = both allowed.
    signature?: { // An HMAC of the request, made with a secret shared with the sender. Verified first, over the raw body.
        secretName: string; // The NAME of a Secret Key of the project, never the secret itself. Must exist at registration. Only read to verify. forwardRequest() can still send a Secret Key, so give this one the Destination https://never.invalid (see tickets/conditions "Where a signature secret may be sent").
        header: string; // The request header carrying the signature. Case-insensitive. Up to 256 characters.
        algorithm?: 'sha256' | 'sha1' | 'sha512'; // Default 'sha256'.
        encoding?: 'hex' | 'base64'; // How the signature in the header is written. Default 'hex'.
        separator?: string; // Splits the header value into items, each trimmed. 1 to 8 characters. Absent: the whole value is one item.
        parts?: string[]; // Patterns matched against each item, each with at most one ${name} capture. At least one captures ${signature}. Up to 10, each up to 256 characters. Default ['${signature}'].
        signed?: string; // Template of the signed bytes. Tokens: ${body}, ${method}, ${header:Name} and the captures of parts. Up to 512 characters. Default '${body}'.
        timestamp?: string; // Template resolving to unix time in seconds, or milliseconds above 10^12. Same tokens. Absent: no time check.
        tolerance?: number; // Seconds the timestamp may be away from now, 1 to 86400. Only used with timestamp. Default 300.
        secret_encoding?: 'raw' | 'base64' | 'hex'; // How the stored secret becomes the HMAC key. Default 'raw'.
        secret_prefix?: string; // Removed from the start of the stored secret before decoding. Up to 64 characters.
    };
    ip?: { // Passes when the caller's IP matches any value ('!=': none of them). A value that is "", [], null or missing is no check.
        operator: '=' | '!=' | '>' | '>=' | '<' | '<=' | 'eq' | 'ne' | 'gt' | 'gte' | 'lt' | 'lte';
        value: string | string[];
    };
    user_agent?: { // Passes when the user agent matches any value ('!=': none of them). A value that is "", [], null or missing is no check.
        operator: '=' | '!=' | '>' | '>=' | '<' | '<=' | 'eq' | 'ne' | 'gt' | 'gte' | 'lt' | 'lte';
        value: string | string[];
    };
    headers?: { // Every header listed must be sent and match. Rows on the same header are alternatives. Every row needs a value: null is refused.
        key: string; // Header name, matched case-insensitively.
        operator: '=' | '!=' | '>' | '>=' | '<' | '<=' | 'eq' | 'ne' | 'gt' | 'gte' | 'lt' | 'lte';
        value: string | string[];
    }[];
    body?: TicketConditionRow[];   // Rows against the POST body. Refused on a GET ticket: a GET request has no body.
    params?: TicketConditionRow[]; // Rows against the query string, on GET and POST.
    user?: { // consumeTicket() with auth: true only, the one call that carries a user. A webhook always fails these (AUTH_REQUIRED). Actions read the same attributes as ${user[key]}.
        key: string; // A consumer attribute, such as "email_verified" or "access_group".
        operator: '=' | '!=' | '>' | '>=' | '<' | '<=' | 'eq' | 'ne' | 'gt' | 'gte' | 'lt' | 'lte';
        value: string | number | boolean | (string | number | boolean)[]; // Required: null is refused.
    }[];
    record_access?: string; // consumeTicket() with auth: true only. A record id the consumer must own or have been granted. A webhook always fails it (AUTH_REQUIRED). Actions read it as ${record_access}.
}
```

The parts are evaluated in the order `method`, `signature`, `ip`, `user_agent`, `headers`, `body`, `params`, `user`, `record_access`. The first one that fails is the one reported, and an empty or absent part is not checked.

Rows of `headers`, `body`, `params` and `user` follow one rule: rows with the same `key` are alternatives, rows with different keys must all be satisfied, and a field the request does not carry is a mismatch (a row compared with `null` or `undefined` aside, see [TicketConditionRow](#ticketconditionrow)). A failure is `CONDITION_FAILED` with `detail: { field, keys }`, `keys` listing every key that failed.

On two strings `>=` means "starts with" and `<=` means "ends with"; on two numbers they compare as numbers. `=` and `!=` compare strictly (`1` is not `"1"`). Ordering operators never pass on mixed types, booleans, `null` or a missing field. A `value` list passes `=` and the ordering operators when any member matches, and `!=` when none does.

`user` and `record_access` only pass on [consumeTicket](#consumeticket) with `auth: true`, the one call that carries a user. A third-party webhook has no session, so a ticket using either always fails for webhooks.

A `signature` that does not verify, for any reason, fails with `CONDITION_FAILED` and `detail: { field: "signature" }`. Public-key signatures (RSA, ECDSA, Ed25519) are not supported. See [Signature](/tickets/conditions.md#signature).

See [Conditions and Placeholders](/tickets/conditions.md)

## TicketEvent

```ts
type TicketEvent =
    | { type: 'record_created'; table: string } // Once for each record created in `table`. The table's name, written out; never a reference.
    | { type: 'user_created' }                  // Once for each new account of the project: at its first login, or when an admin creates it.
    | { type: 'email_received' };               // Once for each e-mail sent to the project's email alias, <alias>@mail.skapi.com.
```

`condition.event` makes a ticket run on the event, a moment after it, as a queued run. The ticket has no endpoint: [consumeTicket](#consumeticket) and its POST and GET URLs are refused with `EVENT_ONLY`. One event per ticket, fixed when the ticket is registered: registering it again with `event` added or removed is refused.

- `body` rows and `${body}` read the record as `postRecord()` resolves with it ([RecordData](/api-reference/data-types/README.md#recorddata)), the new user `{ user_id, email, email_verified, name, locale, access_group, approved, timestamp, anonymous }`, or the e-mail `{ from_address, from_name, to, cc, subject, text, date, message_id, in_reply_to, references, attachments: [{ name, size, type }], spf, dkim, dmarc, envelope_from }`: `spf`, `dkim` and `dmarc` are the receiving server's verdicts (`"PASS"`, `"FAIL"`, `"GRAY"`, `"PROCESSING_FAILED"`, or `null` when there is none), and `envelope_from` the SMTP `MAIL FROM` address (`""` when there is none). `user` rows and `${user}` read the record's uploader, or the new user; an e-mail has none. `${params}` is `{ event, event_id, time }`.
- A record's `data` is `null` for a private record (`${params[data_private]}` is `true`), for data over 32 KB (`data_offloaded`) and for a record whose data could not be carried and could not be read again (`data_omitted`).
- Next to `event`, registration refuses `method`, `signature`, `ip`, `user_agent`, `headers`, `params`, `record_access`, `return200` and the ticket's `limit_per_user`. In a `record_created` ticket it also refuses a `post_record` at any depth, a `request` to a ticket URL of the same project, and a `request` whose scheme or host is a reference.
- An event that does not pass the rows runs nothing and is not logged. Delivery is not exactly once and not in order.

See [Event](/tickets/conditions.md#event)

## TicketConditionRow

```ts
type TicketConditionRow = {
    key: string; // A path relative to its own list, written without ${ }: "id" is the body's id, "order[id]" its order.id; in a Check answer, a path in the enclosing action's answer ("body[status]" on a response). Never templated.
    operator?: '=' | '!=' | '>' | '>=' | '<' | '<=' | 'eq' | 'ne' | 'gt' | 'gte' | 'lt' | 'lte'; // A match row. Without it: a capture-only row, which never passes or fails anything.
    value?: string | number | boolean | null | undefined | Array<string | number | boolean | null>; // A literal, never templated. A match row with no value compares with undefined.
    setValueWhenMatch?: any; // When this row is the first to match its key, replaces the value at key (in the request, or in the answer for a Check answer), so ${body[...]} or ${response[...]} reads the replacement. null replaces nothing.
    placeholder?: string; // Stores the value at key (after any replacement) under this name, when the row matches or is capture-only. Actions read it as ${placeholder[NAME]}. Must match ^[A-Za-z_][A-Za-z0-9_]*$
}
```

A row of `condition.body` (the POST body) or `condition.params` (the query string), and a `response` row of a Check answer (`check_answer`).

- Rows are read in order, and every one of them: there is no short-circuit, so every capture-only row fills its placeholder. For each key the first match row that matches wins: its `setValueWhenMatch` replaces the value, in the data itself where the field exists, and its `placeholder` captures the result. The later match rows on that key are skipped without being evaluated, so nothing is re-checked against the replaced value; a later row on another key whose path runs through the replaced field reads the replacement. A match row that does not match captures nothing. At the ticket's condition keys and values are literal: `${...}` inside a row is plain text. In a `check_answer` action the key is literal but `value` and `setValueWhenMatch` may hold `${response...}` and `${placeholder[NAME]}`.
- A capture-only row captures whenever its path exists, and leaves the placeholder unset otherwise.
- Query string values are JSON-parsed when they parse, otherwise they stay strings: `?qty=2` is the number `2`, so a `params` row matches it with `value: 2`, not `"2"`. Header values are always strings.
- `null` and `undefined` keep their JavaScript meaning, and a missing field is `undefined`: `= null` passes on a field that is there and `null`; `!= null` on anything else, a missing field included; `= undefined` on a missing field; `!= undefined` on a field that is there, `null` included. Ordering operators never pass with either. `undefined` is a single value, never a list member.

See [Body and Params](/tickets/conditions.md#body-and-params)

## TicketAction

`act` is the readable name, such as `post_record`, or its short code, such as `pstr`. The skapi.com dashboard and the MCP server accept both, also mixed in one ticket, and show the readable name. The backend itself knows only the short codes: a ticket is stored with them, `getTickets()`, the log and an error's `action.act` give them back, and anything that sends a ticket to the backend directly must use them. A ticket saved with short codes keeps working. See [Actions](/tickets/actions.md).

```ts
type TicketAction =
    | {
        act: 'set_access_group' | 'acsg'; // Set the access group of a user. Answers the SUCCESS text the grant returns.
        exe: {
            group: number | 'admin' | string; // 1..99. 'admin' is 99. Or a reference that gives one, such as "${placeholder[GROUP]}".
            user_id?: string; // The target. Absent = the consumer.
            actions?: TicketAction[]; // The Then chain, run after the action. Reads the answer as ${response}; a cond in it checks the answer.
        };
        err?: TicketAction[]; // Error chain, run when this action fails.
        retry?: boolean; // Try again on a failure: up to 3 more times, 1, 2 and 4 seconds apart, within the time budget. Never for a failure inside Then.
    }
    | {
        act: 'grant_record_access' | 'acsr'; // Grant private access to a record. Answers the SUCCESS text the grant returns.
        exe: {
            record_id: string; // A record id, not a unique id.
            user_id?: string | string[]; // The grantees. Absent = the consumer.
            actions?: TicketAction[];
        };
        err?: TicketAction[];
        retry?: boolean;
    }
    | {
        act: 'post_record' | 'pstr'; // Post a record. Everything except user_id, condition and actions is the postRecord() payload. Any other key (remove_bin, reference_private_key, progress) is refused at registration. Answers the record (RecordData), with updated_by?: string, the user who last updated it when that was not its uploader. Its ip carries the address only when the action posts as the record's uploader, as the project owner (no user_id) or as an admin in access group 99, else '' or '0.0.0.0' for a signed-out uploader.
        exe: {
            table: string | { // A plain name is { name } in the public group.
                name: string;
                access_group?: number | 'public' | 'authorized' | 'admin' | 'private'; // 0..99. Absent: public on a create, unchanged on an update. The dashboard always writes it. 'private' needs user_id.
                subscription?: { // Needs user_id. null clears every setting on an update.
                    is_subscription_record?: boolean;
                    upload_to_feed?: boolean;
                    notify_subscribers?: boolean;
                    feed_referencing_records?: boolean;
                    notify_referencing_records?: boolean;
                } | null;
            };
            data?: any;
            index?: { name: string; value: string | number | boolean };
            tags?: string[];
            unique_id?: string; // One record in the project can have it at a time: a post with a unique ID that a record already has is refused ('Unique ID "<id>" is already taken.') and the chain stops there. It does not update the record.
            record_id?: string; // Update instead of create.
            reference?: string | null; // The record ID or unique ID of the record this one references.
            notification?: { title: string; body: string }; // The text of the push notification sent to the uploader's subscribers when the record is created with table.subscription.notify_subscribers. Both required, together at most 3072 bytes. Ignored on an update.
            readonly?: boolean; // Needs user_id.
            source?: {
                referencing_limit?: number; // Default: null (Infinite)
                prevent_multiple_referencing?: boolean; // If true, a single user can reference this record only once.
                can_remove_referencing_records?: boolean; // When true, owner of the record can remove any record that are referencing this record. Also when this record is deleted, all the record referencing this record will be deleted.
                can_modify_referencing_records?: boolean; // When true, owner of the record can change the data, tags and index of any record that references it, or unlink it. Set it when the record is created.
                only_granted_can_reference?: boolean; // When true, only the user who has granted private access to the record can reference this record.
                /** Index restrictions for referencing records. null removes all restrictions. */
                referencing_index_restrictions?: {
                    name: string; // Allowed index name
                    value?: string | number | boolean; // Allowed index value
                    range?: string | number | boolean; // Allowed index range
                    condition?: 'gt' | 'gte' | 'lt' | 'lte' | 'eq' | 'ne' | '>' | '>=' | '<' | '<=' | '=' | '!='; // Allowed index value condition. Checked when a referencing record is posted: on a string value '>=' is a 'starts with' check, while '<=' is a plain 'lesser or equal' comparison and is not 'ends with'.
                }[] | null;
                allow_granted_to_grant_others?: boolean; // When true, the user who has granted private access to the record can grant access to other users.
            };
            user_id?: string; // Post as this user: a user ID (UUID) once its references are filled in, not the project owner's own. Anything else fails the action. Absent = the project owner, who cannot create a private, read-only or subscription record.
            actions?: TicketAction[]; // The Then chain. Reads the record as ${response}: ${response[record_id]}.
        };
        err?: TicketAction[];
        retry?: boolean;
    }
    | {
        act: 'get_records' | 'getr'; // Read records, as getRecords() does. Needs at least one of record_id, unique_id, table and reference. Answers what getRecords() resolves with: { list, endOfList, startKey }, each item of list a RecordData. A query that matches nothing answers an empty list and is not a failure; a record named by record_id or unique_id that does not exist fails the action (ACTION_FAILED, detail code NOT_EXISTS), and that failure is not retried.
        exe: {
            record_id?: string; // One record, by its record ID.
            unique_id?: string; // One record, by its unique ID.
            table?: string | { // A plain name is { name }, with no access group filled in.
                name: string;
                access_group?: number | 'public' | 'authorized' | 'admin' | 'private'; // 0..99. Needed with index or tag.
                subscription?: string; // A user ID: the subscription records of that user.
            };
            reference?: string; // The records that reference this record ID or unique ID.
            index?: {
                name: string | '$updated' | '$uploaded' | '$referenced_count' | '$user_id';
                value: string | number | boolean;
                condition?: 'gt' | 'gte' | 'lt' | 'lte' | 'eq' | '>' | '>=' | '<' | '<=' | '=';
                range?: string | number | boolean;
            };
            tag?: string;
            limit?: number; // How many records at most. Default 50.
            ascending?: boolean;
            startKey?: { [key: string]: any }; // The startKey of an earlier answer: read the page after it.
            user_id?: string; // Read as this user: a user ID (UUID) once its references are filled in, not the project owner's own. Absent = the project owner, to whom a user's private record comes back with data { __is_private__: null } unless the owner was given access.
            actions?: TicketAction[]; // The Then chain. Reads the answer as ${response}: ${response[list][0][record_id]}, ${response[endOfList]}.
        };
        err?: TicketAction[];
        retry?: boolean;
    }
    | {
        act: 'request' | 'req'; // HTTP request with a nested chain on its response. Answers the whole response: { status, headers, body }.
        exe: {
            url: string; // Starts with http:// or https:// and a hostname, and resolves to a public address. Values put in with ${...} are percent-encoded. A URL that is one whole reference is refused. Sent as a browser sends it: a tab or line break removed, a hostname outside ASCII IDNA-encoded, a space, another control character or a character outside ASCII in the path or query percent-encoded. A ticket URL of this project (/tp/, /tg/ or /tpa/<service_id>/) is refused unless a Respond comes before it, earlier in the same chain, in an earlier action's Then chain or in an ancestor chain, so the call runs as a queued run.
            method?: 'GET' | 'HEAD' | 'POST' | 'PUT' | 'PATCH' | 'DELETE' | 'OPTIONS'; // Default GET. Written out, never a reference.
            secretName?: string; // A Secret Key of the project. Must exist at registration. ${CLIENT_SECRET} in the values of headers, data and params is its value. With it, the url's scheme and host must be written out.
            headers?: { [name: string]: string }; // Values templated. A Host or X-Skapi-Ticket header is refused: the engine sets both. A name that is not ASCII or holds ':', a line break or NUL is refused, and so is a value whose text outside ${...} holds a line break, NUL or a character outside Latin-1. A value that breaks that rule once its references are filled in fails the call (REQUEST_FAILED, reason 'invalid_header').
            data?: any; // The body of a POST, PUT or PATCH; not sent on the other methods. Sent as JSON when a content-type header says application/json, else form encoded. In a form body a nested value is sent under bracket keys: { metadata: { user_id: "u1" } } goes out as metadata[user_id]=u1 and { items: [{ price: "p" }] } as items[0][price]=p; a flat key such as "metadata[user_id]" still works; nested at most 32 levels, and never a list at the top, or the action fails with REQUEST_FAILED.
            params?: { [key: string]: any }; // Added to the query string on every method. A value that is not text is sent as compact JSON.
            timeout?: number; // Seconds each HTTP call may take, 1 to 300, written out. Default 10. Never longer than the run has left: 25 seconds when a caller waits, 300 in an event run, a call that waited in line, or the rest after a Respond. A call that takes longer fails with REQUEST_FAILED, reason 'timeout'.
            actions?: TicketAction[]; // The Then chain, any action, run on an answer below 300. Reads the response as ${response}: ${response[status]}, ${response[headers][content-type]} (header names lowercase) and ${response[body][key]}; ${body} is still the request the ticket received. A cond in it checks the response.
        };
        err?: TicketAction[];
        retry?: boolean;
    }
    | {
        act: 'send_email' | 'mail'; // Send e-mail: a custom template of the project to one address (to) or to one user (user_id). Exactly one of the two. The project needs an email alias. Answers the SUCCESS text of the send. Every e-mail carries Auto-Submitted: auto-replied when it answers an e-mail (in_reply_to given, or an email_received ticket), else auto-generated.
        exe: {
            template: string; // The template's ID, as the Custom tab of Automated Emails and the upload reply show it. Literal; it must be stored when the ticket is registered.
            to?: string; // The recipient: one address, or a reference that gives one, such as "${user[email]}". An address read from the request (${body[...]}, ${params[...]}) lets any caller send the template to any address. Used as filled in: letter case kept; spaces at either end fail the action ('"to" has spaces around it. Trim the address before it reaches the ticket.').
            user_id?: string; // In place of to: a user ID, or a reference that gives one. The e-mail goes to that user's own verified address. When the ID names no user of this project, or the user has no verified address, nothing is sent and the action still succeeds, answering "SUCCESS: No e-mail sent. The user has no verified e-mail address." The answer and the log never hold the address.
            placeholders?: { [name: string]: string | number | boolean }; // Values for the placeholders the template carries, by name: { "order": "${body[order][id]}" } fills ${order}. Templated. "service_name" and "email" (the recipient), and with user_id "name" (the user's name), are filled by default and may be overwritten here. Up to 30.
            in_reply_to?: string; // A message ID, such as "${body[message_id]}": the In-Reply-To header, so the e-mail answers that one in its conversation. Templated. Optional.
            references?: string;  // The References header: message IDs separated by spaces. Templated. The in_reply_to ID when not given.
            reply_to?: string;    // The Reply-To: one address, or a reference that gives one. Templated, checked like to. Absent: the project's e-mail address. From is always the alias.
            actions?: TicketAction[]; // The Then chain. Reads the SUCCESS text as ${response}.
        };
        err?: TicketAction[];
        retry?: boolean;
    }
    | {
        act: 'send_newsletter' | 'nlsd'; // Send newsletter: a stored newsletter of a group to every subscriber of the group. The project needs an email alias. Answers the SUCCESS text of the send.
        exe: {
            group: 'public' | 'authorized' | number | string; // "public", "authorized", a number from 2 to 99, or a named group. Literal.
            newsletter: string; // The newsletter's message_id (getNewsletters()). Literal; it must be stored under the group when the ticket is registered.
            actions?: TicketAction[];
        };
        err?: TicketAction[];
        retry?: boolean;
    }
    | {
        act: 'send_notification' | 'push'; // Send notification: a push notification to users of the project, on every device they registered with subscribeNotification(). Answers the text "SUCCESS: Notification queued."; there is no delivery receipt.
        exe: {
            user_id: string | string[]; // One user ID, a list of them, or a reference that gives either.
            title: string; // Templated.
            body: string; // Templated.
            actions?: TicketAction[];
        };
        err?: TicketAction[];
        retry?: boolean;
    }
    | {
        act: 'convert' | 'conv'; // Convert: one value to or from base64 or JSON text, or form text into an object. Answers the converted value, read as ${response} in its Then chain (${response[key]} for parsed JSON). A value it cannot convert fails the action with ACTION_FAILED (detail code INVALID_PARAMETER); the message never holds the value. Never retried.
        exe: {
            value: any; // Any JSON, templated: a value that is one whole reference keeps its type. Required; null is a value.
            to: 'base64' | 'base64url' | 'text_from_base64' | 'text_from_base64url' | 'value_from_json' | 'json_text' | 'value_from_form'; // Literal. base64, base64url: the value as UTF-8 text, encoded (base64url: URL-safe, no padding); a value that is not text is written as compact JSON text first. text_from_base64, text_from_base64url: the text the value holds (padding optional, whitespace ignored; must be UTF-8 text). value_from_json: the value a JSON text holds (the value must be text). json_text: the value as compact JSON text. value_from_form: the object a form text (application/x-www-form-urlencoded) holds: + is a space, values stay text, a[b]=1 nests, a[0]=x makes a list, a repeated name or one ending in [] is a list; up to 32 levels; the value must be text.
            actions?: TicketAction[]; // The Then chain. Reads the converted value as ${response}.
        };
        err?: TicketAction[];
    }
    | {
        act: 'calculate' | 'calc'; // Calculate: arithmetic on numbers, number text and dates. Answers { result: number }, read as ${response[result]} in its Then chain; a Check answer row on the key "result" compares it as a number. Values are read loosely: numbers; true and false as 1 and 0; null and empty text as 0; text holding a number ("42", " -3.5 ", "1e3", "1,234.50"); an ISO 8601 date or time as milliseconds since the epoch (UTC when it names no zone). A list is spread into its members. Decimal arithmetic; a whole result is a whole number. A value it cannot read, a division by zero or a result too large fails the action with ACTION_FAILED (detail code INVALID_PARAMETER); the message names the value's place (values[1]), never the value. Never retried.
        exe: {
            op: 'add' | 'subtract' | 'multiply' | 'divide' | 'remainder' | 'min' | 'max' | 'abs' | 'round' | 'floor' | 'ceil' | 'count'; // Literal. count: how many items one list holds (an object: its keys); values is that list, or one whole reference such as "${response[list]}" (inside a list it counts 1); text, numbers, true, false and null fail. subtract and divide: the first value with each of the others. remainder: with the sign of the first value. abs, floor, ceil: one value. round: a value and, if you like, the decimal places (negative for tens, hundreds); halves away from zero. Registration also takes + - * / % sum mod modulo minimum maximum ceiling and stores the name.
            values: any; // A list of values, or one value; templated. A value that is one whole reference keeps its type, and a list is spread. A value written out must read as a number when the ticket is registered.
            actions?: TicketAction[]; // The Then chain. Reads { result } as ${response}.
        };
        err?: TicketAction[];
    }
    | {
        act: 'respond' | 'resp'; // Respond: answer the caller now, then stop or go on. One per run.
        exe: {
            status?: number | string; // 100 to 599, or a reference. Default 200. An error status is an answer, not a failure.
            body?: any; // Any JSON, templated. Absent: the receipt { tkid, hash }. A "stage" key is refused.
            resume?: 'stop' | '0m' | string | number; // After the answer: "stop" (default), "0m" (go on at once, in the background), "10m" | "2h" | "3d" (after that delay, rounded to the nearest whole minute: the run starts a few seconds after that :00), or a time in milliseconds since the epoch (a literal in the past is refused, a fixed time starts on the second). May be a reference that gives one of these, such as "${params[wait]}". A run that goes on is a queued run, metered per month.
        };
        err?: TicketAction[];
    }
    | {
        act: 'check_answer' | 'cond'; // Check answer: rows on the answer of the action whose Then chain this is. A row that does not pass fails the chain here with CONDITION_FAILED. Answers nothing. Inside a Then chain only.
        exe: {
            response: TicketConditionRow[]; // Rows on the enclosing action's answer, whatever its shape: key is a literal path in it ("record_id" on a posted record, "body[status]" or "headers[content-type]" on a response), "" the whole answer as text. value and setValueWhenMatch may hold ${response...} and ${placeholder[NAME]}, resolved before the comparison; any other reference is refused.
        };
        err?: TicketAction[];
    };

```

Every string value of `exe` is templated right before the action runs (for `request`: `url`, `headers`, `data` and `params`; for `send_email`: `to`, `user_id`, `placeholders`, `in_reply_to`, `references` and `reply_to`; for `respond`: `status`, `body` and `resume`; `method`, `secretName`, `timeout`, the `template` of a `send_email`, both keys of a `send_newsletter`, a Then chain's `actions` and every part of a `check_answer` are not). Only text inside `${ }` is a reference, and everything outside it is used as written: `"orders"` and `"order[id]"` are plain text. A string that is exactly one `${...}` keeps the value's type; inside longer text the value becomes text. `$${...}` writes a literal `${...}`.

| reference | reads |
|---|---|
| `${body}`, `${body[key]}` | the request body the ticket received, at every depth. `${body[order][id]}` is the body's `order.id` |
| `${params}`, `${params[key]}` | the query string, on GET and POST |
| `${headers[name]}` | a request header, case-insensitive. `authorization` and `cookie` read `<redacted>` |
| `${placeholder[NAME]}` | a value a condition row captured |
| `${user}`, `${user[key]}` | the consumer's attributes. `consumeTicket()` with `auth: true` only |
| `${ip}`, `${user_agent}`, `${method}` | the caller's IP address, user agent and HTTP method |
| `${record_access}` | the record id the condition's `record_access` names. `consumeTicket()` with `auth: true` only |
| `${response}`, `${response[key]}` | the answer of the enclosing action, in its Then chain (`actions`) only: the record a `post_record` posted, the records a `get_records` read (`list`, `endOfList`, `startKey`), the response of a `request` (`status`, `headers`, `body`), the converted value of a `convert`, the `{ result }` of a `calculate`, the SUCCESS text of a grant or a send |
| `${error}`, `${error[key]}` | in an `err` chain: `code`, `message`, `detail`, `action`, `path` |
| `${ticket}`, `${ticket[key]}` | this consumption: `id`, `service`, `owner`, `consume_id`, `timestamp`, `hash`; `${ticket[now]}` is the time the value is filled in, in milliseconds |
| `${CLIENT_SECRET}` | reserved: see below |

Registration refuses anything else inside `${ }` (`${id}`, `${ip[x]}`, `${placeholder}`, `${[ip]}`), and a reference that can never resolve where it is written (`${response}` outside a Then chain, `${error}` outside an `err` chain), with `INVALID_PARAMETER` and a message that lists the valid forms. A reference that does not resolve when the action runs fails the action before it does anything: `PATH_NOT_FOUND`, `PLACEHOLDER_MISSING`, or `AUTH_REQUIRED` for `${user}` on a request that is not signed in. See [Templating](/tickets/conditions.md#templating).

`${CLIENT_SECRET}` is only allowed in the `headers`, `data` and `params` values of a `request` that names a `secretName`, and registration refuses it anywhere else. Each call is held to the Destinations of the Secret Key it carries, and every copy of the key's value in the response, as sent or escaped up to three times over with percent-encoding, backslash escapes and HTML character references (mixed character by character), is replaced by the text `${CLIENT_SECRET}` before it is checked, logged or returned in an error. A copy escaped four times over is not found, and one is not guaranteed to be found when a round of escaping left part of an earlier round's escape readable on its own, such as the `%BA` of `%&#68;0%BA`. The whole response is searched and passed on, never cut. When the run's time budget (25 or 300 seconds) runs out while a long one is searched, the action fails with `REQUEST_FAILED` and `detail: { reason: "timeout" }`. A key that no longer exists fails the action with `REQUEST_FAILED` and `detail: { reason: "secret_missing", secretName }`. See [Sending a Secret Key](/tickets/actions.md#sending-a-secret-key).

See [Actions](/tickets/actions.md)

## TicketError

```ts
type TicketError = {
    code:
        'INVALID_SERVICE' |
        'SERVICE_DISABLED' |
        'TICKET_NOT_FOUND' |
        'TICKET_EXPIRED' |
        'TICKET_EXHAUSTED' |
        'USER_LIMIT_REACHED' |
        'TICKET_BUSY' |
        'EVENT_ONLY' |
        'ISSUER_CANNOT_CONSUME' |
        'AUTH_REQUIRED' |
        'METHOD_NOT_ALLOWED' |
        'CONDITION_FAILED' |
        'PATH_NOT_FOUND' |
        'PLACEHOLDER_MISSING' |
        'REQUEST_FAILED' |
        'TIMEOUT' |
        'ACTION_FAILED' |
        'ACTION_FORBIDDEN' |
        'QUOTA_EXCEEDED' |
        'ALREADY_RESPONDED' |
        'INTERNAL_ERROR';
    message: string; // Human readable, one sentence.
    stage: 'ticket' | 'condition' | 'action';
    action?: { // Only when stage is 'action'.
        act: 'acsg' | 'acsr' | 'pstr' | 'getr' | 'req' | 'mail' | 'nlsd' | 'push' | 'conv' | 'calc' | 'resp' | 'cond'; // The short code, as stored.
        path: string; // The failed action's place in the ticket, such as "actions[1].err[0]".
    };
    detail?: { [key: string]: any }; // Code specific, such as { field, keys } on CONDITION_FAILED, { status, body } or { reason } on REQUEST_FAILED, and { concurrency, running, waiting, self_calling } on TICKET_BUSY. See the error table.
    ticket_id: string;
}
```

The flat error body every consume endpoint answers with, and the `cause` of the `SkapiError` that [consumeTicket](#consumeticket) rejects with. A success body never has `stage`; an error body always does.

See [Error Codes](/tickets/errors.md#error-codes)
