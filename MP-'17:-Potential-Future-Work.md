## Potential Future Work

### General Issues

#### Constant Mappings are case-sensitive
For now all the constant mappings are case-sensitive, meaning that a query like ```SELECT COUNT(*) FROM T``` will be executed as expected, whereas ```SELECT Count(*) FROM T``` would fail because of a missing mapping. 

### Testing & Benchmarking

#### Complete TPC-C
The TPC-C benchmark currently works with hand-written query plans. Now that the SQL translator should be able to handle all existing TPC-C queries, this can be changed.
Additionally, not all scenarios have been implemented, both with regards to tests as well as benchmarks.
More details can be found in the source code.

#### Complete TPC-H
We started to implement TPC-H tests, but they operate on very small example tables, mainly to test that they can be compiled and executed without exceptions.
The TPC-H suite could be enhanced by supporting more queries and also by implementing them as benchmarks. The TPC-H table generator already exists in the code base but is not used yet.

#### TPC-H verification with SQLite
We verify the TPC-C scenarios with SQLite to make sure that Hyrise is doing the right thing. This should be done for TPC-H as well.
However, the more likely way of going forward is a query test suite that will be compared with SQLite, which is not being tailored to TPC-C/H benchmarks.

### Translators

#### Sub-SELECTs
Generall, there are three types of subqueries:
 1. Subqueries that return a table, e.g.:
 ```sql
 SELECT *
 FROM (
    SELECT a, b
    FROM t
 ) as s
```
 2. Subqueries that return a column, e.g.:
 ```sql
 SELECT *
 FROM t
 WHERE a IN (
    SELECT a
    FROM t2
    WHERE b > 100
)
```
3. Subqueries that return a scalar, e.g.:
 ```sql
 SELECT *
 FROM t
 WHERE a = (
    SELECT MIN(a)
    FROM t2
)
```
We currently support the first type of subqueries, but we **do not yet handle aliases for them**.  
The second and third types of queries are unsupported as of now. One way to support these types of subqueries would be for the `SQLToASTTranslator` to rewrite the query to a *JOIN*. There is a great potential for optimization in the third case because the optimizer can use the knowledge that the value in use is the minimum for column *a* of table *t*. It could therefore employ the statistics it has to estimate the cardinality of the *JOIN*.  
Note that the `IN` operator is not supported by Hyrise per se, but every `IN` clause we could come up with so far can be rewritten as a *JOIN*.

#### Support HAVING functions that are not in SELECT clause
Typically, *HAVING* queries look something like this:
```sql
SELECT a, SUM(b)
FROM t
GROUP BY a
HAVING SUM(b) > 100
```
However, queries like this one are allowed as well:
```sql
SELECT a, SUM(b)
FROM t
GROUP BY a
HAVING AVG(c) > 5
```
The difference is that the aggregate used in the *HAVING* clause is not part of the *SELECT* clause. Hyrise currently does not support the second type of query because it first translates the *SELECT* list to an `Aggregate` operator, and then uses that as input for a `TableScan`, which filters rows according to the *HAVING* clause. The translator won't be able to find the column to filter on because the `Aggregate` does not create it. Therefore, the translator should include the aggregate functions of the HAVING clause in the `Aggregate`. These clauses can be arbitrarily complex (think subqueries), but it would be a start to support at least the basic functionality.

**Note** In the current implementation, ALIASing the aggregate in the select list such as `SELECT SUM(a) as b FROM t GROUP BY c HAVING SUM(a) > 5` will not work, since Expressions are compared using their ALIAS as well. See `find_column_id_for_expression`

#### Temporary columns
Some operators create temporary columns that are only used by the subsequent operator, but should not be part of the result set (see the *HAVING* functionality right above). We might want to have an option in the translator to mark a column as temporary and then use a `Projection` as the final operator to remove all those temporary columns from the result.

#### UNION
The translator currently does not translate *UNION* queries. The respective operator already exists.

