# Table and Chunk Layout

**Figure of Layout here (aus Max' MA?)**

In Hyrise, each table is implicitly horizontally partitioned into one or multiple units. These units are called chunks:

* All chunks of a table share the same relational structure
* Chunks can only hold a certain amount of tuples. Each table defines this *maximum chunk size*. Chunks cannot contain more than 2^32 tuples.
* New tuples are added to the most recent chunk until this chunk reaches the maximum chunk size
* When a chunk cannot take any further tuples, a new chunk is created and the just filled chunk is considered immutable. Tuples are neither updated nor deleted, Hyrise follows an **insert-only** approach. The visibility of outdated tuples is handled via [MVCC](Mvcc.md). 
* We know that the column / column name is awful

## Live Cycle of Chunks

As shortly outlined above, chunks pass through multiple stages:

* Chunks start as being mutable and write-optimized, consisting of so-called value columns which simply hold the inserted values without the application of any compression
* Over time, chunks are becoming more and more read-optimized
	* As soons as a chunk is filled up, it becomes immutable
	* Asynchronously, Hyrise applies [compression](Compression.md) techniques to immutable chunks. Thereby, value columns are replaced with [encoded columns](sourceCodeLink)
	* With increasing age, certain chunks are possibly accessed less frequently and more heavyweight compression compression could be applied or chunks could be moved to other storage tiers


## Research Notes
   * Over the past years multiple databases started to use some kind of chunking concept in contrast to previous columnar databases such as SAP HANA, MonetDB
   * Examples are [HyperDB](http://hyper-db.de), [PelotonDB](http://pelotondb.io), or SAP Vora
   * An interesting argument for chunking can be found here: http://www.vldb.org/pvldb/vol6/p1474-chasseur.pdf
