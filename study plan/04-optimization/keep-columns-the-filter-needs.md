# Keep columns the filter needs

```sql
SELECT name
FROM emps
WHERE age > 30
```

The project asks only for `name`. The filter still reads `age`. A project pushed under the filter must carry both columns.

`ProjectFilterTransposeRule` pushes a `Project` past a `Filter`.

Next: [Read fewer columns](read-fewer-columns.md)
