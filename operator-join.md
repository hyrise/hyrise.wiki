As of now (February 2017) Opossum implements three Join operators: a nested-loop join, a hash-based join, and a sort-based join.

### Interface
```Cpp
Join(
   const std::shared_ptr<AbstractOperator> left,
   const std::shared_ptr<AbstractOperator> right,
   optional<
  std::pair<std::string, std::string> > column_names,
   const std::string &op,
   const JoinMode mode);
```

### More details
 * [Nested-Loop Join](operator-join-nestedloop)
 * [Hash-based Join](operator-join-hash)
 * [Sort-based Join](operator-join-sort)