# Table and Chunk Layout

In Hyrise, each table is implicitly horizontally partitioned into one or multiple units. These units are called chunks:

* All chunks of a table share the same relational structure
* The data in one column (e.g., customer.name) is thus split over different chunks. Within these chunks, it is stored in so-called segments. Across all chunks, the segments constitute the entire column.
* Chunks can only hold a certain amount of tuples. Each table defines this *maximum chunk size*. Chunks cannot contain more than 2^32 tuples.
* New tuples are added to the most recent chunk until this chunk reaches the maximum chunk size
* When a chunk cannot take any further tuples, a new chunk is created and the just filled chunk is considered immutable. Tuples are neither updated nor deleted, Hyrise follows an **insert-only** approach. The visibility of outdated tuples is handled via [MVCC](Mvcc). 

## Life Cycle of Chunks

As shortly outlined above, chunks pass through multiple stages:

* Chunks start as being mutable and write-optimized, consisting of so-called value segments which simply hold the inserted values without the application of any compression
* Over time, chunks are becoming more and more read-optimized
	* As soons as a chunk is filled up, it becomes immutable
	* Asynchronously, Hyrise applies [compression](Compression) techniques to immutable chunks. Thereby, value segments are replaced with [encoded segments](sourceCodeLink)
	* With increasing age, certain chunks are possibly accessed less frequently and more heavyweight compression compression could be applied or chunks could be moved to other storage tiers


## Research Notes
   * Over the past years multiple databases started to use some kind of chunking/horizontal table partitioning concept in contrast to previous columnar databases such as SAP HANA, MonetDB
   * Examples are [HyperDB](http://hyper-db.de), [PelotonDB](http://pelotondb.io), [DuckDB](https://duckdb.org), [Quickstep](https://quickstep.cs.wisc.edu) or SAP Vora
   * An interesting argument for chunking can be found here: http://www.vldb.org/pvldb/vol6/p1474-chasseur.pdf
