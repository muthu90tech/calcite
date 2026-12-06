# Where to read in Calcite

The Java tree is large. Read one doc or one rule with the matching study file.

1. `calcite/site/_docs/algebra.md` through “Adding a Project”, then the filter-and-aggregate section. Match [Read a table](../05-queries/01-read-a-table.md), [Choose columns](../05-queries/02-choose-columns.md), and [Group](../05-queries/06-group.md).
2. `calcite/core/src/test/java/org/apache/calcite/examples/RelBuilderExample.java` — those trees in runnable Java.
3. `calcite/site/_docs/tutorial.md`, section “Optimizing queries using planner rules” — [Read fewer columns](../04-optimization/read-fewer-columns.md).
4. `rel/rules/ReduceExpressionsRule.java` and `rel/rules/ProjectFilterTransposeRule.java` — the rewrites for [Keep some rows](../05-queries/03-keep-some-rows.md).
5. `calcite/site/_docs/index.md` — the planner pushing `JOIN` and `GROUP BY` into MySQL.
6. `plan/volcano/package-info.java` — [VolcanoPlanner](../04-optimization/volcano-planner.md), after a rule match and `transformTo` are clear.

Calcite stops at the plan. It then generates Java (the `enumerable` adapter) or sends SQL to another system (the JDBC adapter). Storage, indexes, and buffer pools are outside this repo.
