# Fold a condition that is always true

`WHERE age > 30 AND 1 = 1` returns the same rows as `WHERE age > 30`. The optimizer drops the condition that is always true.

`FilterReduceExpressionsRule` in `calcite/core/src/main/java/org/apache/calcite/rel/rules/ReduceExpressionsRule.java` does this kind of folding.

Next: [Keep columns the filter needs](keep-columns-the-filter-needs.md)
