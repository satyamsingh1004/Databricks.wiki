# Tiny File Problem
* When a table has too many underlying tiny files, read latency suffers as a result of the time spent for just opening and closing those tiny files.
* Recommendation - To avoid this problem, it’s best to have a file size between 16MB and 1GB

# bin packing (compaction) features
## Optimize & Z-order
* [OPTIMIZE](https://docs.databricks.com/spark/latest/spark-sql/language-manual/delta-optimize.html) compacts the files to get a file size of up to 1GB, which is [configurable](https://docs.databricks.com/delta/tune-file-size.html#configure-delta-lake-to-control-data-file-size)
* ZORDER, which physically sorts or co-locates data by chosen column(s).
* Always choose high cardinality columns (for example: customer_id in an orders table) for Z-ordering. Date columns are usually low cardinality columns, so they should not be used for Z-order — they are a better fit as the partitioning columns.
* For Z-order, choose the columns that are most frequently used in filter clauses or as join keys in the downstream queries.
* Compute-optimized instance family is recommended for the OPTIMIZE command as it’s a compute-intensive operation

## Auto Optimize
* Table properties
  * delta.autoOptimize.optimizeWrite = true 
  * delta.autoOptimize.autoCompact = true

* In Spark session conf for all new tables
  * set spark.databricks.delta.properties.defaults.autoOptimize.optimizeWrite = true
  * set spark.databricks.delta.properties.defaults.autoOptimize.autoCompact = true

## Partitioning
* Databricks recommends not to partition tables under 1TB in size and let [ingestion time clustering](https://www.databricks.com/blog/2022/11/18/introducing-ingestion-time-clustering-dbr-112.html) automatically take effect. This feature will cluster the data based on the order the data was ingested by default for all tables.
* You can partition by a column if you expect data in each partition to be at least 1GB
* Always choose a low cardinality column — for example, year, date — as a partition column

## File size tuning
* In cases where the default file size targeted by Auto-optimize (128MB) or Optimize (1GB) isn’t working for you, you can fine-tune as
  delta.targetFileSize = 134217728

## Data Shuffling
* Data shuffle occurs as a result of wide transformations such as joins, aggregations and window operations, among others.

# Broadcast hash join
* When executing joins, Spark automatically broadcasts tables less than 10MB; however, we may adjust this threshold to broadcast even larger tables
    set spark.sql.autoBroadcastJoinThreshold = <size in bytes>
* Spark 3.0 and above comes with [AQE (Adaptive Query Execution)](https://docs.microsoft.com/en-us/azure/databricks/spark/latest/spark-sql/aqe), which can also convert the sort-merge join into broadcast hash join (BHJ) when the runtime statistics of any join side is smaller than the adaptive broadcast hash join threshold, which is 30MB by default. You can also increase this threshold by changing the following configuration
  set spark.databricks.adaptive.autoBroadcastJoinThreshold = <size in bytes>
* Note that broadcast hash join is not supported for a full outer join. For the right outer join, only the left-side table can be broadcast, and for other left joins only the right-side table can be broadcast.
* If you’re running a driver with a lot of memory (32GB+), you can safely raise the broadcast thresholds to something like 200MB
  set spark.sql.autoBroadcastJoinThreshold = 209715200;
  set spark.databricks.adaptive.autoBroadcastJoinThreshold = 209715200;
* Always explicitly broadcast smaller tables using hints or PySpark broadcast function
  Why do we need to explicitly broadcast smaller tables if AQE can automatically broadcast smaller tables for us? 
  The reason for this is that AQE optimizes queries while they are being executed.
  Spark needs to shuffle the data on both sides and then only AQE can alter the physical plan based on the statistics of the shuffle stage and convert 
  to broadcast join
  Therefore, if you explicitly broadcast smaller tables using hints, it skips the shuffle altogether and your job will not need to wait for AQE’s 
  intervention to optimize the plan
* Never broadcast a table bigger than 1GB because broadcast happens via the driver and a 1GB+ table will either cause OOM on the driver or make the 
  drive unresponsive due to large GC pauses
* The driver can only collect up to 1GB of data in memory at any given time, and anything more than that will trigger an error in the driver, causing 
  the job to fail.
* In [Photon](https://learn.microsoft.com/en-us/azure/databricks/runtime/photon), we have the executor-side broadcast.

# Shuffle hash join over sort-merge join
* In most cases Spark chooses sort-merge join (SMJ) when it can’t broadcast tables.Sort-merge joins are the most expensive ones. 
* set spark.sql.join.preferSortMergeJoin = false
* Setting the preferSortMergeJoin config option to false for each job is not necessary.
* Databricks [Photon](https://docs.databricks.com/runtime/photon.html) engine also replaces sort-merge join with shuffle hash join to boost the query performance.

# Leverage cost-based optimizer (CBO)
* The CBO is enabled by default.

## Data Spilling
* Spilling needs to be avoided at all costs and in doing so, we must tune the number of shuffle partitions. 
* AQE auto-tuning
  set spark.sql.shuffle.partitions=auto
  reduce the value of the per partition size used by AQE to determine the initial shuffle partition number (default 128MB) as follows:
  -- setting to 16MB for example
  set spark.databricks.adaptive.autoOptimizeShuffle.preshufflePartitionSizeInBytes = 16777216
* Manually fine-tune
   As a rule of thumb, we need to make sure that after tuning the number of shuffle partitions, each task should approximately be processing 128MB to 
   200MB of data
   The optimal size of data to be processed per task should be 128MB approximately. 
* If you are neither using auto-tune (AOS) nor manually fine-tuning the shuffle partitions, then as a rule of thumb set this to twice, or better 
  thrice, the number of total worker CPU cores
  spark.conf.set(“spark.sql.shuffle.partitions”, 2*<number of total worker cores in cluster>)
* If there is skewness in data, then fine-tuning the shuffle partitions will not help with data spills.In that case, you should first get rid of the data skew.

## Data Skewness
* [Data skew](https://docs.databricks.com/optimizations/skew-join.html#skew-join-optimization) is the situation where only a few CPU cores wind up processing a huge amount of data due to uneven data distribution.
# Identification of skew
* If all the Spark tasks for the shuffle stage are finished and just one or two of them are hanging for a long time, that’s an indication of skew.
* In the tasks summary metrics, if you see a huge difference between the min and max shuffle read size, that’s also an indication of data skewness
* Even after fine-tuning the number of shuffle partitions, if there are a lot of data spills, then this might actually be because of skewness
# Skew remediation
* Filter skewed values
  If it’s possible to filter out the values around which there is a skew, then that will easily solve the issue. If you join using a column with a lot of null values, for example, you’ll have data skew. In this scenario, filtering out the null values will resolve the issue.
* Skew hints
  In the case where you are able to identify the table, the column, and preferably also the values that are causing data skew, then you can explicitly 
  tell Spark about it using [skew hints](https://docs.microsoft.com/en-us/azure/databricks/delta/join-performance/skew-join) so that Spark can try to 
  resolve it for you.
  SELECT /*+ SKEW(’table’, ’column_name’, (value1, value2)) */ * FROM table
* AQE skew optimization
  Spark 3.0+’s [AQE](https://docs.databricks.com/spark/latest/spark-sql/aqe.html#dynamically-handle-skew-join) can also dynamically solve the data 
  skew for you. It’s by default enabled.
  By default any partition that has at least 256MB of data and is at least 5 times bigger in size than the average partition size will be considered 
  as a skewed partition by AQE. You can also change these values to fine-tune default AQE behavior
  When your job has more than 2,000 shuffle partitions, Spark can no longer keep track of specific shuffle block size
* Salting
  It’s a strategy for breaking a large skewed partition into smaller partitions by appending random integers as suffixes to skewed column values. 
  example [notebook](https://www.databricks.training/spark-ui-simulator/experiment-1596/v002-S/index.html)
  salting should be the last choice, not the first, as it requires code changes. Hints and AQE solutions are much simpler to implement.

## Data Explosion
* During a Spark job execution after a certain transformation step, you may see an unusually big rise in data volume, which is considered a data 
  explosion.
* The following are some of the most prevalent transformations that can result in a data explosion:
  Explode function - The explode operation is represented by the Generate node in Spark UI 
  Join operation - While reading input data from sources like Parquet, Delta, etc., Spark approximately reads 128MB per task per core, which is a very 
  decent partition size to fit inside the memory available to each CPU core. But due to data explosion, the 128MB data might get converted into a 
  significantly high volume (for example, a couple of GBs), which is problematic as a single CPU core might not have enough memory to fit that 
  exploded partition. As a consequence, for subsequent wide transformations, a lot of data might get spilled into the disk, which can significantly 
  impact the query performance.
* When the explosion is happening due to a join operation, a simple solution would be to increase the number of shuffle partitions, which will 
  decrease the size of the partition to much less than 128MB.

## Data Skipping and Pruning
# Delta data skipping
* Delta [data skipping](https://docs.databricks.com/delta/data-skipping.html#data-skipping-with-z-order-indexes-for-delta-lake) automatically collects 
  the stats (min, max, etc.) for the first 32 columns for each underlying Parquet file when you write data into a Delta table.

# Column pruning
* To avoid scanning extraneous data, always inquire about what columns are truly part of the workload computation and are needed by downstream 
  queries. Only those columns should be selected from the source database. 

# Predicate pushdown
* This aims at pushing down the filtering to the “bare metal” — i.e., a data source engine.
* To leverage the predicate pushdown, all you need to do is add filters when reading data from source tables. Predicate pushdown is data source engine 
  dependent. It works for data sources like Parquet, Delta, Cassandra, JDBC, etc., but it will not work for data sources like text, JSON, XML, etc.

# Partition pruning
* To leverage partition pruning, all you have to do is provide a filter on the column(s) being used as table partition(s).

# Dynamic partition pruning (DPP)
* It’s enabled by default on Spark 3.0+.

# Dynamic file pruning (DFP)
* DFP is automatically enabled in Databricks Runtime 6.1 and higher.

## Data Caching
# Delta cache
* The [Delta cache](https://docs.microsoft.com/en-us/azure/databricks/delta/optimizations/delta-cache) accelerates data reads by creating copies of 
  remote files in nodes’ local storage (SSD drives) using a fast intermediate data format.
* Use Accelerated instances with Delta cache enabled by default (such as Standard_E16ds_v4 in the memory-optimized category and Standard_L4s in the 
  storage-optimized category in Azure cloud
* Delta cache can be enabled on the workers of other instance families with SSD drives (such as Fsv2-series in the compute-optimized category in Azure 
  cloud). To explicitly enable the Delta caching, set the following configuration:
  set spark.databricks.io.cache.enabled = true

# Spark cache
* Using cache() and persist() methods, Spark provides an optimization mechanism to [cache](https://spark.apache.org/docs/latest/rdd-programming- 
  guide.html#rdd-persistence) the intermediate computation of a Spark DataFrame so they can be reused in subsequent actions.
* Similarly, you can also cache a table using the [CACHE TABLE](https://spark.apache.org/docs/3.0.0-preview/sql-ref-syntax-aux-cache-cache-table.html) 
  command. There are different [cache modes](https://spark.apache.org/docs/latest/rdd-programming-guide.html#which-storage-level-to-choose) that allow 
  you to choose where to store the cached data (in the memory, in the disk, in the memory and the disk, with or without serialization, etc.).
* Spark caching is only useful when more than one Spark action (for instance, count, saveAsTable, write, etc.) is being executed on the same DataFrame
* Databricks recommends using Delta caching instead of Spark caching, as Delta caching provides better performance outcomes. The data stored in the 
  disk cache can be read and operated on faster than the data in the Spark cache. This is because the disk cache uses efficient decompression 
  algorithms and outputs data in the optimal format for further processing using whole-stage code generation.
* Any compute-heavy workload (with a lot of wide transformations like joins and aggregations) would benefit from Delta caching, especially when 
  reading from the same tables over and over. Always use Delta cache-enabled instances for those workloads.

## Intermediate Results — When to Persist Them
* the better approach would be to [create temp views](https://docs.databricks.com/spark/latest/spark-sql/language-manual/sql-ref-syntax-ddl-create- 
  view.html#create-view) instead of materialized Delta tables since temp views are lazily evaluated and are actually not materialized.
* Always turn an intermediate table into a temporary view if it is used only once in the same Spark job
* If an intermediate table is being used more than once in the same Spark job, you should leave it as a Delta table rather than turning it into a 
  temporary view since using a temporary view can cause Spark to execute the related query in part more than once. It is strongly advised to use Delta 
  cache-enabled worker instances in this situation so that the temporary table can be automatically cached in worker SSD drives to speed up the 
  scanning.

## Merge optimizations
* for the merge-heavy tables, it’s recommended to have smaller file sizes from 16MB to 64MB, varying on a case-by-case basis and workload. 
* Partition pruning - Provide the partition filters in the ON clause of the merge operation to discard the irrelevant partitions.
* File pruning - Provide Z-order columns (if any) as filters in the ON clause of the merge operation to discard the irrelevant files. You can add 
  multiple conditions using the AND operator in the ON clause
* Broadcast join - Since Delta merge performs joins behind the scene, you can speed it up by explicitly broadcasting the source DataFrame to be merged 
  in the target Delta table if the source DataFrame is small enough (<= 200MB)
* Low shuffle merge - With this “[low shuffle](https://docs.microsoft.com/en-us/azure/databricks/delta/optimizations/low-shuffle-merge)” MERGE, only 
  updated rows will be reorganized by the operation, while unchanged rows remain in the same order and file grouping they were in before the operation
* Low shuffle merge is enabled by default in Databricks Runtime 10.4 and above.

## Data Purging
* Vaccum - The default threshold is 7 days.
  deltaTable.deletedFileRetentionDuration  = “interval 15 days”
  The default retention period of log files is 30 days, configurable through the delta.logRetentionDuration.
  Set deltaTable.deletedFileRetentionDuration and delta.logRetentionDuration to the same value to have the same retention for data and transaction 
  history
  Never run this command as part of your job but run it as a separate job on a dedicated job cluster, usually clubbed with the OPTIMIZE command

## DLT
* DLT is a managed ETL framework

## Databricks Cluster Configuration and Tuning
* Never use an all-purpose cluster for an automated job;
* Always use autoscaling when running ad hoc queries, interactive notebook execution, and developing/testing pipelines using interactive clusters with 
  minimum workers set to 1. The combination of both can bring good cost savings.
* Autoscaling should not be used for Spark Structured Streaming workloads because once the cluster scales up, it is tough to determine when to scale 
  it down. 
* Instance types based on workloads
  <html>
<body>
<!--StartFragment-->

VM Category | Workload Type
-- | --
Memory Optimized | For ML workloadsWhere a lot of shuffle and spills are involvedWhen Spark caching is needed
Compute Optimized | Structured Streaming jobsELT with full scan and no data reuseTo run OPTIMIZE and Z-order Delta commands
Storage Optimized | To leverage Delta cachingML and DL workloads with data cachingFor ad hoc and interactive data analysis
GPU Optimized | ML and DL workloads with an exceptionally high memory requirement
General Purpose | Used in absence of specific requirementsTo run VACUUM Delta command

<!--EndFragment-->
</body>
</html>

* Never choose a single worker for a production job, as it will be the single point for failure
* Start with 2-4 workers for small workloads (for example, a job with no wide transformations like joins and aggregations)
* Start with 8-10 workers for medium to big workloads that involve wide transformations like joins and aggregations, then scale up if necessary
* Fine-tune the shuffle partitions when applicable to fully engage all cluster cores
* Remember that if shuffle partitions are fine-tuned and data skew and spill issues are addressed, adding additional workers will not result in a 
  higher cost. In this situation, adding more workers will proportionally reduce the total execution time, resulting in a cost that is more or less 
  the same.
* always set the number of shuffle partitions as a multiplication of the total number of worker cores.
  set spark.sql.shuffle.partitions = M*<number of total cores in cluster>

# Spot instances
* Great for interactive ad hoc/shared clusters
* Can use them for production jobs without SLAs
* Not recommended for production jobs with tight SLAs
* Never use spot instances for the driver

# Ganglia UI
* Ganglia UI is your friend to make sure that all the cores are fully engaged.
* The average cluster load should always be greater than 80%
* During query execution, all squares in the cluster load distribution graph (on the left in the UI) should be red (with the exception of the driver 
  node), indicating that all worker cores are fully engaged
* The use of cluster memory should be maximized (at least 60%-70%, or even more)

# Instance pools
* [Databricks pools](https://docs.microsoft.com/en-us/azure/databricks/clusters/instance-pools/) reduce cluster start and autoscaling times by 
  maintaining a set of idle, ready-to-use instances.
* When a cluster is attached to a pool, cluster nodes are created using the pool’s idle instances. When instances are idle in the pool, they only 
  incur Azure VM costs and no DBU costs.
* Pools are recommended for workloads with tight SLAs, where fast access to additional compute resources is a requirement (i.e., fast autoscaling) to 
  improve processing time while minimizing cost.

## Other
* For shuffle-heavy workloads, it is recommended to use fewer larger node sizes, which will help with reducing network I/O when transferring data 
  between nodes
* Choosing workers with a large amount of RAM (>128GB) can help jobs perform more efficiently but can also lead to long pauses during garbage 
  collection, which negatively impacts the performance and in some cases can cause job failure. Therefore, it’s not recommended to choose workers with 
  more than 128GB RAM.
* Don’t call collect() functions to collect data on the driver
* Prefer Delta cache over Spark cache

## Clusters
* The primary cost of a cluster includes the Databricks Units (DBUs) consumed by the cluster and the cost of the underlying resources needed to run 
  the cluster.
* Cluster mode - Single Node clusters are intended for jobs that use small amounts of data or non-distributed workloads such as single-node machine 
  learning libraries. Multi Node clusters are for larger jobs with distributed workloads.
* Providing a large amount of RAM can help jobs perform more efficiently but can also lead to delays during garbage collection.




*Auto Optimize is particularly useful in the following scenarios:

Streaming use cases where latency in the order of minutes is acceptable.
MERGE INTO is the preferred method of writing into Delta Lake.
CREATE TABLE AS SELECT or INSERT INTO are commonly used operations.

* To ameliorate skew, Delta Lake on Databricks SQL accepts skew hints in queries.

If the skew is known, manual skew hints can be provided. See [Skew join optimization](https://learn.microsoft.com/en-us/azure/databricks/optimizations/skew-join).
With Databricks Runtime 7.3 and above, skew join hints are not required. Skew is automatically taken care of if [adaptive query execution](https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe) (AQE) and spark.sql.adaptive.skewJoin.enabled are both enabled.


# Run analyze table to collect table statistics
Run analyze table to collect statistics on the entire table for the query planner. See [ANALYZE TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-analyze-table).

SQL

Copy
ANALYZE TABLE mytable COMPUTE STATISTICS FOR ALL COLUMNS;
This information is persisted in the metastore and helps the query optimizer by:

Choosing the proper join type.
Selecting the correct build side in a hash-join.
Calibrating the join order in a multi-way join.
It should be run alongside OPTIMIZE on a daily basis and is recommended on tables < 5TB. The only caveat is that analyze table is not incremental.


# Cost Optimization
* Auto stop and start of Azure VMs
* Serverless SQL warehouse
* Cluster Utilization
* Spot instances
* System Tables





