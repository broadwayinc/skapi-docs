# API Reference: Authentication

Below are the parameters and return data type references for the methods in TypeScript format.

## signup

```ts
signup(
    params: SubmitEvent | { 
        email: string; // Required. Must be in email format. ex) user@email.com
        username?: string; // Optional. Becomes the account's PERMANENT login ID and can never be changed. The email logs the account in as well once that address is VERIFIED (not before), unless it is already a login ID another account was granted. A changed email logs the account in only after it is verified too.
        password: string; // At least 6 characters and a maximum of 60 characters.
        name?: string;
        phone_number?: string; // Must be in "+0012341234" format.
        address?: string | {
            formatted: string;
            locality: string;
            region: string;
            postal_code: string;
            country: string;
        }; // OpenID Standard Claims object is also supported.
        gender?: string;
        birthdate?: string; // Must be in YYYY-MM-DD format
        picture?: string; // URL of the profile picture.
        profile?: string; // URL of the profile page.
        website?: string; // URL of the website.
        nickname?: string; // Nickname of the user.
        misc?: string; // Additional string value that can be used freely. Visible to the account owner, to admins and to the project owner.
        email_public?: boolean; // Default = false
        phone_number_public?: boolean; // Default = false
        address_public?: boolean; // Default = false
        gender_public?: boolean; // Default = false
        birthdate_public?: boolean; // Default = false
    },
    options?: {
        /**
         * When true, user is required to confirm their signup confirmation on first login. (Default = false).
         * When URL or relative path of the website is given, It will redirect the user after successful confirmation.
         * NOTE: Relative path will not work if the website is not hosted.
         */
        signup_confirmation?: boolean | string;

        /**
         * The newsletter the user is subscribed to once they confirm their e-mail, with no newsletter
         * confirmation e-mail of its own: 0 or 'public' (the public newsletter), 1 or 'authorized' or true
         * (Service Email), or the name of a named newsletter group of the service. Requires
         * 'signup_confirmation'; a user whose e-mail is never confirmed is never subscribed. (Default = false)
         */
        email_subscription?: boolean | number | string;

        /** When true, user is logged in soon as the signup process is sucessful.
         * Cannot use with 'signup_confirmation'. (Default = false)
         */
        login?: boolean;

        /**
         * Per-call e-mail template overrides.
         * Each value is the message_id of a template already uploaded to your project's
         * Automated Emails page. Overrides your project's template for this call only.
         * See [Automated Emails](/email/email-templates.md#overriding-the-template-for-a-single-call).
         */
        template?: {
            /**
             * message_id of the template to use for the signup confirmation e-mail.
             * 'signup_confirmation' must also be set, otherwise throws INVALID_PARAMETER.
             */
            signup_confirmation?: string;

            /** message_id of the template to use for the welcome e-mail. */
            welcome?: string;
        };
    }
): Promise<
    UserProfile |
    "SUCCESS: The account has been created. User's signup confirmation is required." |
    "SUCCESS: The account has been created.">
```

