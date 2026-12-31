
# Tags

Tags are additional metadata that can be associated with a record. They provide extra search criteria for more detailed queries, either on their own or in combination with indexes. Unlike indexes, tags cannot be queried with conditional operators.
The number of records is also tracked for each tag name.

To add tags to a record, you can use the `config.tags` parameter in the [`postRecord()`](/api-reference/database/README.md#postrecord) method.
This parameter accepts a string or an array of strings or string with comma separated values, allowing you to add multiple tags to a single record.

## Adding Tags to a Record

Here's an example of how to add tags to a record:

```js
let record = {
    title: "Dukkha",
    artist: "Asian Spice House",
    tracks: 7
};

let config = {
    table: {name: 'Albums', access_group: 'public'},
    index: {
        name: "year",
        value: 2023
    },
    tags: ['Indie', 'Experimental']
}

skapi.postRecord(record, config);
```

:::danger
Tag validation rules:

- Maximum length: 64 characters per tag
- Must not be empty
- Must not include control characters or sentinel `􏿿`
:::

## Querying Records by Tag

You can also utilize tags in your queries.

Example below lists albums released after 2020, that have the tag 'Experimental'.

```js
skapi.getRecords({
    table: {name: 'Albums', access_group: 'public'},
    index: {
        name: "year",
        value: 2020,
        condition: '>'
    },
    tag: 'Experimental'
}).then(response=>{
    // List of albums released after 2020, that have the tag 'Experimental'.
    console.log(response.list);
});
```

The `tag` in a record query is matched **exactly**, and no condition widens it: the prefix search described below belongs to [`getTags()`](/api-reference/database/README.md#gettags), not to [`getRecords()`](/api-reference/database/README.md#getrecords).
When one thing has been tagged more than one way, `Experimental` and `Experimental Rock` for example, a query on one of those spellings returns only that spelling's records and reports its count as though it were the whole set.
List the spellings first with `getTags({ table, tag, condition: '>=' })`, then query each one and merge the results yourself.

A record's tags are indexed in the background, a moment after the record is posted or updated. Until then a query by tag can miss a record that has just been given the tag, and can meet a record that has just lost it: that record is left out of the answer. So a page can hold fewer records than `limit`, even none, while `endOfList` is `false`. Keep reading with `startKey` while `endOfList` is `false`, and to take one record with a tag, read with a `limit` such as `20` and use `list[0]`, not `limit: 1`.

:::tip
To query multiple tags simultaneously, you can make multiple API calls and await them all at once in Javascript Promise.all().
Then you may sort the data as you wish.

Following Example below shows fetching albums with the tag 'Experimental' OR 'Indie'
:::

```js
let experimental = skapi.getRecords({
    table: {name: 'Albums', access_group: 'public'},
    tag: 'Experimental'
})

let indie = skapi.getRecords({
    table: {name: 'Albums', access_group: 'public'},
    tag: 'Indie'
});

Promise.all([experimental, indie]).then(res=>{
    let experimental = res[0].list;
    let indie = res[1].list;

    let or_list = {};
    for(let r of experimental) or_list[r.record_id] = r;
    for(let r of indie) or_list[r.record_id] = r;

    // 'Experimental' OR 'Indie' in { [record_id]: record } format.
    console.log(or_list);
})
```

## Fetching Tag Information

You can fetch all tags used in a table with [`getTags()`](/api-reference/database/README.md#gettags).

```js
skapi.getTags({
    table: 'MyTable'
}).then(response=>{
    console.log(response); // List of all tags in table named 'MyTable'
})
```

This call gives no `condition`, and that is what makes it a listing.
When only `table` is given, the omitted `condition` defaults to `>=`, a prefix search on the tag name, and with no `tag` to prefix it matches every tag in that table.

When **both** `table` and `tag` are given and `condition` is omitted, the default is an **exact** match on the tag instead.

Calling `getTags()` with no argument at all, or with an empty query object, returns every tag in the project, ordered by record count, descending.
That is the widest listing there is:

```js
skapi.getTags().then(response=>{
    console.log(response); // Every tag in the project, most used tag first
})
```

Set `ascending: true` in the fetch options to list the least used tags first:

```js
skapi.getTags({}, { ascending: true }).then(response=>{
    console.log(response); // Every tag in the project, least used tag first
})
```

Given only a `tag` and no `table`, the tag is matched **exactly** across the whole project, so the call finds that tag in every table that uses it:

```js
skapi.getTags({
    tag: 'Experimental'
}).then(response=>{
    console.log(response); // The tag 'Experimental', in every table it appears in
})
```

So the combinations are:

- neither `table` nor `tag`: every tag in the project, ordered by record count, descending (ascending with `ascending: true`).
- `table` alone: every tag in that table.
- `tag` alone: that tag across all tables.
- `table` and `tag`: an exact match on that tag in that table.
- `table`, `tag` and `condition: '>='`: every tag in that table whose name starts with the value.
- `table`, `tag` and `condition: '<='`: every tag in that table whose name ends with the value.
- `tag` and `condition: '>='`, with no `table`: every tag whose name starts with the value, in every table.
- `tag` and `condition: '<='`, with no `table`: every tag whose name ends with the value, in every table.
- `condition` with neither `table` nor `tag`: rejected with `"table" or "tag" is required for condition.`

```js
skapi.getTags({ condition: '>=' }); // Error: "table" or "tag" is required for condition.
```

### Who can read tag information

`getTags()` lists the tags of the records whose access group the caller may read, and counts those records only:

| Caller | Tags listed |
| --- | --- |
| Not signed in | Tags of `public` records. |
| Signed in | Tags of records in every access group up to the user's own, and of the `private` records the user may read: their own and those shared with them. |
| Admin (access group 90 to 99) | Tags of records in every numbered access group, and of the `private` records the admin may read. |
| The project owner | Every tag, everyone's `private` records included. |

Private records that can only be read through a record they reference are not counted, and records for [subscribers](/database/subscription.html) only for admins and the project owner.

Each tag comes with one counter per access group, so you know which group to ask [`getRecords()`](/api-reference/database/README.md#getrecords) for:

```js
skapi.getTags({ table: 'MyTable', tag: 'Rock' }).then(response => {
    console.log(response.list[0]);
    // {
    //     table: 'MyTable',
    //     tag: 'Rock',
    //     number_of_records: 6,
    //     number_of_records_in_access_group_public: 3,
    //     number_of_records_in_access_group_authorized: 2,
    //     number_of_records_in_access_group_private: 1 // your own, and shared with you
    // }
})
```

`number_of_records` is the sum of the counters. A group without records with that tag has no counter. Other groups are named by their two digits, such as `number_of_records_in_access_group_05`, and group `99` is `number_of_records_in_access_group_admin`.

:::warning
Table names and unique IDs are **not** filtered this way. Do not put anything sensitive in one.
:::

For more detailed information on all the parameters and options available with the [`getTags()`](/api-reference/database/README.md#gettags) method, 
please refer to the API Reference below:

### [`getTags(query, fetchOptions?): Promise<DatabaseResponse<Tag>>`](/api-reference/database/README.md#gettags)

### Querying tags

You can also query tags that meets the `condition`.

```js
skapi.getTags({
    table: 'MyTable',
    tag: 'A',
    condition: '>'
}).then(response=>{
    console.log(response); // List of all tags starting from 'A' in table named 'MyTable'
})
```

In this example, the condition property is set to `>`, and `tag` is set to `A`.  This query will return the tag names that come after tag 'A' in lexicographic order, such as 'Ab', 'B', 'C', 'D' and so on.

To list only the tags whose name **starts with** 'A', set `condition` to `>=`, which is a prefix search.

While you are exploring and do not know the exact spelling, pass `>=`.
Because it is a prefix search it surfaces related entries: in real data a tag very often carries a leading name shared with the rest of its data set, a series name for example, or an entity recorded once plainly and once with a parenthesised alias, such as a tag `Asian Spice House` and a tag `Asian Spice House (alias)`.
An exact match finds one spelling and silently misses its siblings, while the prefix finds the whole family.
When you already know the exact name, give both `table` and `tag` and omit `condition`: that is the exact match you want.

To list the tags whose name **ends with** a value, set `condition` to `<=`:

```js
skapi.getTags({
    table: 'MyTable',
    tag: 'Rock',
    condition: '<='
}).then(response=>{
    console.log(response); // Tags of 'MyTable' ending with 'Rock', such as 'Rock', 'PunkRock' and 'IndieRock'
})
```

Leave `table` out to search every table at once, with `>=` as well as with `<=`: the call then returns the tags that start or end with the value, in each table they appear in.

An 'ends with' search reads each tag from its last character backwards, and the results come back in that order. `fetchOptions.ascending` still applies, but it orders by that reversed reading rather than by the tag itself, so sort the returned list yourself if you need it ordered by tag.
