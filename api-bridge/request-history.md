
# Fetching Request History

A `forwardRequest()` call made with `queue`, `poll` or `stream` is stored in your project so the result can be retrieved later, even if the original call returned before the third-party API responded, or if the page was reloaded mid-request. A call without any of them is answered directly and is not stored.

The history is kept until you delete the project, which deletes it too. To delete a request sooner, set `expires` when you send it.

Use [`forwardRequestHistory(params, fetchOptions)`](/api-reference/api-bridge/README.md#forwardrequesthistory) to list past requests for a given `url` and `method`:

```js
const history = await skapi.forwardRequestHistory({
    url: 'https://api.openai.com/v1/images/generations',
    method: 'POST'
});

console.log(history.list); // RequestHistory[]
```

## Who can read it

- **Your users** read their own requests only. `forwardRequestHistory()` never returns another user's.
- **You, the project owner,** can read the requests of every user of your project on the project's **Request History** page on [skapi.com](https://www.skapi.com), or by asking the project's Agents chat or an AI app you connected to [mcp.skapi.com](https://mcp.skapi.com). The requests the AI opens for you are then sent to the company that runs it. Admins of your project cannot. Tell your users about it in your privacy policy.

Requests, their answers and your Secret Keys are stored encrypted. Skapi opens them on the server for the people above. Nothing changes in your code, and requests stored before this was introduced can still be read.

## Timestamps

Every [`RequestHistory`](/api-reference/data-types/README.md#requesthistory) item carries these timestamps, all in milliseconds:

- `created`: when the request was made. It is set once and never changes, so it is the value to sort or display a request list by.
- `updated`: when the request status last changed. For a request that has settled (`resolved` or `failed`) this is when its response arrived, so `updated - created` is how long the third-party API took.
- `responded`: when the third-party API's response finished arriving. It is recorded once and never changes. Use it, rather than `updated`, to show when an answer came back for a [streamed request](/api-bridge/streaming-request.md): finalizing a streamed request stores its response afterwards and moves `updated` to that moment, while `responded` stays where it was. It is absent on a request that has not settled, on one that failed before any response arrived, and on requests made before this value was recorded, so fall back to `updated` when it is missing.

```js
const history = await skapi.forwardRequestHistory({
    url: 'https://api.openai.com/v1/images/generations',
    method: 'POST'
});

for (const item of history.list) {
    const answered = item.responded ?? item.updated;
    console.log(new Date(item.created), item.status, answered - item.created + 'ms');
}
```

## Polling History Items

Items with `status: 'running'` or `status: 'pending'` include a `poll()` method. Call it to start polling that specific item:

```js
const history = await skapi.forwardRequestHistory({
    url: 'https://api.openai.com/v1/images/generations',
    method: 'POST'
});

for (const item of history.list) {
    if (item.status === 'running' || item.status === 'pending') {
        item.poll({
            latency: 2000,
            onResponse(result) { console.log('Resolved:', result); },
            onError(err) { console.error('Failed:', err); }
        });
    }
}
```

## Filtering by Status

Pass a `status` filter to return only requests in a specific state:

```js
skapi.forwardRequestHistory({
    url: 'https://api.openai.com/v1/images/generations',
    method: 'POST',
    status: 'pending'
});
```

## Filtering by Queue

If the original request used a `queue` name, pass the same `queue` to return only requests in that queue:

```js
skapi.forwardRequestHistory({
    url: 'https://api.openai.com/v1/images/generations',
    method: 'POST',
    queue: 'image-jobs'
});
```

::: warning Queue names match as a prefix
A bare `queue` lookup is a prefix range: `queue: 'image'` also returns requests queued as
`'image-jobs'`, `'image-retry'`, and every other queue starting with `'image'`. Pass
`queue_exact: true` when you want only the named queue.
:::

A queue listing returns only your own requests. Another user's requests on a queue with the
same name are never listed, so naming another user's queue returns nothing of theirs.

## Exact Queue Matching

`queue_exact: true` restricts the listing to exactly the named queue:

```js
skapi.forwardRequestHistory({
    url: 'https://api.openai.com/v1/images/generations',
    method: 'POST',
    queue: 'image',
    queue_exact: true // 'image' only; 'image-jobs' etc. are excluded
});
```

The server reads only the rows of the named queue, so other queues that start with the
same name cost nothing.

::: warning Requests queued before 2026-06-05
Requests queued before 2026-06-05 were stored under an older queue format, and
`queue_exact: true` does not list them. To see those, list the queue without `queue_exact`.
:::

The inverse also exists: `queue_exclude: '<name>'` drops one queue's rows from a listing,
which is how you fetch everything *except* a background queue.

`queue_exclude` is applied server-side after the read, so a page can come back short
(or even empty) while more requests remain. Keep paging by `startKey`/`endOfList` as usual;
never treat a short page as the end of the list.

## Compact Listings

Request and response bodies can be large (file contents, long AI conversations). When you
only need to *list* requests (render a history view, label rows, check whether something
finished), pass `compact: true`:

```js
const history = await skapi.forwardRequestHistory({
    url: 'https://api.openai.com/v1/images/generations',
    method: 'POST',
    compact: true
});

for (const item of history.list) {
    // item.request_body / item.response_body are omitted. Instead:
    console.log(item.request_text);             // first text of the request's last user message, truncated
    console.log(item.response_text);            // the head of the response text, truncated
    console.log(item.response_complete_marker); // whether the response carried the completion marker
    console.log(item.compact);                  // true: bodies were deliberately omitted, not empty
}
```

Each item carries lightweight stubs **instead of** the full `request_body` and
`response_body`; the bodies never leave the server, so a page of heavy requests costs a
fraction of the bandwidth. `request_text` can be missing when a request body's shape has
no recognizable user message. When you do need a full body, re-fetch that listing without
`compact`, or `poll()` a still-running item, which always resolves with the full result.

## Light Listings

`fields: 'ids'` (SDK 2.7.0 or newer) lists each request with only its `id`, `status`,
`created`, `updated`, `queue_name` and [`cref`](/api-bridge/polling-request.md#finding-a-request-whose-reply-was-lost),
with no bodies at all. Use it to find out which requests exist and where they stand.
`after: '<request id>'` lists only the requests newer than one you already know:

```js
const fresh = await skapi.forwardRequestHistory({
    url: 'https://api.openai.com/v1/images/generations',
    method: 'POST',
    queue: 'image-queue',
    fields: 'ids',
    after: newestKnownId,
    deadline: 15000 // fail with TIMEOUT after 15 seconds
});
```

A listing also takes `deadline` (milliseconds in all, then `TIMEOUT`), `fresh: true` (do not
join an identical listing already on its way) and `signal` (an `AbortSignal`; aborting fails it
with `ABORTED`).

For full parameter details, see the API reference:

### [`forwardRequestHistory(params, fetchOptions): Promise<DatabaseResponse<RequestHistory[]>>`](/api-reference/api-bridge/README.md#forwardrequesthistory)