See [UserProfile](/api-reference/data-types/README.md#userprofile)

#### Errors
```ts
{
  code: 'EXISTS';
  message: "The account already exists.";
}
|
{
  code: 'EXISTS';
  message: 'E-mail "user@email.com" is already a login ID in this service.' | "The login ID is already used by another account in this service.";
  // 'E-mail': a signup without 'username' whose email is already the email login another account was GRANTED by verifying that address. The other: a 'username' that is such an address, which only an e-mail address such as "jane@email.com" can be.
}
|
{
  code: 'REQUEST_EXCEED';
  message: "Too many attempts. Please try again later.";
}
|
{
  code: 'CODE_DELIVERY_FAILURE';
  message: "Failed to deliver verification code.";
}
|
{
  code: 'INVALID_REQUEST';
  message: "Signup validation failed.";
}
|
{
  code: 'ERROR';
  message: "Failed to signup.";
}
```

A signup is refused when its login ID is already a login ID another account of the project was granted,
for example a signup without `username` using the verified email of an account that was created with a
username. A login ID an account holds without proof, such as an email login for an address it never
verified, refuses nothing: it is removed and the signup goes through.
A login ID another account was itself created with gives `The account already exists.` instead. A signup
with a `username` whose email is already another account's login ID is not refused: the account is
created and only its username logs it in. See
[When a login ID is already taken](/authentication/create-account.md#when-a-login-id-is-already-taken).

## resendSignupConfirmation

```ts
resendSignupConfirmation(): Promise<'SUCCESS: Signup confirmation e-mail has been sent.'>
```

#### Errors
```ts
{
  code: 'INVALID_REQUEST',
  message: 'Least one login attempt is required.'
}
```

## login

```ts
login(
    params: SubmitEvent | {
        username?: string; // The account's permanent login username, when it was created with one.
        email: string; // The account's current email, once it is verified, or the address the account was created with when it has no username. Required unless 'username' is given. An unverified address answers INCORRECT_USERNAME_OR_PASSWORD.
        password: string;
    }
): Promise<UserProfile>
```

See [UserProfile](/api-reference/data-types/README.md#userprofile)

#### Errors
```ts
{
  code: "SIGNUP_CONFIRMATION_NEEDED";
  message: "The account signup needs to be confirmed.";
}
|
{
  code: 'USER_IS_DISABLED';
  message: 'This account is disabled.';
}
|
{
  code: 'INCORRECT_USERNAME_OR_PASSWORD';
  message: 'Incorrect username or password.';
}
|
{
  code: 'MFA_REQUIRED'; // The password is correct and the account has two-step login on. Call verifyMFA() with the code from the authenticator app.
  message: 'A code from the authenticator app is required to sign in. Call verifyMFA() with the code.';
}
|
{
  code: 'REQUEST_EXCEED';
  message: 'Too many attempts. Please try again later.';
}
```

## verifyMFA

```ts
verifyMFA(
    params: SubmitEvent | {
        code: string; // The 6 digit code from the authenticator app.
    }
): Promise<UserProfile>
```

Finishes a login that [`login()`](#login) or [`openIdLogin()`](#openidlogin) rejected with `MFA_REQUIRED`. Call it on the same page within 3 minutes. See [Two-Step Login (MFA)](/authentication/mfa.md).

See [UserProfile](/api-reference/data-types/README.md#userprofile)

#### Errors
```ts
{
  code: 'INVALID_CODE'; // Can be retried with the next code.
  message: 'Incorrect authenticator code.' | 'This authenticator code was already used. Wait for the next code.';
}
|
{
  code: 'INVALID_REQUEST';
  message: 'No sign-in is waiting for an authenticator code. Call login() first.' | 'The sign-in has expired. Call login() again.';
}
|
{
  code: 'INVALID_PARAMETER';
  message: '"code" should be the 6 digit code from the authenticator app.';
}
|
{
  code: 'REQUEST_EXCEED';
  message: 'Too many attempts. Please try again later.';
}
```

## setupMFA

```ts
setupMFA(
    options?: {
        issuer?: string; // Name shown in the authenticator app. Default: the project name.
        account_name?: string; // Account label shown in the app. Default: the user's e-mail, or their user ID.
    }
): Promise<{
    secret: string; // The key as text, for typing into the app.
    uri: string; // otpauth:// link. Show it as a QR code to scan.
}>
```

Starts two-step login setup for the logged-in user. Follow it with [`enableMFA()`](#enablemfa). See [Turning it on](/authentication/mfa.md#turning-it-on).

## enableMFA

```ts
enableMFA(
    params: SubmitEvent | {
        code: string; // The 6 digit code the authenticator app shows after scanning.
        password?: string; // The account password. Given, the account is signed out on every other device; this one stays logged in.
    }
): Promise<'SUCCESS: MFA has been enabled.'>
```

Turns two-step login on after [`setupMFA()`](#setupmfa). With `password`, the account is also signed out on every other device and this one stays logged in (an account that already has two-step login on keeps its devices). See [Signing out other devices](/authentication/mfa.md#signing-out-other-devices).

#### Errors
```ts
{
  code: 'INVALID_CODE'; // Nothing changed. Can be retried with the next code.
  message: 'Incorrect authenticator code.';
}
|
{
  code: 'INCORRECT_USERNAME_OR_PASSWORD'; // Nothing changed.
  message: "The password is not this account's current password.";
}
|
{
  code: 'INVALID_REQUEST';
  message: 'This session was signed in with an OpenID provider and has no password to check. Turn on MFA without "password".'
    | 'Every session was signed out, but this one could not sign in again. MFA is still off: sign in and turn it on again.';
}
|
{
  code: 'INVALID_REQUEST';
  message: 'Call setupMFA() first.';
}
|
{
  code: 'INVALID_PARAMETER';
  message: '"code" should be the 6 digit code from the authenticator app.';
}
```

## disableMFA

```ts
disableMFA(
    params: SubmitEvent | {
        code?: string; // A current 6 digit code from the authenticator app. Required unless 'password' is given.
        password?: string; // The account password. Required unless 'code' is given.
    }
): Promise<'SUCCESS: MFA has been disabled.'>
```

Turns two-step login off for the logged-in user, after checking a current code from the authenticator app or the account's password. The password is checked without touching the current login. When both are given, the code is used. An account with two-step login off already answers `SUCCESS` without a check. The next login takes the password alone. See [Checking and turning it off](/authentication/mfa.md#checking-and-turning-it-off).

#### Errors
```ts
{
  code: 'INVALID_CODE'; // Two-step login stays on. Can be retried with the next code.
  message: 'Incorrect authenticator code.' | 'This authenticator code was already used. Wait for the next code.';
}
|
{
  code: 'INCORRECT_USERNAME_OR_PASSWORD'; // Two-step login stays on.
  message: "The password is not this account's current password.";
}
|
{
  code: 'INVALID_REQUEST'; // A password given in a session signed in with openIdLogin() (that session may also answer INCORRECT_USERNAME_OR_PASSWORD): give a code.
  message: 'This session was signed in with an OpenID provider and has no password to check. Give a current code from the authenticator app instead.';
}
|
{
  code: 'INVALID_PARAMETER';
  message: 'A current code from the authenticator app ("code") or the account password ("password") is required to turn off MFA.' | '"code" should be the 6 digit code from the authenticator app.';
}
|
{
  code: 'REQUEST_EXCEED';
  message: 'Too many attempts. Please try again later.';
}
```

## getMFAStatus

```ts
getMFAStatus(): Promise<{
    enabled: boolean; // true when the logged-in user has two-step login on.
}>
```

`setupMFA()`, `enableMFA()`, `disableMFA()` and `getMFAStatus()` need a logged-in user (`INVALID_REQUEST`: `User login is required.`) and refuse anonymous accounts (`INVALID_REQUEST`, message starting with `Anonymous accounts cannot`).

## getProfile

```ts
getProfile(
    options?: {
        /** When true, JWT token is refreshed before fetching the user attributes. (Default = false) */
        refreshToken?: boolean;
    }
): Promise<null | UserProfile>
```

Resolves `null` when no user is signed in. With `refreshToken: true` it also resolves `null`, instead of rejecting, when the refresh fails (for example with no network); the user may still be signed in, which `getProfile()` without the option tells.

See [UserProfile](/api-reference/data-types/README.md#userprofile)

## logout

```ts
logout(params?: { global: boolean; }): Promise<'SUCCESS: The user has been logged out.'>
```

On an anonymous session (see [anonymousLogin](#anonymouslogin)) `logout()` deletes the temporary account at once, then signs the page out. `global` has no effect on it.

## anonymousLogin

```ts
anonymousLogin(): Promise<UserProfile>
```

Signs the visitor in with a temporary anonymous account: no e-mail, no password, access group `1`, and `anonymous: true` on the profile.
The account lives while a page holds its session (the SDK sends a keep-alive every 10 minutes, and once when a page load restores the session) and is deleted 30 minutes after the last keep-alive, or at once on [`logout()`](#logout).
Resolves to the current profile when the page already holds an anonymous session.
See [Anonymous Login](/authentication/anonymous-login.md).

#### Errors
```ts
{
    code: "INVALID_REQUEST";
    message: "Anonymous login is not enabled for this project."; // The project owner has not turned on Anonymous Login in the project settings.
}
|
{
    code: "INVALID_REQUEST";
    message: "User limit exceeded."; // The project is at the user limit of its plan.
}
|
{
    code: "INVALID_REQUEST";
    message: "A user is already logged in. Log out first."; // A session of another account is held by the page.
}
```

An anonymous account cannot edit its profile, change or reset its password, verify an e-mail, subscribe to newsletters, or disable itself: those methods fail with `INVALID_REQUEST` and a message starting with `Anonymous accounts cannot`.

## verifyAnonymousSession

```ts
verifyAnonymousSession(): Promise<UserProfile | null>
```

Tells a page whether an anonymous session it restored on load still belongs to a live account.
A page load that restores an anonymous session from storage starts one keep-alive beat for it; the server may have deleted the account 30 minutes after the visitor last left, while the stored token itself has not expired.
This method waits for that beat and resolves with the current profile, or with `null` when the account is gone: the beat has already signed the page out, and the page can call [`anonymousLogin()`](#anonymouslogin) for a fresh account before it relies on the session, for example before [`connectRealtime()`](/api-reference/realtime/README.md#connectrealtime).
It forces no token refresh, so a deleted account does not set off a retry of a refresh that can never succeed.
For a signed-in or a signed-out session, where there is nothing anonymous to verify, it resolves with the current profile at once.
Available since 2.2.19. See [Anonymous Login](/authentication/anonymous-login.md#how-long-the-account-lives).

#### Errors

None. A deleted account is reported as `null`, not as an error.

## forgotPassword

```ts
forgotPassword(
    params: SubmitEvent | {
        email: string;
    },
    options?: {
        /**
         * Per-call e-mail template override.
         * See [Automated Emails](/email/email-templates.md#overriding-the-template-for-a-single-call).
         */
        template?: {
            /**
             * message_id of a forgot password template, one sent to the Forgot Password address, to use
             * for the e-mail carrying the password reset code. The code always comes by e-mail.
             */
            forgot_password?: string;
        };
    }
): Promise<'SUCCESS: Verification code has been sent.'>
```

#### Errors
```ts
{
    code: "NOT_EXISTS";
    message: "Username/client id combination not found."
}
|
{
    code: "INVALID_REQUEST";
    message: "User is disabled." | "User password cannot be reset in the current state."
}
|
{
    code: "REQUEST_EXCEED";
    message: "Attempt limit exceeded, please try after some time." | "Rate exceeded";
}
|
{
    code: "CODE_DELIVERY_FAILURE";
    message: "Unable to deliver code to user"
}
```

## resetPassword

```ts
resetPassword(
    params: SubmitEvent | {
        email: string;
        code: string | number;
        new_password: string; // At least 6 characters and a maximum of 60 characters.
    }
): Promise<'SUCCESS: New password has been set.'>
```

On an account that signs in with OpenID, the new password works next to OpenID sign-in only when the
reset code went to the e-mail the OpenID provider shares. Otherwise the account's existing sessions
stop being renewed, so the user signs in again, and on an app without record encryption the next
OpenID sign-in from 2.8.0 takes the account over again: that replaces the password and signs the
account out on every device. If the account's e-mail is not the one the provider shares, that
sign-in first asks to merge (`ACCOUNT_EXISTS`). On an app with record encryption, OpenID sign-in is
refused after a reset (usually with `ACCOUNT_EXISTS`, which `merge` does not get past) and the user
signs in with `login()` and the password. See
[Setting a Password of Their Own](/authentication/openid-login.md#setting-a-password-of-their-own).

## openIdLogin

```ts
openIdLogin(
    params: SubmitEvent | {
        token: string; // ID/Access token fetched from OpenID API service
        id: string; // OpenID Logger ID registered in the project page.
        merge?: boolean | string[] // When true, merges with the previous account whose original login ID matches this OpenID account's. When string[] is given, account is merged with the specified OpenID attribute values. Never matches through an email login alias. Merging replaces the account's password.

        /**
         * Per-call e-mail template override.
         * See [Automated Emails](/email/email-templates.md#overriding-the-template-for-a-single-call).
         */
        template?: {
            /** message_id of the template to use for the welcome e-mail, sent the first time this OpenID account is created. */
            welcome?: string;
        };
    }
): Promise<{
    userProfile: UserProfile;
    openid: { [attribute:string]: string };
}>
```

#### Errors
```ts
{
    code: "ACCOUNT_EXISTS";
    message: "The account already exists."; // This occurs when the user's OpenID unique ID has already been registered through a basic signup and 'merge' was not set. Ask the user, then call again with 'merge'. From 2.8.0 the server sends this error directly.
}
|
{
    code: "INVALID_REQUEST";
    message: "The account needs to be confirmed."; // This occurs when the account is already signed up and requires confirmation from the user
}
|
{
    code: "INVALID_REQUEST";
    message: "The OpenID sign-in could not be completed. Please try again."; // 2.8.0 and newer: the short-lived sign-in proof was refused or expired (it is valid for 5 minutes). Start the OpenID sign-in again.
}
|
{
    code: "INVALID_REQUEST";
    message: "The account changed during the OpenID sign-in. Please try again."; // 2.8.0 and newer: the account changed while the sign-in was being completed, for example a password reset finished at the same moment. Signing in again works.
}
|
{
    code: "INVALID_REQUEST";
    message: "This account signs in with its password and an authenticator app code. Sign in with the password."; // 2.8.0 and newer: the account has both a password of its own and an authenticator app (MFA) turned on.
}
|
{
    code: "INVALID_REQUEST";
    message: "The OpenID provider has not verified this e-mail."; // 2.8.0 and newer: the logger identifies users by e-mail (its Username Key is 'email') and the provider says the user's e-mail is not verified.
}
|
{
    code: "INVALID_REQUEST";
    message: "This account has its own password. Update the app to the latest Skapi SDK to sign in with OpenID, or sign in with the password."; // SDK 2.7.0 and older: the account holds a password of its own, set with a password reset. Also on an app with record encryption, when that reset code went to the e-mail the provider shared at an earlier 2.8.0 OpenID sign-in on an app without encryption. Sign in with login().
}
|
{
    code: "MFA_REQUIRED";
    message: "A code from the authenticator app is required to sign in. Call verifyMFA() with the code."; // The account has two-step login on. Call verifyMFA() with the code from the authenticator app.
}
|
{
    code: "EXISTS";
    message: "The login ID of this OpenID account is already used by another account."; // This occurs, with or without 'merge', when the OpenID login ID is the email login another account of the project was GRANTED by verifying that address, and in the rare case where an unproven email login on another account cannot be removed safely.
}
```

From 2.8.0 no password reaches the app: the server checks the provider's token and the account, and
the SDK signs in with a short-lived sign-in proof (valid for 5 minutes, for that one account) instead
of a password the server made for the account. The parameters and the return value are unchanged.
Accounts with an authenticator app, and apps created with the `encryption` option, keep the previous
sign-in, so an account with two-step login on still rejects with `MFA_REQUIRED` and
[`verifyMFA()`](#verifymfa) finishes it. Blocked, disabled and unconfirmed accounts are refused as
before. See [How openIdLogin() Signs the User In](/authentication/openid-login.md#how-openidlogin-signs-the-user-in).

Existing OpenID accounts, including ones created or merged by older SDKs, are moved to the new
sign-in on their first OpenID sign-in from 2.8.0. That one time, the account is signed out on its
other devices. An authenticator app the user set up stays on. Only an account taken over through a
merge, or one that was not proven to belong to the user, gets its authenticator app turned off. See
[Existing Accounts](/authentication/openid-login.md#existing-accounts).

With `merge`, the account's password is replaced, as before. From 2.8.0 the merge also signs the
account out on every device, turns off an authenticator app left on the account (the user can set one
up again once signed in), and if the account's e-mail is not the e-mail the OpenID provider shares,
that e-mail stops counting as verified (the user can verify it again once signed in). A new account created by an OpenID sign-in from 2.8.0
gets its e-mail marked verified only when the provider says the e-mail is verified, or does not say
otherwise. After a merge
the user can give the account a password of their own with a
[password reset](/authentication/openid-login.md#setting-a-password-of-their-own). That password
works next to OpenID sign-in only when the reset code went to the e-mail the OpenID provider shares.
Otherwise the account's existing sessions stop being renewed, so the user signs in again, and on an
app without record encryption the next OpenID sign-in takes the account over again: it replaces
that password and signs the account out on every device. On an app with record encryption, OpenID
sign-in is refused after the reset and the user signs in with the password.

`merge` matches an existing account by its original login identifier: the value it was created with,
its `username` if it has one, otherwise the email it signed up with. It never matches through an email
login alias. With a logger whose Username Key is `email`, that means:

- An account created without a `username` using that email is merged into, even if its email has been
  changed since.
- An account created with a `username` whose email is that address is **not** merged into.
- An account created without a `username` whose email was later changed to that address is **not**
  merged into either.

In the last two cases `openIdLogin()` never merges, because merging replaces the account's password and
must never act on an account that only answers to that email through its email login. What happens
instead depends on whether that account has **verified** the address:

- It has verified it, so the email login is one it was granted: `openIdLogin()` fails with the `EXISTS`
  error above, whether `merge` is set or not. The rare case where an unverified email login cannot be
  removed safely gives the same error.
- It has not verified it: that email login is removed, and a **new** OpenID account is created for the
  address, so two accounts of the project then carry the same email address. The other account keeps
  logging in with the login ID it was created with. The removal happens before signup restrictions are
  checked, so it stands even when the login is then refused because signup is off or the user limit is
  reached.

See [Login IDs](/admin/permissions.md#login-ids).