# Profilers

To get a short introduction to profiling and the different profiling techniques you can read [this blogpost](https://medium.com/hyrise/need-for-speed-hyrise-e51d35075ad9).

This page will show you how to create measurements in Hyrise with these tools:
* [Callgrind (Valgrind)](#callgrind-valgrind)
* [Apple Instruments](#apple-instruments)
* [Intel vTune](#intel-vtune-profiler)
* [Gprof](#gprof)
* [USDT with SystemTap and dtrace](#usdt-with-systemtap-and-dtrace)

## Callgrind (Valgrind)

Callgrind is a code profiler, that is part of the [Valgrind instrumentation framework](http://valgrind.org/).


### Installation

#### Linux

The main Ubuntu package repository already contains the Valgrind framework. Hence, you simply have to run:

`sudo apt-get install valgrind kcachegrind`

in order to install the tool suite.

#### macOS

Valgrind is not supported on the current macOS version (High Sierra). In older versions it can be installed with `brew install valgrind`

You can install the visualization tool *qcachegrind* on macOS High Sierra though. This tool lets you explore the profiling results from a linux machine by importing the output files (as described in the next section).

To install *qcachegrind* run: `brew install qcachegrind`

### Usage

There are 2 possible ways of using callgrind:

1. Profile a whole program
2. Profile only a part of an application

In the next 2 subsections the different methods are described in detail.

Regardless of the used method the result of a run will be written in a file named `callgrind.out.<PID>`. In order to explore those results *kcachegrind* (respectively *qcachegrind*) might be the tool of your choice. *kcachegrind* is part of the *Valgrind* linux package. Simply run `kcachegrind callgrind.out.<PID>`. The graphic below depicts the user interface of *kcachegrind*. It provides some nice features, such as call graphs, execution time and frequency of a method, the callers and callees of a function, and so on.

![User interface of *kcachegrind*](https://i.imgur.com/h9iOro9.jpg)

#### Profiling an entire program

Let us assume we have the following simple piece of code we would like to profile:

```
#include <iostream>

int32_t add(int32_t addend1, int32_t addend2) {
    auto result = addend1 + addend2;
    const auto string_value = std::to_string(result);  
    std::cout << string_value << std::endl;
    return result;
}

int main(int argc , char *argv[]) {
    int32_t sum = 0;
    for (int32_t i = 0; i < 255; ++i) {
        add(sum, i);
    }
    return 0;
}
```

First of all we have to compile it the known way (via `g++ simple.cpp -o simple.out`). Then we can start profiling via:
`valgrind --tool=callgrind simple.out`

One might notice that the program's execution time is significantly slower (I had a slowdown factor of 100). This is because of the instrumentation profiling technique. Callgrind adds additional instructions to the code in order to profile it. 

The visualization of the output is depicted in the previous graphic. It shows, that the *main* method calls *add* 255 times. The *add* method itself takes 99.45 % of the execution time. Almost 56 % belong to the casting operation and 40.55 % are needed for the *std::cout* call.


#### Profiling a part of a program

This was a rather small code example. Let us think of a larger application, such as Hyrise. One might not want to profile the whole program, but only a few lines or a method of it. In order to do so, one has to include the callgrind library and tell the profiler when to start and stop profiling.

Imagine, we only want to find out, which part of the *add* method is slow. This is how the modified code looks like:

```
#include <iostream>
#include <valgrind/callgrind.h>

int32_t add(int32_t addend1, int32_t addend2) {
    CALLGRIND_START_INSTRUMENTATION;
    auto result = addend1 + addend2;
    const auto string_value = std::to_string(result);  
    std::cout << string_value << std::endl;
    CALLGRIND_STOP_INSTRUMENTATION;
    return result;
}

int main(int argc , char *argv[]) {
    int32_t sum = 0;
    for (int32_t i = 0; i < 255; ++i) {
        add(sum, i);
    }
    return 0;
}
```

Again, we have to compile the program first via: `g++ simple.cpp -o simple.out`. Then we run it with the following command:

`valgrind --tool=callgrind --instr-atstart=no ./simple.out`

The profiling results have changed in comparison to the previous method. The root node of the resulting call graph is no longer the *main* method, but the *add* method (see graphic below).

![Result of profiling *add*](https://imgur.com/VvY8OZh.jpg)

## Apple Instruments

Apple Instruments is a part of Apple’s Xcode tool set. To start the profiling you just need Xcode and a compiled Hyrise binary (clang on macOS).

When you start Instruments you can select _Time Profiler_, which can measure the total execution time for each function of a given program. The _Time Profiler_ has a button in the top left to select the processes which will be profiled. To profile a Hyrise binary you can click on _Choose Target_, navigate to the binary and select it. 

The fields _Arguments_ and _Working Directory_ can be filled now. If the cli command would look like this example
```
a@mac:/Users/a/hyrise$ ./cmake-build-release/hyriseBenchmarkTPCH --runs 50 --time 1000
```
the fields would have to look like this:
* _Arguments:_ `--runs 50 --time 1000`
* _Working Directory:_ `/Users/a/hyrise`

Now click on _Choose_. That's it. You can click on the record button (top left corner) to execute the binary. When it is finished (or already while it is executing) the execution times for each function can be inspected.

Tip 1: [Display the console output in Instruments](https://stackoverflow.com/a/26199113/5203308),
Tip 2: If you want to change the _Arguments_ or _Working Directory_ fields you first have to navigate to the binary and select it again.

## Intel vTune Profiler

Intel vTune Profiler is a commercial profiler and part of the *Parallel Studio*, but available for free to students. It is available for Windows, Linux and macOS, however, local data collection on macOS is not supported. It performs statistical sampling. It features different analysis types and has access to performance counters in Intel CPUs.

### Installation

Register on the [Intel page for a Parallel Studio license](https://software.intel.com/en-us/qualify-for-free-software/student) and download the installer. Run the installer and follow the instructions.

If you want to profile code on the same machine, it is recommended to install the kernel driver.

When collecting data on Linux, it is suggested to change two runtime kernel parameters:
* Allow processes to trace other processes: `echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope`
* Allow processes to get event data about other processes: `echo 0 | sudo tee /proc/sys/kernel/perf_event_paranoid`

### Running analyses

In order to get not only function names, but also call stack information (highly recommended), the binary needs to contain debug symbols. We therefore suggest building the binary in CMake build type `RelWithDebInfo`.

The profiler can be run locally or even remotely via SSH. Remote data collection, however, requires vTune Profiler to be installed also on the remote machine.

It suports starting an analysis in "paused" state, which means that the analyzed program will start running, but no data will be collected. This is useful to skip uninteresting parts. If e.g. initial data generation should be skipped, there is the option *Analysis Target -> [x] Automatically resume collection after (sec)*.

![vTune Amplifier - Memory Access - Bottom-up view](https://i.imgur.com/YT725aw.png)


#### Analysis types

This is not a complete list. Here, we only highlight analysis types that we found useful for our needs.

##### Basic Hotspots

This performs code profiling like other tools, giving suggestions on expensive code parts ("hotspots"). It does not require the kernel driver to be installed.

##### Advanced Hotspots

This type performs code profiling aided by the kernel driver, which allows finer resolution and lower overhead. It also presents some performance counter values. We found that it provides more data, but finally leads to a more cluttered result.

When using this type, we suggest picking *Event mode: USER* to prevent system and kernel methods from being collected.

##### Memory Access

This analysis uses hardware events to analyze memory accesses, showing memory bandwidth utilization, cache misses and information about memory-bound methods. It seems to only work on CPUs based on Sandy Bridge and newer.

##### General Exploration

This analysis collects all available performance events. Since only a subset of these counters can be active at any given time, it usually needs to run the application multiple times to collect all data.

Unfortunately, the event names are often not self-explanatory. A description of each event can be found in the "Analysis Type" tab when viewing the analysis result.

#### Comparison

Two analysis results can be compared, yielding a diff that shows changes between these two results. Because of statistical sampling, noise is introduced in every result which leads to a noisy diff. Usually, only the top changes are of interest.

We found that sometimes, stack frame information is garbled or lost and functions appear multiple times in different locations. This makes it harder to see what is really relevant.

## Gprof

Gprof is a performance analysis tool, that is part of the GNU project for [GNU Binutils](https://www.gnu.org/software/binutils/). It is a hybrid code profiler using both instrumentation and sampling technique.

A major drawback of the profiler is the bad visualition of the profiling results.

### Installation (Linux)

Gprof is only available on Linux so far. It does not understand Mach-O executables. Thus, it cannot be used to profile OS X programs.
Normally, the profiler is already preinstalled on the Linux operating system. Otherwise, run:

`sudo apt-get install binutils`

### Usage


First of all you need to compile Hyrise with `-pg` flags as follows:

`cmake -DCMAKE_C_FLAGS=-pg -DCMAKE_CXX_FLAGS=-pg -DCMAKE_BUILD_TYPE=Debug ..`

With these flags the compiler inserts the instrumentation code during the compilation. After making your project, run the program you want to profile. Let us do this with TPC-H benchmark query 1:

`./cmake-build-debug/hyriseBenchmarkTPCH -r 10 -s 1 -c 1000000 --queries 1`

A new file called *gmon.out* will be created in your working directory. It contains the sampling information of the profiled program. In order to see the results you have to run:

`gprof ./cmake-build-debug/hyriseBenchmarkTPCH gmon.out` (Note: you do not need to pass command line parameters to your executable)

The results are printed to the console. You may want to pipe it to a file.
So far we did not find the perfect visualization tool for gprof so far. A good tool is [`gprof2dot`](https://github.com/jrfonseca/gprof2dot). In combination with *graphviz* it is capable of rendering the call graph as an image. The command for that is the following:

`gprof ./cmake-build-debug/hyriseBenchmarkTPCH gmon.out | gprof2dot | dot -Tpng -o output.png` (here we pipe gprofs output to gprof2dot script)

Gprof2dot has a few parameters for tuning. The most important ones are:
 
- `-n <FLOAT>`: eliminate nodes below this threshold
- `-s`: strip function parameters, template parameters, and const modifiers from demangled C++ function names
- `-w`: wrap function names

## USDT with SystemTap and dtrace

We removed dtrace support with https://github.com/hyrise/hyrise/pull/2480. If you are interested in dtrace and systemtap, please have a look at the #2480 and the content of this page before 2024-02-09.