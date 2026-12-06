# What a SQL compiler is

A SQL compiler turns a SQL string into an executable plan.

The stages match a programming-language compiler: parse the text, check that it means something, lower it to an intermediate form, then rewrite that form.

The next four files walk one query through those stages:

```sql
SELECT name
FROM emps
WHERE age > 30
```

Next: [State machine](state-machine.md)
