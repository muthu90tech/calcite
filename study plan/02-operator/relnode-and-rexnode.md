# RelNode and RexNode

A `RelNode` is the Java object for one relational operator: scan, filter, project, join, aggregate. Those classes live in `rel`.

A `RexNode` is an expression on values inside one row. In `age > 30`, the `>` is a `RexNode`. The filter holds that expression as its condition. Expressions live in `rex`.

The filter is the operator. `age > 30` is the condition that operator uses.

Next: [Adding a project](../03-project/adding-a-project.md)
