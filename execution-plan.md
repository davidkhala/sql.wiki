# Rule-based optimizer (RBO)
When an SQL can have different execution plans, rules are not enough to determine which one is better.
So we can compute cost to choose the best execution plan.

# cost-based optimizer (CBO)
It uses metadata and statistics to estimate the amount of processing (memory, CPU, network traffic, and I/O) required for each operation.

engines that have complete implementation :
- [Doris](https://doris.apache.org/docs/query-acceleration/statistics?_highlight=cbo)
- [SparkSQL](https://spark.apache.org/docs/3.1.2/sql-ref-syntax-aux-analyze-table.html#content)
- [Trino](https://trino.io/docs/current/optimizer/cost-based-optimizations.html)
