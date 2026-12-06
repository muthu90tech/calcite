# Join a second table

Read this after the single-table tree is familiar.

```sql
SELECT e.name
FROM emps e
JOIN depts d ON e.deptno = d.deptno
WHERE e.age > 30
```

```text
LogicalProject(NAME)
  LogicalFilter(age > 30)
    LogicalJoin(emps.deptno = depts.deptno)
      LogicalTableScan(emps)
      LogicalTableScan(depts)
```

A typical rewrite pushes the age filter under the join, onto `emps` only, because `age` comes from `emps`:

```text
LogicalProject(NAME)
  LogicalJoin(emps.deptno = depts.deptno)
    LogicalFilter(age > 30)
      LogicalTableScan(emps)
    LogicalTableScan(depts)
```

The join then sees only employees older than 30. That is the same `Filter` from [Keep some rows](03-keep-some-rows.md), moved under the join. Rules that move filters and projects across joins live in `rel/rules/`, next to `FilterProjectTransposeRule`.

Join order and join algorithm (nested loop, hash) are cost choices for [VolcanoPlanner](../04-optimization/volcano-planner.md).

Next: [Where to read in Calcite](../06-this-repo/reading-order.md)
