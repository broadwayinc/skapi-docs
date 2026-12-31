# Table Information

Skapi tracks all tables in your database.
Use [`getTables()`](/api-reference/database/README.md#gettables) to retrieve table names, record counts, table sizes, and when a table last changed.

You can fetch the full table list like this:

```js
skapi.getTables().then(response => {
    console.log(response); // List of all tables in the database
});
```

Called with no argument, or with an empty query object, [`getTables()`](/api-reference/database/README.md#gettables) returns **every** table in the project.
That is how you list everything: give no `table`, and give no `condition`.

### Who can read table information

Anyone can read table information, signed in or not: the listing is served to any caller that knows the project ID. What the answer contains depends on who asks:

Table **names** are never filtered: the response carries every table in the project, whatever access group the records inside it live in.
The per access group record counters are filtered to the caller:

| Counter | Who receives it |
| --- | --- |
| `number_of_records_in_access_group_public` | Everyone, signed in or not. |
| `number_of_records_in_access_group_authorized`, and every numbered group up to the caller's own | A signed in user, up to and including their own access group. |
| `number_of_records_in_access_group_private`, `number_of_records_in_access_group_admin` | Admins and the project owner. |

`number_of_records` and `size` are **not** filtered.
Both are totals over every access group in the table, so `number_of_records` is normally larger than the counters you can see add up to.

### When a table last changed

`last_updated` is the time, as a 13 digit timestamp, when a record in the table was last added, edited, moved to another access group, or deleted.
It lets you keep data you fetched and fetch again only when something changed:

```js
let table = (await skapi.getTables({ table: 'my_collection' })).list[0];

if (!table.last_updated || table.last_updated > lastFetched) {
    // something changed since: fetch the records again
}
```

It counts changes in every access group, like `number_of_records` and `size`, and everyone who can read those can read it.
It follows a change within a few seconds, so when you compare it with your own time, allow for a minute.
A table that has not changed since December 31, 2026 has no `last_updated` until its next change.

### Querying tables

To retrieve information for a specific table, pass an existing table name:

```js
skapi.getTables({
    table: 'my_collection',
}).then(response => {
    console.log(response.list);
    // [{
    //     table: 'my_collection';
    //     number_of_records: string;
    //     size: number;
    //     last_updated?: number;
    //     number_of_records_in_access_group_public?: number;
    //     number_of_records_in_access_group_private?: number;
    //     number_of_records_in_access_group_authorized?: number;
    //     number_of_records_in_access_group_admin?: number;
    //     number_of_records_in_access_group_xx?: number; // for other access groups
    // }]
})
```

No `condition` is given here, and an omitted `condition` is an **exact** match on the table name.
This returns the table named `my_collection` and nothing else.

You can also query table names using `condition`.

```js
skapi.getTables({
    table: 'C',
    condition: '>'
}).then(response => {
    console.log(response); // Table names starting from 'C'
})
```

In this example, `condition` is set to `>` and `table` is set to `C`.
This returns table names that come after `C` in lexicographic order, such as `Cc`, `D`, `E`, and `F`.

To fetch table names that start with a prefix, set `condition` to `>=`:

```js
skapi.getTables({
    table: 'my_',
    condition: '>='
}).then(response => {
    console.log(response); // Table names starting from 'my_' (for example, 'my_collection')
})
```

While you are exploring and do not know the exact spelling, pass `>=` rather than omitting `condition`.
It is a prefix search, so it also surfaces related entries: in real data a table name very often carries a leading name shared with the rest of its data set, such as a source or dataset prefix, so `my_collection` and `my_collection_archive` are only found together by the prefix.
An exact match finds one spelling and silently misses its siblings.
When you already know the exact name, omitting `condition` is the exact match you want.

To fetch table names that **end with** a value, set `condition` to `<=`:

```js
skapi.getTables({
    table: '_archive',
    condition: '<='
}).then(response => {
    console.log(response); // Table names ending with '_archive' (for example, 'my_collection_archive')
})
```

An 'ends with' search reads each table name from its last character backwards, and the results come back in that order. `fetchOptions.ascending` still applies, but it orders by that reversed reading rather than by the table name itself, so sort the returned list yourself if you need it ordered by name.

So there are six ways the call can land:

- no argument, or an empty query object: every table in the project.
- `table` alone: an exact match on that name.
- `table` with `condition: '>='`: every table name starting with that value.
- `table` with `condition: '<='`: every table name ending with that value.
- `table` as an empty string: rejected with `"table" should not be empty.`
- `condition` with no `table`: rejected with `"table" is required for condition.`

```js
skapi.getTables({ table: '' });            // Error: "table" should not be empty.
skapi.getTables({ condition: '>=' });      // Error: "table" is required for condition.
```

Condition-based table search is useful when you need to check whether a table already exists before uploading data.

For more detailed information on all the parameters and options available with the [`getTables()`](/api-reference/database/README.md#gettables) method, 
please refer to the API Reference below:

### [`getTables(query, fetchOptions?): Promise<DatabaseResponse<Table>>`](/api-reference/database/README.md#gettables)
