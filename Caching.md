# Disk Cache 
The [Disk cache](https://learn.microsoft.com/en-us/azure/databricks/optimizations/disk-cache) (formerly known as “Delta cache”) stores copies of remote data on the local disks (for example, SSD) of the virtual machines.
The recommended (and easiest) way to use disk caching is to choose a worker type with SSD volumes when you configure your cluster. Such workers are enabled and configured for disk caching.

# Spark Caching

The [Spark cache](https://spark.apache.org/docs/latest/sql-performance-tuning.html#caching-data-in-memory) (by using .persist() and .unpersist()) can store the result of any subquery data and data stored in formats other than Parquet (such as CSV, JSON, and ORC). However, if used at the wrong locations in a query, it might eat up all memory and can even slow down queries substantially. As a rule of thumb, avoid Spark caching unless you know exactly the impact.

* Feature	        disk cache	                                                Apache Spark cache
* Stored as	Local files on a worker node.	                                In-memory blocks, but it depends on storage level.
* Applied to	Any Parquet table stored on ABFS and other file systems.	Any DataFrame or RDD.
* Triggered	Automatically, on the first read (if cache is enabled).	        Manually, requires code changes.
* Evaluated	Lazily.	Lazily.
* Force cache	CACHE SELECT command	                                        .cache + any action to materialize the cache and .persist.
* Availability	Can be enabled or disabled with configuration flags, 
                  enabled by default on certain node types.	                Always available.
                  Evicted	Automatically in LRU fashion or on any file change,
                  manually when restarting a cluster.	                        Automatically in LRU fashion, manually with unpersist.
