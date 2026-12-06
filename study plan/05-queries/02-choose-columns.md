# Choose columns

```sql
SELECT name, deptno FROM emps
```

```text
LogicalProject(NAME, DEPTNO)
  LogicalTableScan(emps)
```

This is [adding a project](../03-project/adding-a-project.md). See “Adding a Project” in `calcite/site/_docs/algebra.md`.

Next: [Keep some rows](03-keep-some-rows.md)
