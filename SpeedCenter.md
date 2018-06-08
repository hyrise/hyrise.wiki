# Speed Center
We are using an adapted version of PyPy's [Speed Center](http://speed.pypy.org/) to track the performance of Hyrise over time. From within HPI, it can be accessed on [athen](https://athen.eaalab.hpi.uni-potsdam.de). For each commit in the master, we automatically build a release version of Hyrise and execute various benchmarks, both [micro benchmarks](TODO) and end-to-end benchmark suites, such as [TPC-H](TODO).

This allows us to track how our changes hopefully improve the speed of Hyrise over time and notice performance issues that get introduced by accident.

![](figures/speedcenter.png)

## Code and Installation
The modified code, the build scripts, and installation instructions are stored in [a separate repository](TODO).