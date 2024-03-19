This short tutorial explains how to get, setup, and run Hyrise. Please refer to our [readme](https://github.com/hyrise/hyrise/blob/master/README.md) for specific build/compiler options.

### Get the Hyrise source code

1. Clone the repository: `git clone --recursive git@github.com:hyrise/hyrise.git`
1. Enter the Hyrise directory: `cd hyrise`

### Install the dependencies and prepare the build

1. Let the install script handle Hyrise's dependencies: `./install_dependencies.sh`
1. Create the build directory: `mkdir cmake-build-debug && cd cmake-build-debug`
1. Generate Makefiles: `cmake ..`
1. Build the Hyrise Console: `make hyriseConsole -j [#Threads]`
1. Leave the build directory: `cd ..`

In case you are using an unsupported system and are seeing compiler errors, you can turn off the extraordinarily strict compiler flags by passing `-DHYRISE_RELAXED_BUILD=On` to cmake.

For most users, we recommend using the [Ninja build system](https://ninja-build.org) (install it via `brew install ninja` or `apt install ninja-build`). When calling `cmake`, pass `-G Ninja` to use ninja (e.g., `cmake -DCMAKE_BUILD_TYPE=Release -G Ninja ..`). Ninja is faster than `make` in most cases and automatically uses all system threads (thus, there is no need to pass `-j`).

### Run Hyrise

1. Start the console: `./cmake-build-debug/hyriseConsole`
1. Get instructions: `help`
1. Generate TPC-H tables: `generate_tpch 0.1` (where `0.1` corresponds to roughly 100MB of data being generated)
1. Execute test statement: `SELECT * FROM nation;`
1. Execute TPC-H statements (e.g. TPC-H 5): 

```sql
SELECT n_name, SUM(l_extendedprice * (1.0 - l_discount)) as revenue FROM
customer, orders, lineitem, supplier, nation, region WHERE c_custkey =
o_custkey AND l_orderkey = o_orderkey AND l_suppkey = s_suppkey AND
c_nationkey = s_nationkey AND s_nationkey = n_nationkey AND n_regionkey
= r_regionkey AND r_name = 'ASIA' AND o_orderdate >= '1994-01-01' AND
o_orderdate < '1995-01-01' GROUP BY n_name ORDER BY revenue DESC;
```

6. Experiment with our visualization (graphviz needed): `visualize [QUERY]`


Please refer to the console's `help` function, our [readme](https://github.com/hyrise/hyrise/blob/master/README) or [wiki](https://github.com/hyrise/hyrise/wiki) for further information.

## Run the TPC-H benchmark

1. Simply execute `hyriseBenchmarkTPCH` in your build folder. If you have built Hyrise in a debug mode, you will receive a warning telling you that the numbers are not representative for the actual performance.
1. To change parameters such as the scale factor or the default execution time, have a look at `hyriseBenchmarkTPCH --help`.

More details and some limitations can be found [here](https://github.com/hyrise/hyrise/wiki/TPCH).