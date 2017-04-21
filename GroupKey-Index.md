# GroupKey-Index

The GroupKeyIndex works on a single dictionary compressed column. It uses two structures:
* A **postings-list** containing record positions (i.e. ChunkOffsets) in the attribute vector and
* An **index offset**, mapping value-IDs to offsets in the postings-list
 
An example structure along with the corresponding dictionary column might look like this:

| (i)        | Attribute Vector | Dictionary   | Index Offset | Index Postings |
| ---------- | ---------------- | ------------ | ------------ | -------------- |
| 0          | 4                | apple        | 0            | 4              | 
| 1          | 2                | charlie      | 1            | 5              | 
| 2          | 3                | delta        | 3            | 6              | 
| 3          | 2                | frank        | 5            | 1              | 
| 4          | 0                | hotel        | 6            | 3              | 
| 5          | 1                | inbox        | 7            | 2              | 
| 6          | 1                |              |              | 0              | 
| 7          | 5                |              |              | 7              | 

How to read this:

*  The 0th-row means: The position for the value "apple" (with the valueID 0) can be found at the 0th, i.e. first position, in the index postings. I.e. "apple" can be found at i = 4 in the attribute vector.

* The 2nd (until 4th) row means: The position for the value "delta" (with the valueID 3) can be found from i = 3 until i = 5 in the index postings. I.e. "delta" can be found at i =1 and 3 in the attribute vector.  

* The 5th (until 7th) row means: The position for the value "inbox" (with the valueID 5) can be found from i = 7 up to the end in the index postings. I.e. "inbox" can be found at i = 7 in the attribute vector.

This is also how the index looks up values internally: Given a search value, the corresponding valueID is retrieved from the underlying DictionaryColumn. Then the value in the index offset at the position = valueID is looked up. This value tells us where in the index postings we start reading the resulting ChunkOffsets. To know where to stop reading, we search for the value in the index offset at the position = valueID + 1, i.e. the upper-bound of the search value. 

In Opossum, this means we first request the lower-bound on the index for a certain search value, we thus retrieve the iterator pointing to the corresponding position in the index postings, and iterate forward until we reach the upper-bound on the index for this search value.

## Sources

The GroupKeyIndex is based on the paper [Fast Lookups for In-Memory Column Stores: Group-Key Indices, Lookup and Maintenance](https://www.researchgate.net/publication/267425399_Fast_Lookups_for_In-Memory_Column_Stores_Group-Key_Indices_Lookup_and_Maintenance).

The implementing .hpp-file for OpossumDB can be found [here](https://gitlab.hpi.de/OpossumDB/OpossumDB/blob/develop/src/lib/storage/index/group_key/group_key_index.hpp).