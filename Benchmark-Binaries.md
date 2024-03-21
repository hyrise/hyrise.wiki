**There are two main ways for running benchmarks:**
 * benchmark binaries for well-known benchmarks such as TPC-H, TPC-DS, or Join Order Benchmark
 * file based benchmarks where both data and queries are provided by the user

## Benchmark Binaries

Benchmark binaries are intended to ease running well-known benchmarks. They automatically load/generate benchmark data and execute the benchmarks' queries.
Supported benchmarks include TPC-H, TPC-C, TPC-DS, Star Schema Benchmark, or Join Order Benchmark.

## The File-Based Benchmark Runner

The `FileBasedBenchmarkRunner` expects a config, a set of tables to load, and a set of queries to execute. 

### Config
The config (`BenchmarkConfig`) contains some options to, e.g, be verbose, set the chunk size, or enable the scheduler. The full set of options can be viewed with `./build/hyriseBenchmark**** --help`. The config can be specified via command line options. Example: 

```bash
> ./build/hyriseBenchmarkFiledBased --verbose --chunk_size=1000 --queries="my-queries.sql" --tables="my-tables"
```

### Tables
The tables need to be specified via --tables=/path/to/tables and must point to either 1) a single file or 2) a directory.
1) the single file must be a `.tbl` or `.csv` file.
2) the directory must be contain an arbirtray number of (nested) files as specified in 1).

### Queries
The queries must be specified similarly to the tables via --queries=/path/to/queries and must point to either 1) a single file or 2) a directory.
1) the single file must be a `.sql` file and may contain 1 or more queries where each must be in a separate line.
2) the directory must contain an arbirtray number of (nested) files as specified in 1).

If only one query is present in a file, the query will be named as the file but without the ending, e.g. `query.sql` will become `query`. If 2 or more are present, they will become `query.0`, `query.1`, and so on.

### Encoding
Additionally to the normal config, a config for column encodings can be provided. To do this, set the `encoding` option to a `.json` file that contains the encoding rules. The encoding config represents the column encodings  (applied to all segments of a column) specified for a benchmark. If encoding (and vector compression) were specified via command line args, this will contain no custom encoding mapping but only the column default.

This will lead to each column to be encoded/compressed by this default. If a JSON config was provided, a column- and/or type-specific encoding/compression can be chosen (same for all segments of a column).
All encoding/compression types can be viewed with the `help` command or seen in constant_mappings.cpp.
The encoding is always required, the compression is optional. 

The JSON config must look like this:
```
{
  "default": {
    "encoding": <ENCODING_TYPE_STRING>,               // required
    "compression": <VECTOR_COMPRESSION_TYPE_STRING>,  // optional
  },

  "type": {
    <DATA_TPYE>: {
      "encoding": <ENCODING_TYPE_STRING>,
      "compression": <VECTOR_COMPRESSION_TYPE_STRING>
    },
    <DATA_TPYE>: {
      "encoding": <ENCODING_TYPE_STRING>
    }
  },

  "custom": {
    <TABLE_NAME>: {
      <COLUMN_NAME>: {
        "encoding": <ENCODING_TYPE_STRING>,
        "compression": <VECTOR_COMPRESSION_TYPE_STRING>
      },
      <COLUMN_NAME>: {
        "encoding": <ENCODING_TYPE_STRING>
      }
    },
    <TABLE_NAME>: {
      <COLUMN_NAME>: {
        "encoding": <ENCODING_TYPE_STRING>,
        "compression": <VECTOR_COMPRESSION_TYPE_STRING>
      }
    }
  }
}
```

A small example:
```
{
  "default": {
    "encoding": "Dictionary
  },

  "type": {
    "int": {
      "encoding": "FrameOfReference"
    }
  },

  "custom": {
    "nation": {
      "id": {
        "encoding": "LZ4"
      }
    }
  }
}
```

This will encode the `id` column of the `nation` table with LZ4 heavy-weight compression, all other columns that are of type `int` with a frame-of-reference encoding and the rest with dictionary encoding.

# Comparing Benchmark Results

If you run a benchmark twice (e.g., with old and new code) and store the JSON result, you can use `python ./scripts/compare_benchmarks old.json new.json` to easily compare the results:

<img width="1585" alt="image" src="https://github.com/hyrise/hyrise/assets/1745857/d48408bc-cb7c-466d-8aee-a567199a5a76">

If you want to post the results to GitHub, you can format the output using GitHub markdown by passing the `--github` flag to the script.

<details>
<summary>Configuration Overview - click to expand</summary>

