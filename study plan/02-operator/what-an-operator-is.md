# What an operator is

An operator is one step in the query tree. It takes a table, or the rows from the step below it, and produces another table.

```sql
SELECT name
FROM emps
WHERE age > 30
```

```text
LogicalProject(NAME)          -- keep the name column
  LogicalFilter(age > 30)     -- keep rows where age > 30
    LogicalTableScan(emps)    -- read emps
```

Each line is one operator. `TableScan`, `Filter`, and `Project` are the operator kinds. The tree is the whole plan. Data flows from the bottom operator up to the top one.

Next: [RelNode and RexNode](relnode-and-rexnode.md)
