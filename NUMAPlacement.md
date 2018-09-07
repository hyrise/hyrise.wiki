# NUMA Placement

Once we go over the limits of a single CPU (28 cores, 1.5 TB memory) and add a second CPU, we end up having Non-Uniform Memory Access (short NUMA). When some memory is located on a different processor, it has higher access costs both in terms of latency and throughput. Reducing the impact of this is the goal of our NUMA components. If we run on a non-NUMA system, most of the components described here are reduced to no-ops or removed altogether.

Our NUMA support is still under development and we can not yet claim to be NUMA-aware.

## Initial Allocation

We use [Polymorphic Memory Resources (PMR)](https://en.cppreference.com/w/cpp/memory/memory_resource) for all data structures that should be explicitly placed on a certain NUMA node. Currently, we define `pmr_vector = std::vector<T, PolymorphicAllocator<T>>;` and `pmr_concurrent_vector ~ tbb::concurrent_vector<T>`. To allocate such a vector on a given node, you need to pass a `polymorphic_allocator`, which you get from the `memory_resource`. In this example, a value segment is allocated on NUMA node 3:

```
const auto alloc = PolymorphicAllocator<Chunk>(NUMAPlacementManager::get().get_memory_resource(3));
auto value_segment = std::allocate_shared<ValueSegment<int>>(alloc, alloc);
```

You can also use `NUMAPlacementManager::get_next_memory_resource`, for which the placement manager gives you the memory resource considered "best" for the next allocation. Currently, this is simply round robin.

## Migration

Chunks are migrated using the `ChunkMigrationTask`, which asynchronously moves a chunk's memory to a different node by copying the contents. Migration decisions are made by the `MigrationPreparationTask`, which calculates the utilization of the chunks both in terms of memory and bandwidth usage.

## Scheduling

Scheduler support for NUMA is still under development.