```diff
 +Configuration Overview---------+------------------------------------------------+------------------------------------------------+
 | Parameter                     | old.json                                       | new.json                                       |
 +-------------------------------+------------------------------------------------+------------------------------------------------+
 |  GIT-HASH                     | f7417f58c4618845c7b8a8d4559788ad3c7a04e6-dirty | ce0e86e0d7a6d6dc1ef6bb92f710e8f995f4ea27-dirty |
 |  benchmark_mode               | Ordered                                        | Ordered                                        |
 |  build_type                   | release                                        | release                                        |
 |  chunk_indexes                | False                                          | False                                          |
 |  chunk_size                   | 65535                                          | 65535                                          |
 |  clients                      | 1                                              | 1                                              |
 |  clustering                   | None                                           | None                                           |
 |  compiler                     | clang 15.0.7                                   | clang 15.0.7                                   |
 |  cores                        | 28                                             | 28                                             |
 |  data_preparation_cores       | 0                                              | 0                                              |
 |  date                         | 2024-03-05 00:15:11                            | 2024-03-15 23:36:28                            |
 |  encoding                     | {'default': {'encoding': 'Dictionary'}}        | {'default': {'encoding': 'Dictionary'}}        |
 |  max_duration                 | 60000000000                                    | 60000000000                                    |
-| ≠max_runs                     | -1                                             | 50                                             |
 |  scale_factor                 | 10.0                                           | 10.0                                           |
 |  time_unit                    | ns                                             | ns                                             |
 |  use_prepared_statements      | False                                          | False                                          |
 |  using_scheduler              | True                                           | True                                           |
 |  utilized_cores_per_numa_node | [0, 0, 0, 28]                                  | [0, 0, 0, 28]                                  |
 |  verify                       | False                                          | False                                          |
-| ≠warmup_duration              | 0                                              | 1000000000                                     |
 +-------------------------------+------------------------------------------------+------------------------------------------------+
```
</details>

```diff
 +----------++----------+----------+--------++----------+----------+--------+----------------------+
 | Item     || Latency (ms/iter)   | Change || Throughput (iter/s) | Change |              p-value |
 |          ||      old |      new |        ||      old |      new |        |                      |
 +----------++----------+----------+--------++----------+----------+--------+----------------------+
 | TPC-H 01 ||  4633.24 |  4676.75 |   +1%  ||     0.20 |     0.20 |   +0%  | (run time too short) |
-| TPC-H 02 ||    54.10 |    65.15 |  +20%˄ ||    16.83 |    14.19 |  -16%˄ | (run time too short) |
 | TPC-H 03 ||   599.47 |   605.32 |   +1%˄ ||     1.65 |     1.64 |   -1%˄ | (run time too short) |
 | TPC-H 04 ||   517.11 |   514.61 |   -0%˄ ||     1.92 |     1.92 |   +0%˄ | (run time too short) |
 | TPC-H 05 ||   507.03 |   514.08 |   +1%˄ ||     1.95 |     1.93 |   -1%˄ | (run time too short) |
-| TPC-H 06 ||    59.90 |    63.22 |   +6%˄ ||    15.58 |    14.53 |   -7%˄ | (run time too short) |
 | TPC-H 07 ||   269.46 |   273.94 |   +2%˄ ||     3.63 |     3.59 |   -1%˄ | (run time too short) |
 | TPC-H 08 ||   248.94 |   250.87 |   +1%˄ ||     3.93 |     3.90 |   -1%˄ | (run time too short) |
 | TPC-H 09 ||  1700.07 |  1716.18 |   +1%  ||     0.58 |     0.57 |   -3%  | (run time too short) |
 | TPC-H 10 ||   990.97 |  1001.90 |   +1%˄ ||     1.00 |     0.99 |   -1%˄ | (run time too short) |
-| TPC-H 11 ||    56.68 |    59.49 |   +5%˄ ||    16.00 |    15.42 |   -4%˄ | (run time too short) |
 | TPC-H 12 ||   453.07 |   454.64 |   +0%˄ ||     2.17 |     2.17 |   +0%˄ | (run time too short) |
 | TPC-H 13 ||  2342.58 |  2337.10 |   -0%  ||     0.42 |     0.42 |   +0%  | (run time too short) |
 | TPC-H 14 ||   142.36 |   145.71 |   +2%˄ ||     6.77 |     6.62 |   -2%˄ | (run time too short) |
 | TPC-H 15 ||   148.48 |   147.39 |   -1%˄ ||     6.50 |     6.52 |   +0%˄ | (run time too short) |
 | TPC-H 16 ||   640.44 |   625.76 |   -2%˄ ||     1.53 |     1.59 |   +3%˄ | (run time too short) |
 | TPC-H 17 ||    74.53 |    77.37 |   +4%˄ ||    12.50 |    12.00 |   -4%˄ | (run time too short) |
 | TPC-H 18 ||  2533.67 |  2513.12 |   -1%  ||     0.38 |     0.38 |   -0%  | (run time too short) |
 | TPC-H 19 ||   122.55 |   126.69 |   +3%˄ ||     7.83 |     7.56 |   -4%˄ | (run time too short) |
 | TPC-H 20 ||   207.64 |   207.75 |   +0%˄ ||     4.70 |     4.70 |   +0%˄ | (run time too short) |
 | TPC-H 21 ||   859.17 |   854.94 |   -0%˄ ||     1.15 |     1.16 |   +1%˄ | (run time too short) |
 | TPC-H 22 ||   140.31 |   144.28 |   +3%˄ ||     6.88 |     6.68 |   -3%˄ | (run time too short) |
 +----------++----------+----------+--------++----------+----------+--------+----------------------+
 | Sum      || 17301.77 | 17376.25 |   +0%  ||          |          |        |                      |
 | Geomean  ||          |          |        ||          |          |   -2%  |                      |
 +----------++----------+----------+--------++----------+----------+--------+----------------------+
 |    Notes || ˄ Execution stopped due to max runs reached                                         |
 +----------++----------+----------+--------++----------+----------+--------+----------------------+
```