# State machine

A SQL string goes in. An executable plan comes out. Running that plan returns the rows.

Open [state-machine.html](state-machine.html) and select each state. The page shows the value the test records there. Arrow keys move along the pipeline. Optimize has a Before and After switch.

```mermaid
stateDiagram-v2
  direction TB
  [*] --> SqlText
  SqlText --> ParseTree: parse
  ParseTree --> Validated: validate
  Validated --> Algebra: translate
  Algebra --> Optimized: optimize
  Optimized --> Plan: implement
  Plan --> [*]
```

The catalog (tables and columns) enters at validate. Rules enter at optimize.

Parse, validate, and translate below are the same statement, `SELECT * FROM emp WHERE deptno = 10`. The tests write that statement as `from emp |> where deptno = 10`. A bare `FROM` is `SELECT *`, and `|> WHERE` is `WHERE`. Optimize and implement are the nearest before-and-after fixture. That fixture still filters `emp.deptno = 10`, on a different statement.

`DEPTNO` is field 7. `SqlValidatorTest` records the `emp` row type as `EMPNO`, `ENAME`, `JOB`, `MGR`, `HIREDATE`, `SAL`, `COMM`, `DEPTNO`, `SLACKER`.

## SQL text

Input to every stage after this one.

```sql
SELECT * FROM emp WHERE deptno = 10
```

## Parse tree

`SqlParserTest.testPipeWhere` parses that statement. The recorded condition is `` (`DEPTNO` = 10) ``. Written as ordinary SQL, the tree is:

```text
SELECT *
FROM `EMP`
WHERE (`DEPTNO` = 10)
```

Names are not checked yet.

## Validated

`SqlValidatorTest.testPipeSyntaxType` checks that statement against the catalog and records this result type:

```text
RecordType(INTEGER NOT NULL EMPNO, VARCHAR(20) NOT NULL ENAME, VARCHAR(10) NOT NULL JOB, INTEGER MGR, TIMESTAMP(0) NOT NULL HIREDATE, INTEGER NOT NULL SAL, INTEGER NOT NULL COMM, INTEGER NOT NULL DEPTNO, BOOLEAN NOT NULL SLACKER) NOT NULL
```

## Algebra

`SqlToRelConverterTest.testPipeWhere` stores this tree in `core/src/test/resources/org/apache/calcite/test/SqlToRelConverterTest.xml`:

```text
LogicalFilter(condition=[=($7, 10)])
  LogicalTableScan(table=[[CATALOG, SALES, EMP]])
```

`$7` is `DEPTNO`. `=($7, 10)` is the `RexNode` on the filter.

## Optimized

`RelOptRulesTest.testAggregateConstantKeyRule` runs `AGGREGATE_ANY_PULL_UP_CONSTANTS` on:

```sql
select count(*) as c
from sales.emp
where deptno = 10
group by deptno, sal
```

Before, from `core/src/test/resources/org/apache/calcite/test/RelOptRulesTest.xml`:

```text
LogicalProject(C=[$2])
  LogicalAggregate(group=[{0, 1}], C=[COUNT()])
    LogicalProject(DEPTNO=[$7], SAL=[$5])
      LogicalFilter(condition=[=($7, 10)])
        LogicalTableScan(table=[[CATALOG, SALES, EMP]])
```

After, `deptno` is no longer a group key. The filter already fixed it at 10, so the plan carries the literal `10`:

```text
LogicalProject(C=[$2])
  LogicalProject(DEPTNO=[10], SAL=[$0], C=[$1])
    LogicalAggregate(group=[{0}], C=[COUNT()])
      LogicalProject(SAL=[$5])
        LogicalFilter(condition=[=($7, 10)])
          LogicalTableScan(table=[[CATALOG, SALES, EMP]])
```

## Executable plan

`RelOptRulesTest.testAggregateConstantKeyRuleInVolcano` takes that same SQL through `VolcanoPlanner` with the enumerable scan, filter, project, and aggregate rules. The stored plan is:

```text
EnumerableProject(C=[$2])
  EnumerableProject(DEPTNO=[10], SAL=[$0], C=[$1])
    EnumerableAggregate(group=[{0}], C=[COUNT()])
      EnumerableProject(SAL=[$5])
        EnumerableFilter(condition=[=($7, 10)])
          EnumerableTableScan(table=[[CATALOG, SALES, EMP]])
```

Each `Logical*` operator is now an `Enumerable*` operator. That plan is what Calcite can run by generating Java.

Next: [Parse](parse.md)
