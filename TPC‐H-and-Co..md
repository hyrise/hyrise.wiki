# TPC-H Benchmarks

One of our goals is to make it easy to run the most relevant benchmarks right out of the box. Part of this is our TPC-H benchmark runner. We use [tpch-dbgen](https://github.com/electrum/tpch-dbgen) to generate the TPC-H tables.

## Usage

First, build the TPC-H suite using `make -j hyriseBenchmarkTPCH` in your build folder. Remember to [set the build mode to release](Installation) if you want any reliable numbers. Now, you can simply execute the `hyriseBenchmarkTPCH` binary. Options of benchmark suite can be found by using `--help` (e.g., to change the scale factor and for limiting the queries that are executed).

If you want to execute TPC-H queries, e.g., in the Hyrise Console, we provide ready to execute [sample queries](https://github.com/hyrise/hyrise/blob/master/resources/tpch_validation_queries.sql).

# Additional Benchmark Binaries

Besides TPC-H, we also build binaries to automatically run the *Star Schema Benchmark* (SSB; `hyriseBenchmarkSSB`), *TPC-DS* (`hyriseBenchmarkTPCDS`), TPC-C (`hyriseBenchmarkTPCC`), Join Order Benchmark (JOB, `hyriseBenchmarkJoinOrder`). The [JCC-H benchmark](https://link.springer.com/chapter/10.1007/978-3-319-72401-0_8) can be run by passing the `-j` flag to the TPC-H binary.
All those benchmarks generate and load the required data automatically.