# Read a table

```sql
SELECT * FROM emps
```

```text
LogicalTableScan(emps)
```

`RelBuilder` code is `builder.scan("EMP").build()`. This scan is the leaf every later tree sits on.

Next: [Choose columns](02-choose-columns.md)
