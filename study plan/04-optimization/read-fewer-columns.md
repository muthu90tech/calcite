# Read fewer columns

`SELECT name FROM emps` needs one column. A plain scan still reads every column of the file.

The CSV tutorial in `calcite/site/_docs/tutorial.md` shows the rewrite. The naive plan is `EnumerableCalc` over a full `EnumerableTableScan`. `CsvProjectTableScanRule` turns that into a `CsvTableScan` that lists only the needed field.

Next: [Rules](rules.md)
