
# Indexing

When uploading records, you can set additional indexing options in the `index` property.
Indexing lets you categorize records and search for specific values using conditions or value ranges.
Indexed values are also tracked by their sum, average, and the number of records for each index name.
The `index` object consists of the index's `name`, used for indexing, and its corresponding `value`, which is searchable.

## Configuring Indexing for Records

For example, let's consider a table of music albums. You can create an index for the `name` "year" and its corresponding `value` as the release year. This can be set when uploading/updating a record.

This enables searching for music albums by release year when quering records.

```js
let album = {
    title: "Getz/Gilberto",
    artist: "Stan Getz, João Gilberto",
    tracks: 10
};

let config = {
    table: {name: "Albums", access_group: "public"},
    index: {
        name: "year",
        value: 1964
    }
};

skapi.postRecord(album, config);
```


## Querying with Index

Once indexed record is uploaded, you can fetch records based on the "year" in the "Albums" table.

```js
skapi.getRecords({
    table: {name: "Albums", access_group: "public"},
    index: {
        name: "year",
        value: 1964
    }
}).then(response => {
    console.log(response.list); // List of albums released on year 1964.
});
```


## Querying Index with Conditions

You can broaden your search by using the `condition` parameter within the `index` parameter.

```js
skapi.getRecords({
    table: {name: "Albums", access_group: "public"},
    index: {
        name: "year",
        value: 1960,
        condition: '>' // Greater than given value
    }
}).then(response => {
    console.log(response.list); // List of albums released after the year 1960.
});
```

The index value can be of type `number`, `string`, or `boolean`.

When the index value type is `number` or `boolean`, conditions work as they do with numbers. `<=` on a `number` or `boolean` value is still a plain 'lesser or equal' comparison; only `string` values get the 'ends with' behavior described below.

When the index value type is `string`, `>` and `<` will search for strings that are higher or lower in the lexicographical order, respectively.
`>=` (more than or equal to) acts as a 'starts with' operation when searching for string values.
`<=` (less than or equal to) acts as an 'ends with' operation when searching for string values.

The `condition` parameter takes the following string values:

- `>`: Greater than the given value.
- `>=`: Greater or equal to the given value. When the value is `string`, it works as 'starts with' condition.
- `=`: Equal to the given value. (default)
- `<`: Lesser than the given value.
- `<=`: Lesser or equal to the given value. When the value is `string`, it works as 'ends with' condition.

### Ends with (string values)

When the index value is a `string`, use `condition: '<='` to fetch every record whose index value **ends with** the given value:

```js
// posted with index { name: 'title', value: 'Getz/Gilberto' }
skapi.getRecords({
    table: {name: 'Albums', access_group: 'public'},
    index: {
        name: 'title',
        value: 'Gilberto',
        condition: '<=' // Ends with "Gilberto"
    }
}).then(response => {
    console.log(response.list); // Albums whose "title" index value ends with 'Gilberto'
});
```

To end-with-match the leaf value of a compound (dot-delimited) index name, see [Ends with on the value of a compound index](#ends-with-on-the-value-of-a-compound-index).

An 'ends with' search reads the index value from its last character backwards, and the results come back in that order. `fetchOptions.ascending` still applies, but it orders by that reversed reading rather than by the index value itself, so sort the returned list yourself if you need it ordered by value.

:::tip
'ends with' is served by a separate suffix index, which is written whenever a record's index value is written. A record whose index value was written before that suffix index existed is matched once its index value, table, tags, or reference changes. The `=`, `>`, `>=`, and `<` conditions are not affected.
:::


:::warning
When querying an index with conditions, it will only return records with the same value type.

ex) '2' and 2 are different values.
:::

:::danger
`index.name` (custom) rules:

- Maximum length: 128 characters
- Must not be empty
- Must not start with `$` (reserved namespace)
- Must not include control characters or sentinel `􏿿`

Reserved names are limited to: `$uploaded`, `$updated`, `$referenced_count`, `$user_id`.

`index.value` (string) rules:

- Maximum length: 256 characters
- Must not be empty: the server refuses an empty string
- Control characters and sentinel `􏿿` are not allowed

`index.value` (number) rules:

