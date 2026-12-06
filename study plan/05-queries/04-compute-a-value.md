# Compute a value

```sql
SELECT name, age + 1 AS next_age
FROM emps
WHERE age > 30
```

The tree shape stays scan, filter, project. The project now holds an expression, `age + 1`, as well as a column reference.

`ProjectReduceExpressionsRule` folds expressions that are already constants, such as `1 + 1`.

Next: [Sort and limit](05-sort-and-limit.md)
