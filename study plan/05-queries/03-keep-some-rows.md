# Keep some rows

```sql
SELECT name
FROM emps
WHERE age > 30
```

```text
LogicalProject(NAME)
  LogicalFilter(age > 30)
    LogicalTableScan(emps)
```

`Filter` sits under `Project` because the select list runs after `WHERE`. The condition is a `RexNode`. The filter is a `RelNode`.

This is the first place a rule can fire. [Fold a condition that is always true](../04-optimization/fold-true-conditions.md). [Keep columns the filter needs](../04-optimization/keep-columns-the-filter-needs.md).

Next: [Compute a value](04-compute-a-value.md)
