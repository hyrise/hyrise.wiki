# TPC-H Benchmarks

One of our goals is to make it easy to run the most relevant benchmarks right out of the box. Part of this is our TPC-H benchmark runner, which extends the [General-Purpose Benchmark Runner](TODO). We use [tpch-dbgen](https://github.com/electrum/tpch-dbgen) to generate the TPC-H tables.

## Usage

First, build the TPC-H suite using `make -j hyriseBenchmarkTPCH` in your build folder. Remember to [set the build mode to release](Installation.md) if you want any reliable numbers. Now, you can simply execute the `hyriseBenchmarkTPCH` binary. The benchmark suite supports the same options as the General-Purpose Benchmark Runner and additional options for the TPC-H scale factor and for limiting the queries that are executed.

## Support

So far, we support the following TPC-H Queries:

+-------------+----------------------------------------+
| TPC-H Query | Status                                 |
+-------------+----------------------------------------+
| 1           | supported                              |
| 2           | supported                              |
| 3           | supported                              |
| 4           | supported                              |
| 5           | supported                              |
| 6           | supported                              |
| 7           | supported                              |
| 8           | supported                              |
| 9           | supported                              |
| 10          | supported                              |
| 11          | supported                              |
| 12          | supported                              |
| 13          | supported                              |
| 14          | supported                              |
| 15          | supported in expression rewrite branch |
| 16          | supported in expression rewrite branch |
| 17          | supported in expression rewrite branch |
| 18          | supported in expression rewrite branch |
| 19          | supported in expression rewrite branch |
| 20          | supported in expression rewrite branch |
| 21          | supported in expression rewrite branch |
| 22          | supported in expression rewrite branch |
+-------------+----------------------------------------+

A major limitation is that we are using fixed values instead of randomized queries. Now that we are close to supporting TPC-H from an SQL perspective, properly executing the benchmark is high on our list, as is improving the overall TPC-H performance.

Also, some queries have been slightly rewritten to compensate for things like lacking type conversion support (also coming with the expression rewrite branch). Details can be found in `tpch_queries.cpp`.