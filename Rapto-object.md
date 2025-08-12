An object is considered the key-value interface with its related metadata.

## Key
Key are considered the unique ID of a value and are interpreted as any ASCII string with a maximum length of 255. The forbidden character is a space.

## Field types
Rapto works with three fundamental field types: `integer`, `decimal`, and `string`. <ins>They are restricted for efficiency, generalization, and minimalist reasons.</ins>

`integer` and `decimal` were chosen for reasons of computational performance and query response speed. <br>
`string` instead is used for ASCII strings or more complex data to serialize.

| Rapto field type |          Data type          |           Size limit           |
|:-----------------|:---------------------------:|:------------------------------:|
| `integer`        | 64-bit signed int           | -2^63 to 2^63-1                |
| `decimal`        | 64-bit floating point       | IEEE-754 FP64 limits           |
| `string`         | Array of 8-bit unsigned int | Max len of 2^32, approx. 4 GiB |

## Metadata
The metadata associated with the key are the fundamental `last-access` and `access-times`. <br>
Other data, such as IDLE time, can be obtained from queries. The choice of these 2 fundamental metadata is to minimize the overhead in frequent key interactions.

| Metadata     | Query command name |            Information             |
|--------------|:------------------:|:----------------------------------:|
| last access  | `LAST`             | Last access to key in µs timestamp |
| access times | `FREQ`             | Quantity of access to key          |