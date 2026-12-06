# Study plan

Read one file at a time. Each file is one concept.

Apache Calcite is the compiler and optimizer between a SQL statement and the work the engine does. It has no storage engine. Packages live under `calcite/core/src/main/java/org/apache/calcite/`. Paths below are from the workspace root.

## Compiler

1. [What a SQL compiler is](01-compiler/what-it-is.md)
2. [Parse](01-compiler/parse.md)
3. [Validate](01-compiler/validate.md)
4. [Translate](01-compiler/translate.md)
5. [Optimize and implement](01-compiler/optimize-and-implement.md)

## Operator

6. [What an operator is](02-operator/what-an-operator-is.md)
7. [RelNode and RexNode](02-operator/relnode-and-rexnode.md)

## Project

8. [Adding a project](03-project/adding-a-project.md)

## Optimization

9. [What optimization does](04-optimization/what-optimization-does.md)
10. [Fold a condition that is always true](04-optimization/fold-true-conditions.md)
11. [Keep columns the filter needs](04-optimization/keep-columns-the-filter-needs.md)
12. [Read fewer columns](04-optimization/read-fewer-columns.md)
13. [Rules](04-optimization/rules.md)
14. [HepPlanner](04-optimization/hep-planner.md)
15. [VolcanoPlanner](04-optimization/volcano-planner.md)

## Build the query

16. [Read a table](05-queries/01-read-a-table.md)
17. [Choose columns](05-queries/02-choose-columns.md)
18. [Keep some rows](05-queries/03-keep-some-rows.md)
19. [Compute a value](05-queries/04-compute-a-value.md)
20. [Sort and limit](05-queries/05-sort-and-limit.md)
21. [Group](05-queries/06-group.md)
22. [Join a second table](05-queries/07-join.md)

## This repo

23. [Where to read in Calcite](06-this-repo/reading-order.md)
