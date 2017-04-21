# CompositeGroupKey-Index

The CompositeGroupKey-Index works on an arbitrary number of dictionary compressed column, but is closely related to the [GroupKeyIndex](group-key-index) in its internal workings.

 It uses three structures:
 *  A **position list** containing record positions (ie ChunkOffsets)
 * A **sorted store** containing all unique concatenated keys of the input columns
 * An **offset list** storing where the positions for a certain concatenated key start at in the position list

Two exemplary input attribute vector might look like this:

| (i) | Attribute Vector 1 | Attribute Vector  2| 
| :----------: | :------ | :------------ | 
| 0       | 4   | 1|
| 1       | 2   | 2|
| 2       | 3   | 4| 
| 3       | 2   | 2| 
| 4       | 0   | 3| 
| 5       | 1   | 2|
| 6       | 1   | 0 | 
| 7       | 5   | 1 |

Then, the internal structures of the CompositeGroupKeyIndex would look like this:

| (i) | Concatenated Key (sorted) | Offset | Position | 
| :----------: | :------ | :------------ | :--------- | 
| 0       | 03   | 0| 4      |
| 1       | 10  | 1| 6     |
| 2       | 12 | 2| 5      |
| 3       | 22   | 3| 1      | 
| 4       | 34  | 5| 3     |
| 5       | 41  | 6| 2      |
| 6       | 51   | 7|  0    | 
| 7       |   | |    7  |

How to read this:

*  The 0th-row means: The position for the concatenated key "03" (i.e. the search values resulted in a valueID of 0 for the first value and the valueID 3 for the second value) can be found at the 0th, i.e. first position, in the index postings. I.e. "03" can be found at i = 4 in the attribute vectors.

* The 3rd (and 4th) row means: The position for the concatenated key "22" can be found from i = 3 to i = 4 the index postings. I.e. "22" can be found at i = 1 and 3 in the attribute vectors.

In OpossumDB, valueIDs can have a variable length depending on how many values have to be stored in the respective attribute vector. This means that the composited keys can be of variable length as well. To account for that, we implemented a VariableLengthKey. Its implementation and further details can be found [here](https://gitlab.hpi.de/OpossumDB/OpossumDB/blob/develop/src/lib/storage/index/group_key/variable_length_key.hpp).

## Sources

The CompositeGroupKeyIndex is based on the paper [Composite Group-Keys: Space-efficient Indexing of Multiple Columns for
Compressed In-Memory Column Stores](http://imdm.ws/2014/papers/faust.pdf).

The implementing .hpp-file for OpossumDB can be found [here](https://gitlab.hpi.de/OpossumDB/OpossumDB/blob/develop/src/lib/storage/index/group_key/group_key_index.hpp). We extended the paper's implementation by adding the possibility to save non-unique keys as well.