# Micro Benchmarks

Microbenchmarks show the performance of single operators or database components in an isolated environment and not in the context of a full query. Microbenchmarks are helpful to observe the performance of single operators and to assess the direct impact of changes to the implementation to any component. Hence, with microbenchmarks we can, e.g., answer the question how changes to the implementation of the storage layer affect the TableScan's or HashJoin's performance. For the implementation of those benchmarks, we used the [googlebenchmark library](https://github.com/google/benchmark).

Please note that we do not run the microbenchmarks as part of our CI pipeline due to their long runtime.

### Example:
To execute the benchmarks (assuming build is in `cmake-release`) matching the pattern "JoinHash", run the following command from the Hyrise root:

`./cmake-release/hyriseMicroBenchmarks --benchmark_filter=JoinHash`