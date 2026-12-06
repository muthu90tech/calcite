# VolcanoPlanner

`VolcanoPlanner` (`plan/volcano`) is cost-based. It keeps sets of equivalent trees, tries many rule applications, and keeps the cheapest plan.

Cost is rows, CPU, and I/O. Physical properties such as sort order are tracked as traits. The design follows the Volcano optimizer.

Join order and join algorithm wait for this planner. A single-table filter can be rewritten with rules before cost matters.

Next: [Read a table](../05-queries/01-read-a-table.md)
