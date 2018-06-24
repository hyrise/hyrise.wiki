TODO...

## Comparing Benchmark Results

If you run a benchmark twice (e.g., with old and new code) and store the JSON result, you can use `python ./scripts/compare_benchmarks old.json new.json` to easily compare the results:

![](https://user-images.githubusercontent.com/575106/41331748-f289d372-6eda-11e8-92d5-ff0e1f7589f5.png)

Right now, this only works if the benchmark results use the same configuration (e.g., for TPC-H: The same selection of executed queries). If you feel like it, you can expand the python script so that it can deal with different benchmark configurations.