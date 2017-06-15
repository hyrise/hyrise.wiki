## Potential Issues With Transformations

### Predicate Push-Down

#### Problem
It is not possible to push down predicates arbitrarily.  
Consider this query:

```sql
SELECT A.*, B.c
FROM A
JOIN (
  SELECT COUNT(*) as c
  FROM A
) AS B
WHERE A.c1 = 1
```

If the predicate `A.c1 = 1` was pushed down, `COUNT(*)` would likely yield an incorrect count.

#### Impact
Investigate whether this is only a problem when aggregate functions are used.

### ON clause vs. WHERE clause

#### Problem
While filters in inner joins can be applied in the ON-clause as well as the WHERE-clause without changing the result, the same is not necessarily true for outer joins. A great explanation why can be found [here](https://stackoverflow.com/a/20981676/2362807).

#### Impact
We have to be careful when filtering tables after executing outer joins. Generally, filters should be applied as early as possible. Luckily, the issue raised here does not contradict this. In fact, it can only lead to a problem if a filter in the ON-clause was applied *after* the outer join.