#### NATURAL JOIN
The translator currently does not handle *NATURAL JOIN* queries. It is, however, the task of the `SQLToASTTranslator` to find the columns to join on and subsequently create a `JoinNode` of type *INNER JOIN*.
The operators currently only support a single pair of *JOIN* columns, so the translator should fail if there is more than one column with the same name in both input tables.

### Rules

#### Remove unnecessary Projections
There could be an easy rule to remove unnecessary `Projections` from the query plan. Those `Projections` could for example be *Star-SELECTs*. The rule can recognize this by comparing the `output_column_names` of the `ProjectionNode` with those of the previous node.

#### Transform to BETWEEN
If a query has a predicate like `x >= a AND x <= b` it could be transformed to `x BETWEEN a and b`. This is easy for integral types, slightly harder for floating point numbers, and impossible for strings. Thus, the translator has to consider the underlying data type.

#### JOIN elimination
A quite advanced rule could be added to the optimizer to find *JOINs* that are not necessary. This [article](https://blog.jooq.org/2017/09/01/join-elimination-an-essential-optimiser-feature-for-advanced-sql-usage/?utm_source=dbweekly&utm_medium=email) provides a nice introduction into some *JOINs* that can be avoided.

### Operators

#### Projection doesn't support multi-type operations

`SELECT a+b FROM t` doesn't work if `a` and `b` have different types.


### Statistics component

#### Histograms for more precise predictions
Currently, only the min and max value as well as the distinct count and null value ratio of a column are used in statistics component. This is sufficient for columns with equal value distributions but inaccurate if outliers are present.

#### Efficient gathering of statistics
Statistics are currently calculated via an unscheduled aggregate operator. Especially the calculation of the distinct count can be done more efficiently outside of an operator as it is currently achieved by looking at the row count of the result table of a group by.

#### Updating statistics
Statistics for a column are generated when needed but never updated. A functionality to update statistics is therefore needed. Updates could be triggered manually or after a certain amount of time or changes to a table, or when the estimations become bad despite precise statistics (such as histograms).

#### Support other operators besides table scans and joins in statistics component
Support for other operators like aggregates, unions and projections is essential for the translator. It needs to be able to get an approximate row count from the statistics component for each of his AST nodes. Statistics should also be able to predict a selectivity of the validate operator based on the number of deleted entries within a table.

Basically every operator that changes the table should have one statistics pendant.

#### Better estimations for string columns
Selectivity estimations are less accurate as strings cannot be subtracted from each other like numbers. Therefore, statistics component currently returns for the predicate greater than ‘m’ on a string column, which contains all letters of the alphabet, a default selectivity for open ended ranges of 1/3. The actual selectivity in this example is 1/2 as the character m is the 13th of 26 characters.

#### Incorporate chunk concept
Generate chunk statistics with column chunk statistics during chunk compression as data within a compressed chunk does not change. Combine all column chunk statistics of a column during creation of column statistics.


### Misc

* Migrate `TEST_F(SQLQueryOperatorTest, DISABLED_ComplexQueryTest)` to SQLtoResultTest
* `Expression::to_string()` should support logical operators
* Check enabling disabled benchmarks in sql_benchmark
* In `SQLToASTTranslator::_translate_select()` assert for function ref being aggregate
* `// TODO(anybody): Translate TOP` ???
* `SQLToASTTranslator::_translate_order_by` doesn't support ordering by aggregate columns
* Queries like `SELECT * FROM t WHERE 1 BETWEEN a AND 3` are no supported, see comment in `SQLToASTTranslator::_translate_predicate`
* `TODO(anybody): uncomment test once filtering after joins works.`
* Support predicates with different types of value and column in statistics component.
* Support type AllParameterVariant instead of AllTypeVariant for value2 in statistics component.
* Selectivity calculations for greater/smaller than predicates on integer columns are imprecise. See TODO in function `estimate_selectivity_for_two_column_predicate` in `column_statistics.cpp`.
