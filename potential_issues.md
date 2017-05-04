## Potential Issues With Transformations

### Predicate Push-Down

#### Problem
It is not possible to push-down predicates arbitrarily.  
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