* https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe 

* Adaptive query execution (AQE) is query (runtime) re-optimization that occurs during query execution. (optimization based on runtime statistics)
* Each shuffle and broadcast stage contains data statistics.
* Spark query plan is based on compile time statistics. AQE is based on runtime statistics of shuffle and broadcast stages.
* The motivation for runtime re-optimization is that Azure Databricks has the most up-to-date accurate statistics at the end of a shuffle and broadcast exchange 
* As a result, Azure Databricks can opt for a better physical strategy, pick an optimal post-shuffle partition size and number, or do optimizations that used to require hints, for example, skew join handling.

* AQE is enabled by default. It has 4 major features:
  * Dynamically changes sort merge join into broadcast hash join.
  * Dynamically coalesces partitions (combine small partitions into reasonably sized partitions) after shuffle exchange. 
  * Dynamically handles skew in sort merge join and shuffle hash join by splitting (and replicating if needed) skewed tasks into roughly evenly sized tasks.
  * Dynamically detects and propagates empty relations.

* AQE applies to all queries that are:
  * Non-streaming
  * Contain at least one exchange (usually when there’s a join, aggregate, or window), one sub-query, or both.

* Not all AQE-applied queries are necessarily re-optimized. The re-optimization might or might not come up with a different query plan than the one statically compiled. 