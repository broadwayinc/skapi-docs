# Plans and Limits

Every project runs on one of three plans.
The Skapi dashboard shows the Trial plan as **Free**; this documentation uses the name **Trial**, which is what the API and the plan card call it.
The limits below are per project.

| | Trial | Standard | Premium |
| --- | --- | --- | --- |
| Price | Free | $19 (€17.75) per month | $89 (€83.15) per month |
| User accounts | 50 | 50,000 | 100,000 |
| Database storage | 500 MB | 3 GB | 10 GB |
| File storage, pooled | 1 GB | 120 GB | 600 GB |
| Email storage | 50 MB | 1 GB | 5 GB |
| E-mail sends per month | 50 | 5,000 | 50,000 |
| Newsletter subscribers | 50 | 5,000 | 50,000 |
| Bandwidth per month | 10 GB | 100 GB | 400 GB |
| API requests per month | 500,000 | 3,000,000 | 15,000,000 |
| Queued ticket runs per month | 100 | 10,000 | 100,000 |
| Ticket log retention | 30 days | 90 days | Kept |
| Past a limit | Stop | Stop | Billed as overage |

Customers in countries that use the euro are charged the euro price, by card or by SEPA Direct Debit.
A bank debit takes several business days, and the plan starts when the payment arrives.
An account with an active subscription in US dollars stays in US dollars.

One Trial limit is counted per owner rather than per project: across every Trial project one owner has, 200 newsletter mails per calendar month, on top of each project's own 50.
Standard and Premium are always counted per project and have no owner cap.

