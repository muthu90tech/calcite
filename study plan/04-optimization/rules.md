# Rules

Calcite searches by rules. A rule matches a small pattern in the tree and replaces it with an equivalent pattern.

`CsvProjectTableScanRule` matches a project on a CSV scan and replaces both with one scan that already lists the needed columns. The rule calls `transformTo` with the new tree.

Next: [HepPlanner](hep-planner.md)
