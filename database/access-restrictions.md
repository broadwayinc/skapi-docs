
# Access Restrictions

Skapi database allows you to set access restrictions on records. This allows you to control who can access your records.

A table is always written as an object with its `name` and its `access_group`. The `access_group` sets who can access
the records.

The following values can be set for `table.access_group`:

- Number 0 to 99: Integer from 0 to 99 can be set to define the access level.
- `private`: Only the uploader of the record will have access.
- `*`: Shorthand for `private`. The SDK converts it to `private` before the request is sent.
- `public`: Everyone can read the record, including visitors who are not signed in. (Equivalent to number 0)
- `authorized`: Only users who are signed in to your project can read the record. (Equivalent to number 1)
- `admin`: The record will only be accessible to admins (access groups `90` ~ `99`) and the project owner. (Equivalent to number 99)


::: tip
Users can only access records that have an access group that is the same or a lower number than the access group defined in their user profile.

Admins (access groups `90` ~ `99`) and the project owner are the exception: they query and upload records in **every** access group, including `admin` (`99`). Fetching a single record by its `record_id` is stricter for admins in access groups `90` ~ `98`: a record in a higher access group than their own is refused with `No access to the record.` Admins in access group `99` and the project owner reach any record. Private records are off limits to all of them. See [Admin Permissions](/admin/permissions.md#records).

The user profile's access group is set by the project owner, and by admins with [`grantAccess()`](/api-reference/admin/README.md#grantaccess), up to their own access group and only on accounts below their own. See [Granting an access group](/admin/permissions.md#granting-an-access-group).
:::

::: tip
A user cannot upload a record with `access_group` set to a higher level than their own access level, unless the record references a record the user was granted private access to with [`grantPrivateRecordAccess()`](/api-reference/database/README.md#grantprivateaccess). Even then the record can go no higher than the referenced record's own access group. Being able to read the referenced record, or having uploaded it, is not enough: a reference to a `public` record lets no record above the user's own access group, and neither does a reference to a private record. Admins and the project owner can upload to any access group.

A record above the user's access group with no reference is refused with `User has no access to this group.`, and one whose reference does not qualify with `User has no access to this group. A record above your access group must reference a record you were granted, and stay at or below that record's access group.` (or, when the referenced record is private, `User has no access to this group. A private record lends no access group: a record that references it can be at most your own access group, or private.`) The same check runs on every update of such a record, also when the update does not send `reference` again: once the user holds no grant on the referenced record, they can update the record only by moving it to an access group up to their own.

You can read more about [referencing records](/database/referencing.md).
:::

::: warning
Anonymous (unsigned) users can only create records with `access_group` set to `public`.
:::

## Reading public records without signing in

**Anyone can read public records with [`getRecords()`](/api-reference/database/README.md#getrecords), signed in or not.** A visitor who opens your page needs no account and no login call:

```js
const skapi = new Skapi('project_id');

// nobody is signed in
skapi.getRecords({
    table: { name: 'posts', access_group: 'public' }
}).then(response => {
    console.log(response.list); // the public records of 'posts'
});
```

Use `public` for what every visitor should see: blog posts, product lists, a game's ranking. Records in any other access group are refused to a visitor who is not signed in:

| `access_group` | Visitor who is not signed in | Signed-in user |
|---|---|---|
| `public` (`0`) | **Can read** | Can read |
| `authorized` (`1`) | Refused | Can read |
| `2` ~ `98` | Refused | Can read with the same access group or a higher one |
| `admin` (`99`) | Refused | Admins and the project owner only |
| `private` | Refused | The uploader, and the users it was shared with |

::: warning
Public means public. Anyone who knows your project ID can read every public record in full, also without your page. Never save personal or secret data in a public record: use `private` or another access group.
:::

A visitor who signs in with [`anonymousLogin()`](/authentication/anonymous-login.md) has a temporary account and counts as a signed-in user in access group `1`, so `authorized` records are readable too.

Reading and writing are separate. Whether a visitor who is not signed in can **save** public records is decided by the **Prevent Anonymous** switch in your project settings, and that switch does not change who can read.

::: tip
skapi-js before 2.9.5 could refuse a visitor who was not signed in with the code `REQUIRE_LOGIN`. Update the SDK if you see it.
:::

## Table and access group

A table means one table in one access group, so `getRecords()` and `deleteRecords()` take both together:

```js
await skapi.getRecords({ table: { name: 'notes', access_group: 'public' } });  // public records of 'notes'
await skapi.getRecords({ table: { name: 'notes', access_group: 1 } });         // its 'authorized' records
await skapi.getRecords({ table: { name: 'notes' } });                          // refused: "table.access_group" is required
```

A delete works the same way: `deleteRecords({ table: { name: 'notes', access_group: 'public' } })` deletes your
public records in `notes`, and the records the table holds in any other access group are left where they are.

To read what references a record across every table and access group, send `reference` without `table`. Which calls
need a table at all is in [What a query needs](/database/fetch.md#what-a-query-needs).

::: warning
On an **update**, `postRecord(data, { record_id, table: { name: 'notes' } })` leaves the record in the access group it
is already in: the group is filled back in from the stored record, so an update never has to repeat it. To **move** a
record between groups, name the group you want: `table: { name: 'notes', access_group: 'private' }`. Moving a record in
or out of `'private'` is not a metadata change, see [Encrypting Private Record Data](/database/encryption.md). When a
record is **created**, an `access_group` left out means `public`.
:::

## Creating Record With Access Restrictions

Here's an example that demonstrates uploading record with `authorized` level access:

```js
let data = {
    myData: "Only for authorized users"
};

let config = {
    table: {
        name: 'ForAuthorizedUsers',
        access_group: 'authorized'
    }
};

skapi.postRecord(data, config).then(record => {
    console.log(record); // Only the logged users will have access this record.
});
```


## Fetching Records with Access Restrictions

In order to fetch records with `access_group` that is not `public`, you need to specify the `access_group` you are trying to fetch from. In this example, we are trying to fetch records from the "ForAuthorizedUsers" table with `authorized` access.

```js
let config = {
    table: {
        name: 'ForAuthorizedUsers',
        access_group: 'authorized'
    }
};

skapi.getRecords(config)
    .then(response => {
        // response
        /**
         * endOfList: true,
         * list: [
         *  {
         *      data: { myData: "Only for authorized users" },
         *      table: { name: 'ForAuthorizedUsers', access_group: 'authorized' },
         *      ...
         *  }, ...
         * ],
         * startKey: 'end',
         * ...
         */
    });
```

## Private Records

Private records are only accessible to the uploader of the record.

A private record that references another record is also readable by the users with private access to that record: its uploader, and the users it is shared with. This does not depend on the referenced record's access group, so a public record opens none of the private records attached to it.
A [`getRecords({ reference })` without `table`](/database/referencing.md#fetching-every-record-that-references-a-record) follows the same rule: the user who uploaded the referenced record, and the users it was shared with, get every record that references it (every access group, private and subscription records included); anyone else gets access groups `0` up to their own, no private records, and only the subscription records they uploaded.

The project owner and admins read a private record's data only on the same terms as any other user. See [Private records](/admin/permissions.md#private-records).

The example below demonstrates uploading a private record:

```js
let data = {
    myData: "My private data"
};

let config = {
    table: {
        name: 'PrivateCollection',
        access_group: 'private'
    }
};

skapi.postRecord(data, config).then(record => {
    console.log(record); // Only the uploader will be able to access this record.
});
```

Then, if someone else tries to fetch the record, they will get an error:

```js
let config = {
    record_id: 'record_id_of_the_private_record'
};

skapi.getRecords(config)
    .catch(err=>alert(err.message)); // User has no private access.
```

## Grant Private Access

Users can grant private access of their record to other users by using the [`grantPrivateRecordAccess(params)`](/api-reference/database/README.md#grantprivateaccess) method.

```js
skapi.grantPrivateRecordAccess({
    record_id: 'record_id_of_the_private_record',
    user_id: 'user_id_to_grant_access'
})
```

When the user is granted access to the record, they will be able to fetch the record either if it's private or even if it has higher access group than the user.

Access granted users can also see all the records that is referencing this record at all access groups including private records.

You can read more about [referencing records](/database/referencing.md).

### Private access keys

To read a private record or its files, the granted user's skapi-js holds a **private access key** for that record. The server hands one out when the user reads the record, and `getFile()` requests one for the record's files. The server checks the key without a database lookup, which keeps reads fast.

A user whose access to a private record comes from the record it references gets the key through that reference: the server gives it only when the private record references that record directly (one level, as in [Private Records](#private-records)), and the user uploaded that record or was granted private access to it. A grant on the private record itself is enough too.

A private access key is valid for **1 hour**. skapi-js renews it on its own: a key that has expired, or will within a minute, is replaced with a fresh one the next time it is needed. You do not need to handle keys yourself.

## Remove Private Access

Users can remove access of their private record from other users by using the [`removePrivateRecordAccess(params)`](/api-reference/database/README.md#removeprivateaccess) method.

Admins (access groups `90` ~ `99`) can remove private access from any record in the project, not only their own.
On an [encrypted](/database/encryption.md) record this stops the user from fetching it, but only the record's uploader can re-encrypt it, so a copy the user already holds stays readable to them.

```js
skapi.removePrivateRecordAccess({
    record_id: 'record_id_of_the_private_record',
    user_id: 'user_id_to_remove_access'
})
```

The user cannot get a new private access key for the record after this. A key they already hold keeps working until it expires, so they lose access to the record and its files **within 1 hour** at most (see [Private access keys](#private-access-keys)).

## Changing the Access Group Clears Private Access

Moving a record **into or out of** the `private` access group removes **every private access
grant on it**.

| Change | Grants |
| --- | --- |
| `private` to any other group | **cleared** |
| any other group to `private` | **cleared** |
| between two non-private groups | untouched |
| no access group change | untouched |

`private` is the only access group where a grant means *"this named user may read this one
record"*. In every other group a grant only widens what an already-qualifying user may do,
such as reading a record above their own access level or seeing the records referencing it,
so those grants stay meaningful and are left alone.

Leaving them in place on the way **out** of `private` would keep an access model the record
no longer uses. Leaving them in place on the way **back in** would silently re-grant users
the owner never re-approved.

```js
// shared with a colleague
await skapi.grantPrivateRecordAccess({ record_id, user_id: 'colleague_user_id' });

// this clears that grant, and so would moving it back to 'private' afterwards
await skapi.postRecord(undefined, {
    record_id,
    table: { name: 'my_collection', access_group: 'authorized' }
});
```

:::warning
The grants are gone, not suspended. If those users should still have access after the
change, grant them again.
:::

This is handled server side, so it applies to every project.

## Only the Owner Can Cross the Private Boundary

A record can only be moved **into or out of** `private` by **the user who owns it**.

Nobody else can change anything on a user's private record either, subscription settings
included, or attach and delete its files. This holds for the project owner and admin accounts
too.

The two refusals below are what the project owner and admin accounts get, because they are the
only other accounts allowed to update another user's record at all (on a read-only record, admins
in access groups `90` ~ `98` get `Record is read only.` first). Any other user is refused
before either check, for a private record or not, with:

```ts
{
    code: "INVALID_REQUEST";
    message: "User has no access to update this record.";
}
```

A request from the project owner or an admin account that sets `table.access_group` of a user's
private record to any other group, moving it out of `private`, is refused with:

```ts
{
    code: "INVALID_REQUEST";
    message: "User has no access to change the private access of the record.";
}
```

From the project owner or an admin account, any other change to that record, including a
request that keeps it in `private` or changes only its subscription settings, and moving another
user's record into `private`, are refused with:

```ts
{
    code: "INVALID_REQUEST";
    message: "Only the owner of a record can move it into or out of the private access group.";
}
```

The reason is that `private` is the only access group whose contents may be
[end-to-end encrypted](/database/encryption.md). Nobody but the owner holds the key, so a
different account moving the record across that line would either seal it under a key the
owner does not have, or publish bytes that nobody can decrypt. Both destroy the record while
reporting success, and neither is recoverable.

The rule is enforced whether or not encryption is enabled, so that a project cannot enable
it later and discover its records were already stranded.

On another user's non-private record, the project owner and admins in access group `99` can
change the data and the other settings, including moving it between any two non-private
access groups and changing its subscription settings. The project owner cannot make it
read-only. Admins in access groups `90` ~ `98` can change none of its data or settings
except its subscription settings. Files are a separate right: the project owner and every admin
(access groups `90` ~ `99`) can attach files to it and delete its files, see [Files on
Records of Other Users](/database/handling-files.md#files-on-records-of-other-users).
On a record posted by an anonymous user, subscription settings can only be kept or turned
off. See [Admin Permissions](/admin/permissions.md#updating-another-user-s-record) and
[Subscription](/database/subscription.md#who-can-change-subscription-settings).

## Allowing Others to Grant Private Access to Others

By default, The owner of the record has access to grant private access of the uploaded record to others.

The owner of the record can also allow other granted users to grant private access of the uploaded record to others.

When uploading a record, if the uploader set `source.allow_granted_to_grant_others` to `true` users with private access to the record can grant access to other users as well.

```js
skapi.postRecord(null, {
    table: {
        name: 'record_can_be_granted',
        access_group: 'private'
    },
    source: {
        allow_granted_to_grant_others: true
    }
}).then(r=>{
    // now other users with an private access can also grant private access to the record (r) to others.
})
```


## Listing Private Access Grants

You can list records or users that have been granted private access using the [`listPrivateRecordAccess(params, fetchOptions)`](/api-reference/database/README.md#listprivaterecordaccess) method.

:::warning IMPORTANT
Provide either `record_id` or `user_id` (at least one is required).
:::

```js
skapi.listPrivateRecordAccess({
    // Optional: one or both of these fields
    record_id: 'record_can_be_granted',
    user_id: 'user_id_to_check_granted'
}).then(res => {
    // Response shape:
    // {
    //   list: [
    //     { user_id: 'xxxx-xxxx...', record_id: 'record_id_123' },
    //     ...
    //   ],
    //   ...
    // }
})
```

Only users with access to the data can list. With `record_id`, the list is open to the record's uploader, the users it was shared with, the users with private access to the record it references (they uploaded that record or it was shared with them), and the project owner and admins in access group `99`. With `user_id` alone, it is open to that user, the project owner and admins in access group `99`. A user can always list their own grants. Anyone else, admins in access groups `90` ~ `98` included, is refused with the error below, which does not say whether the record exists:

```ts
{
    code: "INVALID_REQUEST";
    message: "User has no access to list the private access of this record.";
}
|
{
    code: "INVALID_REQUEST";
    // user_id without record_id, naming another user
    message: "User has no access to list the private access of this user.";
}
```
