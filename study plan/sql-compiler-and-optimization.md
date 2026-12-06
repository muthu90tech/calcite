# SQL compiler, optimization, and this repo

This repo is Apache Calcite. It is the part of a database that sits between the SQL you write and the work the engine actually does. It is a SQL compiler and optimizer, deliberately without a storage engine, which is why it is a good place to learn this layer.

Study one operator at a time. Each step below adds one clause to the query and one kind of node to the tree. Joins come last.

Packages cited below live under `calcite/core/src/main/java/org/apache/calcite/`.

## What “SQL compiler” means

A SQL compiler turns a string into an executable plan. The stages are the same idea as a programming-language compiler: parse the text, check that it means something, lower it to an intermediate form, then rewrite that form.

Start with one table, a select list, and a filter:

```sql
SELECT name
FROM emps
WHERE age > 30
```

| Stage | What it does for this query | Where it lives |
|---|---|---|
| Parse | Text becomes a tree. `SELECT`, `name`, `emps`, `>`, and `30` are nodes. The table is not checked yet. | `sql` (`SqlParser` produces `SqlNode`s) |
| Validate | `emps` exists, `name` and `age` are columns, and `age > 30` is a legal comparison. | `sql.validate` (`SqlValidator`) |
| Translate | The SQL tree becomes relational algebra: scan, then filter, then project. | `sql2rel` |
| Optimize and implement | That algebra tree is rewritten into a cheaper equivalent, then turned into something that can run (generated Java, or SQL pushed to another database). | `plan`, `rel.rules` |

The intermediate form is the important idea. SQL is a sentence. The compiler’s real object is a tree of operators called relational algebra. In Calcite every operator is a `RelNode`. The query above becomes:

```text
LogicalProject(NAME)
  LogicalFilter(age > 30)
    LogicalTableScan(emps)
```

Read the tree from the bottom:

- `TableScan` reads `emps`.
- `Filter` is `WHERE`. It keeps rows where `age > 30`.
- `Project` is the select list. It keeps `name` and drops the other columns.

`calcite/site/_docs/algebra.md` builds these trees by hand with `RelBuilder`. The same examples are in `calcite/core/src/test/java/org/apache/calcite/examples/RelBuilderExample.java`.

## What optimization does

Many different trees return the same rows. Optimization searches for a cheaper one and must not change the answer.

On a single-table filter, the early rewrites are small:

- Drop a condition that is always true. `WHERE age > 30 AND 1 = 1` is the same as `WHERE age > 30`. `FilterReduceExpressionsRule` in `rel/rules/ReduceExpressionsRule.java` does this kind of folding.
- Keep a column the filter still needs. The project on top asks only for `name`, but the filter reads `age`, so a pushed project under the filter must carry both columns. `ProjectFilterTransposeRule` pushes a `Project` past a `Filter`.
- Read fewer columns from the file or table. The CSV tutorial in `calcite/site/_docs/tutorial.md` shows this with no join: `SELECT name FROM emps` normally scans every column, and `CsvProjectTableScanRule` rewrites it so the scan reads only column 1.

`EXPLAIN PLAN FOR` prints the tree the optimizer chose. In that tutorial, the naive plan is `EnumerableCalc` over a full `EnumerableTableScan`. The optimized plan is a `CsvTableScan` that lists only the needed fields.

Calcite does the search with rules, not with one hardcoded pipeline. A rule matches a small pattern in the tree and replaces it with an equivalent pattern. Two planners run those rules:

- **HepPlanner** (`plan/hep`) applies rules in a fixed order. No cost comparison. Good for rewrites you always want, such as folding `1 = 1`.
- **VolcanoPlanner** (`plan/volcano`) is cost-based. It keeps sets of equivalent trees, tries many rule applications, and keeps the cheapest plan. It follows the Volcano optimizer design: rows, CPU, and I/O are the cost, and physical properties such as sort order are tracked as traits.

## Build the query one clause at a time

Stay on each step until the `RelNode` tree is obvious. Then add the next clause.

### 1. Read a table

```sql
SELECT * FROM emps
```

```text
LogicalTableScan(emps)
```

