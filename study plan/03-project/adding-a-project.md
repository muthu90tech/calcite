# Adding a project

Adding a project means putting a `Project` operator above the table scan. That operator is the select list. It chooses which columns come out, and it can compute new values from them.

```sql
SELECT name, deptno FROM emps
```

```text
LogicalProject(NAME=[$1], DEPTNO=[$7])
  LogicalTableScan(emps)
```

`LogicalTableScan` produces each row of `emps` with every column. `LogicalProject` sits on top and keeps `name` and `deptno`.

`$1` and `$7` are positions in that input row, starting at 0. Calcite uses positions because column names can change as rules rewrite the tree.

`WHERE` is a `Filter`, which drops rows. `Project` keeps the same rows and changes the columns.

In `calcite/site/_docs/algebra.md` this is the `.project(...)` call after `.scan("EMP")`.

Next: [What optimization does](../04-optimization/what-optimization-does.md)
