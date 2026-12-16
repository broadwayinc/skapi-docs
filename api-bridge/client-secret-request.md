# Using Third-Party APIs

You can connect Skapi to third-party APIs (projects outside your app), such as AI service, map service, payment service, or your own external APIs.

If the API requires a client secret, use [`forwardRequest()`](/api-bridge/forward-request.md) to send the request from Skapi's servers with the secret substituted in.

Because client secrets must never be exposed in frontend code, register each secret key securely in Skapi.

## Registering Secret Keys

Open your project in the dashboard and click **Secret Keys** in the project menu.

![The Secret Keys page: the Register Secret button, a search box, and a table of keys with their name, masked secret, their access and their destinations](/screenshots/secrets-list.webp)

*The Secret Keys page. The Secret column shows the first two characters and hides the rest, the eye icon reveals a value to the project owner, and the Access column shows who can send the key with `forwardRequest()`: a lock and a label such as Anyone, Signed-in users, Group 5 or higher, or Tickets and admins.*

Click **+ Register Secret** and fill in the form:

![The Register Secret form: Name, Secret Value hidden behind bullets with an eye icon, an Access select and a Destinations field, with Cancel and Register buttons](/screenshots/secrets-register.webp)

*Registering a key. The value is typed hidden and can be revealed while you check it.*

