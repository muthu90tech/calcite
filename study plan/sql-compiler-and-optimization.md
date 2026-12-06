# Study plan

Read one file at a time. Each file is one concept.

Apache Calcite is the compiler and optimizer between a SQL statement and the work the engine does. It has no storage engine. Packages live under `calcite/core/src/main/java/org/apache/calcite/`. Paths below are from the workspace root.

## Compiler

1. [What a SQL compiler is](01-compiler/what-it-is.md)
2. [State machine](01-compiler/state-machine.md) · [interactive diagram](01-compiler/state-machine.html)
3. [Parse](01-compiler/parse.md)
4. [Validate](01-compiler/validate.md)
5. [Translate](01-compiler/translate.md)
6. [Optimize and implement](01-compiler/optimize-and-implement.md)

## Operator

7. [What an operator is](02-operator/what-an-operator-is.md)
8. [RelNode and RexNode](02-operator/relnode-and-rexnode.md)

## Project

9. [Adding a project](03-project/adding-a-project.md)

## Optimization

10. [What optimization does](04-optimization/what-optimization-does.md)
11. [Fold a condition that is always true](04-optimization/fold-true-conditions.md)
12. [Keep columns the filter needs](04-optimization/keep-columns-the-filter-needs.md)
13. [Read fewer columns](04-optimization/read-fewer-columns.md)
14. [Rules](04-optimization/rules.md)
15. [HepPlanner](04-optimization/hep-planner.md)
16. [VolcanoPlanner](04-optimization/volcano-planner.md)

## Build the query

17. [Read a table](05-queries/01-read-a-table.md)
18. [Choose columns](05-queries/02-choose-columns.md)
19. [Keep some rows](05-queries/03-keep-some-rows.md)
20. [Compute a value](05-queries/04-compute-a-value.md)
21. [Sort and limit](05-queries/05-sort-and-limit.md)
22. [Group](05-queries/06-group.md)
23. [Join a second table](05-queries/07-join.md)

## This repo

24. [Where to read in Calcite](06-this-repo/reading-order.md)
