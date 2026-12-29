# Notifications

Skapi provides methods to manage push notifications, including subscribing, unsubscribing, and sending notifications. This guide explains how to implement push notifications using Skapi from the client side.

:::danger HTTPS REQUIRED.
Notifications only work in an HTTPS environment.
You need to set up HTTPS when developing notification features for your web application.

You can host your application on skapi.com or on your own servers.
:::

## Setting Up Service Worker

The first step for web push notifications is to set up a service worker. In this guide, we use a file named `sw.js` in the project folder. The service worker handles incoming notifications and user interactions in the background, so notifications can still arrive even when the site is closed. This file must exist in your project and be registered correctly, or push notifications will not work.

This is the shortest version. It shows a notification for every push; to stay quiet while the user is looking at your app, use the one in [When Your App Is Already Open](#when-your-app-is-already-open).

### sw.js
```js
self.addEventListener('push', function(event) {
    const data = event.data.json();
    const title = data.title || "Default Title";
    const options = {
        body: data.body || "Default Body",
        icon: 'icon-192x192.png',
        badge: 'icon-192x192.png'
    };
    
    event.waitUntil(
        self.registration.showNotification(title, options)
    );
});

self.addEventListener('notificationclick', function(event) {
    event.notification.close();
    let url = event.target.location.origin;
    event.waitUntil(
        clients.openWindow(url)
    );
});
```

## Subscribing to Notifications

To receive push notifications, users must subscribe first. This requires a VAPID key and a registered service worker. You can get the VAPID key by calling [`vapidPublicKey()`](/api-reference/realtime/README.md#vapidpublickey), then subscribe by calling [`subscribeNotification()`](/api-reference/realtime/README.md#subscribenotification).

### Steps:
1. Retrieve the VAPID key using [`vapidPublicKey()`](/api-reference/realtime/README.md#vapidpublickey).
2. Request notification permission from the user.
3. Add the service worker file (`sw.js`) to your project.
4. Register the service worker.
5. Subscribe to push notifications using `navigator.serviceWorker.pushManager.subscribe()`.
6. Send the subscription details to Skapi using [`subscribeNotification()`](/api-reference/realtime/README.md#subscribenotification).

### Code Example:
```js
/**
 * Converts a Base64 string into a Uint8Array, required for push subscriptions.
 * This function ensures correct padding and decoding.
 */
function urlBase64ToUint8Array(base64String) {
    // Ensure the Base64 string has the correct padding
    const padding = "=".repeat((4 - (base64String.length % 4)) % 4);
    const base64 = (base64String + padding)
        .replace(/-/g, "+") // Convert URL-safe characters back
        .replace(/_/g, "/");

    // Decode Base64 to binary
    const rawData = window.atob(base64);
    const outputArray = new Uint8Array(rawData.length);

    // Convert binary data into a Uint8Array
    for (let i = 0; i < rawData.length; ++i) {
        outputArray[i] = rawData.charCodeAt(i);
    }
    
    return outputArray;
}

// Retrieve the VAPID public key from Skapi
const vapidResponse = await skapi.vapidPublicKey();
const vapid = vapidResponse.VAPIDPublicKey;

// Check if the browser supports service workers
if (!("serviceWorker" in navigator)) {
    alert("Service workers are not supported in this browser.");
    return;
}

// Request notification permission from the user
const permission = await Notification.requestPermission();
if (permission !== "granted") {
    alert("Permission not granted for notifications");
    return;
}

// Register the service worker (sw.js should handle push events)
const registration = await navigator.serviceWorker.register("/sw.js");

// Ensure the service worker is ready
await navigator.serviceWorker.ready;

// Subscribe to push notifications using the VAPID public key
const subscription = await registration.pushManager.subscribe({
    userVisibleOnly: true, // Ensures notifications are always visible to the user
    applicationServerKey: urlBase64ToUint8Array(vapid), // Convert VAPID key to Uint8Array
}).then(sub => sub.toJSON()); // Convert subscription object to JSON format

// Log the subscription object for debugging
console.log("Subscription object:", subscription);

// Send the subscription details to Skapi to store the user's push subscription
await skapi.subscribeNotification(subscription.endpoint, subscription.keys);
```

## When Your App Is Already Open

The `sw.js` above shows a notification for every push, also while the user is looking at your app. A tab of your site and your installed app (PWA) in the same browser share one service worker, so a user with the tab in front still gets a notification, as if it came from the app they did not open.

It is better to show the news inside the app while it is on screen, and leave the device notification for when it is not. Only the service worker knows which of the two it is, so the choice is made in `sw.js`:

### sw.js
```js
// Safari requires a notification for every push, even while the app is open.
const isSafari = /Safari\//.test(navigator.userAgent) && !/Chrome\/|Chromium\/|Edg\//.test(navigator.userAgent);

self.addEventListener('push', function(event) {
    const data = event.data.json();

    event.waitUntil((async () => {
        const windows = await clients.matchAll({ type: 'window', includeUncontrolled: true });
        const visible = windows.filter(w => w.visibilityState === 'visible');

        // The app is on screen: every visible window gets the news.
        // The window in front (or the first one) is asked to show the message.
        const front = visible.find(w => w.focused) || visible[0];
        for (const w of visible) {
            w.postMessage({ type: 'push', data, show: w === front });
        }

        if (front && !isSafari) return;

        // Each notification has a tag of its own, so one does not replace another.
        const tag = String(Date.now());
        await self.registration.showNotification(data.title, {
            body: data.body,
            icon: 'icon-192x192.png',
            badge: 'icon-192x192.png',
            tag
        });

        // Safari: the app has shown it already, so close it at once.
        if (front) {
            const shown = await self.registration.getNotifications({ tag });
            shown.forEach(n => n.close());
        }
    })());
});

self.addEventListener('notificationclick', function(event) {
    event.notification.close();
    event.waitUntil((async () => {
        // Bring an open window to the front, or open a new one.
        const windows = await clients.matchAll({ type: 'window', includeUncontrolled: true });
        return windows[0] ? windows[0].focus() : clients.openWindow(self.location.origin);
    })());
});
```

### In your page
```js
navigator.serviceWorker.addEventListener('message', function(event) {
    if (event.data?.type !== 'push') return;
    const { data, show } = event.data;

    // Mark that there is something new, in every open window.
    document.querySelector('#news-dot').hidden = false;

    // Show a message in the window the user is looking at.
    if (show) {
        const box = document.querySelector('#news-message');
        box.textContent = data.title + ': ' + data.body;
        box.hidden = false;
        setTimeout(() => { box.hidden = true; }, 6000);
    }
});
```

```html
<a href="/inbox.html">Inbox <span id="news-dot" hidden>●</span></a>
<p id="news-message" role="status" hidden></p>
```

Add the listener as soon as your page loads, on every page of your app. A page without it would receive the news and show nothing.

- **Open but hidden** (another tab in front, or the window minimized): the device notification is shown. Browsers require one here, and the user cannot see your app anyway.
- **Different browsers on one device**, such as a tab in Chrome and the app installed from Edge, do not share a service worker. Each one decides for itself.
- **Skapi does not know what is on the user's screen.** It sends the push to every device the user registered. The exception is a [`postRealtime()`](/api-reference/realtime/README.md#postrealtime) notification without `config.always`: it is sent only when the user is not connected to realtime.

## Unsubscribing to Notifications

To stop receiving notifications, users must unsubscribe by calling [`unsubscribeNotification()`](/api-reference/realtime/README.md#unsubscribenotification) with the endpoint and keys.

### Steps:
1. Retrieve the current push subscription from `navigator.serviceWorker.ready.pushManager.getSubscription()`.
2. If a subscription exists, call `unsubscribe()` on it.
3. Notify Skapi by calling [`unsubscribeNotification()`](/api-reference/realtime/README.md#unsubscribenotification).

### Code Example:
```js
// Ensure the service worker is ready before interacting with push notifications
const registration = await navigator.serviceWorker.ready;

// Retrieve the current push subscription (if it exists)
const subscription = await registration.pushManager.getSubscription();

// Check if there is an active subscription
if (!subscription) {
    console.error("No subscription found"); // Log an error if the user is not subscribed
    return;
}

// Convert the subscription object to a plain JSON format
const subscriptionJSON = subscription.toJSON();

// Unsubscribe the user from push notifications
await subscription.unsubscribe();

// Inform Skapi to remove this subscription from its records
const response = await skapi.unsubscribeNotification(subscription.endpoint, subscriptionJSON.keys);
```

## Sending Notifications

You can let users send notifications to each other with [`postRealtime()`](/api-reference/realtime/README.md#postrealtime).
If the recipient is not connected to Realtime, set the `notification` argument to send a push notification message.

```js
skapi.postRealtime(
    { msg: "Hello World!" },
    'recipient_user_id',
    { 
        title: "New Message",
        body: "Someone sent you a message!"
    }
).then(res => console.log(res));
```

If the recipient has subscribed to the Push Notification API, they will receive the message set in the `notification` argument.

The example below shows how to send a notification regardless of whether the recipient is connected to Realtime. By setting `config.always` to `true`, a notification is always triggered for the recipient.

```js
skapi.postRealtime(
    { msg: "Hello World!" },
    'recipient_user_id',
    { 
        title: "New Message",
        body: "Someone sent you a message!",
        config: { always: true }
    }
).then(res => console.log(res));
```

### What the Recipient Receives

Every push notification reaches the service worker as JSON with `title` and `body`, plus two fields the server sets from the sender's login, which the sender cannot change:

```ts
{
    title: string;
    body: string;
    sender: string;      // the sender's user ID, or the project ID when sender_type is "service"
    sender_type: 'owner' | 'admin' | 'user' | 'service';
}
```

A notification sent with `postRealtime()` arrives with the sender's user ID and `"user"`, or `"admin"` / `"owner"` when an admin or the owner sent it. One sent by a ticket arrives with the project ID and `"service"`. `title` and `body` are written by the sender. Use `sender_type` to style or filter notifications, for example to mark the ones from staff, which no user can imitate. See [Trusting the Sender](/realtime/trust.md#push-notifications).

### Notification Limits

The project owner can limit how many notifications each user sends in a minute, or stop users from sending any. Over the limit the realtime message is still delivered, without its notification, and the sender's RealtimeCallback receives an `error` saying why. A notification counts only when it is sent: without `config.always`, one is sent only to a recipient who is not connected. Admins and the project owner are never limited. See [Send Limits](/realtime/limits.md).

## Notifications from Records

Users can also be notified about records: when a user they subscribed to posts a record with `table.subscription.notify_subscribers`, or when someone references a record posted with `table.subscription.notify_referencing_records`. The subscriber turns these on with `get_notified: true` in [`subscribe()`](/api-reference/database/README.md#subscribe) and registers the device as shown above. See [Subscription notifications](/database/subscription.md#notifications) for who is notified and when.

These push messages carry the record beside `title` and `body`:

```ts
{
    title: string;
    body: string;
    type: "record" | "reference"; // "record": a new record. "reference": a new record referencing one of the user's records.
    record_id: string; // The new record.
    table: string; // Table name of the new record.
    user_id: string; // User who posted the new record.
    reference?: string; // Only for "reference": the record that was referenced.
    sender: string; // The project ID: Skapi sent it, not a user.
    sender_type: "service";
}
```

Everything but `title` and `body` is set by the server. The uploader can choose the `title` and `body` of a `"record"` notification.

Your service worker can use them to open the record when the notification is clicked. For example, with a page `/record.html?id=...` in your app:

### sw.js
```js
self.addEventListener('push', function(event) {
    const data = event.data.json();
    const options = {
        body: data.body,
        icon: 'icon-192x192.png',
        badge: 'icon-192x192.png',
        // Kept on the notification for the click handler below.
        data: { record_id: data.record_id || null, reference: data.reference || null }
    };

    // To show nothing while your app is on screen, see "When Your App Is Already Open" above.
    event.waitUntil(
        self.registration.showNotification(data.title, options)
    );
});

self.addEventListener('notificationclick', function(event) {
    event.notification.close();
    const record = event.notification.data || {};
    // A reference opens the record that was referenced (the post that got a comment).
    const id = record.reference || record.record_id;
    const url = id
        ? self.location.origin + '/record.html?id=' + encodeURIComponent(id)
        : self.location.origin;
    event.waitUntil(
        clients.openWindow(url)
    );
});
```

## Sending Notifications (For Admins)

Admins can use the [`pushNotification()`](/api-reference/realtime/README.md#pushnotification) method to send notifications to users.
**Only admins** can use this method to send notifications to **all** users.
You can also target a specific user or multiple users by providing their IDs, up to 1000 per call. Each of them gets the notification on every device they registered. If no user IDs are specified, the notification will be sent to all users who have subscribed to notifications in your system.

The notification arrives with `sender` (the admin's user ID) and `sender_type` (`"admin"`, or `"owner"` for the project owner), set by the server, so the recipient's service worker can tell it apart from a notification any user could send. See [Trusting the Sender](/realtime/trust.md#push-notifications).

:::tip Sending from the server
A [Ticket](/tickets/introduction.md) can send a notification with no admin signed in: after a payment webhook, on a schedule, or when a signed-in user calls it. See the [`send_notification` action](/tickets/actions.md#push-send-a-push-notification).
:::

### Steps:
1. Call [`pushNotification()`](/api-reference/realtime/README.md#pushnotification) with the title and body.
2. Optionally, provide user IDs to send notifications to specific users.
3. If no user IDs are provided, the notification will be sent to all subscribers.

### Code Examples:
```js
skapi.pushNotification(
    { 
        title: "Hello",
        body: "Hi there!"
    }
); // Sends to all subscribers
```

```js
skapi.pushNotification(
    { 
        title: "Admin Alert",
        body: "Only for selected users"
    },
    ["user1", "user2"]
);
```
