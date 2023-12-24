# Disk Cache 
The [Disk cache](https://learn.microsoft.com/en-us/azure/databricks/optimizations/disk-cache) (formerly known as “Delta cache”) stores copies of remote data on the local disks (for example, SSD) of the virtual machines.
The recommended (and easiest) way to use disk caching is to choose a worker type with SSD volumes when you configure your cluster. Such workers are enabled and configured for disk caching.

# Spark Caching

The [Spark cache](https://spark.apache.org/docs/latest/sql-performance-tuning.html#caching-data-in-memory) (by using .persist() and .unpersist()) can store the result of any subquery data and data stored in formats other than Parquet (such as CSV, JSON, and ORC). However, if used at the wrong locations in a query, it might eat up all memory and can even slow down queries substantially. As a rule of thumb, avoid Spark caching unless you know exactly the impact.

![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/0578e643-3fd2-4996-ab7f-d17d4c9b4236)
