# Optimize and implement

Optimize rewrites the algebra tree into a cheaper tree that returns the same rows. Implement turns that tree into something that can run: generated Java, or SQL pushed to another database.

In Calcite the planners live in `plan`. The rewrites live in `rel.rules`.

Next: [What an operator is](../02-operator/what-an-operator-is.md)
