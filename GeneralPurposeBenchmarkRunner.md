The `BenchmarkRunner` is the new core class for running Benchmarks. It expects a config, a set of tables to load, and a set of queries to execute. 

### Config
The config (`BenchmarkConfig`) contains some options to, e.g, be verbose, set the chunk size, or enable the scheduler. The full set of options can be viewed with `./build/hyriseBenchmark --help`. The config can be specified via command line options or via a JSON config file. They behave identically, so the arguments from the command line can just be copied into a valid JSON. If a JSON config is specified, no other command line options may be present. All non-present options will be set with their default values.

Example: 
```bash
> ./build/hyriseBenchmark --verbose --chunk_size=1000 --queries="my-queries.sql" --tables="my-tables"
```

can also be written as

```bash
> cat config.json
{
    "verbose": true,
    "chunk_size": 1000,
    "queries": "my-queries.sql",
    "tables": "my-tables"
}

> ./build/hyriseBenchmark config.json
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
Aditionally to the normal config, a config for column encodings can be provided. To do this, set the `encoding` option to a `.json` file that contains the encoding rules. The encoding config represents the column encodings  (applied to all segments of a column) specified for a benchmark. If encoding (and vector compression) were specified via command line args, this will contain no custom encoding mapping but only the column default.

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
    "encoding": "Dictionary,
    "compression": "SIMD-BP128",
  },

  "type": {
    "int": {
      "encoding": "FrameOfReference"
    }
  },

  "custom": {
    "nation": {
      "id": {
        "encoding": "Dictionary",
        "compression": "Fixed-size byte-aligned"
      }
    }
  }
}
```

This will encode the `id` column of the `nation` table with a fixed-size byte-aligned dictionary, all other columns that are of type `int` with a frame-of-reference encoding and the rest with a SIMD bit-packed 128 dictionary.

### Using the `BenchmarkRunner` programatically
As an example, the `hyriseBenchmarkTPCH` is basically just a wrapper around the `BenchmarkRunner`. It uses the options that it provides and adds some new ones (`scale`, `queries`, which is interpreted differently). When writing a wrapper around the `BenchmarkRunner`, three main things need to be done. 1) parse the custom args, 2) create all necessary tables, and 3) start the runner. For an example implementation, have a look at [tpch_benchmark.cpp](https://github.com/hyrise/hyrise/blob/master/src/benchmark/tpch_benchmark.cpp).

# Comparing Benchmark Results

If you run a benchmark twice (e.g., with old and new code) and store the JSON result, you can use `python ./scripts/compare_benchmarks old.json new.json` to easily compare the results:

![](https://user-images.githubusercontent.com/575106/41331748-f289d372-6eda-11e8-92d5-ff0e1f7589f5.png)

Right now, this only works if the benchmark results use the same configuration (e.g., for TPC-H: The same selection of executed queries). If you feel like it, you can expand the python script so that it can deal with different benchmark configurations.