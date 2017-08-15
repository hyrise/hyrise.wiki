# Joins / Sort Merge Joins
One of the most used operations in a database system is to aggregate data from two different tables. This is called a Join. Since they are both used quite often and expensive to compute, there are sophisticated algorithms which are worth to have a look at.

In general there are sort-based joins and hash-based joins. This document shall focus on the first.

## Interface
Before starting with the Sort Merge Join implementation itself, let’s have a brief look at the provided interface, which is common for every Join in Opossum. It takes two operators, a left and a right one. The output of an Opossum operator is a new Table object, which in most cases references existing columns. Apart from the input tables the interface also defines the join columns, as well as the comparison operator such as =, !=, >, >=, <, or <=. The last parameter is the join mode (e.g. Inner, Left/Right Outer, ..). The mode is relevant if you want to output either only matches (Inner Join) or all rows from the left input with their respective matches, adding NULL values if there is no match (Left Outer Join).


    Join(
       const std::shared_ptr<AbstractOperator> left,
       const std::shared_ptr<AbstractOperator> right,
       optional<std::pair<std::string, std::string> > column_names,
       const std::string &op,
       const JoinMode mode);

# Sort Merge Join
Introduction
## Phases
### Materialization Phase
### Partitioning Phase
### Sort Phase
### Merge Phase

## Evaluation
## Potential Improvements

** References **

[1] Balkesen et al.: _Multi-core, main-memory joins: sort vs. hash revisited_. PVLDB, Volume 7 Issue 1, September 2013, Pages 85-96

** Authors **
Fabian Dumke, Sven Ihde, Arne Mayer, Martin Boissier