E-mail sends are the mails a project chooses to send: every recipient of a newsletter, every invitation e-mail sent or resent to a user, every e-mail a ticket's Send e-mail action sends, and every subscriber a ticket's Send newsletter action reaches. They all count toward the same monthly figure; on Trial and Standard they stop together at the limit. Automated mail, such as the signup confirmation, is not counted. See [Sending Newsletters](/email/newsletters.md#sending-limits) and [Inviting Users](/admin/invite.md).

File storage is one pooled figure covering your web hosting, your record file attachments and your AI indexed files.

Queued ticket runs are the runs of a ticket that go on after a Respond action answered the caller: at once, after a delay or at a time. A call that waited its turn in the line of a ticket with a Concurrency setting is one too, and so is every run of a ticket that runs on an event. See [Queued ticket runs](#queued-ticket-runs).

API requests are the calls your app makes to the Skapi API, signed in or signed out. Hosted pages and file downloads from the CDN are not API requests: they count toward bandwidth. See [API requests](#api-requests).

A Trial project never expires and needs no card.

## Your plan and usage

The **Plan & Usage** card on your project's `Settings` page at [skapi.com](https://www.skapi.com) shows the plan the project is on and how much of each metered limit it uses: user accounts, database storage, the pooled file storage split into hosting, cloud storage and file storage, this month's bandwidth, API requests, e-mail sends and queued ticket runs, and email storage. The note under a meter says how that limit is counted. The **Upgrade Plan** button opens the plan page of the project, and the line under it says what happens past a limit on the current plan.

![The Plan & Usage card on a project's Settings page: a Standard badge, one meter per metered limit with the usage against the limit, an Upgrade Plan button and the hard stop note](/screenshots/settings-plan.webp)

*The Plan & Usage card of a Standard project. Every metered limit has a meter here; the plan page lists the rest.*

## Trial and Standard: hard stop

The Trial and Standard plans stop at their limits instead of billing you for the excess.
A request that needs more than the plan allows is refused, and everything else keeps working.

- New signups past the user limit are refused with `INVALID_REQUEST: User limit exceeded.`
- Record writes past the database storage limit are refused with `EXCEED_LIMIT: Project has exceeded database storage limit. Consider upgrading your plan.`
- File uploads past the file storage limit are refused with `EXCEED_LIMIT: Project has exceeded file storage limit (hosting, files and BunnyQuery index share it). Consider upgrading your plan.` This covers record files, web hosting files and the BunnyQuery index, which share one pool.
- Newsletter sends past the monthly limit are refused, and so are subscriptions past the subscriber limit. One newsletter costs one send per subscriber it goes to, so one send to a full Trial list of 50 subscribers uses all 50 monthly sends. A Trial project is also refused once its owner has used the 200 newsletter mails a month their Trial projects share. Invitation e-mails count as sends too, resends included, and are refused past the project's monthly limit; see [Inviting Users](/admin/invite.md).
- Downloads and hosted pages past the monthly bandwidth allowance are refused until the next month; see [Bandwidth](#bandwidth).
- API requests past the monthly API request limit are refused until the next month with `EXCEED_LIMIT: This project has used its 500,000 API requests for this month. Requests are refused until the month ends. Consider upgrading your plan.` (the number is the plan's own limit); see [API requests](#api-requests).
- A Respond that would queue a ticket run past the month's figure fails with `QUOTA_EXCEEDED`; see [Queued ticket runs](#queued-ticket-runs).
- Full email storage deletes the oldest newsletters to make room. Templates are never deleted, so while templates alone fill it, new templates and newsletters are refused; see [Email storage](#email-storage).

## Reaching a plan limit

A project that reaches or goes past a plan limit is never suspended and never deleted for it.
Its existing data keeps working: users can sign in, records and files can be read, and hosted pages are served (within the bandwidth allowance).
Only the requests that need more than the plan allows are refused, with the errors above.
The one limit that refuses reads too is the monthly API request limit: once it is used up, every API request of the project is refused until the month ends, reads included, while hosted pages and CDN file downloads are still served within the bandwidth allowance.
A project can end up past a storage limit, for example after it moves to a smaller plan; it keeps running the same way, and writes that need more room are refused until it is back under the limit.

The project owner gets an e-mail when a limit reaches 80% of the plan (a usage warning) and again when it reaches 100% (limit reached).
Each e-mail names the limit and shows the usage against it. What happens at the limit is in a highlighted panel, amber for the warning and red once the limit is reached, and the main button opens the project's upgrade page, with a link to its dashboard below.
This covers user accounts, database storage, file storage, email storage, monthly e-mail sends, newsletter subscribers, monthly bandwidth, monthly API requests and monthly queued ticket runs, on Trial and Standard, one e-mail per limit.
For email storage the e-mail says your oldest emails get deleted, because full email storage deletes the oldest newsletters; while templates alone fill it, new templates and newsletters are refused.
A monthly limit starts over with the month.

To make room, either reduce usage or upgrade:

- Delete data you no longer need. The Skapi dashboard lists the project's records, files, hosting files and newsletters, and each can be deleted from there.
- Upgrade the plan from the **Upgrade Plan** button on the project's **Plan & Usage** card.

The project's pages at [skapi.com](https://www.skapi.com) show a red banner when a limit is reached and an amber one when a limit is at 80% or more.
Each banner lists the limits with their figures, says what is refused, and links to where that data can be managed.
The red banner covers database storage, file storage, user accounts, newsletter subscribers and monthly e-mail sends; the month's bandwidth, API requests and queued ticket runs get red banners of their own once used up.
Email storage has no banner, since full email storage deletes the oldest newsletters instead.

On Premium nothing is refused: usage past the plan is billed as overage, below.

## Premium: overage

The Premium plan has no hard stop.
Past an included limit the excess is metered and added to your next invoice, and nothing is ever refused for going over.

| Metric | Rate past the included limit | In euros |
| --- | --- | --- |
| File storage | $0.05 per GB-month | €0.047 |
| Database storage | $0.50 per GB-month | €0.47 |
| Email storage | $0.10 per GB-month | €0.093 |
| E-mail sends | $1.00 per 1,000 | €0.93 |
| Newsletter subscribers | $1.00 per 1,000 subscribers-month | €0.93 |
| Queued ticket runs | $1.00 per 1,000 | €0.93 |
| Bandwidth | $0.12 per GB | €0.112 |
| API requests | $6.00 per 1,000,000 | €5.60 |
| Monthly active users | Free | Free |

Overage is billed in the currency of the subscription.

Storage overage is time weighted rather than a high water mark, so a project that sits over a limit for two days pays for two days and not for the month.

## Queued ticket runs

A ticket's [Respond](/tickets/actions.md#resp-answer-the-caller) action answers the caller at once and can let the rest of the chain go on later: right away in the background, after a delay, or at a time. Every run that goes on is a **queued run**, counted for the UTC month it was queued in. So is a call that waited its turn in the line of a ticket with a [Concurrency](/tickets/introduction.md#one-at-a-time-concurrency) setting: it is answered with a receipt at once and runs when a slot frees, the same shape of run. A ticket that runs on an [event](/tickets/conditions.md#event) (a record created, a user created, an e-mail to the project's email alias) has no caller at all, so each of its runs is a queued run: one for each event that passes its condition. Each e-mail that comes to the alias and passes a ticket's condition is one queued run of that ticket. Trial includes 100 a month, Standard 10,000 and Premium 100,000; Premium is billed $1.00 per 1,000 past that.

When the month's figure is reached, the project's pages at skapi.com show a banner saying so (on Premium, that the rest is billed as overage). On Trial and Standard a Respond that would queue a run past the month's figure fails with `QUOTA_EXCEEDED` at that action, and a call that would join a ticket's line past it is refused with the same code instead of waiting; an event that would start a run past it is not run, and is logged as a failed row with that code: the ticket's other actions, and every Respond that stops, keep working, and the count resets with the month. The **Plan & Usage** card of the project shows the month's queued runs against the plan, and the Tickets page says so when they are used up. See [Going on later](/tickets/actions.md#going-on-later-queued-runs).

The log rows a ticket writes (its consumptions and their action rows) count toward the project's database storage, shown as their own part of the Database figure on Plan & Usage. They are kept 30 days on Trial, 90 days on Standard and for good on Premium, then expire on their own; deleting a ticket deletes its logs, and the owner can [clear a ticket's log](/tickets/errors.md#clearing-the-log) before a time at any moment.

## API requests

Every plan includes a monthly number of API requests, counted for the UTC month and reset at the start of the next one.
An API request is one call your app makes to the Skapi API, such as `getRecords()`, `postRecord()` or `getProfile()`, from a signed-in user or a signed-out visitor alike.
A method that sends more than one request counts each of them.
Trial includes 500,000 a month, Standard 3,000,000 and Premium 15,000,000.
The **Plan & Usage** card of the project shows the month's count against the plan.

Not counted:

- Hosted pages and file downloads served from the CDN. They count toward [bandwidth](#bandwidth).
- What you do in the Skapi dashboard at [skapi.com](https://www.skapi.com).
- Calls to a [ticket](/tickets/introduction.md)'s endpoints: a webhook's POST, a GET link, `consumeTicket()` and the dry run.
- Work Skapi runs in the background for the project, such as a ticket's queued runs, which have [their own monthly figure](#queued-ticket-runs).
- Requests this limit refused.

On Trial and Standard, once the month's figure is used up, every API request of the project is refused with:

```
EXCEED_LIMIT: This project has used its 500,000 API requests for this month. Requests are refused until the month ends. Consider upgrading your plan.
```

The number is the plan's own figure, so a Standard project reads 3,000,000. In the SDK the rejected error has `code` `EXCEED_LIMIT` and that sentence as its `message`.
Refusals stop when the UTC month ends, or about a minute after the plan is upgraded.
Requests are counted in small batches, so a project can go slightly past its figure before the refusals start.

Premium is never refused: requests past its 15,000,000 are billed at $6.00 per 1,000,000.

A page that sends the same request in a loop, or many requests at once for data it already has, uses up the month quickly. Read a long list page by page with `fetchMore`, and keep the results you already fetched instead of asking again.

## Bandwidth

Every plan includes a monthly bandwidth allowance, counted from CDN and storage access logs and reset at the start of each UTC month.
Your project's current figure is on its plan card in the dashboard.

A Trial or Standard project past its allowance gets `EXCEED_LIMIT: Service has exceeded monthly bandwidth limit.` on downloads and hosted pages until the next month starts.
Premium is never refused: bandwidth past its allowance is billed at $0.12 per GB.

## Email storage

Email storage counts the e-mails your project keeps: its newsletters, sent or saved without sending, and its e-mail templates, mailed in or uploaded on the `Automated Emails` page.
Each one stored from December 13, 2026 counts in full: the e-mail as it arrived, its HTML, and its attachments and inline images.
Deleting a newsletter or a template, or a new template pushing out an old one, frees its space.
Mail that only passes through, such as an e-mail that starts a ticket, is not kept and does not count.

On the Trial and Standard plans, exceeding email storage deletes the oldest newsletters to reclaim space.
Templates are never deleted to make room. If deleting every newsletter would still leave the project over the limit, for example when your templates alone fill the storage, no newsletter is deleted, and new templates and newsletters are refused until you delete some or upgrade.
Trial includes 50 MB and Standard 1 GB.
On the Premium plan nothing is ever deleted and the excess is billed.

See [Sending Newsletters](/email/newsletters.md) for the send and subscriber limits.

## Newsletter complaints

On every plan, a project stops sending newsletters when, in the current UTC month, it reaches 5 spam complaints, or a complaint rate of 0.5 percent once at least 100 mails have gone out, whichever comes first.

Newsletter sending stops, and so do invitation e-mails.
The project keeps working, its automated e-mails keep going out, and nothing about it is suspended or deleted.
An upgrade does not lift the block and it does not clear itself when the month rolls over: Skapi staff clear it after looking at the project, so contact us if yours is blocked.

Whenever a newsletter is refused, for this, for the per-owner Trial cap or for the project's own monthly sends, the sender gets a reply from the project's newsletter endpoint address saying which limit was reached.

## Cancelling and failed payments

Cancelling a paid plan keeps that plan until the end of the billing period.
The project then moves to the Trial plan.
It is never suspended or deleted for this, even if it holds more than Trial allows: it keeps running, and writes that need more room are refused until data is reduced or the plan is upgraded again. The cancel dialog in the dashboard tells you beforehand which Trial limits it would be over.

If a payment fails, the paid plan stays in place while the payment provider retries the charge.
Only when every payment retry has failed does the project move to the Trial plan, with the same rule: it is not suspended, and writes past a Trial limit are refused.

## Large record data

Record `data` larger than 32 KB is stored as a file in your project's file storage instead of in the database, and it counts toward file storage rather than database storage.

The SDK puts it back together for you, so `record.data` still comes back whole.
