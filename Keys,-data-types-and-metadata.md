## Keys
Keys are considered the unique ID of a value and are interpreted as any ASCII string with a maximum length of 255. The forbidden character is a space.

## Data types
Rapto works with three fundamental data types: `integer`, `decimal`, and `string`. They are restricted for efficiency, generalization, and minimalist reasons.
`Integer` and `decimal` are efficiently incrementable and decrementable numeric values and are the equivalent of 64-bit int and 64-bit float. As for `string`, it can contain an ASCII string for text or complex data to be deserialized externally. The maximum size is 2^32, approximately 4 GiB.

## Metadata
The metadata associated with the key are the fundamental `last-access` and `access-times`, which respectively measure the `last-access` in µs timestamps, while `access-times` measures the number of times the key is accessed. Other data, such as IDLE time, can be obtained from queries.
The choice of these 2 fundamental metadata is to minimize the overhead in frequent key interactions.


