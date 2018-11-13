# Joins / Hash Joins
One of the most used operations in a database system is to aggregate data from two different tables. This is called a Join. Since they are both used quite often and expensive to compute, there are sophisticated algorithms which are worth to have a look at.

In general there are sort-based joins and hash-based joins. This document shall focus on the latter. 

A basic Hash Join is a variation of the simplest join, the Nested Loop Join. In a Hash Join you iterate over the left input (ideally the smaller table), build a hash table, and use this hash table to find matches while iterating over the right input. Compared to the Nested Loop Join you gain performance due to the fact that lookups in hash tables are cheap. 


## Interface
Before starting with the Radix Hash Join implementation itself, let’s have a brief look at the provided interface, which is common for every Join in Opossum. It takes two operators, a left and a right one. The output of an Opossum operator is a new Table object, which in most cases references existing columns. Apart from the input tables the interface also defines the join columns, as well as the comparison operator such as `=`, `!=`, `>`, `>=`, `<`, or `<=`. The last parameter is the join mode (e.g. Inner, Left/Right Outer, ..). The mode is relevant if you want to output either only matches (Inner Join) or all rows from the left input with their respective matches, adding NULL values if there is no match (Left Outer Join).


    Join(
       const std::shared_ptr<AbstractOperator> left,
       const std::shared_ptr<AbstractOperator> right,
       optional<std::pair<std::string, std::string> > column_names,
       const std::string &op,
       const JoinMode mode);	

# Radix Hash Join
Based on the general Hash Join there are different types of improvements and optimizations. In Opossum we focused on the Radix Hash Join, which is currently one of the fastest hash-based joins. 
Radix is one way to implement partitioning, thus a Radix Hash Join is a Hash Join, which has an additional partitioning phase before building the hash table and probing (also called radix partitioning).

In Opossum we also need to materialize the join columns beforehand.

<a href="/hyrise/zweirise/wiki/assets/images/radix.png"><img src="/hyrise/zweirise/wiki/assets/images/radix.png" alt="Radix Partitioning Example" width="60%"></a><br>Radix Partitioning Example (figure taken from [2]).

The materialization extracts the actual values from the respective column to be able to actually compare for equality. A special characteristic of a hash join is that it only supports the equal operator. Thus this join sacrifices a large set of operators for a fast processing algorithm.
Within the partitioning phase the existing table is split into partitions. For each of those partitions a hash table is generated during the build phase. The right table is also divided into partitions using the same partitioning rule. In the probe phase each partition of the right table gets only compared to a single hash table, namely the one of the respective left partition. Critical for this assumption is that both, left and right are partitioned using the same hashing algorithm. By that we guarantee that values that were partitioned into one “left partition” will be in a single “right partition” as well. 

## Phases

### Materialization Phase
This phase resolves the actual values from the input tables. The OpossumDB architecture separates tables into chunks. Each chunk contains columns that can be stored internally in three different ways: either as a value column which stores the values in a simple array, or as a dictionary column which uses a dictionary containing the values for faster lookups and less memory consumption.  It keeps an array of dictionary indices (the attribute vector) to dereference values. The third option is a reference column which simply points to another value or dictionary column.

<a href="/hyrise/zweirise/wiki/assets/images/radix2.png"><img src="/hyrise/zweirise/wiki/assets/images/radix2.png" alt="Radix Partitioning Example" width="60%"></a>

There are some restrictions to the combination of different column types within a table. It can either have dictionary and/or value columns or reference columns only. Moreover reference columns can not reference other reference columns.
The different column types require different methods for extracting the values. Therefore we used the visitor pattern which allows to treat each column type differently by calling the visit method on a `BaseColumn` object. The function call is handled by the actual column type and calls the appropriate function of the `ColumnVisitable` object which resolves the values from the columns. The materialization is parallelised chunk-wise.


### Partitioning Phase
The partitioning phase finds similar values and groups them into partitions. Although this step introduces additional processing, it speeds up the whole join by taking advantage of the cache performance. Therefore we choose the number of radix-bits such that we hopefully get partitions that are small enough to fit into the L2 cache. Further processing on these partitions will hopefully profit from fast memory accesses through the reduction of cache misses. Partitions are build for both the left and the right table. This allows to only compare rows from one partition of the left table with rows from the same partition from the right table. To illustrate, let’s imagine our partition rule is the following. We split our integer position-wise and group by the tens. By that, each partition will only contain values < 10, between 10 and 20, and so on. Since we applied this partition rule on both the left and the right input, and since we only support Equi Joins for hash joins, we only have to compare a very small number of partitions (in this example it is even 1:1).

In our implementation we used a radix approach as described by Balkensen et al. [1]. Radix works on a bit level. There is a previously defined number of bits that are taken into account.
For each chunk a histogram is created according to the number of radix bits used. After all chunks were processed and the histograms created, we calculate the offset for each partition of each chunk in the output partition vector. This is done by calculating the prefix sum over all partitions. For example partition 0 in chunk 0 will start at index 0. The histogram shows us how many values we have to expect for this partitions. Thus partition 0 of chunk 1 will get a start index at 0 + number of elements in P0C0. After processing all partitions and calculating the prefix sum for each, each partition has a specific write position in the output vector. This allows a lock free write of the actual values to the array.


