## Potential Statistics

### Number of Tuples in a Table
#### Complexity
As of now, the value is calculated by summing up the size of all chunks in a given table. Retrieving the size of a chunk has constant complexity (`std::vector::size()`), therefore the complexity of calculating it for the whole table is linear to the number of chunks in the table.  
For intermediate results the optimizer needs some way to annotate the estimated result size of a temporary table. This can be done in an internal data structure.

#### Applications
The number of tuples in a table is probably both the most basic and most important statistic to gather. We believe it to be required for virtually all estimations in the optimizer.

### Number of NULL Values in a Column
#### Description
Once Opossum can natively handle [NULL values #13](https://github.com/hyrise/zweirise/issues/13), statistics about how many NULL values there are in a column can be helpful.

#### Complexity
There are two options for having the exact number of NULL values in a column. The first option would be to scan the table on-demand. The second option would be to update a counter on every modifying query, i.e. inserts, updates, and deletes. While the complexity of the first option is prohibitive, the second option also comes with significant overhead.  
Alternatively, the count could be estimated. One way would be to sample when to count on modifying queries, e.g. only on every n-th query. Another way would be to scan a part of the table. Those values could be used to extrapolate the count.

#### Applications
The count of NULL values is most prominently subtracted from the cardinality of the table, to only estimate cardinality based on actual values in the column.

### Number of Distinct Values in a Column
#### Description
Estimating or inferring the number of distinct values in a column.  
As of now, we do not have a concept of uniqueness of a column in Opossum. If that is the case at some point, those columns would not need that statistic as the optimizer could infer that the number is equal to the cardinality of the table, minus the number of null values of that column.

#### Complexity
The number of distinct values in dictionary columns is the equal to the size of the dictionary, which can be determined in constant time (`std::vector::size()`).  
In the case of value columns, the challenges are similar as for estimating the number of NULL values. Accurate statistics could only be determined by modifying a set for all values of a column on every modifying query. Additionally, in that case a delete operation would imply an additional table scan to check if the value is still present in another tuple. Alternatively, the statistics could be in form of a complete histogram, which would not require a table scan on delete statements. It would, however, be more expensive both in terms of memory consumption and CPU costs.

#### Applications