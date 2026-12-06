# Parse

Parse turns the SQL text into a tree. `SELECT`, `name`, `emps`, `>`, and `30` become nodes. The parser checks the shape of the statement. It does not check that `emps` exists.

In Calcite this is `SqlParser`. The tree nodes are `SqlNode`s, in package `sql`.

```sql
SELECT name
FROM emps
WHERE age > 30
```

Next: [Validate](validate.md)
