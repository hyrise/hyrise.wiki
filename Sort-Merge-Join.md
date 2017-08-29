# Joins / Sort Merge Joins
One of the most used operations in a database system is to aggregate data from two different tables. This is called a Join. Since they are both used quite often and expensive to compute, there are sophisticated algorithms which are worth to have a look at.

In general there are sort-based joins and hash-based joins. This document shall focus on the first.

## Interface
Before starting with the Sort Merge Join implementation itself, let’s have a brief look at the provided interface, which is common for every Join in Opossum. It takes two operators, a left and a right one. The output of an Opossum operator is a new Table object, which in most cases references existing columns. Apart from the input tables the interface also defines the join columns, as well as the comparison operator such as =, !=, >, >=, <, or <=. The last parameter is the join mode (e.g. Inner, Left/Right Outer, ..). The mode is relevant if you want to output either only matches (Inner Join) or all rows from the left input with their respective matches, adding NULL values if there is no match (Left Outer Join).


    Join(
       const std::shared_ptr<AbstractOperator> left,
       const std::shared_ptr<AbstractOperator> right,
       optional<std::pair<std::string, std::string> > column_names,
       const std::string &op,
       const JoinMode mode);

# Sort Merge Join
Generally, sort-based joins consist of two core phases: the sort phase and the merge phase. In the sort phase, both of the input tables are sorted by the same sorting metric and order. In the merge phase, the join output is produced by going through both sorted input tables and finding equal values. In order to find matching values, an interleaved linear scan on both tables is performed. The sorting phase is considered to be the most expensive phase from a performance perspective. 


## Phases

### Materialization Phase
At first, it is necessary to copy the actual values from the input tables into a temporary data structure for sorting. There are multiple reasons for this. First, the sort-merge-join disturbs the order of the input tables during the sorting. However, the input tables are considered to be constant and not modifiable by the join operator. Second, there are multiple ways to store data in OpossumDB. The data can be stored in either value columns, dictionary columns or reference columns. Reference columns do not contain the actual data, but hold a reference to the actual value in another table. In order to be able to uniformly access all input data, we need to materialize all data beforehand. During materialization we can utilise the fact that most of the data is going to be stored in dictionary columns. Because dictionary columns are stored in a sorted manner, we can materialize the data in an already sorted order without any additional costs. The sortedness of the chunks can later be exploited by recognizing that the partitioned data is going to be partially sorted. Each chunk can be materialized independently and in parallel.

### Partitioning Phase

For the partitioning phase we use two different partitioning methods. The reason for this is that we have different requirements for the output of the partitioning for different join-cases. For the equi-join case it is important, that the same values are placed in the same partitions and that the partitions are individually sorted. However, sortedness between the different partitions is not required. 

### Radix Partitioning ###

For the equi case we use radix partitioning on the n least significant bits of every value. We use the least significant bits instead of the most significant bits because it less likely to result in a skewed partitioning. For real-world data, lower values are much more likely to appear than higher values. Therefore partitioning on the most significant bits would result in most partitions being empty.

### Range Partitioning ###

For the non-equi case (<, <=, >, >=) we use range partitioning. This guarantees complete sortedness, even between the partitions, which is required for the merge phase for the non-equi case. Range Partitioning partitions the data into a specified amount of partitions. The respective values ranges for each partition are determined by sampling the input chunk values. Finally, each value is moved into it's appropriate partition.

### Sort Phase
The partitioning phase represents the first part of sorting the input tables. The partitions from the partitioning phase then need to be individually sorted. For now, we std::sort for this. For future work, 
we could exploit the fact that the data inside the partitions is partially sorted as it consists of sorted runs, because the input chunks were sorted and each's chunks contribution to a partition is written consecutively into the partition. Each partition can be sorted independently and in parallel.

### Merge Phase
At the beginning of the merge phase we have two tables partitioned into a specified number of partitions using an identical partitioning metric. Considering the equi-case where a value from the left table matches a value from the right table if the values are identical, we now only have to consider one partition at a time in order to find all matches, since identical values have to be in the same partition. In order to find matches, we scan through the left hand side and the right hand side of every partition in a linear fashion. In order to reduce the number of value comparisons we first identify runs of values which are consecutive ranges of the same value in a partition. Then, only the combinations of run values have to be compared only once instead of multiple times. If a match is found, the cross product the the run entries are emitted to the join output.

## Evaluation
## Potential Improvements
-Bitonic Sort

**SIMD**

The sort merge join could greatly benefit from SIMD (Single Instruction, Multiple Data). SIMD represents data level parallelism that is implemented in modern cpus in instruction set extensions such as Intel SSE for parallel data operations in up to 128 bit wide registers.

**NUMA**

NUMA is an abbreviation for Non-Uniform Memory Access. In modern multiprocessor systems, every processor has its own local memory that it can access much faster than the other processors memories. A NUMA aware implementation could avoid reading from non-local memory in order to save compuation time.

**References**

[1] Balkesen et al.: _Multi-core, main-memory joins: sort vs. hash revisited_. PVLDB, Volume 7 Issue 1, September 2013, Pages 85-96

**Authors**

Fabian Dumke, Sven Ihde, Arne Mayer, Martin Boissier