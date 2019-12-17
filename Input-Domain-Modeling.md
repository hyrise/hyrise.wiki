Some test files explicitly use input domain modeling (see code references below):

```
Tested functions:
  size_t memory_consumption() const;

|    Characteristic               | Block 1 | Block 2 |
|---------------------------------|---------|---------|
|[A] index is empty               |    true |   false |
|[B] index has NULL positions     |    true |   false |
|[C] index has non-NULL positions |    true |   false |

Base Choice:
  A2, B1, C1
Further derived combinations:
  A2, B1, C2 
  A2, B2, C1
 (A1, B1, C1) --infeasible---+
  A1, B2, C2 <-alternative-<-+
```

Input Domain Modeling is used here as testing technique. The input domain is scoped by parameters, which are structured in terms of characteristics (here `index is empty`, for example).
These characteristics are then partitioned into blocks, which represent the different options for a characteristic and thus sets of values for the actual test case. After characteristics are defined and partitioned into blocks, combinations of these blocks have to be chosen. Choosing all combinations is usually infeasible. (Since in the example above only three characteristics are listed with only two blocks each, choosing all combinations would be possible here.) Instead of choosing all combinations, other choice strategies such as _Each Choice_, _Pair-Wise Choice_ and _Base Choice_ exist.

The added tests are created by using the _Base Choice_:
>Base Choice Coverage (BCC): A base choice block is chosen for each characteristic, and a base test is formed by using the base choice for each characteristic. Subsequent tests are chosen by holding all but one base choice constant and using each non-base choice in each other characteristic.

[AmOf17]

Therefore, a specific base choice has to be chosen. In the example above, the most likely combination from an end-use point of view is chosen, which is (a) the index is not empty, (b) the index stores NULL-positions and (c) the index stores non-NULL-positions. With this base choice, the additional combinations to be tested can be calculated as mentioned in the quote.

Base choice:
  A2, B1, C1
Hold [A] and [B] constant but use all other [C]-blocks yields to:
  A2, B1, C2
Hold [A] and [C] constant but use all other [B]-blocks yields to:
  A2, B2, C1
Hold [B] and [C] constant but use all other [B]-blocks yields to:
  A1, B1, C1
Since this derived combination is infeasible (index is empty but contains postings), one of the blocks held constant is changed so that a feasible combination is achieved:
A1, B2, C2

Examples:
- [btree_index_test.cpp](https://github.com/mweisgut/hyrise/blob/d38b9103e8adde176d0b5c0a860f0a7262470b55/src/test/storage/btree_index_test.cpp#L75-L97)
- [group_key_index_test.cpp](https://github.com/mweisgut/hyrise/blob/d38b9103e8adde176d0b5c0a860f0a7262470b55/src/test/storage/group_key_index_test.cpp#L68-L87)
- [single_segment_index_test.cpp (1)](https://github.com/mweisgut/hyrise/blob/d38b9103e8adde176d0b5c0a860f0a7262470b55/src/test/storage/single_segment_index_test.cpp#L220-L245)
- [single_segment_index_test.cpp (2)](https://github.com/mweisgut/hyrise/blob/d38b9103e8adde176d0b5c0a860f0a7262470b55/src/test/storage/single_segment_index_test.cpp#L270-L301)
- [single_segment_index_test.cpp (3)](https://github.com/mweisgut/hyrise/blob/d38b9103e8adde176d0b5c0a860f0a7262470b55/src/test/storage/single_segment_index_test.cpp#L349-L378)

#### References
[AmOf17] Introduction to Software Testing (2nd Edition); Paul Ammann, Jeff Offutt, Cambridge University Press, 2017