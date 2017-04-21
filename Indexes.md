# Indexes

Indexes are used to directly map input search values to the rows they can be found in to speed up the retrieval of rows. 
Thus, full column scans are no longer needed and the scan performance is greatly improved. On the downside, the index itself consumes additional memory and might require maintenance.

For Opossum, there are currently three index implementations available:

* [GroupKeyIndex](GroupKey-Index)
* [CompositeGroupKeyIndex](Composite-GroupKey-Index)
* [AdaptiveRadixTreeIndex](AdaptiveRadixTree-(ART)-Index)

They all implement the [BaseIndex-interface](base-index).

A more detailed description of each index and the BaseIndex can be found on the respective wiki-page linked above.

## General Design Decisions
All current index-implementations as well as the BaseIndex-interface were built under certain constraints and assumptions that we decided on before doing any implementation. These decisions were made to align the Indexes to the Opossum-design and to make them as efficient as possible.


1.  *Indexes are created per Chunk*: An index is not created for a whole table but always for one chunk, since all operations in Opossum happen per chunk as well.

2.  *Indexes are immutable*: Once created, Indexes are never altered. This greatly simplifies the use of Indexes since no maintenance is necessary. Furthermore, this assumption aligns well with the first decision, since completed chunks in Opossum are by design immutable as well. This means that Indexes can be created on any chunk except for the last, incomplete chunk and they automatically do not have to care about updating themselves since the underlying chunks cannot be updated as well.

3.  *Indexes are only built on DictionaryColumns*: This decision only applies for the current index-implementations to simplify the development but is not necessarily a permanent one. The BaseIndex-interface is generalized to also support other types of [BaseColumns](https://gitlab.hpi.de/OpossumDB/OpossumDB/blob/develop/src/lib/storage/base_column.hpp). However, it has to be kept in mind that in the current implementation of Opossum, only the DictionaryColumn guarantees to be immutable and is thus in line with the first two restrictions. If Indexes are also built on e.g. ValueColumns, it has to be kept in mind that ValueColumns can be altered which would invalidate the index and is not handled.

## Index Comparison

All three index implementations have strength and weaknesses which are outlined below for a quick overview:

| GroupKeyIndex                                   | CompositeGroupKeyIndex           | ART-Index                                                                |
| ---------------------------------------- | ------------------------------------ | ------------------------------------------------------ |
| **+** Fastest creation                         | **-** Slow creation                       | **-** Slow creation                                                 |
| **-** Only works on a single column | **+** Works on multiple columns | **-** Currently only works on a single column       |
| **-** Only works on DictCols             | **-** Only works on DictCols        | **+** Easy to adapt to also handle ValueColumns  |
|                                                            |                                                       | **-** Slower when query-value is not in the chunk |
