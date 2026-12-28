# Project Settings

Go to your project page and click on the **Project Settings** menu.

On this page, you can configure settings for your project.
The button that deletes the project is at the bottom of the page. See [Deleting a Project](/service-settings/deleteservice.md).

:::warning Only the project owner can change these
Every setting on this page belongs to the **project owner's Skapi account**, and to Skapi staff when you ask Skapi for help. An [admin](/admin/permissions.md#project-settings-belong-to-the-project-owner) of your project, access group `99` included, is refused with `INVALID_REQUEST` and `Only the project owner can change project settings.`
:::

## Web Hosting Address

The **Web Hosting** card registers the subdomain your hosted website is served on, as `https://<name>.skapi.com`, and changes or removes it later. The files themselves are uploaded on the project's **Web Hosting** page. See [Hosting your website](/hosting/hosting.md).

## Project Name

You can set the project name in your project settings.

The project name can be used to identify your project in the **My Projects** page, and also can be used to replace [`Automated E-Mail's placeholders`](/email/email-templates.md#template-placeholders).


## CORS

In your project settings, you can set the CORS setting to allow the request from the specific domain.

When left empty, the CORS setting will be set to `*` by default. Otherwise, you can set the CORS setting to the specific domain, for example, `https://example.com`.
You can also set multiple domains by separating them with a comma, for example, `https://example.com,https://example2.com`.

When the CORS setting is configured, requests from other domains will be blocked.

The setting does not apply to [ticket](/tickets/introduction.md#endpoints) endpoints (`/tp/`, `/tg/`, `/tpa/`): they answer every origin.

In production, it is recommended to set the CORS setting to the specific domain to prevent unauthorized access to your project.


## Secret Key

Skapi provides API bridge to your custom APIs.

For example, you might have your own external server that you want your users to connect to.

To protect your own APIs from unauthorized access, store a key on the [Secret Keys](/api-bridge/client-secret-request.md#registering-secret-keys) page and send the requests with [`forwardRequest()`](/api-bridge/forward-request.md), which puts the key in a header your API checks. The project secret key that was once set here was retired: see [The project secret key](/deprecated/deprecated.md#the-project-secret-key-api-key).


## Disable/Enable

You can disable your project temporarily from the project dashboard.

This is useful when you need to go under maintainance while temporarily blocking the access to your project without losing the data.
When you disable your project, all the requests to your project will be blocked, and the project will be shown as disabled in the **My Projects** page.

:::warning
Disabling your project will not pause your subscription. You will still be charged for the project even when it is disabled.
:::


## Download Project

You can download a copy of everything in your project, to keep it or to move to another service or web host.

1. Turn off **Project Enabled** under **Advanced**. The copy can be prepared only while the project is disabled, so that nothing changes while it is being read. Turning the project on stops the preparation.
2. Click **Prepare Download** in the **Download Project** section. You can leave the page: Skapi prepares the copy in the background and e-mails the project's owner when it is ready. A small project takes about a minute, a very large one can take hours.
3. Come back and click **Download**. You can turn **Project Enabled** back on as soon as the download is ready.

The download is kept for 7 days and then deleted. Preparing a new one replaces it. It does not count toward your project's file storage.

A large project comes as several zip files of about 4 GB each. Download all of them and unpack them into the same folder.

| In the zip | What it is |
| --- | --- |
| `website/` | Your hosted website, as you uploaded it. Any web host can serve these files. |
| `records.jsonl` | Your records, one JSON object per line. A long list goes on in `records-2.jsonl`, and so on. |
| `files/` | The files attached to your records. A record names its files under `bin`, and the `path` of each one is its path in this folder. |
| `cloud-storage/` | The files of your project's cloud storage, if it has any. |
| `users.jsonl` | Your user accounts, one per line. |
| `subscribers.jsonl` | Your newsletter subscribers, one per line. |
| `tickets.jsonl` | Your tickets, one per line. |
| `email-templates/`, `newsletters/` | Your e-mail templates and the newsletters you sent, as HTML. |
| `project.json` | Your project's settings. |
| `report.json` | How much of each is in the download. |
| `not-included.jsonl` | The files that could not be included, with the reason. Missing when there are none. |

- **Passwords are not in the zip.** Nobody can read them, Skapi included. On another service, have your users set a new password with their e-mail address.
- **A private record belongs to the user who wrote it.** When that user has not given you access, its `data` is `{ "__is_private__": null }`, and `report.json` says how many there are.
- **Encrypted records stay encrypted.** See [client-side encryption](/database/encryption.md).
- **Secret Keys are not in the zip.** Copy them from the services they belong to.


## Allow Signup

You can prevent user signup by turning off this option.
This setting will prevent anyone to signup or prevent anyone from removing their account in your project.

If this option is turned off, only the admin can create, disable user accounts from the **Users** page.
This is useful when you want to create a private project for a specific group of users.

## Anonymous Login

When this is on, visitors can sign in with a temporary anonymous account through [`anonymousLogin()`](/api-reference/authentication/README.md#anonymouslogin): no e-mail, no password, access group `1`.
The account lives while a page holds its session and is deleted 30 minutes after the visitor leaves, with everything it owns.
See [Anonymous Login](/authentication/anonymous-login.md).

A project created from skapi.com starts with it on; a project created from bunnyquery.com, starts with it off. While it is off, `anonymousLogin()` fails with `INVALID_REQUEST` and `Anonymous login is not enabled for this project.`

It does not depend on **Allow Signup**: a project can close signups and still let visitors in anonymously.
It is unrelated to **Prevent Anonymous** below, which is about visitors **without** an account writing public records.

Anonymous accounts count as users of the project while they exist, toward the plan's user limit and the month's active users.
It is returned to every client as `conf.anonymous_login` on [`getConnectionInfo()`](/api-reference/connection/README.md#getconnectioninfo).


## Prevent Inquiry

You can prevent users from sending inquiries to your project by turning off this option.

This is useful when you are not planning to use the [`sendInquiry()`](/api-reference/email/README.md#sendinquiry) method, and want to prevent spam.


## Freeze Database

You can freeze your database to prevent write operations by non-admin users.

When the database is frozen, every user below access group `90` is blocked from performing write operations. Only read operations will be allowed. They are refused with `Database is frozen. Write access is denied for this user.`, and on a delete with `Database is frozen. Delete access is denied for this user.`

Admins (access groups `90` ~ `99`) and the project owner still write as usual, so a frozen project stays manageable: they upload, update and delete records and files while it is frozen. See [Admin Permissions](/admin/permissions.md#a-frozen-database).
## Realtime Limits

How many realtime messages and notifications one user may send in a minute are set on the **Users** page, in the **Realtime Limits** card above the user list. Empty means no limit (the default), and `0` stops users from sending any. Admins and the project owner are never limited. See [Send Limits](/realtime/limits.md).
