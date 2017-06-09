The current implementation of the Aggregate (as of PR #24) allows the grouping of a set of columns (like `GROUP BY` in SQL), and optionally the calculation of aggregates (e.g., `MIN`, `MAX`, `COUNT`) on another set of columns.

All column types are supported and can be aggregated unless it is non-sensical, e.g. `AVG` on a string column.

# Usage
The current interface looks like this:

```C++
Aggregate(const std::shared_ptr<AbstractOperator> in,
          const std::vector<std::pair<std::string, AggregateFunction>> aggregates,
          const std::vector<std::string> groupby_columns);
```

Currently supported aggregate functions are the following: 
```C++
enum AggregateFunction { Min, Max, Sum, Avg, Count };
```

The following is a basic example that groups a table by columns `a` and `b`, and for each group calculates `COUNT(c)`:

```C++
std::vector<std::string> groupby = {std::string("a"), std::string("b")};
std::vector<std::pair<std::string, AggregateFunction>> aggregates = {std::make_pair(std::string("c"), Count)};

auto aggregate = std::make_shared<Aggregate>(some_table_wrapper, aggregates, groupby);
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
The partitioning phase groups the input table by the given list of `groupby_columns`. This is achieved by invoking the `PartitionBuilder` on each group column of each chunk. The visitors will slowly build a global structure called `keys_per_chunk`, which contains the *group key* for each row in the input table. It is a vector of vectors, i.e., `std::vector<std::shared_ptr<std::vector<AggregateKey>>>`. The first level is the chunk ID and the second level is the chunk offset. So the group by for the third row in the second chunk is stored in `(*keys_per_chunk[1])[2]`. The group key's type is `AggregateKey` and is currently defined as a list of values:

```C++
using AggregateKey = std::vector<AllTypeVariant>;
```

So if we group by three columns, each group by will be a vector of three `AllTypeVariant`s. These vectors are gradually filled by the `PartitionBuilder`s, each adding the values of the next group by to the existing group keys.