# SQL

The [rewritten](ComparisonToHyrise1) Hyrise, in contrast to its predecessor, offers an SQL interface. Typically, there is no need for research database systems to support the processing of SQL queries. In order to enable simpler benchmarking and also opening up opportunitites for research in the area of query optimization, we decided to include an SQL interface.

**insert figure**

The SQL interface's modular architecture consists of four core components each producing intermediary results as shown in above figure. We describe each component in more detail in this article. The input to the interface is a SQL string and its output being a physical query plan that is executed by our execution engine.

## SQL Parser
The SQL parser transforms a given string into so-called *statements* which are data structures (C++ objects) that programmatically represent SQL statements. These statements are still on the abstraction level of the SQL language. The purpose of this transformation is to create a semantically well-defined processable representation instead of a plain string. Examples for statements are `SelectStatement, PrepareStatement or UpdateStatements`.

The parser was developed as a standalone module and is integrated into Hyrise as a git submodule. However, it could (and is) used independently in other environments. Further information and development documentation can be found at its GitHub [repository](https://github.com/hyrise/sql-parser).

## SQL Translator
The SQL translator takes the formerly produced statements and transforms these into a *Logical Query Plan (LQP)* thereby changing the abstraction level. A LQP representation is closer to the relational algebra as the aforementioned statements. LQPs are directed acyclic graphs consisting of LQPNodes. The nodes of an LQP represent operations like the application of predicates or joins.


## Optimizer


## LQP Translator
PQP: wie setzt das DBMS die zuvor spezifizierten Operationen konkret um (IndexScan vs TableScan)