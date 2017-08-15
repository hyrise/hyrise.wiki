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
At first, it is necessary to copy the actual values from the input tables into a temporary data structure for sorting. There are multiple reasons for this. First, the sort-merge-join disturbs the order of the input tables during the sorting. However, the input tables are considered to be constant and not modifiable by the join operator. Second, there are multiple ways to store data in OpossumDB. The data can be stored in either value columns, dictionary columns or reference columns. Reference columns do not contain the actual data, but hold a reference to the actual value in another table. In order to be able to uniformly access all input data, we need to materialize all data beforehand. During materialization we can utilise the fact that most of the data is going to be stored in dictionary columns. Because dictionary columns are stored in a sorted manner, we can materialize the data in an already sorted order without any additional costs. The sortedness of the chunks can later be exploited by recognizing that the partitioned data is going to be partially sorted.

### Partitioning Phase


### Sort Phase
### Merge Phase

## Evaluation
## Potential Improvements
-Bitonic Sort
-SIMD
-NUMA

**References**

[1] Balkesen et al.: _Multi-core, main-memory joins: sort vs. hash revisited_. PVLDB, Volume 7 Issue 1, September 2013, Pages 85-96

**Authors**

Fabian Dumke, Sven Ihde, Arne Mayer, Martin Boissier