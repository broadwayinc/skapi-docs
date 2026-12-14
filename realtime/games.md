# Multiplayer Games

Skapi carries the messages between players and tells every receiver who sent each one. The game itself (moving the cars, deciding who crossed the line first) runs in your app. This page shows how to split that work so a race stays fair and looks the same on every screen, including on slow or lossy connections.

## What Goes Where

| Part of the game | Use | Why |
|---|---|---|
| Lobby, who is online, chat | A [realtime group](/realtime/group.md) | Everyone in the group hears join and leave notices. |
| Joining a room, ready, invites | [`postRealtime()`](/realtime/post.md) to the host's user ID | One message to one player. |
| Positions during the race | A group of its own for the race, or a [WebRTC data channel](#positions-over-data-channels) between the players | The group is simpler. A data channel has the lowest delay and no message fee. |
| Who won | One referee, see [Who Decides](#who-decides) | Only one place should decide. |
| Saved scores | [Records](/database/create.md) written by the referee | Read them back by the referee's user ID. |

## Who Decides

Every multiplayer game needs one place where the result is decided. There are three ways to do it:

| Who decides | How | Can a player cheat? |
|---|---|---|
| Each player, for their own car | Every page reports its own finish time, and every page sorts the times. | Yes. A changed page can report any time. Fine for a casual game with friends. |
| The host | The player who made the room checks every report and sends the result. Other pages accept a result only when its `sender` is the host. | Only the host. |
| A referee account | A page logged in with an admin account (access group `90` to `99`) joins the race group, checks every report and sends the result. Other pages accept a result only with `sender_type` `"admin"`. | No player can. |

`sender` and `sender_type` are set by the server from the sender's login, so no player can send a message that looks like it came from the host or from an admin. See [Trusting the Sender](/realtime/trust.md). Admins are also never held back by [Send Limits](/realtime/limits.md).

### Accepting a result only from the referee

```js
skapi.connectRealtime((rt) => {
    if (rt.type !== 'message' || rt.sender_rid !== raceGroup) return;

    if (rt.message?.t === 'result') {
        // Any player can write { t: 'result' } in a message. Only the referee's counts.
        if (rt.sender_type !== 'admin') return;
        showResult(rt.message.order);
    }
});
```

### Checking every report on the referee's page

The referee never takes a report as it is. Before it counts a position, it checks that the car could really be there, given the time since the last report and the game's own rules:

```js
const MAX_SPEED = 77;      // metres a second: the fastest a car can go in your game
const TRACK_LENGTH = 3200; // metres
const MIN_LAP = 45;        // seconds: faster than this is not possible
const last = new Map();    // user ID -> the last report that passed

function check(sender, car) {
    // car = { t: seconds since the start, s: metres along the track }
    if (car.s < 0 || car.s > TRACK_LENGTH) return false;

    const prev = last.get(sender);
    if (prev) {
        const dt = car.t - prev.t;
        if (dt <= 0) return false;                            // old or repeated
        if (car.s - prev.s > MAX_SPEED * dt + 1) return false; // further than the car can go
    }
    if (car.s === TRACK_LENGTH && car.t < MIN_LAP) return false;

    last.set(sender, car);
    return true;
}
```

When a car reaches the end of the track in a report that passed, the referee records its time. When every car has finished or left, it sends `{ t: 'result', order }` to the race group.

## Agreeing on the Time

Every device's clock is a little different, often by more than a second. The game needs one clock everyone agrees on, to start the race at the same moment and to compare times. Take it from the host (or the referee) by asking for its time a few times and keeping the answer that came back fastest:

```js
// on a player's page: ask the host for its time
let offset = 0;        // host time minus my time, in milliseconds
let best = Infinity;   // the fastest round trip so far

function ping() {
    skapi.postRealtime({ t: 'ping', at: Date.now() }, hostUserId);
}

// in the RealtimeCallback
if (rt.type === 'private' && rt.sender === hostUserId && rt.message?.t === 'pong') {
    const roundTrip = Date.now() - rt.message.at;
    if (roundTrip >= 0 && roundTrip < best) {
        best = roundTrip;
        // the host read its clock about half way through the round trip
        offset = rt.message.hostTime - rt.message.at - roundTrip / 2;
    }
}

// on the host's page: answer with its own clock
if (rt.type === 'private' && rt.message?.t === 'ping') {
    skapi.postRealtime({ t: 'pong', at: rt.message.at, hostTime: Date.now() }, rt.sender);
}
```

Send a few pings (one every couple of seconds while players wait in the room). The host then sends `{ t: 'start', at: Date.now() + 5000 }`, and each player starts the race when its own clock reaches `start.at - offset`.

## Sending Positions

A smooth race does not send every frame:

1. Each page moves its own car in fixed steps (for example 120 steps a second), the same on every device.
2. It sends its car's state about 10 times a second: the race time, position and speed.
3. Every page draws the other cars from their latest state, moved forward by their speed for the time since that state was sent, and eases them toward each new state so they do not jump.

```js
// sending: about 10 times a second
if (raceTime - lastSent >= 0.1) {
    skapi.postRealtime({ t: 'car', race: raceId, data: [raceTime, car.s, car.x, car.v] }, raceGroup);
    lastSent = raceTime;
}

// receiving: keep only the newest state of each car
if (rt.type === 'message' && rt.message?.t === 'car' && rt.message.race === raceId) {
    const [t, s, x, v] = rt.message.data;
    const other = cars.get(rt.sender);
    if (other && t > other.t) Object.assign(other, { t, s, x, v });
}
```

Things to know when sending through a group:

- Each send is one message to every member. At 10 a second, a player sends 600 messages a minute. If the project has a **Messages per User** limit under that, players' updates are refused once they reach it. See [Send Limits](/realtime/limits.md).
- A page that sends faster than 10 times a second has its messages gathered for up to 100 milliseconds by the SDK. See [Sending Often](/realtime/group.md#sending-often).
- Each player's messages arrive in the order they were sent. Messages from different players have no order between them, so compare race times, not arrival order. See [Message Order](/realtime/group.md#message-order).

### Positions over data channels

A [WebRTC data channel](/realtime/webRTC.md#data-channels) goes straight from one browser to another, so positions arrive sooner and send no realtime messages. The `gaming` preset fits a race: messages may arrive out of order, and one not delivered within 100 milliseconds is dropped instead of holding back newer ones.

A call connects two players, so in a race of four each page keeps a connection to each of the other three. To avoid two players calling each other at the same time, the player with the smaller connection ID makes the call:

```js
const peers = new Map(); // connection ID -> connection

function onPeerEvent(cid, e) {
    if (e.type === 'message' && e.label === 'gaming') applyCar(cid, JSON.parse(e.data));
    if (e.type === 'connectionstatechange' && e.state === 'closed') peers.delete(cid);
}

// after everyone has joined the race group
async function connectPlayers() {
    const { list } = await skapi.getRealtimeUsers({ group: raceGroup });
    const me = list.find((u) => u.user_id === myUserId);
    for (const p of list) {
        if (p.cid <= me.cid) continue; // the other player calls me
        const call = await skapi.connectRTC(
            { cid: p.cid, channels: ['gaming'], meta: { race: raceId } },
            (e) => onPeerEvent(p.cid, e)
        );
        peers.set(p.cid, await call.connection);
    }
}

// in the RealtimeCallback: answer calls from players in this race only
if (rt.type === 'rtc:incoming') {
    if (rt.meta?.race === raceId && racePlayers.has(rt.sender)) {
        rt.connectRTC({}, (e) => onPeerEvent(rt.sender_cid, e))
            .then((rtc) => peers.set(rt.sender_cid, rtc));
    }
    else {
        rt.hangup();
    }
}

// sending: to every connected player
function sendCar(state) {
    const text = JSON.stringify(state);
    for (const rtc of peers.values()) {
        if (rtc.channels.gaming?.readyState === 'open') rtc.channels.gaming.send(text);
    }
}
```

The race group still carries the start, the quits and the referee's result, which must arrive. A data channel only reaches the players, so a referee page that checks positions needs the positions through the group, or its own connection to each player.

## Testing with Lag and Packet Loss

A race that works on one computer can fall apart on real connections. Test with at least three players, each signed in as a different user (separate browser profiles, or other devices), and slow one of them down.

The simplest way works in any browser: wrap your sending in a function that delays and drops messages on purpose, and turn it on for one player.

```js
const LAG = { delay: 150, jitter: 60, loss: 0.03 }; // milliseconds, milliseconds, 3% lost

function send(message, recipient) {
    if (Math.random() < LAG.loss) return; // lost
    const wait = LAG.delay + Math.random() * LAG.jitter; // uneven delay also mixes the order
    setTimeout(() => skapi.postRealtime(message, recipient), wait);
}
```

To slow down the whole connection instead, on Linux:

```sh
# add 150 ms of delay (give or take 50 ms) and lose 3% of packets
sudo tc qdisc add dev eth0 root netem delay 150ms 50ms loss 3%
# put it back
sudo tc qdisc del dev eth0 root
```

On a Mac, Apple's Network Link Conditioner does the same (in Additional Tools for Xcode).

What to watch:

- The cars are in the same places on every screen, a little behind on the slow player's.
- The finishing order is the same on every screen.
- The race starts at the same moment for everyone, even on the slow player.
- A player who closes the tab shows as gone: watch for the `USER_LEFT` and `USER_DISCONNECTED` notices.
- A player whose connection drops for a few seconds comes back into the race. Their page gets a `reconnect` event, then joins the race group again.

## Saving Results

When the referee writes the results as records, other players read them back by the referee's user ID, so a record posted by anyone else is not counted:

```js
// on the referee's page
await skapi.postRecord(
    { race: raceId, order },
    { table: { name: 'race_results', access_group: 'public' }, index: { name: 'race', value: raceId } }
);

// on any page
const results = await skapi.getRecords({
    table: { name: 'race_results', access_group: 'public' },
    index: { name: '$user_id', value: refereeUserId }
});
```

See [Indexing](/database/indexing.md) for `$user_id`.