`RelBuilder` code is `builder.scan("EMP").build()`. There is nothing to reorder. This is only the leaf every later tree sits on.

### 2. Choose columns

```sql
SELECT name, deptno FROM emps
```

```text
LogicalProject(NAME, DEPTNO)
  LogicalTableScan(emps)
```

`Project` does not filter rows. It only chooses and computes output columns. Calcite stores those columns as ordinals (`$1`, `$7`), not only as names. See “Adding a Project” in `calcite/site/_docs/algebra.md`.

### 3. Keep some rows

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

`Filter` sits under `Project` because the select list runs after `WHERE`. The condition is a row expression (`RexNode`), a different object from the relational operators around it. Expressions live in `rex`; operators live in `rel`.

This is the first place a rule can fire. `FilterReduceExpressionsRule` simplifies the condition. `ProjectFilterTransposeRule` can insert a narrower project under the filter so the scan does not carry unused columns, while still passing `age` through for the predicate.

### 4. Compute a value in the select list

```sql
SELECT name, age + 1 AS next_age
FROM emps
WHERE age > 30
```

The tree shape stays scan, filter, project. The project now holds an expression, not only a column reference. `ProjectReduceExpressionsRule` folds expressions that are already constants, such as `1 + 1`.

### 5. Sort and limit

```sql
SELECT name
FROM emps
WHERE age > 30
ORDER BY name
LIMIT 10
```

A `Sort` (and a fetch for `LIMIT`) goes on top of the project. The filter still belongs under the project. Sorting fewer rows is cheaper, so the filter stays below the sort.

### 6. Group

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

`WHERE` filters rows before grouping, so that filter sits under `Aggregate`. `HAVING` filters groups after aggregation, so that filter sits on top. `algebra.md` builds this shape with `aggregate` then `filter`. The two filters are the same operator. Their position in the tree is what makes one `WHERE` and the other `HAVING`.

### 7. Join a second table

Only after the single-table tree is familiar:

```sql
SELECT e.name
FROM emps e
JOIN depts d ON e.deptno = d.deptno
WHERE e.age > 30
```

```text
LogicalProject(NAME)
  LogicalFilter(age > 30)
    LogicalJoin(emps.deptno = depts.deptno)
      LogicalTableScan(emps)
      LogicalTableScan(depts)
```

A typical rewrite pushes the age filter under the join, onto `emps` only, because `age` does not come from `depts`:

```text
LogicalProject(NAME)
  LogicalJoin(emps.deptno = depts.deptno)
    LogicalFilter(age > 30)
      LogicalTableScan(emps)
    LogicalTableScan(depts)
```

The join then never sees employees older than 30. That is the same filter operator from step 3, moved to a cheaper place. Rules that move filters and projects across joins live next to `FilterProjectTransposeRule` in `rel/rules/`. Join order and join algorithm (nested loop versus hash) are cost choices for `VolcanoPlanner`, which is why they wait until this step.

## How to use this repo

Read in this order. The Java tree is large. The docs and one rule carry each step.

1. `calcite/site/_docs/algebra.md` through “Adding a Project”, then the filter-and-aggregate section. Match steps 1, 2, and 6 above.
2. `calcite/core/src/test/java/org/apache/calcite/examples/RelBuilderExample.java` — the same trees in runnable Java.
3. `calcite/site/_docs/tutorial.md`, section “Optimizing queries using planner rules” — `SELECT name FROM emps` and `CsvProjectTableScanRule`. This is step 2 turning into a physical scan.
4. `rel/rules/ReduceExpressionsRule.java` and `rel/rules/ProjectFilterTransposeRule.java` — the first rewrites that apply to step 3, before any join.
5. `calcite/site/_docs/index.md` — the same planner pushing `JOIN` and `GROUP BY` into MySQL once a second table exists.
6. `plan/volcano/package-info.java` — the cost-based planner, after a rule match and `transformTo` are clear.

Calcite will not teach storage, indexes, or a buffer pool. It stops at the plan, then either generates Java (the `enumerable` adapter) or sends SQL to another system (the JDBC adapter). That split is useful: this repo is the compiler and the optimizer, which is the layer past writing statements.