### Build Phase 
The build phase is responsible for creating the hash tables for each partition. This step is parallelized partition-wise. The hash tables are always built for the partitions of the smaller input table. 
As mentioned previously a hash table allows a faster lookup for existing join partners. The most challenging part is to handle hash collisions appropriately. We addressed this problem by using a Cuckoo Hash Table. It reduces possible hash collisions by using multiple internal hash tables with different hash function each.  If collisions occur on inserting a value, it will be stored in on the other available internal hash tables. However, if a collision appears in all used internal hash tables, the stored values are reinserted with a different salt for each existing hash table assuming that all the entries can be stored without a collision anymore.
The more hash tables are used internally, the lower the risk of collisions. Even if collisions appear already inserted values can be rearranged easily. This lean approach provides a fast hash table where we do not have to take care of collisions by ourselves. Lookups are in worst-case O(1), due to the fact that we don’t have to chain values which belong into the same hash bucket, which usually leads to slightly worse complexity for general hash tables.

If the input contains the same value multiple times, we don’t chain them in the hash table, but instead just aggregate all the RowIDs for these values. This helps us finding join matches more efficiently in the probe phase.

However, we need to check the accessed values of the hash table with the requested one to make sure that we got a match.

### Probe Phase
In the probe phase we make use of the previous preparing steps and find the actual join matches. Therefore we iterate over each partition of the right input and match them with the appropriate left partition. Having these two partitions, we can simply lookup for each right value, whether the left hash table contains a matching value. Since we wrote lists of RowIDs for all same values, we get all matching RowIDs with one lookup. These matching rows are written into a new PosList[b][c][d].
After iterating all right rows in this chunk, we add a new chunk to the output table, which contains ReferenceSegments with the new PosList. Thus we will have one output chunk per right partition.
This approach allows a lock-free write in the probe phase, however, we might end up with quite a lot of chunks at this point.


## Evaluation
For the evaluation of the proposed hash join implementation a similar setup as described by Balkensen et al. [1] was chosen. It uses a smaller table R with n rows and n unique values and a bigger table S that contains of 16 x n rows and n unique values. Therefore every element from table R has approximately 16 join partners in table S.

The benchmarks were executed on a MacbookPro with a 2.30 GHz Intel i7-4850HQ and 8 GB RAM.

<a href="/hyrise/zweirise/wiki/assets/images/runtimes_10k_chunks_scatter.png"><img src="/hyrise/zweirise/wiki/assets/images/runtimes_10k_chunks_scatter.png" alt="Run times for variable input size." width="60%"></a>

The above graph shows an exponential rise of the runtime necessary to perform the join with our approach. But apart from the overall runtime it is essential to know how much time is necessary for each of the phases. Therefore we measured the impact of the number of rows to the phases.

<a href="/hyrise/zweirise/wiki/assets/images/phases_10M_stacked.png"><img src="/hyrise/zweirise/wiki/assets/images/phases_10M_stacked.png" alt="Run times for the different phases of the hash join and variable chunk sizes." width="60%"></a>

For this benchmark a join was performed with 10 million rows within the bigger table. The graph shows the impact of the chunk size. The smaller the chunk size the faster the performance. Smaller chunks allow us to parallelize the algorithm better than having a bigger chunksize. We furthermore see, that especially the materialization phase increases with a larger chunk size whereas all the other phases stay the same. The reason for this behaviour is the chunk-wise parallelization during materialization. Within the other phases the parallelization happens partition-wise.

To have a better understanding of the performance in comparison to state of the art join implementations we compared it to a well known columnar oriented database and to a row oriented one.

<a href="/hyrise/zweirise/wiki/assets/images/comparison.png"><img src="/hyrise/zweirise/wiki/assets/images/comparison.png" alt="Run times for variable input sizes and different database engines." width="60%"></a>

<a href="/hyrise/zweirise/wiki/assets/images/hyrise_comparison.png"><img src="/hyrise/zweirise/wiki/assets/images/hyrise_comparison.png" alt="Run times for variable input sizes and different database engines (here, HYRISE v1 vs v2)." width="60%"></a>

This comparison shows the better performance of the columnar oriented layout (please note, that this is a 'SAP HANA'-like implementation). Furthermore it actually states a better performance for the implemented approach to a commercially used database. But as we do not have to deal with a lot of other problems like consistency or logging right now, it is an unfair comparison. Nevertheless it shows that the state of the art algorithm does perform quite well.

## Potential Improvements

* For skewed data sets, we should add a second radix phase that basically reacts to the partition sizes. Almost small enough partitions can be directly forwarded to the join phase while large partitions might be further radix clustered.
* The join does currently not care about NUMA, neither in its allocation strategy nor in its task scheduling strategy.


**References**

[1] Balkesen et al.: _Multi-core, main-memory joins: sort vs. hash revisited_. PVLDB, Volume 7 Issue 1, September 2013, Pages 85-96

[2] Balkesen et al.: _Main-memory hash joins on multi-core CPUs: Tuning to the underlying hardware_. ICDE 2013: 362-373

**Authors**

Timo Djürken, Sven Lehmann, Markus Petrykowski, Martin Boissier