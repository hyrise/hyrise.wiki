# Chunking Concept

In Hyrise, each table is horizontally partitioned into one or more units. These units are called chunks:
   * all chunks of the same table share the same relational structure
   * each table has a default chunk size
   * new tuples are added to the most recent chunk until this chunk reaches the chunk size limit
   * after a chunk is full, a new chunk for incoming tuples is created and the just filled chunk is considered **read-only**

## Live Cycle of Chunks
   * Chunks start as being write-optimized and become more and more read-optimized over time
     * Chunks start being composed of value segments which can directly written without imposing any encoding overhead (due to dictionary encoding)
     * After a while (or via the auto compress flag of a table) chunks are compressed (i.e., asynchronously rewritten to use dictionary-encoded and order-preserving segments)
   * in the future, "old" chunks might also be more compressed (e.g., using run-length encoding) or might be moved to other storage tiers

## Research Notes
   * Over the past years multiple databases started to use some kind of chunking concept in contrast to previous columnar databases such as SAP HANA, MonetDB
   * Examples are [HyperDB](http://hyper-db.de), [PelotonDB](http://pelotondb.io), or SAP Vora
   * An interesting argument for chunking can be found here: http://www.vldb.org/pvldb/vol6/p1474-chasseur.pdf