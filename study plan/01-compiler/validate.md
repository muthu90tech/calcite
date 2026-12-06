# Validate

Validate checks that the parse tree means something against a catalog of tables and columns.

For this query it checks that `emps` exists, that `name` and `age` are columns of `emps`, and that `age > 30` is a legal comparison.

In Calcite this is `SqlValidator`, in package `sql.validate`.

Next: [Translate](translate.md)
