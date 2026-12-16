# API Reference: Third-Party APIs

Below are the parameters and return data type references for the methods in TypeScript format.

## forwardRequest

```ts
forwardRequest(
    form: SubmitEvent | HTMLFormElement | FormData | { [key: string]: any } | null, // Flattened into the request, or sent verbatim with multipart: true. null when everything is in the options.
    options: {
        secretName?: string; // The name of a key registered on your project's Secret Keys page, substituted for "$CLIENT_SECRET". OPTIONAL: a request that names none is forwarded with only what you supplied.
        url: string; // The destination endpoint URL.
        method?: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE' | 'HEAD'; // Defaults to 'POST'.
        headers?: { [key: string]: string }; // Request headers as a key-value object. A name starting with "x-skapi-" is refused.
        data?: { [key: string]: any }; // Request body as a key-value object. Wins over the form on a key collision. Refused together with multipart: true.
        params?: { [key: string]: string }; // Query parameters as a key-value object, and the merge target of the form for GET, DELETE and HEAD.
        multipart?: boolean; // Relay the form's own bytes, the way a browser would send them, files included, instead of flattening it to fields. Keep the encoded body under 2 MB minus 64 KB. Defaults to false.
        skapiHeaders?: boolean | { user?: boolean; service?: boolean }; // Which of "x-skapi-user" and "x-skapi-service" the destination is told. Both values are written server side from the VERIFIED identity of the request. Defaults to false.
        poll?: number; // Optional polling interval in milliseconds. When > 0, polling starts automatically: onResponse is called once with the final result (errors go to onError), and the promise resolves with that final result. When omitted or 0, the status object is returned with a poll() method to start polling manually. Any other value must be 1000 or more: a shorter interval is refused with INVALID_PARAMETER.
        queue?: string; // Optional queue name. Requests sharing the same queue are processed sequentially on the server side. A queue name is shared by every user of the project, so a fixed name puts all users' requests in one line; put the user's id in the name (user_id + '-images') for a line per user. With poll and no queue, each request gets a queue of its own.
        expires?: number; // Optional expiration time in seconds for the request record.
        stream?: boolean; // Read the destination's response INCREMENTALLY and relay the raw bytes as they arrive, instead of downloading the whole body first. Requires a queue, and mints one when you did not name one. Never sent to the destination. Defaults to false. See Streaming below.
        realtime?: boolean; // ALSO push each relayed piece over skapi's websocket, so onStream fires as the piece is relayed instead of on the next poll tick. Only meaningful alongside stream and onStream. Purely an accelerator: the poll still runs and still carries the read on its own if the socket cannot be opened. Defaults to false. See Streaming below.
        notify?: boolean; // Status push (SDK 2.5.0 or newer). Each status change of this queued request (pending, running, resolved, failed, cancelled) is sent to the signed-in user's websocket connections, and its poll then reads the request when a change arrives plus once a minute, instead of at every interval. Needs a signed-in user and a queue; otherwise it is ignored. Purely an accelerator: with no socket or no messages the poll runs at its normal interval. On by default (SDK 2.9.6 or newer) when a user is signed in and the request is queued (a queue, or poll or stream, which make one); pass false to turn it off. Before 2.9.6 it defaulted to false. See onRequestStatus below.
        onStream?: (chunk: string, seq: number, via?: 'socket' | 'poll') => void; // Called with each relayed piece, in order, with the sequence number it was stored under and which transport carried it. Raw text, never parsed. Its presence is what makes the poll loop fetch chunks at all.
        onResponse?: (res: any, meta?: { executed?: number }) => void; // Called with the final response once polling resolves, or immediately for non-queued direct responses. `meta` carries facts about the REQUEST rather than the response, because a settled poll resolves with the destination's own answer and there is nowhere in that answer to put one of skapi's. `meta.executed` is when the worker BEGAN running the request, in milliseconds, the same value forwardRequestHistory() reports as `executed`; `updated - executed` is the call itself, while `updated - created` also counts the wait in the queue. Optional: a request that began and ended between two poll ticks never showed a status envelope and has none, so show nothing rather than falling back to `created`. A one-argument callback is unaffected. Delivered only when this request was QUEUED and therefore polled: a direct, non-queued response never went through a poll and is called with one argument.
        onError?: (err: any) => void; // Called when polling or the initial request fails.
        responseType?: 'json' | 'text'; // How the promise resolves with the destination's answer. A skapi status object is handed back untouched either way.
        signal?: AbortSignal; // Aborting stops THIS CLIENT polling the request. The request is already on the server and is NOT cancelled; cancelForwardRequest() is what removes it.
        cref?: string; // SDK 2.7.0 or newer. Your own reference for this request: 1 to 64 letters, digits, "_" or "-", a new one per request. Stored on the request and handed back by the reply, forwardRequestHistory(), forwardRequestStatus() and forwardRequestRead(), so a send whose reply was lost can be found by it instead of sent again. Anything else is refused with INVALID_PARAMETER.
    }
): Promise<any | {
    id: string;           // Request ID in "stamp:entropy" format.
    status: 'pending';    // Queue status at the time of queueing. Newly queued requests are always 'pending'.
    queue_name: string;   // The queue this request belongs to (plain queue name).
    in_queue: number;     // Unresolved requests in this queue, INCLUDING this one. 1 means this request is at the head (processing next); 2 means one request is ahead of it.
    realtime_group?: string; // Present when the request was made with realtime: true. The room its pieces are pushed to. Keep it beside the ID if you may want to re-attach later: forwardRequestStream() takes it as realtimeGroup, and it cannot be rebuilt from the ID.
    notify?: true; // Present when notify was accepted. Absent when you passed notify: false, when the server does not support it yet, or when nobody is signed in: the poll then runs at its normal interval.
    cref?: string; // The cref the request was sent with.
    poll?: (arg?: { latency?: number; onStream?: (chunk: string, seq: number, via?: 'socket' | 'poll') => void }) => Promise<any>; // Present when the request was queued. Call to start manual polling. In practice you only receive this object when poll is omitted or 0. See Behavior below.
}>
```

