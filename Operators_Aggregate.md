The current implementation of the Aggregate (as of PR #24) allows the grouping of a set of columns (like `GROUP BY` in SQL), and optionally the calculation of aggregates (e.g., `MIN`, `MAX`, `COUNT`) on another set of columns.

All column types are supported and can be aggregated unless it is non-sensical, e.g. `AVG` on a string column.

# Usage
The current interface looks like this:

```C++
AggregateHash(const std::shared_ptr<AbstractOperator>& in,
                const std::vector<std::shared_ptr<AggregateExpression>>& aggregates,
                const std::vector<ColumnID>& groupby_column_ids);
```

Currently supported aggregate functions are the following: 
```C++
enum class AggregateFunction { Min, Max, Sum, Avg, Count, CountDistinct, StandardDeviationSample, Any };
```

The following is a basic example that groups a table by columns `a` and `b`, and for each group calculates `COUNT(c)`:

```C++
std::vector<std::string> groupby = {std::string("a"), std::string("b")};
std::vector<std::pair<std::string, AggregateFunction>> aggregates = {std::make_pair(std::string("c"), Count)};

auto aggregate = std::make_shared<AggregateHash>(some_table_wrapper, aggregates, groupby);
aggregate->execute();
```
As previously mentioned, `aggregates` is optional and an empty vector can be passed as well. This would be the equivalent of a `DISTINCT` query.

**Note:** 
It is necessary to explicitly state the types of the `aggregates` and `groupby_columns` parameters. Unfortunately, `make_shared` is not able to deduce the correct types from a call like this: `std::make_shared<Aggregate>(tbl, {std::string("a")}, {std::make_pair(std::string("c"), Count)});`. If somebody knows why, or how to fix this, please let me know.

# Implementation
The Aggregate operator is divided into two phases: the *partitioning (or grouping) phase*, and the *aggregation phase*. The latter is obviously skipped when there are no aggregates to be calculated. Both phases are executed with the visitor pattern and each have their respective visitors: `PartitionBuilder` and `AggregateVisitor`.

## Template Parameters
This operator is heavily templated to enable maximum flexibility in regards to the possible column types, but also the possible aggregation types. Throughout the code, we use two import class templates: `typename ColumnType` and `typename AggregateType`. 

`ColumnType` is the type of the aggregated column, e.g. `std::string` or `double`. Depending on the aggregation, the result can differ from the original column type. Therefore, `AggregateType` denotes the type of the output column for a particular aggregation. To demonstrate, the following table shows the different combinations that are currently implemented:

| ColumnType               | Aggregate | AggregateType |
|--------------------------|-----------|---------------|
| any (`T`)                | MIN, MAX  | `T` |
| any (`T`)                | COUNT     | `long` |
| int, long, float, double | AVG       | `double` |
| std::string              | AVG       | *invalid* |
| int, long                | SUM       | `long` |
| float, double            | SUM       | `double` |

## Aggregate Traits
In order to create this mapping between ColumnType, AggregateFunction and AggregateType, we use the concepts of *traits*. Similar to the standard `std::type_traits` or `std::iterator_traits`, we define traits for our aggregations like so:

```C++
template <typename ColumnType, AggregateFunction function, class Enable = void>
struct aggregate_traits {
  typedef ColumnType column_type;
  typedef void aggregate_type;
  static constexpr AggregateFunction func = function;
  static constexpr const char *aggregate_type_name = "";
};
```

This trait type can then be further specialized. For example, to make sure that `COUNT` always has an AggregateType of `long`, we use the following trait:

```C++
template <typename ColumnType>
struct aggregate_traits<ColumnType, Count> {
  typedef ColumnType column_type;
  typedef int64_t aggregate_type;
  static constexpr const char *aggregate_type_name = "long";
};
```

This allows us to create objects that are templated for a certain AggregateType without knowing it beforehand. The helper function `make_aggregate_context` can access the trait information for a given ColumnType and AggregateFunction and build the correct `AggregateContext` (which is templated with an AggregateType):

```C++
typename aggregate_traits<ColumnType, function>::aggregate_type aggregate_type;
return std::make_shared<AggregateContext<ColumnType, decltype(aggregate_type)>>();
```

## Partitioning Phase
The partitioning phase groups the input table by the given list of `groupby_columns`. This is achieved by invoking the `PartitionBuilder` on each group column of each chunk. The visitors will slowly build a global structure called `keys_per_chunk`, which contains the *group key* for each row in the input table. It is a vector of vectors, i.e., `std::vector<std::shared_ptr<std::vector<AggregateKey>>>`. The first level is the chunk ID and the second level is the chunk offset. So the group by for the third row in the second chunk is stored in `(*keys_per_chunk[1])[2]`. Adding the additional level of chunks allows us to execute the partitioning in parallel for every chunk. The group key's type is `AggregateKey` and is currently defined as a list of IDs:

```C++
using AggregateKey = std::vector<uint64_t>;
```

The IDs are calculated by creating an unordered_map and having an ID counter for each group by column. Thus, each value gets a unique subkey. The ID `0` is reserved for NULL values. So if we group by three columns, each group key will be a vector of three `uint64_t`s. They AggregateKey vectors are gradually filled by the `PartitionBuilder`s, each adding the values of the next group by to the existing group keys.

Assuming the following input table with three columns and two chunks:

| Column `a` | Column `b` | Column `c` |
|------------|------------|------------|
| Chunk 1 |
| 1 | a | 5 |
| 2 | b | 6 |
| Chunk 2|
| 3 | a | 7 |

In column `b`, the value `a` would have the ID `1` and the value `b` would have the ID `2`. In column `a`, the IDs would be equal to the values. Grouping the table by columns `a` and `b` would result in a `keys_per_chunk` like this:

```C++
keys_per_chunk = {
  std::shared_ptr<std::vector<AggregateKey>>{ { 1, 1 }, { 2, 2} },
  std::shared_ptr<std::vector<AggregateKey>>{ { 3, 1 } }
}
```

## Aggregation Phase
At this stage, the input is grouped/partitioned by the given group keys. `keys_per_chunk` gives us the group key for every row in the table. We then create an `AggregateVisitor` for each aggregated column in each chunk. They are created via the helper method `make_aggregate_visitor`, which uses the aforementioned traits to create the correct visitor object. Each visitor will generate a lambda according to its ColumnType, AggregateType and AggregateFunction. These lambda will be called for every value of the aggregated column.  As an example, the lambda function for `MIN` looks like this:

```C++
[](ColumnType new_value, optional<AggregateType> current_aggregate) {
      return (!current_aggregate || value_smaller(new_value, *current_aggregate)) ? new_value : *current_aggregate;
    }
```

`new_value` is the next value in the column, and `current_aggregate` is the current aggregated value. Because it is an `optional`, it needs to be checked (`!current_aggregate`) and dereferenced (`*current_deference`).

The results of the aggregates will be stored in the `results` map of the visitor, which is defined as: 

```C++
std::shared_ptr<std::map<AggregateKey, AggregateResult<AggregateType>>> results;
```

For each group key, it stores the result in the form of `AggregateResult<AggregateType>` which is defined as:

```C++
template <typename T>
class AggregateResult {
 public:
  AggregateResult() {}

  optional<T> current_aggregate;
  size_t aggregate_count = 0;
};
```

`current_aggregate` stored the result of the lambda functions and `aggregate_count` simply counts the number of rows in this group. This is useful for `AVG` and `COUNT`. Note that we are using a regular `std::map` for the aggregations, which means that we currently cannot parallelize this phase. 

## Operator Output
The output table consist of only one chunk. The columns are, in order from left to right: groupby columns (if there are any), and then the aggregated columns. All are `ValueSegment`s and in the same order as given from the input variables, i.e. `groupby_columns` and `aggregates`. 

The groupby columns will have the same type as their source columns. The aggregated column types are defined by their `aggregate_traits` (see above). The names of the aggregated columns contain the function and column name like so: `MAX(column_a)`. 

Because of how we are currently writing the results, the output will probably be sorted (in ascending order) by the group keys. However, this is not defined behavior so do not rely on this!