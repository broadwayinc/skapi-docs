# OpenID Login

Skapi supports OpenID authentication through configurable OpenID Loggers.

## What is OpenID?

OpenID is an authentication standard that lets users sign in with an identity provider (for example, Google) instead of creating a separate password for every app.

::: tip OpenID users and client-side encryption
[Client-side encryption](/database/encryption.md#turning-it-on) works for OpenID users with
nothing extra to set up. On an app created with the `encryption` option, the SDK sets up and
unlocks the user's encryption at their OpenID sign-in, exactly as it does for a password login.
A normal OpenID sign-in never needs the encryption recovery code, on any device. It is needed
once after a forgotten-password reset (the user then signs in with the password), once after a
[merge](#merging-an-openid-account-with-a-previous-account) if the account had already set up
encryption with its password, once if the OpenID Logger is
deleted and registered again, and once if Skapi changes the server key the OpenID sign-in is
made with. After that one unlock, every OpenID sign-in opens encryption by
itself. See
[When the recovery code is needed](/database/encryption.md#when-the-recovery-code-is-needed).
:::

## Login with OpenID Profile

If you have access to an OpenID provider API, you can register an OpenID Logger in your Skapi project settings.

:::warning An OpenID Logger is a project setting
Registering, updating, deleting and listing OpenID Loggers belong to the **project owner's Skapi account**, and to Skapi staff when you ask Skapi for help. An [admin](/admin/permissions.md#project-settings-belong-to-the-project-owner) of your project, access group `99` included, is refused with `INVALID_REQUEST` and `Only the project owner can change project settings.` The same holds for the [Secret Keys](/api-bridge/client-secret-request.md#registering-secret-keys) a logger uses.
:::

Although providers differ in details, the overall process is:

1. You redirect the user to the provider's login page.
2. The provider authenticates the user.
3. The user is redirected back to your app.
4. Exchange the returned authorization code for an access token with [`forwardRequest()`](/api-bridge/forward-request.md) and a stored Secret Key.
5. Call [`openIdLogin()`](/api-reference/authentication/README.md#openidlogin) with the token.

## Google OAuth Example

This example shows how to implement Google OAuth authentication.

### 1. Set Up Google OAuth Service

Go to the [Google Cloud Console](https://console.cloud.google.com/) and create your OAuth app.

Follow Google's [setup instructions](https://support.google.com/cloud/answer/15549257?sjid=3416534526948669406-NC), and make sure your redirect URL points back to your web app.

### 2. Set Up Link to Google Login

After setting up OAuth in [Google Cloud Console](https://console.cloud.google.com/), create a button that sends users to Google's OAuth login URL with the parameters registered for your app.

```html
<button onclick="googleLogin()">Google Login</button>
<script>
    const GOOGLE_CLIENT_ID = '1234567890123-your.google.client.id';
    const REDIRECT_URL = window.location.origin + window.location.pathname; // URL user to redirect back to on successful login.

    function googleLogin() {
        const state = crypto.randomUUID();
        const authURL = new URL('https://accounts.google.com/o/oauth2/v2/auth');

        authURL.searchParams.set('client_id', GOOGLE_CLIENT_ID);
        authURL.searchParams.set('redirect_uri', REDIRECT_URL);
        authURL.searchParams.set('response_type', 'code');
        authURL.searchParams.set('scope', 'https://www.googleapis.com/auth/userinfo.profile https://www.googleapis.com/auth/userinfo.email');
        authURL.searchParams.set('prompt', 'consent');
        authURL.searchParams.set('state', state);
        authURL.searchParams.set('access_type', 'offline');

        window.location.href = authURL.toString();
    }
</script>
```

### 3. Register a Secret Key

After a successful Google login, the user is redirected back to your page with a `code` query parameter.

You must exchange this `code` for an access token. Because this step requires a client secret, store the secret in Skapi and request the token with [`forwardRequest()`](/api-bridge/forward-request.md).

To register a secret key in Skapi:

1. In the project page, click on the **Secret Keys** menu.
2. Click **+ Register Secret**.
3. In the form, enter:
    - **Name:** A key identifier. For this guide, use **ggltoken**.
    - **Secret Value:** The exact client secret from your Google OAuth app.

4. Click **Register**.

For more information about registering a secret key, see [Secret Keys](/api-bridge/client-secret-request.md#registering-secret-keys).

After registering the client secret, run the following code on the redirect page to exchange the authorization code for an access token:

```js
// Page user has redirected to

const GOOGLE_CLIENT_ID = '1234567890123-your.google.client.id';
const REDIRECT_URL = window.location.origin + window.location.pathname;
const urlParams = new URLSearchParams(window.location.search);
const code = urlParams.get('code');

const tokenResponse = await skapi.forwardRequest({
    code,
    client_id: GOOGLE_CLIENT_ID,
    client_secret: '$CLIENT_SECRET',
    redirect_uri: REDIRECT_URL,
    grant_type: 'authorization_code'
}, {
    secretName: 'ggltoken',
    url: 'https://oauth2.googleapis.com/token',
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    }
});
const ACCESS_TOKEN = tokenResponse?.access_token;
```

### 4. Register Your OpenID Logger in Skapi

To log users into your Skapi project with the token, you must register an OpenID Logger.

The logger configuration tells Skapi how to request user profile attributes from the OAuth provider and which attribute to use as the unique account identifier.

1. Log in to [skapi.com](https://www.skapi.com) and open the project.
2. From the side menu, click **Open ID**. The page lists the loggers the project has, with their Logger ID, Username Key, Request URL and Method.

![The Open ID page of a Skapi project, listing two loggers with their Logger ID, Username Key, Request URL and Method, and a Register Logger button](/screenshots/openid-list.webp)

*The Open ID page. Click a row to open a logger. Tick rows and use the delete icon to remove them.*

3. Click **+ Register Logger**.
4. Fill in the form:

    - **Logger ID:** The name your app passes to [`openIdLogin()`](/api-reference/authentication/README.md#openidlogin). You can use any name, and it cannot change later. For this guide, use **google**.
    - **Username Key:** The attribute of the provider's profile response that becomes the user's unique username. It cannot change later. For this example, use **email**.
    - **Request URL:** The endpoint that returns the user's profile. `$TOKEN` in the URL is replaced by the OpenID token at sign-in. For this example, use `https://www.googleapis.com/oauth2/v3/userinfo`.
    - **Method:** `GET` or `POST`, as the API requires. For this example, use `GET`.
    - **Header [JSON]:** Request headers as JSON. `$TOKEN` is replaced here too. Use:

        ```
        {
            "Authorization": "Bearer $TOKEN"
        }
        ```

    - **Get Parameters [JSON]** or **Post Body [JSON]:** Query parameters for `GET`, or the request body for `POST`, as JSON. Leave it blank for this example.
    - **Condition:** Optional. Only users whose profile attribute meets the condition can sign in through this logger. **Attribute** is the profile attribute to compare, **Condition** is the comparison, and **Value** is what it is compared with. On text, `>=` means the attribute **starts with** the value and `<=` means it **ends with** it, so `email` `<=` `@mycompany.com` lets in only that e-mail domain. Leave them blank for this example.

![The Register Logger form filled in for Google: Logger ID google, Username Key email, the userinfo Request URL, Method GET, an Authorization header in the Header JSON field, and an empty Condition section](/screenshots/openid-register.webp)

*The logger form filled in for this example.*

5. Click **Register**.

To change a logger later, click its row on the **Open ID** page, edit the request fields and click **Update**. The Logger ID and the Username Key are fixed once registered. **Delete** at the bottom of the form removes the logger, and users who signed in through it lose access to the project.

:::tip Let an AI agent do it
The Skapi MCP server can register, update and delete OpenID loggers for you from an AI agent, along with the secret key the token exchange uses. See [Connecting the Skapi MCP server](/introduction/getting-started.md#connecting-the-skapi-mcp-server).
:::

Now call [`openIdLogin()`](/api-reference/authentication/README.md#openidlogin) with the logger ID and the access token to sign in (or create) the user.

In this example, the logger ID is `google`.

```js
skapi.openIdLogin({ id: 'google', token: ACCESS_TOKEN }).then(user => {
    // User has logged in!
});
```

### [`openIdLogin(event?: SubmitEvent | params): Promise<{ userProfile: UserProfile; openid: { [attribute: string]: string } }>`](/api-reference/authentication/README.md#openidlogin)

### Wrapping up: All in one page

This example shows the entire flow in one page. After the user signs in with Google and is redirected back to your app, use [`forwardRequest()`](/api-bridge/forward-request.md) to exchange the authorization code for an access token.

Then call [`openIdLogin(event?: SubmitEvent | params): Promise<{ userProfile: UserProfile; openid: { [attribute: string]: string } }>`](/api-reference/authentication/README.md#openidlogin) to sign the user in to your Skapi project.

```html
<button onclick="googleLogin()">Google Login</button>
<script>
    const GOOGLE_CLIENT_ID = '1234567890123-your.google.client.id';
    const REDIRECT_URL = window.location.origin + window.location.pathname;

    function googleLogin() {
        const state = crypto.randomUUID();
        const authURL = new URL('https://accounts.google.com/o/oauth2/v2/auth');

        authURL.searchParams.set('client_id', GOOGLE_CLIENT_ID);
        authURL.searchParams.set('redirect_uri', REDIRECT_URL);
        authURL.searchParams.set('response_type', 'code');
        authURL.searchParams.set('scope', 'https://www.googleapis.com/auth/userinfo.profile https://www.googleapis.com/auth/userinfo.email');
        authURL.searchParams.set('prompt', 'consent');
        authURL.searchParams.set('state', state);
        authURL.searchParams.set('access_type', 'offline');

        window.location.href = authURL.toString();
    }

    async function handleOAuthCallback() {
        const urlParams = new URLSearchParams(window.location.search);
        const code = urlParams.get('code');

        if (!code) {
            return;
        }

        try {
            const tokenResponse = await skapi.forwardRequest({
                code,
                client_id: GOOGLE_CLIENT_ID,
                client_secret: '$CLIENT_SECRET',
                redirect_uri: REDIRECT_URL,
                grant_type: 'authorization_code'
            }, {
                secretName: 'ggltoken',
                url: 'https://oauth2.googleapis.com/token',
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json'
                }
            });

            if (!tokenResponse?.access_token) {
                throw tokenResponse;
            }

            const ACCESS_TOKEN = tokenResponse.access_token;

            await skapi.openIdLogin({ id: 'google', token: ACCESS_TOKEN });

            window.history.replaceState({}, document.title, REDIRECT_URL);
            
            // User has now logged in. Do whatever you want from here... 
            alert('Login Success!');
        }
        catch (error) {
            console.error('Google OAuth login failed:', error);
            alert('Login failed. Please try again.');
        }
    }

    handleOAuthCallback();
</script>
```

## How openIdLogin() Signs the User In

From Skapi SDK 2.8.0 (skapi-js, and the Python, Kotlin/Java and Swift SDKs), no password reaches your app. Skapi checks the provider's token and the account, then gives the SDK a short-lived sign-in proof: it is valid for 5 minutes and works only for that one account. The SDK signs in with it, and the login tokens come straight to your app.

Before 2.8.0, Skapi sent the app a password made for the account, and the SDK signed in with it. That password never changed, so anyone who saw it once could sign in as the user without the provider.

The parameters and the return value of [`openIdLogin()`](/api-reference/authentication/README.md#openidlogin) are the same as before, so updating the SDK is all it takes.

### Existing Accounts

Existing OpenID accounts, including ones created by older SDKs, are moved to the new sign-in on their first OpenID sign-in from 2.8.0. That one time, the account is signed out on its other devices. An authenticator app the user set up stays on. Only an account taken over through a [merge](#merging-an-openid-account-with-a-previous-account), or one that was not proven to belong to the user, gets its authenticator app turned off.

If the sign-in proof is refused or has expired, for example because the device clock or a slow network delayed it past 5 minutes, `openIdLogin()` rejects with `INVALID_REQUEST` and `The OpenID sign-in could not be completed. Please try again.` Start the OpenID sign-in again to get a new token from the provider.

If the account changes while the sign-in is being completed, for example a password reset finishes at the same moment, `openIdLogin()` rejects with `INVALID_REQUEST` and `The account changed during the OpenID sign-in. Please try again.` Signing in again works.

Blocked, disabled and unconfirmed accounts are refused exactly as before.

When an OpenID sign-in from 2.8.0 creates a new account, its e-mail is marked verified only when the provider says the e-mail is verified, or does not say otherwise. If the provider says the e-mail is not verified and the logger does not identify users by e-mail, the account's e-mail starts unverified and the user can [verify it](/user-account/email-verification.md) once signed in.

When the logger identifies users by e-mail (its **Username Key** is `email`) and the provider says the user's e-mail is not verified, `openIdLogin()` from 2.8.0 rejects with `INVALID_REQUEST` and `The OpenID provider has not verified this e-mail.` The user verifies the e-mail with the provider, then signs in again.

Two kinds of sign-in keep the previous way, where the SDK signs in with the password Skapi made for the account:

- **Accounts with an authenticator app.** The new sign-in would skip the code, so for an account with [two-step login](/authentication/mfa.md) turned on, `openIdLogin()` rejects with `MFA_REQUIRED` and [`verifyMFA()`](/api-reference/authentication/README.md#verifymfa) finishes the login, as before. An account that has both a password of its own and an authenticator app cannot use OpenID sign-in: `openIdLogin()` fails with `INVALID_REQUEST` and `This account signs in with its password and an authenticator app code. Sign in with the password.`
- **Apps with record encryption.** On an app created with the [`encryption`](/database/encryption.md#turning-it-on) option, `openIdLogin()` signs in as it did before 2.8.0, and the SDK sets up and unlocks the user's encryption with that password. Nothing changes for these apps.

### Setting a Password of Their Own

A user who signed up through an OpenID provider can also set a password of their own with the normal [password reset](/authentication/forgot-password.md): [`forgotPassword()`](/api-reference/authentication/README.md#forgotpassword) with the account's e-mail, then [`resetPassword()`](/api-reference/authentication/README.md#resetpassword). The reset code goes to the account's verified e-mail. This works when the logger's **Username Key** is `email`, as in the Google example above, so that the account's e-mail is its login ID.

A password reset whose code went to the e-mail the OpenID provider shares keeps working next to OpenID sign-in: the user can sign in either way.

On an app with [record encryption](/database/encryption.md#turning-it-on) this is different: after a password reset, `openIdLogin()` is refused. The usual error is `ACCOUNT_EXISTS` and `The account already exists.`, and calling again with `merge` does not help. It is `INVALID_REQUEST` and `This account has its own password. Update the app to the latest Skapi SDK to sign in with OpenID, or sign in with the password.` only when the reset code went to the e-mail the OpenID provider shared at an earlier OpenID sign-in from Skapi SDK 2.8.0 or newer on an app without record encryption. Either way, the user signs in with [`login()`](/api-reference/authentication/README.md#login) and that password, and unlocks their encrypted records once with their encryption recovery code and that password. See [When the recovery code is needed](/database/encryption.md#when-the-recovery-code-is-needed).

After a password reset whose code did not go to that e-mail, the account's existing sessions stop being renewed, so the user signs in again. On an app without record encryption, the next OpenID sign-in from Skapi SDK 2.8.0 takes the account over again: it replaces that password and signs the account out on every device. If the account's e-mail is not the one the provider shares, that sign-in first asks to merge (`ACCOUNT_EXISTS`). See [Merging an OpenID Account with a Previous Account](#merging-an-openid-account-with-a-previous-account).

### Older SDKs

Apps on Skapi SDK 2.7.0 or older still sign in with OpenID as before, except on an account that holds a password of its own after a [password reset](#setting-a-password-of-their-own). There `openIdLogin()` fails with `INVALID_REQUEST` and `This account has its own password. Update the app to the latest Skapi SDK to sign in with OpenID, or sign in with the password.` The user can sign in with [`login()`](/api-reference/authentication/README.md#login) and their password, or the app can update its SDK.

## Merging an OpenID Account with a Previous Account

In some cases, you may want to merge a user's OpenID account with an existing account. Accounts created by admins are merged like any other account that matches (see below which accounts match): an account made with [`createAccount()`](/api-reference/admin/README.md#createaccount), or an invited account once its invitation is accepted. A matching account that is still waiting for its signup confirmation, or whose invitation has not been accepted yet, cannot be merged: `openIdLogin()` fails with `INVALID_REQUEST` and `The account needs to be confirmed.`, with or without `merge`.

To enable merging, set your OpenID Logger ID to `by_skapi`.
Then, when calling `openIdLogin`, use the `merge` option to control what gets merged. Set `merge: true` to merge the OpenID account into the existing account (its password is replaced and no profile attributes are copied), or pass an array of OpenID attribute names, such as `["name"]`, to merge and also copy those attributes.

For example, to merge and also copy the user's "name" attribute:

```js
skapi.openIdLogin({ id: 'by_skapi', token: ACCESS_TOKEN, merge: ["name"] });
```

:::warning What happens to the account's password
A merge replaces the account's password, as before, and the old password no longer works. From Skapi SDK 2.8.0 the merge also:

- signs the account out on every device.
- turns off an authenticator app ([two-step login](/authentication/mfa.md)) left on the account. The user can set one up again once signed in.
- stops counting the account's e-mail as verified if it is not the e-mail the OpenID provider shares. The user can verify it again once signed in.

An account that was merged through Skapi SDK 2.7.0 or older is treated like any other [existing account](#existing-accounts): its first OpenID sign-in from 2.8.0 signs it out on its other devices once, and an authenticator app the user set up stays on.

After a merge, the user can give the account a password of their own with a [password reset](#setting-a-password-of-their-own). That password works next to OpenID sign-in only when the reset code went to the e-mail the OpenID provider shares. Otherwise, on an app without record encryption, the next OpenID sign-in takes the account over again. On an app with record encryption, OpenID sign-in is refused after the reset and the user signs in with the password (see [Setting a Password of Their Own](#setting-a-password-of-their-own)).

On an app with [record encryption](/database/encryption.md#turning-it-on), when the account had already set up encryption (it had signed in with its password while encryption was on), its encrypted records were locked with the old password, so the first OpenID sign-in after a merge leaves encryption locked. The app unlocks it once with the user's encryption recovery code, `unlockEncryptionWithRecoveryCode({ code })`, or with the old password, `unlockEncryption({ password: oldPassword })`, in that same signed-in session. From then on, OpenID sign-ins on any device open the records. If the account had not set up encryption before, that first OpenID sign-in sets encryption up and no code is needed. See [When the recovery code is needed](/database/encryption.md#when-the-recovery-code-is-needed).
:::

Merge only matches the account whose original login identifier is the OpenID account's login ID, for
example an account created without a `username` using the same email. It never matches an account
through its email login: an account created with a `username` that uses the same email, or an account
whose email was changed to that address later, is not merged into.

What happens to such an account depends on whether it has **verified** that address. If it has, the
email login is one it was granted, and `openIdLogin()` fails with `EXISTS` and
`The login ID of this OpenID account is already used by another account.`, with or without `merge`. If
it has not, that email login is removed and a new OpenID account is created for the address, so two
accounts of your project then carry the same email address. See
[`openIdLogin()`](/api-reference/authentication/README.md#openidlogin) and
[Login IDs](/admin/permissions.md#login-ids).

:::tip
You can first attempt login without the `merge` parameter and only prompt the user to merge if the account already exists:

```js
skapi.openIdLogin({ id: 'by_skapi', token: ACCESS_TOKEN })
    .catch(err => {
        if (err.code === 'ACCOUNT_EXISTS') {
            if (confirm('An account already exists. Merge them now?')) {
                return skapi.openIdLogin({ id: 'by_skapi', token: ACCESS_TOKEN, merge: true });
            }
        }
        throw err; // Re-throw if not handled
    });
```
:::