Relays a request to a destination of your choosing from Skapi's servers instead of from the browser,
optionally substituting one of your stored secret keys into it.

**The first argument is the form:** a submit event, a form element, a `FormData`, a plain object, or
`null` when everything is already in the options. Unless `multipart: true` is set it is **flattened**
to a plain key-value object, where repeated field names collapse to an array, and merged into
`params` for `GET`, `DELETE` and `HEAD` and into `data` for every other method. On a key collision
the explicit `options.data` or `options.params` value wins.

**Files are dropped by that flattening**, because the merged object travels as JSON and a file has no
representation in it. Set `multipart: true` to relay the form's own bytes instead, the way a browser
posting it would send them, files included, with the content type the body actually has.

**Behavior:**
- For non-queued requests (no `queue`), the response is returned directly and `onResponse` is also called with the result.
- When `poll > 0`, polling starts automatically: `onResponse` is called once with the **final** result, and the promise resolves with that final result, not with the status object. Errors go to `onError`. A queue is auto-generated when no `queue` was given and either `poll > 0` or `stream: true`.
- When `poll` is `0` or omitted, the promise resolves with the status object plus a `poll()` method. Call `poll()` to start polling; it resolves with the final result and rejects with the error. (The `poll()` on a `forwardRequestHistory()` item also takes `onResponse` and `onError`.)
- The promise returned by `poll()` also carries a `stop()` method that stops that one poll. See [stopForwardRequestPolling](#stopforwardrequestpolling).
- A request has at most one poll (SDK 2.7.0 or newer): starting `poll()` or `forwardRequestStream()` for a request that already has one stops the old one, which resolves with `{ id, status: 'stopped' }`, and aborts its read in flight.
- A poll ends when skapi reports the request finished, and resolves with the destination's answer even when that answer has a `status` of its own, such as `'pending'` from an API that starts a job.
- A read that fails on the way does not end the poll (SDK 2.7.0 or newer): `NETWORK_ERROR`, `TIMEOUT`, `RATE_LIMITED`, `TOO_MANY_REQUESTS`, `SERVER_ERROR` and a token refresh that got no answer are tried again on a later tick, waiting twice as long each time up to 30 seconds. A `401` refreshes the sign-in token once and carries on; with no user signed in the poll waits for a sign in. Only the server's own answer ends it, so a poll rejects (and calls `onError`) only with a refusal, such as `NOT_EXISTS` for a request that is gone. See [When a read fails](/api-bridge/polling-request.md#when-a-read-fails).
- Polls waiting on the same queue run one at a time, oldest request first.
- If `onResponse` or `onError` throws, the error is printed to the console and the poll still settles, so the queue behind it keeps moving.
- `secretName` is optional. When you name one, `$CLIENT_SECRET` is substituted server side in the `url` and in the values of `headers`, `data` and `params` at any depth, and the key's access group authorizes the caller. Nothing is substituted inside a `multipart` body. When `$CLIENT_SECRET` appears nowhere, the SDK leaves `secretName` out and sends the request as written. When you name none, nothing is substituted and no placeholder is required.
- When the named key has **Destinations** set and `url` does not match one of them, the request is refused with `INVALID_REQUEST` and `Destination is not allowed for this client secret.`, and nothing is sent. A matching request is sent with redirects turned off. A queued request is checked again right before it is sent. See [Restricting Where a Key Can Be Sent](/api-bridge/client-secret-request.md#restricting-where-a-key-can-be-sent).
- `multipart: true` is refused together with `data`, and refused with no form in the first argument, both with `INVALID_PARAMETER`. The encoded body is capped at **2 MB minus 64 KB (2,031,616 characters)**, which is roughly a 1.5 MB file, because a raw body rides the ordinary request and shares its payload budget. Upload anything larger first and send its url.
- `responseType: 'text'` resolves with a string, `'json'` parses one, and a skapi status object is handed back untouched either way. The destination is called server side and its body is relayed, so the destination's own status code is the `status_code` of the row [forwardRequestHistory](#forwardrequesthistory) lists.
- `signal` aborts **this client's poll**, not the request. An already-aborted signal throws `INVALID_REQUEST` before anything is sent, and on the direct non-queued path there is no poll, so it does nothing.

:::info Who is calling
`skapiHeaders` is off by default, so the destination is told nothing about the caller. `true` sends
both `x-skapi-user` and `x-skapi-service`; `{ user: true }` or `{ service: true }` sends only that
one. `x-skapi-user` is the signed-in caller's **user id**, and is left out entirely for a signed-out
caller rather than sent empty. `x-skapi-service` is **the service this request runs against**, which
is not necessarily the caller's own connection service. Both are written on the server from the
verified identity of the request.

A header of your own whose name starts with `x-skapi-` is **refused** with `INVALID_PARAMETER`,
matched without regard to case, whatever `skapiHeaders` says. Both the SDK and the server refuse it,
and that refusal is what lets a destination trust the prefix.
:::

:::info
`queue_name` is the plain queue name (e.g. `"image-queue"`) on every response that carries it:
this one, `forwardRequestHistory()` results, and the object a `poll()` resolves with.
:::

**Streaming:**

With `stream` omitted or `false`, the response is downloaded whole and stored on the request row.
That is the default, and every existing caller behaves exactly as before.

With `stream: true`, the server reads the response incrementally and relays the raw bytes into a
chunk store as they arrive, so you can render an answer while the destination is still producing it.
Skapi does not parse the stream. It relays bytes, and whatever format those bytes are in (server-sent
events, NDJSON, anything else) is between you and your destination.

:::warning
`stream` says how **skapi** reads the response. Asking the destination to produce one incrementally
is part of your own request, so whatever that API requires goes in the request body, the first
argument, as usual (most spell it `"stream": true`). The two halves fail quietly on their own: set only the body's and skapi buffers
the whole event transcript into the stored response, where a reader expecting that API's normal
document finds a wall of `data: {...}` lines; set only skapi's and the destination answers one plain
document that is honestly relayed in pieces, so a reader looking for frames finds none. Skapi cannot
catch either, because your request body is yours and is never inspected.
:::

```js
let text = '';

let res = await skapi.forwardRequest({ report: 'quarterly', stream: true }, {
    url: 'https://api.example.com/v1/export',
    secretName: 'my_secret',
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'x-api-key': '$CLIENT_SECRET' },
    // Whatever THIS destination requires to answer in pieces. Passed through untouched;
    // skapi neither reads nor writes your body.
    // Skapi's own flag, telling it to relay that response as it arrives.
    stream: true,
    poll: 1000,
    onStream: (chunk) => { text += chunk; }
});

// A streamed request settles with a status and NO body: the text was the stream.
console.log(res.status); // 'resolved'

// Store the version you want kept, and release the chunks.
await skapi.forwardRequestFinalize(res.id, text, {
    url: 'https://api.example.com/v1/export',
    method: 'POST'
});
```

A streamed request's chunks are kept **indefinitely** until you finalize it. Nothing expires them on
a timer, and until then every read of that request has to fetch and re-parse all of them. Finalize as
soon as you have what you want: that is what turns a pile of relayed bytes into an ordinary history
entry.

See [Forwarding Requests](/api-bridge/forward-request.html) and [Streaming Request](/api-bridge/streaming-request.html)

## forwardRequestStream

```ts
forwardRequestStream(
    requestId: string, // The request ID ("stamp:entropy"), or an already-composed full ID.
    options: {
        url?: string; // The URL the request was sent to. Required unless requestId is a full ID.
        method?: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE' | 'HEAD'; // The method it was sent with. Required unless requestId is a full ID.
        onStream?: (chunk: string, seq: number, via?: 'socket' | 'poll') => void; // Called with each relayed piece, in order, with its sequence number and which transport carried it. Raw text, never parsed.
        realtimeGroup?: string; // The realtime_group the dispatching forwardRequest() handed back. With it, this read ALSO listens on skapi's websocket while the request is still running. Without it the read works exactly as before, at poll speed.
        since?: number; // Start after this sequence number instead of from the beginning, so a reader that already holds part of a response does not receive it twice. Default 0.
        poll?: number; // Polling interval in milliseconds while the request is still running. Default 1000, and must be 1000 or more: a shorter interval is refused with INVALID_PARAMETER.
        onResponse?: (res: any) => void; // Called once with whatever this resolves with.
        onError?: (err: any) => void; // Called if the read itself fails.
    }
): Promise<any> & { stop: () => void } // The request's terminal status, or the stored body when it was finalized.
```

Reads a streamed request **this call did not start**: a page reload, a second tab, or a request from
history that was never finalized. `forwardRequest()` streams into the callback of the caller
that started the request, and this is how any other reader gets at the same text.

**Behavior:**
- **Still running:** polls and delivers text through `onStream` until the request settles, then
  resolves with its terminal status.
- **Already finished, not finalized:** fetches the whole stored text at once (paging internally until
  there is none left), delivers it through `onStream` in order, and resolves. This is what makes an
  unfinalized request re-readable.
- **Already finalized:** resolves with the stored body itself, exactly the value that was kept.
  Nothing streams, because the chunks were released when that version was stored.

A status envelope always carries `status`, `id` and `in_queue` **together**, and a finalized body is
anything that does not. Do not test `status` alone: the body you finalized may carry a `status` field
of its own, and a destination's own response very often does. That is the one place the two resolved shapes
differ. See [StreamPollResult](/api-reference/data-types/README.md#streampollresult) and
[ForwardRequestStreamOptions](/api-reference/data-types/README.md#forwardrequeststreamoptions).

The returned promise carries a `stop()` that ends the read without touching the request itself, and
the read is registered under the same key a poll is, so
[stopForwardRequestPolling](#stopforwardrequestpolling) reaches it too. A stopped read resolves with
`{ id, status: 'stopped' }` and does not call `onResponse`.

Like a poll (SDK 2.7.0 or newer), a request has one reader: this read stops a poll or another read
of the same request, and a later one stops this. A read that fails on the way is tried again with
the same waits as a poll, and only the server's answer ends it. See
[forwardRequest](#forwardrequest) Behavior.

If `onResponse` or `onError` throws, the error is printed to the console and the read still resolves
(or rejects with the read's own error), so a throwing callback never fails a successful read.

See [Streaming Request](/api-bridge/streaming-request.html)

## forwardRequestFinalize

```ts
forwardRequestFinalize(
    requestId: string, // The request ID ("stamp:entropy"), or an already-composed full ID.
    data?: any,        // The version to keep. Sent verbatim; sending nothing keeps nothing.
    options?: {
        url?: string;  // The URL the request was sent to. Required unless requestId is a full ID.
        method?: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE' | 'HEAD'; // The method it was sent with. Required unless requestId is a full ID.
        ifAbsent?: boolean; // SDK 2.7.0 or newer. Store only when the request has no stored result yet. When it has one, nothing changes and the answer is { finalized: false, reason: 'exists' }.
    }
): Promise<{
    finalized: boolean; // false when the request is unknown, has not finished yet, or was never streamed.
    message: string;    // Why, when finalized is false.
    reason?: string;    // 'exists' when ifAbsent was set and a result was already stored.
}>
```

Stores the version of a streamed request you want **kept** as that request's history, and releases
the relayed chunks it was assembled from. A streamed request settles with a status and no body, so
until you call this its history entry comes back with `response_body: null`.

The content is entirely yours. Skapi does not validate it, parse it, or interpret it: text you
assembled from the chunks, a rebuilt response object, a summary, a single word. It is stored as given
and returned as given, and it becomes what [forwardRequestHistory](#forwardrequesthistory)
lists and what a later poll of that request hands back.

**Behavior:**
- Only the caller who made the request can finalize it. Another user's ID addresses a request that
  does not exist, and answers `{ finalized: false, message: 'Request not found.' }`.
- Only a **streamed** request can be finalized. A buffered one already stored the destination's own
  answer, and that answer is not yours to overwrite.
- Only a **finished** request can be finalized. Finalizing a `pending` or `running` one would race
  the server's own settle, so it is refused with `finalized: false`.
- Finalizing twice simply replaces the kept version, so a call lost to the network can be repeated.
  With `ifAbsent: true` a second finalize changes nothing: use it when more than one tab or reader
  may settle the same request, so a reader with only part of the text cannot replace a complete
  answer another one kept.
- Storing a result is what **deletes** the chunks. After this, `forwardRequestStream()` on the
  same request returns the stored body and streams nothing.

See [Streaming Request](/api-bridge/streaming-request.html)

## forwardRequestHistory

```ts
forwardRequestHistory(
    params: {
        url: string; // The destination endpoint URL used in the original request.
        method: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE' | 'HEAD'; // The HTTP method used in the original request.
        queue?: string; // Optional queue name to filter history by. When omitted, all requests for the given url and method are returned.
        status?: 'pending' | 'running' | 'resolved' | 'failed'; // Optional status filter.
        compact?: boolean; // Return lightweight label stubs instead of full request/response bodies. See below.
        queue_exact?: boolean; // Match the named queue exactly instead of as a prefix. See below.
        queue_exclude?: string; // Drop one queue's rows from the listing. See below.
        fields?: 'ids'; // SDK 2.7.0 or newer. A light listing: each item is only id, status, created, updated, queue_name and cref, with no bodies. See below.
        after?: string; // SDK 2.7.0 or newer. Only requests newer than this request ID ("stamp:entropy").
        deadline?: number; // SDK 2.7.0 or newer. Milliseconds the listing may take in all; past it, it fails with TIMEOUT.
        fresh?: boolean; // SDK 2.7.0 or newer. Do not join an identical listing already on its way.
        signal?: AbortSignal; // SDK 2.7.0 or newer. Aborting fails the listing with ABORTED.
    },
    fetchOptions?: FetchOptions // Pagination and fetch behavior options.
): Promise<DatabaseResponse<RequestHistory[]>>
```

See [DatabaseResponse](/api-reference/data-types/README.md#databaseresponse)

See [RequestHistory](/api-reference/data-types/README.md#requesthistory)

Each history item carries two timestamps, both in milliseconds: `created`, the time the
request was made (set once, never changes), and `updated`, the time of the most recent
status change (for a settled request, when its response arrived). An item whose response
arrived also carries `responded`, the time that response finished arriving. It is set once
and, unlike `updated`, does not move when a streamed request is finalized.

Listing modifiers:

- `compact: true` returns each item with label stubs (`request_text`, `response_text`,
  `response_complete_marker`, and `compact: true`) **instead of** `request_body` and
  `response_body`; the full bodies never leave the server. Use it to render long lists
  cheaply, then re-fetch without `compact` (or `poll()` a live item) when a full body is
  actually needed.
- `queue_exact: true` restricts a `queue` listing to exactly the named queue. Without it
  the queue lookup is a prefix range, so queue `"u1"` also matches `"u1-bg"` and every
  other queue that starts with `"u1"`. The server reads only the named queue's rows.
  Requests queued before 2026-06-05 were stored under an older queue format and are not
  listed with `queue_exact`; list the queue without it to see those.
- `queue_exclude: "<name>"` drops one queue's rows from the listing: the inverse filter,
  for fetching everything except a background queue.
- `fields: "ids"` returns each item with only `id`, `status`, `created`, `updated`,
  `queue_name` and `cref`, so a page stays small however large the requests are. A running
  or pending item still has `poll()`.
- `after: "<request id>"` returns only requests newer than that one: what has appeared since
  the newest request you already know.

A `queue` listing returns only the caller's own requests: rows another user queued under the
same queue name are left out.

`queue_exclude` and that filter are applied server-side after the read, so a page can come back short (or
even empty) while more requests remain. Rely on `endOfList`/`startKey` to keep paging, never
on a page's length.

## forwardRequestStatus

```ts
forwardRequestStatus(
    requests: (string | { id: string; url?: string; method?: string })[], // Full request IDs, or { id, url, method } with the short "stamp:entropy" ID.
    opts?: {
        deadline?: number; // Milliseconds each call may take in all (a token refresh and the wait in the queue included); past it, it fails with TIMEOUT.
        fresh?: boolean;   // Default true: never join an identical read already on its way.
        signal?: AbortSignal; // Aborting fails the call with ABORTED.
        service?: string;
        owner?: string;
    }
): Promise<{
    list: ForwardRequestStatus[]; // In the order asked.
}>
```

SDK 2.7.0 or newer. Reads where many requests stand: status, stream position, whether a result is
stored, timestamps and `cref`, without any bodies. The read is strongly consistent, so a request
that just changed shows its new status. Up to 100 requests go in one call to the server; more are
sent 100 at a time, one call after another. A request this user cannot see (expired, deleted, never
sent, or someone else's) comes back with `status: 'missing'` instead of failing the call. An empty
list resolves with `{ list: [] }` and sends nothing. A short ID without `url` and `method` is
refused with `INVALID_PARAMETER`.

See [ForwardRequestStatus](/api-reference/data-types/README.md#forwardrequeststatus) and
[Reading many requests at once](/api-bridge/polling-request.md#reading-many-requests-at-once).

## forwardRequestQueueCounters

```ts
forwardRequestQueueCounters(
    queues: string[], // 1 to 20 queue names.
    opts?: { service?: string; owner?: string; deadline?: number; fresh?: boolean; signal?: AbortSignal }
): Promise<{
    queues: { [name: string]: {
        cnt: number;      // Requests on the queue that still exist.
        rct: number;      // Of those, the ones that have finished. Grows whenever one finishes.
        seq: number;      // Requests ever added to the queue. Grows whenever one is added.
        in_queue: number; // cnt - rct: unfinished requests.
    } }
}>
```

SDK 2.7.0 or newer. A few bytes per queue, so it can be read often: read the requests themselves
(`forwardRequestStatus()`) only when `rct` or `seq` moved. A queue that never had a request is left
out. `deadline`, `fresh` (default true) and `signal` work as for `forwardRequestStatus()`.

## forwardRequestRead

```ts
forwardRequestRead(
    params: {
        id: string; // The request ID ("stamp:entropy") with url and method, or a full ID alone.
        url?: string;
        method?: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE' | 'HEAD';
        since?: number; // A chunk sequence number (0 for the beginning): also return a streamed request's text after it.
        deadline?: number; // Milliseconds the read may take in all; past it, it fails with TIMEOUT.
        fresh?: boolean;   // Default true: never join an identical read already on its way.
        signal?: AbortSignal; // Aborting fails the read with ABORTED.
        service?: string;
        owner?: string;
    }
): Promise<ForwardRequestEnvelope>
```

SDK 2.7.0 or newer. Reads one request in full and always answers in the same shape,
`{ id, status, body?, error?, chunks?, last_seq?, final_seq?, more?, ... }`: a resolved request does
not come back as its bare body the way a poll hands it back, so the status is always there. With
`since`, a streamed request's text after that point comes back in `chunks` (resolved or failed: the
text a failed stream got before it failed is included), with `more: true` when there is more than
one read returns. A result that is stored but could not be loaded this time comes back as
`body_unavailable: true` instead of failing the read.

See [ForwardRequestEnvelope](/api-reference/data-types/README.md#forwardrequestenvelope).

## cancelForwardRequest

```ts
cancelForwardRequest(
    params: {
        url: string; // The destination endpoint URL of the request to cancel.
        method: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE' | 'HEAD'; // The HTTP method of the request to cancel.
        id: string; // The request ID to cancel.
        queue?: string; // Optional queue name the request belongs to. Provide this to also remove the request from the client-side queue.
    }
): Promise<{ removed: boolean; message: string }>
```

Cancels the **request**. To stop watching one without cancelling it, use
[stopForwardRequestPolling](#stopforwardrequestpolling).

With `queue`, a poll for that request that is still waiting its turn in the client-side queue ends
right away and resolves with `{ id, status: 'stopped' }`, the same as a stopped poll. Only that request's
own queued job is removed: the other requests in the queue keep their place.

## stopForwardRequestPolling

```ts
stopForwardRequestPolling(
    params?: {
        url?: string; // The destination endpoint URL of the request. Required when identifying by id.
        method?: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE' | 'HEAD'; // The HTTP method of the request. Required when identifying by id.
        id?: string; // The request ID whose poll should stop. Pair with url and method.
        queue?: string; // Stop every poll started with this queue name instead of a single request.
    }
): number // How many live polls were stopped.
```

Stops polling **without cancelling the request**. The request keeps running on the server; only this
client stops asking about it. Call it again later to pick the result back up.

Pass `id` (with `url` and `method`) to stop one request, `queue` to stop every poll on a queue, or no
arguments at all to stop every live poll.

**Behavior:**
- A stopped poll **resolves** with `{ id, status: 'stopped' }`. It does not reject, so `await` sites do
  not need a `catch`.
- `onResponse` and `onError` are **not** called for a stopped poll; a stop is not a result.
- Stopping a request that is still waiting in a queue also removes it from that queue, freeing the slot
  for the next request.
- A read the poll has on its way is aborted (SDK 2.7.0 or newer).
- Stopping an unknown or already-finished request is a no-op and returns `0`.

To cancel the request itself rather than just stop watching it, use
[`cancelForwardRequest()`](#cancelforwardrequest).

## isPollStopped

```ts
isPollStopped(
    res: any // A resolved poll result.
): boolean // true if the result came from stopForwardRequestPolling rather than the server.
```

Distinguishes a stopped poll from a real API result, so a handler can ignore it instead of treating
`{ status: 'stopped' }` as a response.

## onRequestStatus

```ts
onRequestStatus(
    callback: (event:
        | {
            type: 'status';
            id: string;        // The request ID ("stamp:entropy"), as forwardRequest() returned it.
            queue?: string;    // The queue the request is on.
            status: 'pending' | 'running' | 'resolved' | 'failed' | 'cancelled';
            previous?: string; // The status before this change. Absent when the request was just created.
            updated?: number;  // When the request changed, in milliseconds.
            executed?: number; // When the server began running the request, in milliseconds.
        }
        | { type: 'connected' | 'disconnected' }
    ) => void
): () => void // Removes the listener.
```

SDK 2.5.0 or newer. Tells you when a request made with `notify` (on by default since SDK 2.9.6 for
a signed-in user's queued request) changes status, including requests this page holds no poll for: one the server queued as the continuation of yours, or one
sent from another tab of the same user.

- The websocket stays open while a listener is registered. One is opened when your app has none
  and a user is signed in, and closed 10 minutes after the last listener and the last `notify`
  poll are gone. A connection your app opened itself is used as it is and never closed.
- These messages never reach your own `connectRealtime()` callback.
- `{ type: 'connected' }` arrives whenever the listener is on an open connection: the first time,
  and again after every reconnect. Messages sent while the connection was down are not kept, so
  read again whatever you show when it arrives. `{ type: 'disconnected' }` arrives when the
  connection drops.
- A status event is a hint, not the result: read the request (its `poll()`, or
  `forwardRequestHistory()`) for the outcome.

## isRequestStatusLive

```ts
isRequestStatusLive(): boolean
```

`true` while status messages are arriving: the server accepted `notify` on one of this page's
requests, the websocket is open, and a status message has arrived on it. Polls of `notify`
requests slow down only while this is `true`.

## forwardRequestQueueCount

```ts
forwardRequestQueueCount(
    params: {
        queue: string; // The queue name to check.
    }
): Promise<{
    queue_name: string; // The queue name.
    in_queue: number;   // Number of requests currently waiting in the queue.
}>
```
