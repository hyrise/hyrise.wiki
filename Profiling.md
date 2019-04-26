# Profilers

To get a short introduction to profiling and the different profiling techniques you can read [this blogpost](https://medium.com/hyrise/need-for-speed-hyrise-e51d35075ad9).

This page will show you how to create measurements in Hyrise with these tools:
* [Callgrind (Valgrind)](#callgrind-valgrind)
* [Apple Instruments](#apple-instruments)
* [Intel vTune](#intel-vtune-amplifier)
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

## Intel vTune Amplifier

Intel vTune Amplifier is a commercial profiler and part of the *Parallel Studio*, but available for free to students. It is available for Windows, Linux and macOS, however, local data collection on macOS is not supported. It performs statistical sampling. It features different analysis types and has access to performance counters in Intel CPUs.

### Installation

Register on the [Intel page for a Parallel Studio license](https://software.intel.com/en-us/qualify-for-free-software/student) and download the installer. Run the installer and follow the instructions.

If you want to profile code on the same machine, it is recommended to install the kernel driver.

When collecting data on Linux, it is suggested to change two runtime kernel parameters:
* Allow processes to trace other processes: `echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope`
* Allow processes to get event data about other processes: `echo 0 | sudo tee /proc/sys/kernel/perf_event_paranoid`

### Running analyses

In order to get not only function names, but also call stack information (highly recommended), the binary needs to contain debug symbols. We therefore suggest building the binary in CMake build type `RelWithDebInfo`.

The profiler can be run locally or even remotely via SSH. Remote data collection however requires vTune Amplifier to be installed also on the remote machine.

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

USDT(**U**ser-Level **S**tatically **D**efined **T**racing) is an alternative way of instrumenting your application code. In comparison to some other profilers (such as callgrind and gprof) one can exactly define where to instrument the code and what to trace. Therefore, you have to define probes (see [probes](#probes)) in your code. Furthermore, a script (description in section [SystemTap files](#systemtap-files)) is needed, that receives and processes the fired events. The big advantage of USDT is, that one can attach/detach the tracer on demand. The script can be started before running the program's binary or in the meantime. If not attached, the probe just has a very little execution time, since this is only a few lines of assembly code (4 NOPs). When attached, the execution time might go up a little, depending on the frequency and complexity of the probe.

### Installation

##### Linux

The SystemTap package is available in the standard Linux repository. Thus, you only have to run

`sudo apt install systemtap systemtap-sdt-dev`

in order to install the necessary packages.

##### Mac OS

SystemTap is not available on Mac OS systems. Even compiling its source code does not work. Hence, there is a need for an alternative tracer. Dtrace is one of the most common ones. However, the code probes have a different style compared to SystemTap. The tokens are converted automatically. For a detailed description how this works, see [here](https://github.com/hyrise/hyrise/wiki/Profiling#internal-code-probe-conversion).
Dtrace should already be installed on Apple systems, since it comes with Xcode.

A version for Debian-like systems is under development.

**NOTE**: System integrity protection (SIP) is enabled by default. This safety feature prohibits the usage of USDT in combination with dtrace. You can fully disable SIP, but also partially by allowing the usage of dtrace. A detailed description how this can be achieved, have a look this [post](https://stackoverflow.com/a/33584192).

### Probes

SystemTap probes have the following syntax:
1. `DTRACE_PROBE(provider, probe_name)` OR
2. `DTRACE_PROBEN(provider, probe_name, arg1, arg2, ..., argN)` (with N > 0, N <= 12)

As you can see, the probe definition depends on the arguments passed to it. Let us have a closer look at those:
- **provider**: This is an arbitrary symbol, that identifies the application or module.
- **name**: A symbol identifying the probe. It is possible to use a probe with the same name at different points within the code. However, it is not advisable to have a different amount of arguments in this case.
- **arg1, ... , argN**: You can pass a fixed number of arguments to your probe. These can be primitive types (*int*, *long*, *float*, *string*) or pointer values. The probe's definition depends on the amount of these arguments. Here are two small examples:

1. `DTRACE_PROBE(hyrise, task_created)`
2. `DTRACE_PROBE2(hyrise, task_started, _id, _description)`

The first probe has no additional arguments. Hence, its constructor is not *DTRACE_PROBE0* but *DTRACE_PROBE*. This probe seems to be useless, but it is not. For example, you can get the timestamp when the event was fired. Indeed, this is the topic of the next section.

Probe no. 2 has **two** additional arguments. For this reason the constructor is *DTRACE_PROBE***2**. The arguments could be of the type *uint32_t* and *std::string* in this case.

(Only on Linux systems) In order to verify, that your binary contains probes, you can run `readelf -n <path/to/binary>` (if *readelf* is not installed, run `sudo apt install binutils`). The command line output should look like:

```
...

Displaying notes found in: .note.stapsdt
  Owner                 Data size   Description
  stapsdt              0x00000048   NT_STAPSDT (SystemTap probe descriptors)
    Provider: hyrise
    Name: job_start
    Location: 0x00000000002adfa1, Base: 0x0000000000b83712, Semaphore: 0x0000000000000000
    Arguments: 4@24(%rdi) 32@224(%rdi) 8@%rdi
...
```

##### Writing your own probes

- In order to convert code probes properly both provider and probe name must be uppercase. We added an assertion for this.
- SystemTap scripts are written in SystemTap language which is similar to `C` programming language. Dtrace scripts are written in `D`. Some basic operations, such as if-statements or loops, are not available. Furthermore, some functions might not be available or have a different name.
- In some cases you may wish to have an identifier. Therefore, we used `this` in some cases (but also other objects). SystemTap automatically converts these objects to addresses of type `long`. Dtrace cannot handle those pointers. Hence, you have to add `reinterpret_cast<uintptr_t>(this)`
- Dtrace cannot handle `std::string`s but `char*`

##### Internal code probe conversion

Dtrace probe names are a concatenation of the provider and probe name joined by an underscore. We do this with the help of a macro file. Here is an example how the probes are converted:

Probe as it appears in the code (SystemTap compatible): DTRACE_PROBE1(HYRISE, DEMO_PROBE, some_variable)

Converted probe (Dtrace compatible): HYRISE_DEMO_PROBE(some_variable)

If the generated token (HYRISE_DEMO_PROBE in this case) is not defined, an error would be raised. In order to avoid this, we wrote a CMake command, that generates another macro file containing an empty definition. This definition will be used, if there is no other available.

### SystemTap files

The SystemTap script allows users to monitor activities of a running Linux system. It contains handlers, that listen to specific events - called probes. Once an observed event occurs a subroutine is started in order to collect, evaluate, filter or summarize data.

##### Probe design

The probe's design is relatively simple: `probe event {statements}` followed by a statement block enclosed by braces (`{}`). The code within this block is written in SystemTap language, which has the syntax and semantic of C code. Let us have a look at the following example and then analyze it step by step:
```
   1   global job_start
   2   
   3   probe process(@1).provider("hyrise").mark("job_start")
   4   {
   5       /*
   6         arg1: _id (int) 
   7         arg2: _description  (string)
   8         arg3: this  (long, needed as identifier)
   9       */
   10   
   11       job_start[$arg3] = gettimeofday_us()
   12       description = user_string($arg2)
   13       printf("Starting job with id %i\n"
   14              "\tCalled by %s\n"
   15              "\tRunning on cpu %i\n"
   16              "\tDescription: \"%s\"\n", $arg1, job_caller[$arg3], cpu(), description)
   17   }
```
The underlying probe in the code is: `DTRACE_PROBE3(hyrise, task_started, _id, _description, this)`

At the beginning of the script the global variable `job_start` gets defined. This variable is shared among all probes. We will use it as an associative array storing the job as a key and its starting point as value. One does not need to specify a variable's type at all. It is automatically inferred by the translator.

The third line specifies the observed event. With `process()` the binary containing the USDT probes is selected. In this example the first argument passed to the session should contain the path to it. After that, the provider and probe name are selected. Those specify the probe within the code we want to listen to. This line is followed by the statement block, that reaches until line 17.

Skipping the comment, the first command executed is located in line 11. The current time with micro second precision is stored in the global variable `job_start`. The function `gettimeofday_us()` is just one out of many timestamp functions supported by SystemTap. With `$argN` one can access the N-th argument of a probe. In this case the 3rd argument of the DTRACE_PROBE - which is *this* - serves as the key. Actually, we do not use the variable in this probe. It simply shows what possible is.

After that, the second argument of the probe is evaluated. Since this is a *string*, it needs special attention. Depending whether it is defined in user-space (which it should be when talking about USDT) or kernel-space, the programmer has to call `user_string` or `kernel_string` respectively in order to retrieve the string.

Finally, the results are printed. The function `cpu()` analyzes, on which CPU the process is running on. There are also different print functions for different purposes. For example, `println()` does not support variable substitution, but adds a line terminator at the end of the string.

Generally, there are a lot of functions supported by SystemTap. Most of them are listed [here](https://sourceware.org/systemtap/tapsets/) in combination with a small description. Here are some functions, that are worth knowing:
- @hist_log(array) - Print logarithmic histogram on console
- @hist_lin(array, min, max, stepping)  - Print linear histogram on console
- aggregate functions like @count(array), @sum(array), @min(array), @max(array), @avg(array)
- print_ubacktrace() - Get stack trace
- ucallers(long) - Get the first n callers

Besides tracing user-level probes, SystemTap is also able to trace kernel and module probes, e.g.:
`probe kernel.function("*@net/socket.c") { }`
`probe module("ext3").function("*") { }`

Furthermore, there are 3 types of asynchronous events: *begin*, *end* and *timer events*. The *begin* probe starts at the beginning of a SystemTap session, whereas *end* will be executed after terminating the execution. Timer probes are running regularly. Attention: Their probe definition has a different style.  Here are 2 small examples of such probes:

```
// Print the first argument passed to SystemTap session, which is supposed to be the probed binary
probe begin
{
    printf("Probing binary %s\n", @1)
}
```

```
// Print "Hello World!" every 10 ms
probe timer.ms(10)
{
  println("Hello World!")
}
```


##### Executing a script

Execute your SystemTap script via `stap <path/to/stap_file.stp>`. You will need privileged rights in order to run it. Either you run it via 'sudo' or you join *stapdev* and *stapusr* group. Note: After you execute the command, tracing will NOT start immediately, because there are happening several things in the background (make them visible via `-v` option): First of all, SystemTap checks whether there are existing scripts ([tapsets](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/systemtap_beginners_guide/understanding-tapsets)) used and substitutes them if necessary. After that the script will be compiled to C code. Then, the compiler creates a kernel module from it. SystemTap loads this module and enables the containing probes. As soon as an event is fired, the specified routine will be executed. After terminating the session, all probes will be disabled and the module gets unloaded.

##### Writing a dtrace probe

1. Add a probe to the code, considering the points above.
2. Add it to the provider.d file
3. Generate a header file by running `dtrace -h -s provider.d` and `make` the project
4. Write your dtrace script
5. Run it via `dtrace -s <path/to/script> -c "<command to be executed>"` OR
   `dtrace -s <path/to/script> -p <PID>`

##### Known issues

We experienced a crash of the SystemTap session, as soon as the handler gets more complex. In our case, we analyzed the stack trace every time the probe was fired. Due to a high frequency of events, the script crashed relatively fast.

##### Further reading

If you are looking for further reading material or SystemTap language documentation, I suggest the following sites:

- Basic description of SystemTaps capabilities: [https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/systemtap_beginners_guide/understanding-tapsets](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/systemtap_beginners_guide/understanding-tapsets)
- Short tutorial [https://sourceware.org/systemtap/tutorial.pdf](https://sourceware.org/systemtap/tutorial.pdf)
- Method overview with short description: [https://sourceware.org/systemtap/tapsets/](https://sourceware.org/systemtap/tapsets/)
- Full method documentation (732 page pdf): [https://sourceware.org/systemtap/tapsets.pdf](https://sourceware.org/systemtap/tapsets.pdf)

### Dynamic Tracing

Dynamic tracing is a different approach of analyzing a program. In contrast to USDT the programmer does not need to place probes within the code. However, tracing capabilities are limited. On the one hand, you can easily analyze function execution times, functions arguments and return values. On the other hand, access to local variables or function arguments is limited. Here is an example of dynamic tracing:

```
probe process(@1).function("*chunk*").return
{
    time = gettimeofday_us() - @entry(gettimeofday_us())
    printf("Execution time is %i μs\n", time)
}
```

This probe calculates the execution time of all methods containing the word *chunk*. NOTE: The compilation time of this script is relatively high.

If you wish to profile a specific function, SystemTap identifies it via its mangled name as soon as you are probing a release build. Whereas you can use the demangled name in builds with debug information.

-----
This page is going to be updated regularly during the next months.