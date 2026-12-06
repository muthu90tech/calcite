# Sort and limit

```sql
SELECT name
FROM emps
WHERE age > 30
ORDER BY name
LIMIT 10
```

A `Sort`, with a fetch for `LIMIT`, goes on top of the project. The filter stays under the project. The sort then sees only the rows that passed `age > 30`.

Next: [Group](06-group.md)
