# Profilers

To get a short introduction to profiling and the different profiling techniques you can read [this blogpost](https://medium.com/hyrise/need-for-speed-hyrise-e51d35075ad9).

This page will show you how to create measurements in Hyrise with these tools:
* Callgrind (Valgrind)
* Apple Instruments
* Performance API (PAPI)
* Intel vTune

## Callgrind (Valgrind)

TODO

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