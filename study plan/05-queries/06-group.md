# Group

```sql
SELECT deptno, COUNT(*) AS c
FROM emps
WHERE age > 30
GROUP BY deptno
HAVING COUNT(*) > 10
```

```text
LogicalFilter(c > 10)
  LogicalAggregate(GROUP BY deptno, c = COUNT(*))
    LogicalFilter(age > 30)
      LogicalTableScan(emps)
```

`WHERE` filters rows before grouping, so that filter sits under `Aggregate`. `HAVING` filters groups after aggregation, so that filter sits on top. Both are `Filter`. Position in the tree is what makes one `WHERE` and the other `HAVING`.

`calcite/site/_docs/algebra.md` builds this shape with `aggregate`, then `filter`.

Next: [Join a second table](07-join.md)
