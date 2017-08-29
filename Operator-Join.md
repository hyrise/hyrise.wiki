As of now (February 2017) Opossum implements three Join operators: a nested-loop join, a hash-based join, and a sort-based join.

As such, OpossumDB supports all major types of joins (e.g., full outer join, left outer join, etc.) but not all are implemented in the fast join operations (i.e., hash and sort-based). The -- currently fatest join method -- hash-based join currently support equi predicates for inner and one-sided outer joins.

In case you need a full outer join or other types, please use the -- rather slow -- nested loop join.

Please note, that the joins only support predicates on a single column. Multi-column joins have to be implemented by concatenating multiple join operations.

### Interface
```cpp
Join(
   const std::shared_ptr<AbstractOperator> left,
   const std::shared_ptr<AbstractOperator> right,
   optional<std::pair<std::string, std::string> > column_names,
   const std::string &op,
   const JoinMode mode);
```

### Join Types Glossary
 * Inner Join: only rows with a join partner are appearing in the output
 * Left Outer Join: rows with a join partner and rows from the left side without a join partner are appearing in the output. For non-matching rows, null values are inserted for the right side.
 * Right Outer Join: rows with a join partner and rows from the right side without a join partner are appearing in the output. For non-matching rows, null values are inserted for the left side.
 * (Full) Outer Join: rows with a join partner and rows without a join partner for both sides are appearing in the output. For non-matching rows, null values are inserted for the non-matching side.
 * Equi Join: equality is used as the join predicate.
 * Inequality Joins: joins using the operators <, <=, >, >=, !=
 * Cross Join: the output is the cross product of the input tables
 * Natural Join: an equi join where the columns that have the same name are used as the join columns.
 * Self Join: one table used for both input tables.
 * Semi Join: a projection of the natural join on one of the input tables columns

### More details
 * [Nested Loop Join](operator-join-nestedloop)
 * [Hash-based Join](Radix-Partitioned-and-Hash-Based-Join)
 * [Sort-based Join](sort-merge-join)