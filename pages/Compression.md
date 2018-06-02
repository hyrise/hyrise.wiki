# Compression
For in-memory databases, compression and the resulting reduction of the database's footprint are important in two ways: First, a small database needs less memory, meaning that smaller servers can be used or more data can be stored on the same server. Second, when the same amount of data requires fewer bytes, this reduces the load on the memory and interconnect buses. While decompressing comes with a certain CPU cost, many tasks are memory-bound by nature and light-weight decompression makes only use of previously unused CPU computation resources.

## Encoding Schemes

Hyrise supports three encoding schemes: Dictionary Encoding, Run-Length Encoding, and Frame of Reference. Within a [chunk](TableAndChunkLayout.md), each column can either be an uncompressed `ValueColumn` or an encoded column as described below. Across chunks, the same column can be encoded using different schemes. This is important especially for the last chunk of a table, which is used for inserts and updates. Here, data is stored uncompressed, which makes it easy to insert new entries.

### Dictionary Encoding

### Run-Length Encoding

### Frame of Reference

## Iterables and Iterators