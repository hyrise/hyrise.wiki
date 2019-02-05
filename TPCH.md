# TPC-H Benchmarks

One of our goals is to make it easy to run the most relevant benchmarks right out of the box. Part of this is our TPC-H benchmark runner, which extends the [General-Purpose Benchmark Runner](GeneralPurposeBenchmarkRunner). We use [tpch-dbgen](https://github.com/electrum/tpch-dbgen) to generate the TPC-H tables.

## Usage

First, build the TPC-H suite using `make -j hyriseBenchmarkTPCH` in your build folder. Remember to [set the build mode to release](Installation) if you want any reliable numbers. Now, you can simply execute the `hyriseBenchmarkTPCH` binary. The benchmark suite supports the same options as the General-Purpose Benchmark Runner and additional options for the TPC-H scale factor and for limiting the queries that are executed. 

If you want to execute TPC-H queries, e.g., in the Hyrise Console, we provide ready to execute [sample queries](https://github.com/hyrise/hyrise/blob/master/resources/tpch_validation_queries.sql).

## Support

We support the SQL syntax of all TPC-H queries. A major limitation is that we are using fixed values instead of randomized queries. Now that we are close to supporting TPC-H from an SQL perspective, properly executing the benchmark is high on our list, as is improving the overall TPC-H performance.

Also, some queries have been slightly rewritten to compensate for things like lacking type conversion support (also coming with the expression rewrite branch). Details can be found in `tpch_queries.cpp`.