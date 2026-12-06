# Translate

Translate lowers the SQL tree into relational algebra. That algebra is the compiler's intermediate form. SQL is a sentence. The algebra is a tree of operators.

```sql
SELECT name
FROM emps
WHERE age > 30
```

```text
LogicalProject(NAME)
  LogicalFilter(age > 30)
    LogicalTableScan(emps)
```

Read the tree from the bottom:

- `TableScan` reads `emps`.
- `Filter` is `WHERE`. It keeps rows where `age > 30`.
- `Project` is the select list. It keeps `name`.

In Calcite this step is package `sql2rel`. Each operator is a `RelNode`.

`calcite/site/_docs/algebra.md` builds these trees with `RelBuilder`. The same examples are in `calcite/core/src/test/java/org/apache/calcite/examples/RelBuilderExample.java`.

Next: [Optimize and implement](optimize-and-implement.md)
