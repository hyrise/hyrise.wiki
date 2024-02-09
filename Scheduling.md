# Scheduling

## Scheduling is optional

While `hyriseServer` uses the multi-threaded `NodeQueueScheduler` (see below), the benchmark binaries currently default to the sequential scheduler. The flag `--scheduler` allows to enable the multi-threaded scheduler.

## NodeQueueScheduler

The NodeQueueScheduler is the main scheduler in Hyrise. It creates task queues per NUMA node and workers are pinned to hardware threads (either all available or a limited set when constrained by `numactl` or `--cores).
Worker mainly pull tasks from their assigned NUMA node queue and only steal from distant queues when their queue is empty.

## Inter-Query Parallelism

When a scheduler is enabled, multiple queries can be executed at the same time. [Multi-Version Concurrency Control](MVCC) makes sure that modifying queries respect the ACID criteria.

## Inter-Operator Parallelism

For execution, [operators](Operators) are wrapped in `OperatorTask`s. While the former deal with the relational algebra side of things, the latter are responsible for being executed in the correct order and aborting if a transaction fails. We express dependencies between operators as a directed acylic graph of successors. If a task is complete, it decrements the predecessor count of its successors. Once the count is zero, the successor tasks either asks the scheduler to be scheduled or, if no scheduler exists, executes within the current thread.

## Intra-Operator Parallelism

If the processing steps within an operator should be executed in parallel, we can use the `JobTask` to spawn tasks on a sub-operator granularity. Their interface is the same as that of `std::thread`, only that the resulting tasks are scheduled by our scheduler and are not mapped to a thread in the operating system. If we wanted to calculate the sum of a segment stored as `ValueSegment<int>`, we could parallelize it across chunks as follows:

```
auto table = [...];
auto tasks = std::vector<JobTask>{};
auto total_sum = std::atomic_int{0};
const auto chunk_count = table->chunk_count();
for(auto chunk_id = ChunkID{0}; chunk_id < chunk_count; ++chunk_id) {
	tasks.emplace_back([chunk_id, &total_sum]() {
		const auto& chunk = table->get_chunk(chunk_id);
                if (!chunk) {
                	continue;  // chunk is deleted.
                }
		const auto& value_segment = std::dynamic_pointer_cast<ValueSegment<int>>(chunk->get_segment(0));

		auto partial_sum = int32_t{0};
		for (const auto value : value_segment->values()) {
			partial_sum += value;
		}
		total_sum += partial_sum;
	});
}
Hyrise::get().scheduler()->schedule_and_wait_for_tasks(tasks);
```