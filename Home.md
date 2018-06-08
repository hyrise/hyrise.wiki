![HYRISE](https://hpi.de/fileadmin/user_upload/fachgebiete/plattner/projects/HYRISE/hyrise.png)
# About Hyrise

Hyrise is an experimental in-memory storage engine designed and developed at the Enterprise Systems research group at the Hasso Plattner Institute in Potsdam, Germany. Hyrise has undergone a major redesign in 2017 and has recently been released [a new version](ComparisonToHyrise1) with a completely rewritten codebase. While most of the core concepts remain the same, it has now a cleaner and more stable codebase that should be easier to understand for students and researchers. One of the ideas behind Hyrise is to provide a flexible platform for research in the area of in-memory data management, allowing to conduct experiments around new data management concepts.

* Hyrise is a strictly **relational database**, aiming at full **[SQL support](SQL)** . We support **stored procedures**, which are stored as named, static entries in our otherwise automatic query cache. **Views** are stored virtually as logical query plans that get embedded at planning time before the entire query gets [optimized](Optimization-Strategies).
* In addition to [our console](FirstSteps), which supports helpful debugging features like inline query plan visualization, we also have a [server](Networking) that implements the **PostgreSQL wire protocol**.
* All data is stored **in-memory**. Currently, only columnar storage is supported, but row-based or hybrid storage is [conceptually possible](ComparisonToHyrise1). Tables are horizontally partitioned into [**chunks**](TableAndChunkLayout), which can be [compressed](Compression) and migrated across [NUMA nodes](NUMAPlacement).
* We use **[MVCC](MVCC)** to guarantee atomicity and isolation. Logging and Checkpointing as means for durability are currently under development. We do not yet support any primary key or other consistency constraints that have to be enforced.
* Data can optionally be **[indexed](IndexesAndFilters)** for easier access to point data. For non-indexed data, we make use of different types of **[filters](IndexesAndFilters)** to reduce the number of chunks that need to be accessed. Finding the sweet spot between different types of indexes and filters is part of our [research](ResearchProjects).
* Our [**JIT** compiler](JIT) uses code specialization and operator fusion to compile multi-operator executables that can run certain queries faster than our [traditional operator model](Operators). We are working on bringing support for more operators into the JIT subsystem and on automatically identifying queries that profit from it.

We are now at a point where most of the core features are implemented. As a next step, we are focusing on performance, both single- and [multi-threaded](Scheduling). Currently, our performance numbers are not yet competitive, but we hope to be there soon.

Please have a look at the sidebar to navigate through our wiki.

## Development Mode

Hyrise is developed by the [research group of Prof. Plattner](https://hpi.de/plattner) at the [Hasso Plattner Institute](https://hpi.de) in Potsdam, Germany. It is a joint effort by our PhD students, student assistants, and graduate students who contribute as part of a seminar, a master's project, or their master's thesis.

While virtually all development is done at HPI, we encourage external researchers to use Hyrise and to adapt it to their needs. We will gladly help with such efforts.