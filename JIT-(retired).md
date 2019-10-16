# Just-in-time query specialisation
## Motivation
Jitting the query plan can be a possibility to speed up query execution by generating and compiling or optimising and specialising query code. The approach does not have the additional costs for query plan interpretation which include indirect function calls, unused branches and use of variants to allow type independence.

## Specialising queries vs compiling queries
When jitting is used in databases, the typical approach is to generate just-in-time query code and compile it. This allows very efficient query execution but comes with the cost of extra query preparation time for generating code and compiling it and further more requires a big effort to write such a query code generator and maintain it when new features are introduced to the database.

Therefore, Hyrise does not have a just-in-time query code generator, but instead uses precompiled for jitting optimised operators which can be fused to one monolithic function before query execution. The jittable operators are compiled and optimised alongside the standard database compilation process but are only translated to LLVM IR bitcode. This allows to specialise the operator bitcode before the query execution with additional context information from the query. The task of the specialisation pass is to identify load instructions in the code, check whether such an instruction loads a constant value and if this is the case, replace the load instruction with the concrete value. Such constant values can be identified with the help of the context information.

## Tuple based processing
In Hyrise the jitting operators process an input not entirely before handing a processed tuple to the next operator. After one tuple has been processed, the output if any is directly passed on to the next which then processes the tuple. Whilst this approach ensures that no big intermediary result tables are passed between tuples (which is especially the case for a query with low selectivity and many filters with the traditional operators), it also causes a clearly higher number of virtual function calls. Yet this theoretical problem does not play any role as these function calls are resolved with the help of the context information and inlined during operator fusion.

## Implementation
After a database query is parsed and optimised, it is translated to a Hyrise operator tree. If jitting is used, this logical query plan translator is jit aware and uses jittable operators when at least two of them are consecutive so that they can be later combined. The consecutive jittable operators are capsuled in a jit operator wrapper.

Once the query is scheduled and the jit operator wrapper is executed, the specialisation and optimisation phase begins. The first jittable operator bitcode is taken and specialised by replacing variable accesses with the variables value, if they are already known and constant. This check is possible with the help of the query context information. As each operator calls its following operator, the operators are fused into one function by an iterative function inlining phase. During function inlining the context information is used, again, to replace load variable access where possible. As a next step, load instructions are substituted with their referenced values, if they are, again, known and constant. Once the code has been specialised, it can be further optimised as now expressions can be evaluated, if they only consist of constant and known values. This is for example interesting for if conditions and switch expressions as these can be removed and replaced with the corresponding branch code, if the expression is evaluated to a constant value. As an optionally next step, loops are unrolled which then causes the previously described phases to be run, again, after unrolling on the unrolled loop code. Once the specialisation and optimisation of the query code is finished, the big monolithic function of the combined jittable queries is executed.

The operators are specialised by the data structure of the tables which is processed but not by the actual data in  the tables. For that reason do operators not hold the tuples which they process. A tuple is capsuled in a runtime context and only passed to the operators by reference. Before the first real jittable operator is executed, a read tuple operator is executed which retrieves the first value of each input column and saves it to the tuple in the runtime context. After the last real jittable operator, a write tuple operator adds the processed tuple to the output table of the jit operator wrapper. The current architecture entails that the jit operator wrapper in contrast to most of the other Hyrise operators materialises its result.

Jitting is currently not enabled by default but is planned to be used automatically when appropriate in the future.

## Debugging

For debugging, you might want to play with the LLVM code itself or you want a debug build with symbols and assertions. For this, follow the LLVM build instructions, but compile the build as follows:

`cmake -DLLVM_BUILD_LLVM_DYLIB=ON -DLLVM_ENABLE_RTTI=ON ../llvm-6.0.0.src`

These additional flags help keeping the compile time down: `-DLLVM_TARGETS_TO_BUILD=X86 -DLLVM_INCLUDE_TESTS=OFF -DLLVM_BUILD_TOOLS=OFF`.

Next, change the main `CMakeLists.txt` and set 
```
set(LLVM_INCLUDE_DIR "~/llvm-6.0.0.src/include/;~/myllvm/include")
set(LLVM_LIBRARY "~/myllvm/lib/libLLVM-6.0.so")
```