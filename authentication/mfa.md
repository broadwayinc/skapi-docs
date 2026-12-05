# Two-Step Login (MFA)

Users can protect their account with an authenticator app. Once it is turned on, logging in takes two steps: the password, then a 6 digit code from the app on their phone. Someone who learns the password still cannot log in without the phone.

It is optional and each user decides for their own account. Any authenticator app works: an app that shows 6 digit codes that change every 30 seconds.

Codes are never sent by SMS.

## Turning it on

Turning it on takes two calls: [`setupMFA()`](/api-reference/authentication/README.md#setupmfa) gives a code to scan, and [`enableMFA()`](/api-reference/authentication/README.md#enablemfa) checks that the app works before switching it on.

### Step 1: Show the QR code

The user must be logged in. [`setupMFA()`](/api-reference/authentication/README.md#setupmfa) returns:

- `uri`: an `otpauth://` link. Show it as a QR code (any QR code library can draw one) for the user to scan with their authenticator app.
- `secret`: the same key as text, for users who type it into the app instead of scanning.

```js
skapi.setupMFA().then(({ uri, secret }) => {
    // Draw `uri` as a QR code, and show `secret` for manual entry.
    console.log(uri); // otpauth://totp/My%20Project:user%40email.com?secret=...&issuer=My%20Project&...
});
```

The app lists the account under your project name and the user's e-mail. To show other names, pass `issuer` (the name shown in the app) and `account_name` (the account label):

```js
skapi.setupMFA({ issuer: 'My App', account_name: 'ana' });
```

### Step 2: Confirm a code

The user types the code the app now shows. [`enableMFA()`](/api-reference/authentication/README.md#enablemfa) checks it and turns two-step login on.

::: code-group

```html [Form]
<form onsubmit="skapi.enableMFA(event).then(r => alert(r)).catch(err => alert(err.message))">
    <label>
        Code from your authenticator app<br />
        <input name="code" inputmode="numeric" autocomplete="one-time-code" required />
    </label>
    <label>
        Password (signs you out on every other device)<br />
        <input name="password" type="password" autocomplete="current-password" />
    </label>
    <input type="submit" value="Turn on" />
</form>
```

```js [JS]
skapi.enableMFA({ code: '123456' }).then((res) => {
    console.log(res); // 'SUCCESS: MFA has been enabled.'
});
```

:::

A wrong code answers `INVALID_CODE` and nothing changes, so the user can try the next code. Calling `enableMFA()` without `setupMFA()` first answers `INVALID_REQUEST` (`Call setupMFA() first.`).

### Signing out other devices

Turning two-step login on is a good moment to make sure nobody else is still logged in: a phone or computer that was signed in before can still be. Pass the account's `password` with the code, and `enableMFA()` signs the account out on every other device while this one stays logged in:

```js
skapi.enableMFA({ code: '123456', password: 'the account password' });
```

- The password is checked first. A wrong password answers `INCORRECT_USERNAME_OR_PASSWORD` (`The password is not this account's current password.`) and nothing changes.
- Other devices can no longer renew their login: they are logged out the next time the app is opened there, or when their current login runs out.
- This device stays logged in with a new login. `onLogin` is called again with the same user.
- Without `password`, other devices stay logged in.
- A session signed in with `openIdLogin()` has no password of the account to give: turn two-step login on without `password` (with one, it answers `INVALID_REQUEST`).
- An account that already has two-step login on (setting up a new phone, for example) keeps its other devices logged in.

## Logging in with a code

When two-step login is on, [`login()`](/api-reference/authentication/README.md#login) checks the password and then rejects with the code `MFA_REQUIRED`. The user is not logged in yet. Ask for the code from the app and pass it to [`verifyMFA()`](/api-reference/authentication/README.md#verifymfa), which finishes the login and returns the [`UserProfile`](/api-reference/data-types/README.md#userprofile), just like a normal `login()`.

```js
async function logIn(email, password) {
    try {
        return await skapi.login({ email, password });
    }
    catch (err) {
        if (err.code !== 'MFA_REQUIRED') throw err;
        // Show a code field, then:
        let code = prompt('Code from your authenticator app');
        return await skapi.verifyMFA({ code });
    }
}
```

With HTML forms, show a second form for the code when the login form fails with `MFA_REQUIRED`:

```html
<form id="login" action="welcome.html"
    onsubmit="skapi.login(event).catch(err => {
        if (err.code === 'MFA_REQUIRED') { login.hidden = true; mfa.hidden = false; }
        else alert(err.message);
    })">
    <input type="email" name="email" required />
    <input type="password" name="password" required />
    <input type="submit" value="Login" />
</form>

<form id="mfa" hidden action="welcome.html"
    onsubmit="skapi.verifyMFA(event).catch(err => alert(err.message))">
    <input name="code" inputmode="numeric" autocomplete="one-time-code" required />
    <input type="submit" value="Verify" />
</form>
```

Things to know:

- **3 minutes.** Call `verifyMFA()` within 3 minutes of `login()`. After that it answers `INVALID_REQUEST` (`The sign-in has expired. Call login() again.`).
- **Same page.** The waiting login is kept in memory only, never saved. If the page reloads between the two steps, call `login()` again.
- **Wrong code.** `INVALID_CODE` (`Incorrect authenticator code.`) can be retried with the next code. A code that was already used answers `INVALID_CODE` too: wait for the app to show a new one.
- **OpenID sign-in.** [`openIdLogin()`](/api-reference/authentication/README.md#openidlogin) can ask for the code too. See [Two-step login and OpenID accounts](#two-step-login-and-openid-accounts) below for every case.

## Checking and turning it off

[`getMFAStatus()`](/api-reference/authentication/README.md#getmfastatus) tells whether the logged-in user has it on, for example to show the right button on a settings page.

```js
skapi.getMFAStatus().then(({ enabled }) => {
    console.log(enabled); // true or false
});
```

[`disableMFA()`](/api-reference/authentication/README.md#disablemfa) turns it off. The next login takes the password alone.

Turning it off needs proof, so that a phone or computer left signed in cannot switch the second step off: give a current code from the authenticator app (`code`) or the account's password (`password`).

::: code-group

```html [Form]
<form onsubmit="skapi.disableMFA(event).then(r => alert(r)).catch(err => alert(err.message))">
    <label>
        Code from your authenticator app<br />
        <input name="code" inputmode="numeric" autocomplete="one-time-code" required />
    </label>
    <input type="submit" value="Turn off" />
</form>
```

```js [JS]
// With a code from the app:
skapi.disableMFA({ code: '123456' }).then((res) => {
    console.log(res); // 'SUCCESS: MFA has been disabled.'
});

// Or with the password:
skapi.disableMFA({ password: 'the account password' });
```

:::

- A wrong code answers `INVALID_CODE` (`Incorrect authenticator code.`) and a wrong password `INCORRECT_USERNAME_OR_PASSWORD` (`The password is not this account's current password.`). Two-step login stays on, and the user can try again.
- Neither given: `INVALID_PARAMETER`. When both are given, the code is used.
- The password is checked without touching the current login: the user stays logged in, and `onLogin` and `onUserUpdate` are not called.
- In a session signed in with `openIdLogin()` the app has no password of the account to give, so the user gives a code. A password there is refused, with `INVALID_REQUEST` or `INCORRECT_USERNAME_OR_PASSWORD`.
- An account that has two-step login off already answers `SUCCESS: MFA has been disabled.` without a check.

## Two-step login and OpenID accounts

An OpenID account (one that signs in with [`openIdLogin()`](/authentication/openid-login.md), for example with Google) can use two-step login too. The OpenID provider already checks that sign-in, so if your app signs users in only through a provider, offering it to those accounts is optional. When it is on, this is what happens:

| The account | What `openIdLogin()` does |
|---|---|
| No authenticator app | Signs the user in. No code is asked for. |
| Authenticator app on, no password of its own | Rejects with `MFA_REQUIRED`. Ask for the code and call [`verifyMFA()`](/api-reference/authentication/README.md#verifymfa), which finishes the sign-in and returns the `UserProfile` alone, without the `openid` value. |
| Authenticator app on and a password of its own | Rejects with `INVALID_REQUEST` and `This account signs in with its password and an authenticator app code. Sign in with the password.` The user signs in with [`login()`](/api-reference/authentication/README.md#login), the password and the code. |

Why the code is asked for: from SDK 2.8.0, `openIdLogin()` signs in without a password (see [How openIdLogin() Signs the User In](/authentication/openid-login.md#how-openidlogin-signs-the-user-in)), and that sign-in never asks for a code. For an account with an authenticator app, Skapi keeps the previous sign-in, where the code is asked for.

More cases:

- **A password of its own.** An OpenID account gets one with a password reset (see [Setting a Password of Their Own](/authentication/openid-login.md#setting-a-password-of-their-own)). From then on, while its authenticator app is on, it signs in with the password and the code, not with `openIdLogin()` (the last row above).
- **Record encryption.** In an app created with the `encryption` option, `openIdLogin()` always uses the previous sign-in, so an account with an authenticator app is asked for the code as in the second row.
- **Merging.** A [merge](/authentication/openid-login.md#merging-an-openid-account-with-a-previous-account) from SDK 2.8.0 into an account that has an authenticator app signs that account out everywhere and turns its authenticator app off, unless the account was already proven to belong to this OpenID user. The user can set one up again once signed in. With record encryption on, or with an SDK older than 2.8.0, the app stays on and `openIdLogin()` asks for the code.
- **Moving to the 2.8.0 sign-in.** An existing OpenID account's first sign-in from SDK 2.8.0 keeps its authenticator app on. It only signs the account out on its other devices once (see [Existing Accounts](/authentication/openid-login.md#existing-accounts)).
- **Turning it off.** In a session `openIdLogin()` signed in, [`disableMFA()`](/api-reference/authentication/README.md#disablemfa) takes a code from the app, not a password.
- **Staying signed in.** Renewing a login (the SDK does it by itself) never asks for a code, for any account.
- **Lost phone.** The same as for any account: see below.

## Lost phone

[Resetting the password](/authentication/forgot-password.md) does **not** turn two-step login off, so a user who lost their phone cannot log in on their own. An admin of your project turns it off for them with [`disableUserMFA()`](/admin/account.md#turning-off-a-user-s-mfa); the user then logs in with their password (or with `openIdLogin()`) and can set it up again.

## Anonymous accounts

A temporary account made with [`anonymousLogin()`](/authentication/anonymous-login.md) cannot use two-step login: `setupMFA()`, `enableMFA()`, `disableMFA()` and `getMFAStatus()` answer `INVALID_REQUEST` with a message starting with `Anonymous accounts cannot`.
