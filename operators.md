# Operators

Hyrise follows a push-based operator model. At the beginning of (almost) every query plan, there is a `GetTable` operator. It is responsible for retrieving a named table from the `StorageManager`. The next operator then calls `get_output()` on the `GetTable` operator, which returns a shared pointer to the table. If, for example, the following operator is a scan operator, it iterates over the chunks in the table and, within each chunk, over the rows in the search column. Matching values are written into a position list, or short `PosList`. These lists form the basis of `ReferenceColumns` - columns that do not hold values themselves, but refer to the original table and column:

![](figures/operators.png)

Each operator outputs a valid table, which is the only data input to the following operator.

## Aggregate

The aggregate operator takes a list of group-by-columns (SQL: `GROUP BY country`) and aggregate definitions (comprising of an aggregate function and a column, SQL: `SUM(order_amount)`). It can be called without group-by-columns, but also without an aggregate function, in which case it acts like a *distinct* operator. Because the group-by-key is currently stored as a vector of [`AllTypeVariant`s](TODO), the aggregate operator is not yet as efficient as it should be.

Please find more information about the aggregate operator [Operators_Aggregate](here).

## Delete

The delete operator takes a table as input and deletes (more correctly: invalidates) all rows. Usually, the input table would be a reference table, created by a table scan. In this case, only the referenced rows are invalidated in the table stored in the `StorageManager`, others would be unharmed. Invalidation is done using [Multi-Version Concurrency Control](MVCC).

## Difference

The difference operator takes two tables *a* and *b* and returns *a-b*, or in SQL terms, `SELECT * FROM a EXCEPT SELECT * FROM b`. It is not used in any end-to-end benchmarks and is only there for completeness.

## Export(Binary|CSV)

These operators take a table and a filename. The table is [exported](ImportExport) to either a CSV file or to our own binary format. For CSV, a meta file is created that contains additional information that cannot be represented in CSV, such as the data type of the columns.

## GetTable

This is the main point of entry into the wonderful world of operators. It takes a table from the StorageManager and wraps it into the `AbstractOperator` interface, providing it to following operators via the `get_output()` method. This keeps us from having each operator distinguish between stored and temporary tables.

## Import(Binary|CSV)

Used to import tables stored either as CSV files or in the Hyrise binary format. For CSV, a meta file can be supplied in order to control the data types and chunk sizes.

## IndexScan

Similar to the TableScan, the IndexScan filters a table by a certain column. Instead of sequentially scanning the table, it uses [indexes](IndexAndFilters) to reduce the number of memory accesses. It is usually used in conjunction with a table scan, which deals with chunks that are not indexed. More details about this can be found on the [optimizer page](Optimizer).

## Insert

The insert takes an input table and a target table name. All values in the input table are inserted into the stored table with the given name. The input table is either a dummy table defined by the user (`INSERT INTO t VALUES (1, 2, 'a')`) or a temporary table that is the result of a select query (`INSERT INTO t SELECT`). Inserts are handled using [Multi-Version Concurrency Control](MVCC).

## JitOperatorWrapper

When parts of the query plan are executed by the [JIT subsystem](JIT), this operator is the interface between JITted and non-JITted subplans.

## JoinHash
TODO

Please find more information about the JoinHash operator [Operators_JoinHash](here).

## JoinIndex
TODO

## JoinNestedLoop
TODO

## JoinSortMerge
TODO

Please find more information about the JoinSortMerge operator [Operators_JoinSortMerge](here).

## Limit

This operator takes an input table and a number of rows. Only the first *n* rows are returned. In the future, this information should be attached to the result-producing operators themselves, so that they can stop producing results after *n* rows.

## Print

The glorious print operator prints the input table to `cout`, giving information on the chunk and column layouts as well as [MVCC information](MVCC). Because it outputs the input table, it can be placed anywhere in the query plan for debugging purposes.

## Product

This is used for joins without conditions (e.g., `SELECT * FROM t1, t2;`).

## Projection
TODO

## Sort
TODO

## TableScan
TODO

## TableWrapper
TODO

This allows us to use an `std::shared_ptr<Table>` in a query plan without having to store it in the `StorageManager`. It is not only more convenient to do so in tests, but also isolates our operator tests from a potential malfunction of the `StorageManager`.

## UnionAll
TODO

## UnionPositions
TODO

There is no equivalent in the relational algebra for our UnionPositions operator. We use it for `OR` conditions that are currently executed as two independent scans:

![](figures/disjunction.png)

Because a tuple `{a: 123, b: 2}` would fulfill both conditions, it is included on both the left and the right side. Simply concatenating the results using the `UnionAll` operator would include that tuple twice. `UnionPositions` compares the position lists on the left and right sides to identify cases where both point to the same tuple. This is different from union distinct, because two input tuples with the same values still remain two tuples in the output.

## Update

For updates, we pass a reference table with the values that are to be updated and a table with the new values. Both have to have the same length, as a 1:1 row-level mapping from old to new values is made. For cases where the new table does not hold all columns, the old values are used. Because of [MVCC](MVCC), updates are realized as invalidations and insertions. This is also the case in the operator implementation, where the *Delete* and *Insert* operators are called.

## Validate