- **Name**: the label your client passes as `secretName` in [`forwardRequest()`](/api-reference/api-bridge/README.md#forwardrequest). Up to 16 characters.
- **Secret Value**: the key itself. It is kept on the server and your client never receives it. Skapi puts it in place of `$CLIENT_SECRET` in the `data`, `params`, `headers` or `url` of a forwarded request.
- **Access**: who can send this key with `forwardRequest()`. It is the key's access group, a number from `0` to `99`:
  - **Anyone (signed out too)**, `0`: any visitor of your app, signed in or not.
  - **Signed-in users**, `1`: any signed-in user, [anonymous accounts](/authentication/anonymous-login.md) included.
  - **Users of access group N or higher**, `2` to `99`: a signed-in user whose [access group](/admin/account.md#assigning-access-group-to-users) is that number or higher.
  - **Tickets and admins only (99)**, `99`: only accounts of access group `99`, your top admins. Use it for a key that only your [tickets](/tickets/actions.md#sending-a-secret-key) use: see [A Key Only Your Tickets Use](#a-key-only-your-tickets-use).
- **Destinations**: optional. Comma-separated URLs this key may be sent to, such as `https://api.example.com/v1`. A request to any other URL is refused. Leave it empty to allow any URL, which leaves the key open to being exposed: the list then shows a warning icon in place of the key icon before its name. See [Restricting Where a Key Can Be Sent](#restricting-where-a-key-can-be-sent).

Click **Register**. Click a row to change a key's value, access or destinations, or to delete it, and tick rows to delete several at once. Requests that use a deleted key start failing.

An AI agent can do this for you. The Skapi MCP server saves, lists and deletes secret keys from a prompt, and the list it reads is masked, so the values never reach the agent. See [Connecting the Skapi MCP server](/introduction/getting-started.md#connecting-the-skapi-mcp-server).

:::warning Secret keys are a project setting
Registering, listing, replacing and deleting them belong to the **project owner's Skapi account**, and to Skapi staff when you ask Skapi for help. Listing them answers with the stored secret values, so it is owner only as well. An [admin](/admin/permissions.md#project-settings-belong-to-the-project-owner) of your project, access group `99` included, is refused with `INVALID_REQUEST` and `Only the project owner can change project settings.`
Using a saved key with [`forwardRequest()`](/api-reference/api-bridge/README.md#forwardrequest) is unchanged for every user of your project.
:::


### A Key Only Your Tickets Use

A [ticket](/tickets/actions.md#sending-a-secret-key) reads a Secret Key on the server, on your behalf, and ignores its access group: a ticket can use any key of your project, whatever its **Access**. So a key that only your tickets send, such as a payment provider's API key or a bot's login for another service, works at any access, and should be **Tickets and admins only (99)**.

At a lower access group, every user who reaches that group can also send the key with `forwardRequest()` to its Destinations, with any of the methods `forwardRequest()` takes, any path below a destination and any body, and read the answer. With a payment key, a signed-in user can create a checkout of their own at any price. With a bot's password, a signed-in user can call the service's login endpoint and read the session token it answers with, which takes over the bot's account.

A project that only runs tickets or bots, and has no users of its own, can also turn off **Allow Signup** and **Anonymous Login** in [Project Settings](/service-settings/service-settings.md#allow-signup), so nobody can sign up or sign in anonymously; only the accounts you create or invite can sign in.

## Sending Requests to Third-Party APIs

After you register your secret key, use [`forwardRequest(form, options)`](/api-reference/api-bridge/README.md#forwardrequest) to send secure requests to third-party APIs.

The example below sends a `POST` request to a third-party API using a key saved as `YourSecretKeyName`. It places `$CLIENT_SECRET` in the `Authorization` header.

```js
skapi.forwardRequest(null, {
    secretName: 'YourSecretKeyName',
    url: 'https://third.party.com/api',
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        Authorization: 'Bearer $CLIENT_SECRET'
    }
})
```

The first argument is the request body, a form or a plain object. This request sends none, so it passes `null`. The `options` object supports these fields, among others:

- `secretName`: Name of the secret key registered in your Skapi project. Optional: a request that names none is forwarded with only what you supplied, and nothing is substituted.
- `url`: Third-party API endpoint URL.
- `method`: HTTP method (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, or `HEAD`). Defaults to `POST`.
- `headers`: Request headers as key-value pairs. A name starting with `x-skapi-` is refused.
- `data`: Request body as key-value pairs, merged over the first argument (used when `method` is not `GET`, `DELETE` or `HEAD`).
- `params`: Query parameters as key-value pairs, merged over the first argument (used when `method` is `GET`, `DELETE` or `HEAD`).
- `multipart`: Relay the form's own bytes, files included, instead of flattening it to fields.
- `skapiHeaders`: Tell the destination who is calling, from the verified identity of the request.
- `poll`: Polling interval in milliseconds. See [Polling for the Result](#polling-for-the-result) below. `0` does not poll; any other value must be `1000` or more.
- `expires`: Expiration time in seconds for the request record. After this period the record is removed and any poll returns an error.
- `queue`: Optional queue name. Requests sharing the same `queue` value are processed sequentially on the server side. Useful for rate-limited APIs or operations that must not run in parallel. A queue name is shared by every user of the project, so for a queue per user put the user's id in the name (`user.user_id + '-images'`); see [Choosing a queue name](/api-bridge/polling-request.md#choosing-a-queue-name). When omitted, requests are processed in parallel.
- `onResponse`: Callback called with the final API response. For non-queued requests it is called immediately alongside the returned promise. For queued requests it is called when polling resolves.
- `onError`: Callback called when the request or polling fails.

:::warning
When you name a `secretName`, include the `$CLIENT_SECRET` placeholder in at least one of these values: `data`, `params`, `headers`, or `url`. A request that names no secret needs no placeholder.
:::

For full parameter details, see the API reference below:

### [`forwardRequest(form, options): Promise<any>`](/api-reference/api-bridge/README.md#forwardrequest)

## Calling a Ticket

A [ticket](/tickets/introduction.md) is an HTTP endpoint of your own project, and `forwardRequest()` can call its open endpoints (`/tp/...` and `/tg/...`) like any other URL. The use is a ticket whose condition checks a header for a key the browser may not hold: the page sends `$CLIENT_SECRET`, the forwarder fills the key in on the server, and the ticket's `headers` condition compares it. Give that key the ticket URL as its Destination, and nothing else can receive it.

```js
let answer = await skapi.forwardRequest({ order: 'A-1001' }, {
    secretName: 'orders_hook_key',
    url: 'https://eu73.skapi.dev/tp/eu73kXm2PqA9vLb4Hs2d/order-paid',
    headers: { Authorization: 'Bearer $CLIENT_SECRET' }
});
```

Two things it cannot do:

- Reach the **signed-in endpoint** (`/tpa/...`). That endpoint is proven by the caller's own login token, which the forwarder never attaches, and it is the one call that carries a user: `${user}`, the `user` and `record_access` conditions and the per-user limit all rest on it. A logged-in user calls it with [`consumeTicket()`](/api-reference/tickets/README.md#consumeticket) and `auth: true`; a call through the forwarder is anonymous to the ticket, whoever is logged in.
- Produce a **`signature`**. That condition expects an HMAC over the raw body, computed by the sender; the forwarder substitutes a value and does not sign.

## Restricting Where a Key Can Be Sent

`forwardRequest()` takes its `url` from your frontend code, so anyone who can call it can also choose where the request goes. For a key whose **Access** is **Anyone (signed out too)**, that includes visitors who are not signed in. Without a restriction, a key can be sent to any address, including one that records it.

:::warning A key with no destinations can be exposed
When **Destinations** is empty, the key can be sent to any URL, so anyone who can call `forwardRequest()` with it can send it to an address that records the value. On the **Secret Keys** page, such a key shows a warning icon in place of the key icon before its name, and hovering the icon says so. Set destinations on the key to limit where it can be sent.
:::

Set **Destinations** on the key to close that. When a key has at least one destination, Skapi only sends it to a URL that matches one of them, and refuses every other request before anything leaves the server.

Each destination is a full URL, and a request URL matches when:

- **The scheme is the same.** `https://` and `http://` are different destinations.
- **The host is the same**, ignoring upper and lower case. `https://*.example.com` matches every subdomain of `example.com`, such as `api.example.com` or `eu.api.example.com`, but not `example.com` itself.
- **The port is the same.** When no port is written, `443` is used for `https://` and `80` for `http://`.
- **The path starts with the destination's path**, at a `/` boundary. `https://api.openai.com/v1` matches `https://api.openai.com/v1` and `https://api.openai.com/v1/chat/completions`, but not `https://api.openai.com/v10` or `https://api.openai.com/dashboard`. A destination without a path matches every path on that host.

The query string is never compared, so `$CLIENT_SECRET` can still go in a query parameter.

```js
// Key "my_secret" registered with Destinations: https://api.example.com/v1

skapi.forwardRequest(null, {
    secretName: 'my_secret',
    url: 'https://api.example.com/v1/chat/completions', // allowed
    method: 'POST',
    headers: { Authorization: 'Bearer $CLIENT_SECRET' }
});

skapi.forwardRequest(null, {
    secretName: 'my_secret',
    url: 'https://example.net/collect', // refused
    method: 'POST',
    headers: { Authorization: 'Bearer $CLIENT_SECRET' }
}).catch((err) => {
    console.log(err.code); // 'INVALID_REQUEST'
    console.log(err.message); // 'Destination is not allowed for this client secret.'
});
```

A key that has destinations is also sent with redirects turned off. If an allowed destination answers with a redirect, you receive that redirect response instead of Skapi following it to another address.

Queued requests are checked twice: when you make the request, and again right before it is sent. If you narrow a key's destinations while requests are waiting in a queue, the waiting requests that no longer match fail instead of being sent.

On a key that has destinations, a request URL is refused whatever those destinations say when it contains user info (`https://name@host`), spaces, backslashes, a placeholder such as `$CLIENT_SECRET` before the path, or `.` and `..` path segments. Each of those can make the address a server reads differ from the one that was compared, so none of them is matched, it is simply refused.

:::tip
Add destinations to every key that can reach a paid or private API. It costs nothing when your frontend only calls the addresses you list, and it means a copy of your frontend code cannot turn your key into someone else's.
:::

## Polling for the Result

Some third-party APIs are slow, or must be rate-limited so requests do not run in parallel. For these, run the request through a **queue** and **poll** for the result instead of waiting on a single response.

- Set `poll` to a polling interval in milliseconds (`1000` or more). When `poll > 0`, the request is queued, the promise resolves immediately with a status object (`id`, `status`, `queue_name`, `in_queue`), and the final result is delivered to your `onResponse` (or `onError`) callback once it is ready.
- When `poll` is `0` or omitted, the returned status object also carries a `poll()` method you can call to start polling manually.
- Add a `queue` name so requests sharing the same `queue` are processed one at a time on the server. The name is shared by every user of the project: a fixed name such as `'my-queue'` puts all users' requests in one line, and a name with the user's id (`user.user_id + '-my-queue'`) gives each user a line of their own. With `poll` and no `queue`, each request gets a queue of its own. See [Choosing a queue name](/api-bridge/polling-request.md#choosing-a-queue-name).

```js
skapi.forwardRequest(null, {
    secretName: 'YourSecretKeyName',
    url: 'https://third.party.com/api',
    method: 'POST',
    queue: 'my-queue',
    poll: 1000, // check every second
    headers: { Authorization: 'Bearer $CLIENT_SECRET' },
    onResponse: (res) => console.log('final result', res),
    onError: (err) => console.error(err)
});
```

To stop watching a poll without cancelling the running request, use [`stopForwardRequestPolling()`](/api-reference/api-bridge/README.md#stopforwardrequestpolling); pick the result back up later by polling again. A stopped poll resolves with `{ status: 'stopped' }`, which [`isPollStopped()`](/api-reference/api-bridge/README.md#ispollstopped) detects.

## Request History

[`forwardRequestHistory()`](/api-reference/api-bridge/README.md#forwardrequesthistory) returns the past requests for a given `url` and `method` as a paginated list of [`RequestHistory`](/api-reference/data-types/README.md#requesthistory) items. Each item includes the `request_body`, the `response_body`, the `status`, and two timestamps in milliseconds: `created` (when the request was made) and `updated` (the most recent status change, i.e. when the response arrived for a settled request).

```js
skapi.forwardRequest(null, {
    secretName: 'YourSecretKeyName',
    url: 'https://third.party.com/api',
    method: 'POST',
    headers: { Authorization: 'Bearer $CLIENT_SECRET' }
}).then(() => skapi.forwardRequestHistory({
    url: 'https://third.party.com/api',
    method: 'POST'
})).then((history) => {
    for (const req of history.list) {
        console.log(req.created, req.updated, req.status);
    }
});
```

## Related Methods

- [`forwardRequestHistory(params, fetchOptions)`](/api-reference/api-bridge/README.md#forwardrequesthistory): list past requests (see above).
- [`cancelForwardRequest(params)`](/api-reference/api-bridge/README.md#cancelforwardrequest): cancel a queued or running request and remove it from the client-side queue.
- [`stopForwardRequestPolling(params?)`](/api-reference/api-bridge/README.md#stopforwardrequestpolling): stop polling locally without cancelling the request.
- [`isPollStopped(res)`](/api-reference/api-bridge/README.md#ispollstopped): tell a stopped-poll result apart from a real API response.
- [`forwardRequestQueueCount(params)`](/api-reference/api-bridge/README.md#forwardrequestqueuecount): how many requests are waiting in a named queue.
