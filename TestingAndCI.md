# Testing

We aim at having a good coverage (i.e., higher than 90 percent). All components of the database should be tested by adding tests to the `src/test` folder. We use Google Test as our testing framework. All tests inherit from `BaseTest(WithParam)`, which makes sure that components such as the storage manager are cleared after each test. The main test binary is `hyriseTest`.

To easily compare two tables, we have the `EXPECT_TABLE_EQ_(UN)ORDERED(a, b)` macro that compares tables and prints differences. To compare your table with an expected result, use the [`load_table`](ImportExport) interface.

Additionally, we have a number of high-level SQL tests that are executed both on Hyrise and on sqlite. We compare results and assume that they should be the same. Test queries are stored in `sqlite_testrunner_queries.sql`.

Some test files explicitly use [input domain modeling](Input-Domain-Modeling).

Besides `hyriseTest`, we create the `hyriseSystemTest` test binary that contains longer running system tests (e.g., stress tests). Further, we use Python scripts to externally test Hyrise components using `pexpect` (e.g., connecting to a Hyrise server and issue queries).

# Coverage

To generate coverage information, run `./scripts/coverage.sh`. This should do all necessary steps for you. For OS X, we use clang; for Linux gcc. As such, results may slightly differ.

Because the sqlite test runner is only meant for high-level tests but should not relieve us from writing small scope unit tests, it is excluded in the calculation of the coverage.

# PR checks

Github enforces that only Pull Requests that pass all tests can be merged. However, to reduce the load on our CI server, some tests are only executed on master. This includes the sanitizer (ASAN, UBSAN) builds as well as builds without NUMA support. In rare cases, this can lead to a failing master even though the PR passed all tests. Also, we do not enforce PRs to be up-to-date with the master. In the case of undetected merge conflicts, this could also lead to a short period where the master fails. We decided to live with this in favor of a faster development process.

Generally, we do not merge any Pull Requests that are untested, even if only in parts. The automatic status checks include the new coverage of the branch as well as the information on how it compares to the current (!) master.

![](figures/ci_checks.png)
