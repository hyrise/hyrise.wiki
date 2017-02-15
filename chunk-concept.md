# Chunking Concept
   * each table has a default chunk size, each chunks is appended to until it is full
   * after a chunk is full, a new chunk is created
   * in case the chunk size is 0, the rows per chunk is unlimited

## Live Cycle of Chunks
   * Chunks start as being write-optimized and become more and more read-optimized
   ** Chunks start being composed of value columns and they can be directly appended to and do not impose an encoding overhead (due to dictionary encoding)
   ** After a while (or via the auto compress flag of a table) chunks are compressed, thus being asynchronously rewritten to consist of dictionary-encoded and order-preserving columns
   * in the near future, "old" chunks might also be more compressed (e.g., run-length encoding) or might be moved to other storage tiers
   * 