* Adaptive query execution (AQE) is query (runtime) re-optimization that occurs during query execution.
* The motivation for runtime re-optimization is that Azure Databricks has the most up-to-date accurate statistics at the end of a shuffle and broadcast exchange 
* As a result, Azure Databricks can opt for a better physical strategy, pick an optimal post-shuffle partition size and number, or do optimizations that used to require hints, for example, skew join handling.

* AQE is enabled by default. It has 4 major features:
  * Dynamically changes sort merge join into broadcast hash join.
  * Dynamically coalesces partitions (combine small partitions into reasonably sized partitions) after shuffle exchange. 
  * Dynamically handles skew in sort merge join and shuffle hash join by splitting (and replicating if needed) skewed tasks into roughly evenly sized tasks.
  * Dynamically detects and propagates empty relations.