# Profilers

To get a short introduction to profiling and the different profiling techniques you can read [this blogpost](https://medium.com/hyrise/need-for-speed-hyrise-e51d35075ad9).

This page will show you how to create measurements in Hyrise with these tools:
* Callgrind (Valgrind)
* Apple Instruments
* Performance API (PAPI)
* Intel vTune

## Callgrind (Valgrind)

Callgrind is a code profiler, that is part of the [Valgrind instrumentation framework](http://valgrind.org/).


### Installation

#### Linux

The main Ubuntu package repository already contains the Valgrind framework. Hence, you simply have to run:

`sudo apt-get install valgrind`

in order to install the tool suite.

#### macOS

Valgrind is not supported on the current macOS version (High Sierra). In older versions it can be installed with `brew install valgrind`

You can install the visualization tool *qcachegrind* on macOS High Sierra though. This tool lets you explore the profiling results from a linux results by importing the output files (as described in the next section).

To install *qcachegrind* run: `brew install qcachegrind`

### Usage

There are 2 possible ways of using callgrind:

1. Profile a whole program
2. Profile only a part of an application

In the next 2 subsections the different methods are described in detail.

Regardless of the used method the result of a run will be written in a file named `callgrind.out.<PID>`. In order to explore those results *kcachegrind* (respectively *qcachegrind*) might be the tool of your choice. *kcachegrind* is part of the *Valgrind* linux package and does not need to be installed additionally. Simply run `kcachegrind callgrind.out.<PID>`. The graphic below depicts the user interface of *kcachegrind*. It provides some nice features, such as call graphs, execution time and frequency of a method, the callers and callees of a function, and so on.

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

On might notice that the program's execution time is significantly slower (I had a slowdown factor of 100). This is because of the instrumentation profiling technique. Callgrind adds additional instructions to the code in order to profile it. 

The visualization of the output is shown in the previous picture. It shows, that the *main* method calls *add* 255 times. The *add* method itself takes 99.45 % of the execution time. Almost 56 % belong to the casting operation and 40.55 % are needed for the *std::cout* call.


#### Profiling a part of a program

This was a rather small code example. Let us think of a larger application, such as *hyrise*. One might not want to profile the whole program, but only a few lines or a method of it. In order to do so, one has to include the callgrind library and tell the profiler when to start and stop profiling.

Imagine, we only what to find out, which part of the *add* method is slow. This is how the modified code looks like:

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

## Performance API (PAPI)

TODO

## Intel vTune

TODO


-----
This page is going to be updated regularly during the next months.