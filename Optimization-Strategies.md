## Optimization Strategies

The core of a query optimizer is its set of transformation rules. On the one hand there are logical transformations which can be applied without looking at the actual data (e.g. predicate pushdown). On the other hand we might want to apply transformations based on statistics about the affected tables, e.g. to choose the best join order. 

All these transformations are applied to a tree data structure, which represents the incoming SQL query. For now we focus on optimizing SELECT statements because performance improvements seem to be more likely here.

To have a starting point, we will sum up some strategies from [MySQL](https://dev.mysql.com/doc/refman/5.5/en/select-optimization.html) and [Apache Spark](https://github.com/apache/spark/blob/master/sql/catalyst/src/main/scala/org/apache/spark/sql/catalyst/optimizer/Optimizer.scala) below.

| Strategy        | Depends on statistics?           | Implemented?  |
| ------------- |:-------------:| -----:|
| Predicate Pushdown      | Yes (in our implementation) | No |
| Predicate Reordering      | Yes      | Yes |
| Join Reordering | Yes     | No |
| Product to Join | No | Yes |
| Distinct Replacement | No | No |
| Outer Join Optimizations | No | No |
| Constant Folding | No | No |



### WHERE

The following rules may seem trivial, but still needs to be implemented as they provide nearly-free optimizations.
- Simplify expressions
    - Removal of unnecessary parentheses: ```(a + 2) + 4``` => ```a + 2 + 4``` => ```a + 6```
    - Constant folding: ```a < (5 + 2)``` => ```a < 7```
    - Constant condition removal: ```5 < 10``` => ```true```
- COUNT(*) without WHERE can use statistics instead of querying the table


![https://screenshots.firefox.com/xUnjvU4HoXBxKBWU/db.inf.uni-tuebingen.de]()

### DISTINCT 

Rewrite the query by using GROUP BY instead of DISTINCT:
```
SELECT DISTINCT c1, c2, c3 FROM t;
=>
SELECT c1, c2, c3 FROm t GROUP BY c1, c2, c3;
```

### Projection and predicate pushdown

In case of an UNION ALL it is safe to pushdown predicates and projections to both sides.

### Predicate reordering

We detect adjacent predicates (Table Scans) in our binary tree and sort them by decreasing selectivity. By that we guarantee that the first predicate produces the smallest intermediate result that is possible within this predicate list. This rule is already implemented in Hyrise.

### Merge adjacent Projections

During transformation it might happen that we chain two Projections. Merge them into one instead.

### Outer Join optimization

In certain situations there are (left/right/full) outer join rewrites possible to reduce the size of intermediate results. 

> We say a predicate p rejects nulls in attribute set A if it evaluates to FALSE or UNKNOWN on every tuple in which all attributes in A are null.

1. ![](https://latex.codecogs.com/gif.latex?R_1&space;\xrightarrow{p_1&space;\wedge&space;p_2}&space;R_2&space;=&space;R_1&space;\xrightarrow{p_1}(\sigma_{p_2}&space;R_2)), if p<sub>2</sub> fully depends on R<sub>2</sub>
2. ![](https://latex.codecogs.com/gif.latex?\sigma_{p_1}(R_1&space;\xrightarrow{p_2}&space;R_2)&space;=&space;(\sigma_{p_1}R_1)&space;\xrightarrow{p_2}R_2), if p<sub>1</sub> fully depends on R<sub>1</sub>
3. ![](https://latex.codecogs.com/gif.latex?\sigma_{p_1}(R_1&space;\xrightarrow{p_2}&space;R_2)&space;=&space;\sigma_{p_1}(R_1&space;\overset{p_2}{\Join}R_2)), if p<sub>1</sub> rejects nulls on R<sub>2</sub>
4. ![](https://latex.codecogs.com/gif.latex?\sigma_{p_1}(R_1&space;\overset{p_2}{\leftrightarrow}&space;R_2)&space;=&space;\sigma_{p_1}(R_1&space;\overset{p_2}{\leftarrow}R_2)), if p<sub>1</sub> rejects nulls on R<sub>2</sub>

In these formulas the right/left arrow stands for left/right outer joins, whereas the traditional join symbol represents an inner join. _Predicate p fully depends on relation R_ means here that the columns in p are a subset from R.

From: [Outerjoin simplification and reordering for query optimization](http://dl.acm.org/citation.cfm?id=244812)

### Optimizer Hints
Several database systems offer users to specify optimizer hints, which tell the optimizer explicitly to do or refrain from applying certain optimizations. We might be able to use the documentation for those hints to gather possible strategies.  
[Optimizer Hints - Oracle](http://docs.oracle.com/cd/B28359_01/server.111/b28286/sql_elements006.htm#SQLRF00219)

### Plan Generation
> The plan generator uses an internal cutoff to reduce the number of plans it tries when finding the one with the lowest
> cost. The cutoff is based on the cost of the current best plan. If the current best cost is large, then the plan generator
> tries harder (in other words, explores more alternate plans) to find a better plan with lower cost. If the current best
> cost is small, then the plan generator ends the search swiftly, because further cost improvement will not be significant.  
> The cutoff works well if the plan generator starts with an initial join order that produces a plan with cost close to
> optimal. Finding a good initial join order is a difficult problem.  
> [The Optimizer - Oracle](http://docs.oracle.com/cd/B28359_01/server.111/b28274/optimops.htm#i37011)

### Further Links
* [Query Transformations - Oracle](http://docs.oracle.com/cd/B28359_01/server.111/b28274/optimops.htm#i37745)
* [Understanding Access Paths - Oracle](http://docs.oracle.com/cd/B28359_01/server.111/b28274/optimops.htm#i44851)

