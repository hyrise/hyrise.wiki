# AdaptiveRadixTree-Index

The AdaptiveRadixTreeIndex (ART) currently works on single DictionaryColumns. Conceptually it also works on ValueColumns.
 
As the name suggest, it internally uses a radix tree that stores partial keys in its nodes. Each node varies depending on the number of keys it has to hold - hence the tree is adaptive. This allows for a very efficient indexing in main memory.

The ART does not compare full keys, but only partial keys in each node: On level n, the n-th byte of the full key is compared. 
In order to store the partial keys, it uses 4 different node-types, which can hold up to 4, 16, 48 and 256 partial keys respectively.
Each node has an array wich contains pointers to its children and (if needed) an index array in order to map partial keys to positions in the array of the child-pointers. 

Furthermore, the index itself holds a vector of `ChunkOffsets`. The leaf-nodes hold iterators pointing to positions in that vector.

## Node4
A Node4 can hold up to 4 partial keys. 
It uses two arrays of length 4 internally:

 *  **partial_keys** which stores the contained partial keys of its children
 *  **children** stores pointers to the children
 
partial_key[i] is the partial key for child children[i].

## Node16
A Node16 can hold up to 16 partial keys.
It has two arrays of lenght 16, very similar to Node4:
 
*  **partial_keys** stores the contained partial_keys of its children
*  **children** stores pointers to the children

Again, partial_key[i] is the partial key for child children[i].

## Node48
A Node48 can hold up to 48 partial keys.
It uses two arrays:
 *  **index_to_child** of length 256 that can be directly adressed
 *  **children** of length 48 stores pointers to the children
 
index_to_child[partial_key] stores the index for the child in children.

## Node256
A Node256 can store up to 256 partial keys. It uses only one array: **children**, which stores pointers to the children and can be directly adressed.

## Leaf
The Lead-Node holds the actual ChunkOffsets for given keys. We adapted this data structure to fit the BaseIndex-iterator-concept.
Each leaf contains two `std::vector<ChunkOffset>::const_iterator`: **lower_bound** and **upper_bound**.

Consider the following example tree showing only its leafs:
 
``` 
            Leaf(0x00000000) Leaf(0x00000001) ... Leaf(0xa101fe07) Leaf(0xa101feaf) ... Leaf(0xfebb34f1)
          _lower_ |  | _upper_     |       | _upper_    | |             |       |           |          |
            bound |  | bound   |---|       | bound      | |         |---|       |           |          |
                  |  |--------|| _lower_   |--|      |--| |--------||           |      |----|          |
                  |           || bound        |      |             ||           |      |               |
  _chunk_offsets: |17|a2|a4|b4|fe|02|03|04|a1|a3|...|12|c1|f3|1a|4f|6d|...|92|9a|27|...|00|13|aa|ab|f1|
 ``` 
 
* lower_bound points to the first ChunkOffset in _chunk_offsets that belongs to the value in the attribute vector that the leaf represents.
E.g.: On ChunkOffset 17 the value is 0x00000000, on ChunkOffset f3 the value is 0xa101fe07

* upper_bound points to the first ChunkOffset in _chunk_offsets that does not contain the value that the leaf represents.
E.g.: at ChunkOffset fe, the value is 0x00000001, not 0x00000000  for the last leaf, _upper_bound = _chunk_offsets.end()


## Sources

The CompositeGroupKeyIndex is based on the paper [The Adaptive Radix Tree: ARTful Indexing for Main-Memory Databases](https://pdfs.semanticscholar.org/6abf/5107efc723c655956f027b4a67565b048799.pdf).

The implementing .hpp-file for OpossumDB can be found [here](https://gitlab.hpi.de/OpossumDB/OpossumDB/blob/develop/src/lib/storage/index/adaptive_radix_tree/adaptive_radix_tree_index.hpp). We extended the paper's implementation by adding the possibility to save non-unique keys as well.