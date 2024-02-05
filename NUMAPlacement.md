# NUMA Placement

Once we go over the limits of a single CPU (28 cores, 1.5 TB memory) and add a second CPU, we end up having Non-Uniform Memory Access (short NUMA). When some memory is located on a different processor, it has higher access costs both in terms of latency and throughput. Reducing the impact of this is the goal of our NUMA components. If we run on a non-NUMA system, most of the components described here are reduced to no-ops or removed altogether.

Our NUMA support is very limited and we can not yet claim to be NUMA-aware.
Experiments in 2023 showed that active placement of chunks/tables and scheduling operators accordingly did not have a positive impact in all cases (see https://github.com/hyrise/hyrise/pull/2598).