- Range: `-4503599627370496` to `4503599627370496` (plus or minus 2<sup>52</sup>), both ends included. A number outside the range is refused with `INVALID_PARAMETER`.
- Decimals are allowed, negative ones included. A number keeps the precision of a JavaScript number, about 15 to 17 significant digits in total, so the larger the whole part, the fewer decimals survive. Between 2<sup>51</sup> and 2<sup>52</sup> only `.5` is left, and at 2<sup>52</sup> none.
- `NaN` and `Infinity` are not allowed.
- To index something larger, such as an ID with more than 15 digits, use a string. A string is sorted as text: fill numbers up with zeros to the same length if their order matters.

The limits of a number, with skapi-js:

| Value | Result |
| --- | --- |
| `4503599627370496`, `-4503599627370496` | Saved. The highest and lowest number. |
| `4503599627370497`, `Number.MAX_SAFE_INTEGER`, `1e21` | Refused with `INVALID_PARAMETER`. |
| `4503599627370495.5` | Saved with its `.5`. |
| `4503599627370495.7` | JavaScript itself makes it `4503599627370495.5`. |
| `0.1`, `1 / 3`, `1e-7`, `5e-324` | Saved with every digit JavaScript has. |

`total_number` and `average_number` of [`getIndexes()`](/api-reference/database/README.md#getindexes) are not bound by this range: the server adds up exactly, to 18 decimals. A total above `9007199254740991` loses its last digits when JavaScript reads it.
:::

:::warning Negative decimals before skapi-js 2.2.22
A negative number with decimals, like `-1.2`, was stored in a form that sorted and read back wrong until October 28, 2026. The server stores it correctly now and saved values of `-1` and below were repaired, but skapi-js older than 2.2.22 reads the corrected form wrong (`-1.2` as `-2.8`). Use skapi-js 2.2.22 or later. A value between `-1` and `0` saved before the fix lost its minus sign and cannot be repaired: save that record again.
:::


## Query Index with Range

In addition to conditions, you can also retrieve records based on a range of values in the index.
To do so, specify the `range` parameter in the `index` object within the [`getRecords()`](/api-reference/database/README.md#getrecords) method.

For example, consider the following scenario:

```js
skapi.getRecords({
    table: {name: "Albums", access_group: "public"},
    index: {
        name: "year",
        value: 1960,
        range: 1970
    }
}).then(response => {
    console.log(response.list); // List of albums released from 1960 to 1970.
});
```

In the example above, the [`getRecords()`](/api-reference/database/README.md#getrecords) method will retrieve all records in the "Albums" table that have a "year" index value between 1960 and 1970 (inclusive).

:::warning
- When using the `range` parameter, the `value` and `range` parameter values should be same type of data.
- The `range` and `condition` parameter cannot be used simultaneously.
:::


## Query Index with Reserved Keywords

Skapi has reserved a few keywords to help with querying your records. 
The reserved keywords are:

- `$uploaded`: Fetches the timestamp(13 digits millisecond format) at which the record was created.
  
- `$updated`: Fetches the timestamp(13 digits millisecond format) at which the record was last updated.
  
- `$referenced_count`: Fetch by the number of records that are [referencing](/database/referencing.md) the record. This can be useful if you need a query like: 'Post that has the most comments'
  
- `$user_id`: Fetches list of record uploaded by given user ID.

With the exception of `$user_id`, all of these reserved keywords can be queried with `condition` and `range` just like any other index values. `$user_id` cannot be queried with condition or range.


## Querying Index with Reserved Keywords
For example, let's query records created after 2021:

```js
skapi.getRecords({
    table: {name: "Albums", access_group: "public"},
    index: {
        name: '$uploaded',
        value: 1609459200000, // this timestamp is 2021 January 1,
        condition: '>'
    }
}).then(response => {
    console.log(response.list); // List of albums uploaded after 2021.
});
 
```

## Compound Index Names

When posting records, you can use compound index names to have more control over querying the records.
This makes it more flexible to search and retrieve records.

### Uploading a Record with a compound index name

In the example below, we are uploading a record with a compound index name:

```js
let album_data = {
    title: "Dukkha",
    tracks: 7
};

skapi.postRecord(album_data, {
    table: {name: 'Albums', access_group: 'public'},
    index: {
        name: 'Band.AsianSpiceHouse.year',
        value: 2023
    }
})
```

In this example, we have created a compound index name by joining the artist type, artist name, and "year" with a period.
The `value` of this index can only be searched when using the full index name (Band.AsianSpiceHouse.year).

### Querying child level compound index names

When compound index name is used, you can also query records by artist type(Band), artist name(AsianSpiceHouse), or release year(2023).

For example, you can query all albums performed by a **'Band'** using the following code:

```js
skapi.getRecords({
    table: {name: 'Albums', access_group: 'public'},
    index: {
        name: 'Band.',
        value: '',
        condition: '>' // More than
    }
}).then(response=>{
    console.log(response.list); // All albums by "Band" type artists.
})
```

Notice `index.name` value includes a period at the end: **'Band.'**.

This allows you to query the child index name of the compound index name as a `string` value.
Since the `index.value` is an empty string and the condition is set to "more than",
this will retrieve all records where the index name begins with **'Band.'**.

The next example shows how you can query albums by artist name.

```js
skapi.getRecords({
    table: {name: 'Albums', access_group: 'public'},
    index: {
        name: 'Band.',
        value: 'Asian',
        condition: '>=' // Starts with
    }
}).then(response=>{
    console.log(response.list); // All albums by "Band" with band name starting with 'Asian'
})
```

In this example, the `value` of the index is set to "Asian" and the `condition` is set to "more than or equal".
This allows you to query all artist names starting with "Asian" where the index `name` begins with "Band."

Just as `>=` matches the child name from the **start**, `<=` matches it from the **end**. Use `condition: '<='` to query all albums whose band name **ends with** a value:

```js
skapi.getRecords({
    table: {name: 'Albums', access_group: 'public'},
    index: {
        name: 'Band.',
        value: 'House',
        condition: '<=' // Ends with
    }
}).then(response=>{
    console.log(response.list); // All albums by "Band" with band name ending with 'House'
})
```

Here the index `name` begins with "Band." and the `value` is "House", so this returns every band whose name ends with "House" (for example, "AsianSpiceHouse" or "SpiceHouse"), but not "HouseOfPain". Only the name segment immediately after "Band." is matched.

The same availability note applies here as for a plain string index. See [Ends with (string values)](#ends-with-string-values).


### Querying with full compound index name

Finally, you can query the band Asian Spice House albums by release year as follows:

```js
skapi.getRecords({
    table: {name: 'Albums', access_group: 'public'},
    index: {
        name: 'Band.AsianSpiceHouse.year',
        value: 2010,
        condition: '>'
    }
}).then(response=>{
    console.log(response.list); // All albums by Asian Spice House released after 2010.
})
```

:::warning
When querying the child index names from the compound index, you need to specify the index respecting the hierarchy of the compound index name. 

From the example above, you cannot simply use **'Band.year'** as an index name to query by the year values.
You must provide the full **'Band.AsianSpiceHouse.year'** as an index name if you want to query the actual value of the index.
:::

### Ends with on the value of a compound index

The `Band.` query above ends-with-matches the child **name** segment. To instead end-with-match the leaf **value** under a compound index, pass the **full** compound name (no trailing period) together with a string value and `condition: '<='`:

```js
// posted with index { name: 'Band.AsianSpiceHouse.title', value: 'Dukkha (Live)' }
skapi.getRecords({
    table: {name: 'Albums', access_group: 'public'},
    index: {
        name: 'Band.AsianSpiceHouse.title', // full compound name (no trailing period)
        value: '(Live)',                     // ends-with matches the leaf value
        condition: '<=' // Ends with
    }
}).then(response=>{
    console.log(response.list); // Albums whose title value ends with '(Live)'
})
```

So with a compound index name, the position of the period decides what `<=` matches:

- a **trailing** period (`Band.`) ends-with-matches the next **name** segment, whatever the type of the leaf value;
- the **full** name (`Band.AsianSpiceHouse.title`) ends-with-matches the leaf **value**, and only when that value is a `string`. A compound index whose leaf value is a `number` or `boolean` still compares with a plain 'lesser or equal'.

## Fetching Index Information

Skapi tracks the index information in each table. You can fetch the index information using the [`getIndexes()`](/api-reference/database/README.md#getindexes) method.

Index information is useful when you want to list all index names used in a table or find out the total number of the records indexed to that index name or average/total value of the index values.

The index information includes:

- `average_number`: The average of the number type values.
- `total_number`: The total sum of the number values.
- `number_count`: The total number of records with number as the index value.
- `average_bool`: The rate of true values for booleans.
- `total_bool`: The total number of true values for booleans.
- `boolean_count`: The total number of records with boolean as the index value.
- `string_count`: The total number of records with string as the index value.
- `index`: The name of the index. (`index_name` is only valid as an `order.by` key.)


For example, let say we have a table called "VoteBoard" that lets user upload records with a compound index name such as "Vote.Beer".
The index value will be boolean.
```js
skapi.postRecord(null, {
    table: {name: 'VoteBoard', access_group: 'public'},
    index: {
        name: 'Vote.Beer',
        value: true // or false
    }
})
```

Then you can fetch information about the **"Vote.Beer"** index in the **"VoteBoard"** table to find out the rating of **"Vote.Beer"**.

```js
skapi.getIndexes({
    table: 'VoteBoard', // Table name
    index: 'Vote.Beer' // index name
}).then(response => {
    console.log(response.list[0]); // index information of "Vote.Beer"
});
```

The `index` parameter decides how much of the table comes back:

- `index` omitted: a prefix listing of **every** index in the table.
- `index` with no trailing period, as in the example above: an **exact** match on that index name.
- `index` ending in a period: a prefix listing of the children of that compound index. `'Vote.'` lists `Vote.Beer`, `Vote.Wine`, and so on.

So to list everything, give the table and nothing else:

```js
skapi.getIndexes({
    table: 'VoteBoard'
}).then(response => {
    console.log(response.list); // Every index in the "VoteBoard" table
});
```

Leave out `table` to search the indexes of every table. The result has one entry for each table that has the index, each with its own `table` and numbers:

```js
skapi.getIndexes({ index: 'Vote.Beer' }).then(response => {
    console.log(response.list); // "Vote.Beer" of every table that has it
});

skapi.getIndexes({ index: 'Vote.' }); // What is nested under "Vote", in every table

skapi.getIndexes(); // Every index of every table
```

[`getIndexes()`](/api-reference/database/README.md#getindexes) has no top level `condition`.
The only condition it accepts is `order.condition`, described in [Querying index value](#querying-index-value) below.

### Index information by access group

`getIndexes()` counts the records the caller may read, and lists the index names those records have:

| Caller | Records counted |
| --- | --- |
| Not signed in | `public` records. |
| Signed in | Records in every access group up to the user's own, and the `private` records the user may read: their own and those shared with them. |
| Admin (access group 90 to 99) | Records in every numbered access group, and the `private` records the admin may read. |
| The project owner | Every record, everyone's `private` records included. |

Records for [subscribers](/database/subscription.html) are counted only for admins and the project owner, and private records that can only be read through a record they reference are not counted.

The numbers of an index are over all of these records. `access_groups` has the same numbers for each access group, so you know which group to ask [`getRecords()`](/api-reference/database/README.md#getrecords) for:

```js
skapi.getIndexes({ table: 'MyTable', index: 'Year' }).then(response => {
    console.log(response.list[0]);
    // {
    //     table: 'MyTable',
    //     index: 'Year',
    //     number_of_records: 3,
    //     number_count: 3,
    //     total_number: 6030,
    //     average_number: 2010,
    //     access_groups: {
    //         public: { number_of_records: 2, number_count: 2, total_number: 4010, average_number: 2005 },
    //         private: { number_of_records: 1, number_count: 1, total_number: 2020, average_number: 2020 }
    //     }
    // }
})
```

The groups are named `public`, `authorized`, `admin` and `private`, and the others by their two digits, such as `'05'`. A group without records with that index is left out.

For more detailed information on all the parameters and options available with the [`getIndexes()`](/api-reference/database/README.md#getindexes) method, 
please refer to the API Reference below:

### [`getIndexes(query, fetchOptions?): Promise<DatabaseResponse<Index>>`](/api-reference/database/README.md#getindexes)

### Querying index value

Suppose you want to list all the indexes in a table and order them in a specific order.
Maybe there is multiple indexes such as "Vote.Beer", "Vote.Wine", "Vote.Coffee" and so on.
And you may want to know the rating of each index and order them by the rating.
In that case, you can use the `order.by` parameter in the `query`.

Example below lists all indexes under the compound index `Vote.` in the **"VoteBoard"** table ordered by `average_bool` from highest value:

:::warning
`order.by` only works on the values under the index name.
If your index name is a [compound index name](#compound-index-names),
You should declare the parent index of your child compound index name.

For example, if you expect to get the index `Vote.Beer` from ordering `average_bool`, you should declare the parent index `Vote.` in the `index` parameter.
:::

```js
let config = {
    ascending: false
};

let query = {
    table: 'VoteBoard',
    index: 'Vote.',
    order: {
        by: 'average_bool'
    }
};

skapi.getIndexes(query, config).then(response => {
    console.log(response.list); // List of indexes ordered from high votes.
});
```

Note that in the `config` object, the `ascending` value is set to `false`.

So the list will be ordered in *descending* order from highest votes to lower votes.

For example, to list all indexes under "Vote." that has higher votes then 50% and order them by `average_bool`, you can do the following:

```js
let config = {
    ascending: false
};

let query = {
    table: 'VoteBoard',
    index: 'Vote.',
    order: {
        by: 'average_bool',
        value: 0.5,
        condition: '>'
    }
};

skapi.getIndexes(query, config).then(response => {
    console.log(response.list); // List of votes that rates higher then 50%, ordered from high votes.
});
```

`order.condition` **requires** `order.value`: a query that sets `order.condition` without `order.value` is rejected.
When `order.value` is given and `order.condition` is omitted, the value is matched **exactly**.
With `order.by` alone and no `order.value`, nothing is matched at all: the whole partition comes back, ordered by that attribute, as in the `average_bool` example above.

### Searching index names

When you are looking for an index by name rather than listing every one, order by `index_name`.
`order.value` is then a piece of the name, and `order.condition` decides how it is matched:

| `order.condition` | Result |
| --- | --- |
| Omitted, with an `order.value` | The index whose name is exactly the value. |
| `>=` | Names that **start with** the value. |
| `<=` | Names that **end with** the value. |
| `>` | Names that come after the value, in character order. |
| `<` | Names that come before the value, in character order. |
| Omitted, with no `order.value` | Every index name, ordered by name. |

The search covers the whole table, or the children of a compound index when you give its parent in `index`.

Pass `>=` instead of a bare value to search from the start of the name:

```js
skapi.getIndexes({
    table: 'VoteBoard',
    order: {
        by: 'index_name',
        value: 'Vote',
        condition: '>=' // Starts with
    }
}).then(response => {
    console.log(response.list); // Indexes of "VoteBoard" whose name starts with 'Vote'
});
```

A bare `order.value` is an exact match on the name, and in real data an index name very often carries a leading name shared with the rest of its data set, such as a source or dataset prefix or a series name.
The exact match finds one spelling and silently misses its siblings, while the prefix finds the whole family.

Pass `<=` to search from the end of the name:

```js
skapi.getIndexes({
    table: 'VoteBoard',
    index: 'Vote.',
    order: {
        by: 'index_name',
        value: 'er',
        condition: '<=' // Ends with
    }
}).then(response => {
    console.log(response.list); // "Vote.Beer", "Vote.Water", and so on
});
```

'Ends with' matches one segment of a [compound index name](#compound-index-names): the one right under `index`, or the first segment of the name when `index` is omitted.
Here `index` is "Vote." and the value is "er", so "Vote.Beer" and "Vote.Water" are returned and "Vote.Wine" is not.
Names nested under a match come back with it: "Vote.Beer.Lager" is returned as well, the same way a `>=` search for "Vote.B" returns it.

An 'ends with' search reads each name segment from its last character backwards, and the results come back in that order. `fetchOptions.ascending` still applies, but it orders by that reversed reading rather than by the name itself, so sort the returned list yourself if you need it ordered by name.
