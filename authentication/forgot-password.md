
# Forgot password

When the user forgets their password, they can request a verification code to reset their password.

:::warning
If the user's email is not verified, they will not be able to receive a verification code and may lose access to their account permanently.
The reset code is always sent by email.

It is recommended to encourage users to verify their email addresses.
For more info on email verification, see [E-Mail Verification](/user-account/email-verification.md).
:::

:::info
Resetting the password does not turn off [two-step login](/authentication/mfa.md). A user who lost their authenticator app needs an admin to turn it off with [`disableUserMFA()`](/admin/account.md#turning-off-a-user-s-mfa).
:::

:::info OpenID users
A user who signed up through an OpenID provider can set a password of their own the same way, with the account's e-mail. The password works next to OpenID sign-in only when the reset code went to the e-mail the OpenID provider shares, and the app needs Skapi SDK 2.8.0 or newer for that. Otherwise the account's existing sessions stop being renewed, so the user signs in again, and on an app without record encryption the next OpenID sign-in from 2.8.0 takes the account over again: that replaces the password and signs the account out on every device. On an app with record encryption, OpenID sign-in is refused after a reset and the user signs in with the password. See [Setting a Password of Their Own](/authentication/openid-login.md#setting-a-password-of-their-own).
:::

## Step 1: Request Verification Code

Use the [`forgotPassword()`](/api-reference/authentication/README.md#forgotpassword) method to request a verification code.

In this example, the [`forgotPassword()`](/api-reference/authentication/README.md#forgotpassword) method is called with the user's email as a parameter.

The user will receive an email containing a verification code that they can use to reset their password.

:::code-group

```html [Form]
<form onsubmit="skapi.forgotPassword(event).then(res => {
    console.log(res) // SUCCESS: Verification code has been sent.
})">
    <input type="email" name="email" placeholder="E-Mail" required>
    <input type="submit" value="Request Verification Code">
</form>
```

```js [JS]
skapi.forgotPassword({email: 'someone@gmail.com'}).then(res=>{
  // User receives an e-mail with a verification code.
  // SUCCESS: Verification code has been sent.
  console.log(res);
});

```
:::

For more detailed information on all the parameters and options available with the [`forgotPassword()`](/api-reference/authentication/README.md#forgotpassword) method, 
please refer to the API Reference below:

### [`forgotPassword(params, options?): Promise<'SUCCESS: Verification code has been sent.'>`](/api-reference/authentication/README.md#forgotpassword)

::: info
Due to security reasons, [`forgotPassword()`](/api-reference/authentication/README.md#forgotpassword) will not tell the user whether the email exists.
:::

The code comes in the **Forgot Password E-Mail**, a template of its own, separate from the verification email. You can customize it on the **Forgot password** tab of the `Automated Emails` page; until you do, Skapi sends its built-in default, the subject `[${service_name}] Password reset code` with the body `Your password reset code is ${code}`.

For more info on email templates, see [E-Mail Templates](/email/email-templates.md).

To use a different template for one call instead of the one set for your project, pass the
`message_id` of a forgot password template in `options.template.forgot_password`. For more info, see
[Overriding the template for a single call](/email/email-templates.md#overriding-the-template-for-a-single-call).

## Step 2: Reset Password

The user will receive an email containing a verification code. After the user receives the verification code, they can use the [`resetPassword()`](/api-reference/authentication/README.md#resetpassword) method to reset their password.

The [`resetPassword()`](/api-reference/authentication/README.md#resetpassword) method is called with the user's email, the verification code received via email, and the new password.

Upon successful password reset, the user's account password will be set to the new password provided.

:::code-group

```html [Form]
<form onsubmit="skapi.resetPassword(event).then(res => {
    console.log(res); // SUCCESS: New password has been set.
})">
    <input type="email" name="email" placeholder="E-Mail" required><br>
    <input type="text" name="code" placeholder="Verification Code" required><br>
    <input type="password" name="new_password" placeholder="New Password" required><br>
    <input type="submit" value="Change Password">
</form>
```

```js [JS]
skapi.resetPassword({
  email: 'someone@gmail.com', 
  code: '123456', // code sent to user's registered email address
  new_password: 'new_password' // The password should be at least 6 characters and 60 characters maximum.
}).then(res => {
  console.log(res);
  // SUCCESS: New password has been set.
});
```
:::

A password reset signs the account out on **every other device**: each one is signed out the
next time it refreshes its login (within a day at most). If the project uses
[client-side encryption](/database/encryption.md#encryption-recovery-codes), a reset
also leaves the user's encrypted private data locked unless they saved their encryption
recovery code.
After the reset they sign in with the new password and pass that password with the code to
[`unlockEncryptionWithRecoveryCode()`](/database/encryption.md#using-it-after-a-forgotten-password).
The password is checked first: one that is not the account's current password is refused with
`INCORRECT_USERNAME_OR_PASSWORD` and nothing changes.
This is needed once, and it is the same for accounts that sign in with OpenID (how they sign in
after a reset is in [Setting a Password of Their Own](/authentication/openid-login.md#setting-a-password-of-their-own)). A password change while signed in
([`changePassword()`](/api-reference/user/README.md#changepassword)) never needs the code. If the
user lost the code, a new one can be made with `regenerateEncryptionRecoveryCode()` on any device
where they are still signed in and unlocked. Do it before the reset: a reset signs every other
device out within a day. See [When the recovery code is needed](/database/encryption.md#when-the-recovery-code-is-needed).

For more detailed information on all the parameters and options available with the [`resetPassword()`](/api-reference/authentication/README.md#resetpassword) method, 
please refer to the API Reference below:

### [`resetPassword(params): Promise<'SUCCESS: New password has been set.'>`](/api-reference/authentication/README.md#resetpassword)