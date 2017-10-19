This short tutorial explains how to get, setup, and run Hyrise. Please refer to our [readme](https://github.com/hyrise/hyrise/blob/master/README.md) for specific build/compiler options.

### Get the Hyrise source code

1. Clone the repository: `git clone git@github.com:hyrise/hyrise.git`
1. Enter the Hyrise directory: `cd hyrise`

### Install the dependencies and prepare the build

1. Let the install script handle Hyrise's dependencies: `./install.sh`
1. Create the build directory: `mkdir cmake-build-debug && cd cmake-build-debug`
1. Generate Makefiles: `cmake ..`
1. Build the Hyrise Console: `make hyriseConsole -j [#Threads]
1. Leave the build directory: `cd ..`

### Run Hyrise

1. Start the console: `./cmake-build-debug/hyriseConsole`
1. Get instructions: `help`
1. Load small TPC-H example tables: `script src/test/tables/tpch/load.script`