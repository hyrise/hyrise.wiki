# First Steps

This article expects you to have followed the [installation instructions](Installation) and built Hyrise natively

## Run Hyrise

Let's start the database server:

1. Start the console: `./cmake-build-debug/hyriseConsole`
1. Get instructions: `help`
1. Load small TPC-H example tables: `script src/test/tables/tpch/sf-0.001/load.script`
1. Execute a test statement: `SELECT * FROM nation;`
1. Execute TPC-H statements (e.g. TPC-H 5): 

```sql
SELECT n_name, SUM(l_extendedprice * (1.0 - l_discount)) as revenue 
FROM customer, orders, lineitem, supplier, nation, region 
WHERE c_custkey = o_custkey AND l_orderkey = o_orderkey AND l_suppkey = s_suppkey 
    AND c_nationkey = s_nationkey AND s_nationkey = n_nationkey AND n_regionkey = r_regionkey 
    AND r_name = 'ASIA' AND o_orderdate >= '1994-01-01' AND o_orderdate < '1995-01-01' 
GROUP BY n_name 
ORDER BY revenue DESC;
```

6. Experiment with our visualization (graphviz needed): `visualize [QUERY]`

## Run the TPC-H benchmark

1. Simply execute `hyriseBenchmarkTPCH` in your build folder. If you have built Hyrise in a debug mode, you will receive a warning telling you that the numbers are not representative for the actual performance.
1. To change parameters such as the scale factor or the default execution time, have a look at `hyriseBenchmarkTPCH --help`.

More details and some limitations can be found [here](https://github.com/hyrise/hyrise/wiki/TPCH).