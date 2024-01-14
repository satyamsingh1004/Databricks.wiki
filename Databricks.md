# Account

![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/09323495-3403-432c-b976-a98e6973d780)

# Architecture

![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/e30c94d4-94dc-4dbc-9834-9f1d9281e4a8)

![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/3b4915ec-4419-4002-b072-9124c9b40290)

![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/7735ebbf-f76c-45da-bac7-aac38c3a2950)

![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/1cfb74d2-1cca-4a69-be05-a5ebd0ee0537)

![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/f6ea6424-f087-49c9-8874-747dbef87305)



# Dynamic Views
* Dynamic views can be used to provide row- and column-level access control, in addition to data masking.
* The owner of a view must have the ability to read the tables and views referenced in the view. A reader of a view does not need the ability to read the tables and views referenced in the view, unless they are using a cluster with Single User access mode.
* To read from a view from a cluster with Single User access mode, you must have SELECT on all referenced tables and views. Dynamic views are not supported with Single User access mode.
* current_user(): Returns the current user’s email address.
* is_account_group_member(): Returns TRUE if the current user is a member of a specific account-level group. 

## Column Masking
CREATE VIEW sales_redacted AS
SELECT
  user_id,
  CASE WHEN
    is_account_group_member('auditors') THEN email
    ELSE 'REDACTED'
  END AS email,
  country,
  product,
  total
FROM sales_raw


CREATE VIEW sales_redacted AS
SELECT
  user_id,
  region,
  CASE
    WHEN is_account_group_member('auditors') THEN email
    ELSE regexp_extract(email, '^.*@(.*)$', 1)
  END
  FROM sales_raw

## Row Filtering
CREATE VIEW sales_redacted AS
 SELECT
   user_id,
   country,
   product,
   total
 FROM sales_raw
 WHERE
   CASE
     WHEN is_account_group_member('managers') THEN TRUE
     ELSE total <= 1000000
   END;


# Cluster Design and Sizing
* Photon will intelligently accelerate parts of a workload through a vectorized Spark engine with which customers see a 3x to 8x increase in performance. The massive increase in performance leads to quicker jobs and consequently lower total costs.
*  Workloads with smaller amounts of data should only require lower memory instance types 
* scaling vertically (using more powerful instance types) over scaling horizontally (adding more nodes) is recommended for complex workloads consisting of a lot of wide transformations requiring data shuffling.
* Spot instances are spare VMs offered by the underlying cloud provider which are put up for bidding in a live marketplace. These instances can enable steep discounts, sometimes offering up to 90% reductions in instance compute costs. The trade off with spot instances is that they can be taken back by the underlying cloud provider at any time with a short notice period (2 minutes for AWS, 30 seconds for Azure and GCP).
spot instances are best suited for development and staging environments.


***

* Analyze past workloads
    * Export Cluster metrics into delta table for a period of time. [Steps](https://github.com/howardwong-db/GangliaExport/blob/main/README.md)
    * Analyze Cluster load (CPU/Memory/Driver) against Data volume/No of files
    * Identify skew, spills
    * T-Shirt size ETL to Small, Medium, Large load
    * Provision clusters accordingly



* When sizing your cluster, consider:
   * How much data will your workload consume?
   * What’s the computational complexity of your workload?
   * Where are you reading data from?
   * How is the data partitioned in external storage?
   * How much parallelism do you need?

***



* Memory - D/E Series VM, Compute - F Series, Storage - F Series
* Use Spot instances for Dev/Testing and Exploratory workspace
* Cluster Policy to enforce VM, DBR, Scaling and other properties
* Use tagging: Ex: Tag each job by engagement to determine cost by runs

*  For simple ETL style workloads that use narrow transformations only (transformations where each input partition will contribute to only one output partition), focus on a compute-optimized configuration. 
* If you expect a lot of shuffles, then the amount of memory is important, as well as storage to account for data spills. Fewer large instances can reduce network I/O when transferring data between machines during shuffle-heavy workloads.
* If you expect many re-reads of the same data, then your workloads may benefit from caching. Consider a storage optimized configuration with Delta Cache.
* Basic batch ETL- Simple batch ETL jobs that don’t require wide transformations, such as joins or aggregations, typically benefit from clusters that are compute-optimized
Autoscaling is not recommended since compute and storage should be pre-configured for the use case.
* Data analysis - single cluster with large memory
Consider enabling autoscaling based on the analyst’s typical workload.
* Complex batch ETL - More complex ETL jobs, such as processing that requires unions and joins across multiple tables, will probably work best when you can minimize the amount of data shuffled. Since reducing the number of workers in a cluster will help minimize shuffles. Autoscaling is not recommended since compute and storage should be pre-configured for the use case.
* Training machine learning models - Since initial iterations of training a machine learning model are often experimental, a smaller cluster such as cluster A is a good choice. A smaller cluster will also reduce the impact of shuffles.
If stability is a concern, or for more advanced stages, a larger cluster such as cluster B or C may be a good choice.
Recommended worker types are storage optimized with Delta Caching enabled to account for repeated reads of the same data and to enable caching of training data. 
typical machine learning jobs will often consume all available nodes, in which case autoscaling will provide no benefit.


# Monitoring and Cost Optimisation
* Azure Monitor to capture all events sent from Azure Databricks (clusters, dbfs, jobs, uc log etc)
* Send cluster metrics to log analytics using these [Steps](https://github.com/howardwong-db/GangliaExport/blob/main/README.md)
* DBR Runtime 13 onwards, new cluster UI metrics. New API available soon
* Cluster driver logs to custom location. [Steps](https://learn.microsoft.com/en-us/azure/databricks/clusters/configure#cluster-log-delivery)
* System tables Public Preview
  * Current : Audit , Billable Usage and Data lineage: [Docs](https://learn.microsoft.com/en-us/azure/databricks/administration-guide/system-tables/), [Demo](https://www.databricks.com/resources/demos/tutorials/governance/system-tables?itm_data=demo_center)
* Future: Compute, Orchestration
* Audit logging into delta tables using DLT and generate dashboards. [Link](https://www.databricks.com/blog/2022/05/02/monitoring-your-databricks-lakehouse-platform-with-audit-logs.html)
* DB SQL logging notebook which can help export query data into delta table for analysis
* One common mis-optimization, when it comes to storage, is neglecting to use lifecycle management where possible. If your storage lifecycle ages objects out before they can be vacuumed by Delta, your tables may break; be sure to test any lifecycle policies on non-production data before implementing them more widely. 

# Platform and Network Design
* Data exfiltration protection
  * Narrow down NSG rules to specific storage, sql, eventHub, Control plane
  * Route traffic to Firewall via UDR for outgoing internet (Data exploration DB)
  * [Data Exfiltration Protection with Azure Databricks](https://www.databricks.com/blog/2020/03/27/data-exfiltration-protection-with-azure-databricks.html)
  * [Region specific resources](https://learn.microsoft.com/en-us/azure/databricks/resources/supported-regions)
* Use [IP Access List](https://learn.microsoft.com/en-us/azure/databricks/security/network/ip-access-list) to control ADB webapp access from know IP Ranges
* Use [Private Link](https://learn.microsoft.com/en-us/azure/databricks/administration-guide/cloud-configurations/azure/private-link) to keep it complete private connection between User→CP→DP→Resources
* Disaster Recovery:
  * Current: DR workspace designed with clusters defined.
  * Update CI/CD to sync up notebooks, jobs,spn to secondary region as part of regular release (Control Plane DR)
  * ARM for workspace deployment, use Terraform for configuring inside DB(Clusters, jobs, Users)
  * [Reference Docs](https://learn.microsoft.com/en-us/azure/databricks/administration-guide/disaster-recovery), 3-Part Blog series ([Blog 1](https://www.databricks.com/blog/2022/04/25/disaster-recovery-overview-strategies-and-assessment.html), [Blog 2](https://www.databricks.com/blog/2022/07/18/disaster-recovery-automation-and-tooling-for-a-databricks-workspace.html), [Blog 3](https://www.databricks.com/blog/2023/03/03/implementing-disaster-recovery-databricks-workspace.html))


# Databricks ETL
* Row level security and Column masking
* Volumes integration (governing unstructured data - images, pdf etc)
* Materialised views
* Databricks Assistant
* Lakehouse AI

## Partitioning
* Partition only if data bigger than 1 TB.
* Use ZOrderBy instead to optimize file layout
* ZOrderBy on predicate columns (join keys, where clause keys)

***

* Analyze power bi query pattern and alter curated layer Zorder by


***


# CI/CD for databricks
* https://github.com/alexott/databricks-nutter-repos-demo


***

* Split code into testable chunks
   * Individual functions: DataFrame+Configuration in, DataFrame out


***


***


# PowerBI/DBSQL
* Best Practices MS Article on PowerBI/DBSQL: [blog 1](https://techcommunity.microsoft.com/t5/analytics-on-azure-blog/power-up-your-bi-with-microsoft-power-bi-and-lakehouse-in-azure/ba-p/3810649), [blog 2](https://techcommunity.microsoft.com/t5/analytics-on-azure-blog/power-up-your-bi-with-microsoft-power-bi-and-lakehouse-in-azure/ba-p/3816771), [blog 3](https://techcommunity.microsoft.com/t5/analytics-on-azure-blog/power-up-with-power-bi-and-lakehouse-in-azure-databricks-part-3/ba-p/3825010)


***



# Unity Catalog 
## Permission Model
![271813287-f817e182-2af6-4371-a840-ab35e54e5996](https://github.com/satyamsingh1004/Databricks/assets/18613788/78074320-c399-44cf-9ed7-55dbffd19302)

## Delta Sharing
![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/7a3f4f58-2188-4f6e-b959-48c830856322)

## Other
* There will only be one Metastore per cloud region

***

* Databricks recommends using Structured Streaming with trigger AvailableNow for incremental workloads that do not have low latency requirements.
* For one-off ingestions, consider using the command COPY INTO instead. See [Get started using COPY INTO to load data](https://learn.microsoft.com/en-us/azure/databricks/ingestion/copy-into/).

***


# Architecture
* DF -> unresolved logical plan -> resolved logical plan -> optimized logical plan -> physical plans ->(Cost based optimizer) optimal physical plan
One of the most important optimizations at this stage is predicate pushdown to the data source level.

* Actions trigger the scheduler, which builds a directed acyclic graph (called the DAG), based on the dependencies between RDD transformations.

* Debugging Spark SQL Queries
we have explain and printSchema functions on DataFrames

* Lazy evaluation allows Spark to combine operations that don’t require communication with the driver (called transformations with one-to-one dependencies) to avoid doing multiple passes through the data.

* Spark is fault-tolerant, meaning Spark will not fail, lose data, or return inaccurate results in the event of a host machine or network failure. if a partition is lost, the RDD has enough information about its lineage to recompute it, and that computation can be parallelized to make recovery faster.

* Spark’s performance advantage over MapReduce is greatest in use cases involving repeated computations.

*  By default, persist() stores an RDD as deserialized objects in memory, but the user can pass one of numerous storage options to the persist() function to control how the RDD is stored. 

* Internally, Spark uses five main properties to represent an RDD. The three required properties are the list of partition objects that make up the RDD, a function for computing an iterator of each partition, and a list of dependencies on other RDDs. Optionally, RDDs also include a partitioner (for RDDs of rows of key/value pairs represented as Scala tuples) and a list of preferred locations (for the HDFS file).

* dependencies between partitions for narrow transformations
![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/ea2bb484-2eac-463d-b821-59892bbe733a)

* wide dependencies between partitions
![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/fad63002-dcf4-4625-a5e6-8d1f33d3ccab)

* Jobs correspond to each action called on an RDD in a given application. Each application may contain many jobs that correspond to one RDD action. 
Each job may contain several stages that correspond to each wide transformation.There is one task for each partition in the resulting RDD of that stage.
Each Spark job corresponds to one action. wide transformations define the breakdown of jobs into stages. Each stage corresponds to a shuffle dependency created by a wide transformation in the Spark program.Several transformations with narrow dependencies can be grouped into one stage. Because the stage boundaries require communication with the driver, the stages associated with one job generally have to be executed in sequence rather than in parallel. 

* 
![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/0b0f26be-d631-43f6-b2c4-90972e0c8862)

* Spark’s high-level scheduling layer uses RDD dependencies to build a Directed Acyclic Graph (a DAG) of stages for each Spark job.

* Tasks
A stage consists of tasks. The task is the smallest unit in the execution hierarchy, and each can represent one local computation. All of the tasks in one stage execute the same code on a different piece of the data. One task cannot be executed on more than one executor. 
The number of tasks per stage corresponds to the number of partitions in the output RDD of that stage.

* Spark job is the set of RDD transformations needed to compute one final result. Each stage corresponds to a segment of work, which can be accomplished without involving the driver. In other words, one stage can be computed without moving data across the partitions. Within one stage, the tasks are the units of work done for each partition of the data.

* Spark SQL schemas are eagerly evaluated, unlike the data underneath.

* wide transformation - dropDuplicates()

* <html>
<body>
<!--StartFragment-->
Operation name | Cost
-- | --
unionAll | Low
intersect | Expensive
except | Expensive
distinct | Expensive

<!--EndFragment-->
</body>
</html>

* Tungsten:
Tungsten’s representation is substantially smaller than objects serialized using Java or even Kryo serializers and also the serialization times can be substantially faster than with native serialization.
By avoiding the memory and GC overhead of regular Java objects, Tungsten is able to process larger datasets than the same handwritten aggregations. Tungsten became the default in Spark 1.5
project to make changes to Apache Spark's execution engine that focuses on substantially improving the efficiency of memory and CPU for Spark applications, 

* Loading and writing JSON is supported directly in Spark SQL, and despite the lack of schema information in JSON, Spark SQL is able to infer a schema for us by sampling the records. Loading JSON data is more expensive than loading many data sources, since Spark needs to read some of the records to determine the schema information. 

* Parquet:
 ability to easily split across multiple files, compression, nested types

* Query Optimizer:
Catalyst is the Spark SQL query optimizer, which is used to take the query plan and transform it into an execution plan that Spark can run. 
Spark is able to apply a number of optimizations on the logical plan and can also choose between multiple physical plans for the same logical plan using a cost-based model.

* While RDDs lack the Catalyst optimizer and relational style queries, they are able to work with a wider variety of data types and provide more direct control over certain types of operations.Compared to RDDs, DataFrames benefit from the efficient storage format of Spark SQL, the Catalyst optimizer, and the ability to perform certain operations directly on the serialized data. One drawback to working with DataFrames is that they are not strongly typed at compile time, which can lead to errors with incorrect column access and other simple mistakes.

# Shared Variables
* Spark has two types of shared variables—broadcast variables and accumulators
## Broadcast Variables
* Broadcast variables give us a way to take a local value on the driver and distribute a read-only copy to each machine rather than shipping a new copy with each task.
* Broadcast variables can be written in the driver program and read on the executors
* Two common examples of using broadcast variables are
  a) broadcasting a small table to join against and 
  b) broadcasting a machine learning model to be able to run the predictions on our data.
* broadcastVar = sc.broadcast([1, 2, 3])
  broadcastVar.value

## Accumulators
* accumulators are written onto the executors and read on the driver
* Accumulators can be unpredictable. In their current state, they are best used where potential multiple counting is the desired behavior.
* Internally, beginning in Spark 2.0, Spark uses accumulators to keep track of task metrics.
* They can be used to implement counters (as in MapReduce) or sums.
* accum = sc.accumulator(0)
  sc.parallelize([1, 2, 3, 4]).foreach(lambda x: accum.add(x))
  accum.value
* An accumulator is created from an initial value v by calling SparkContext.accumulator(v). Tasks running on a cluster can then add to it using the add method or the += operator. However, they cannot read its value. Only the driver program can read the accumulator’s value, using its value method.



* To reuse data between Spark applications, use checkpointing with the same directory.

# Persist
* useDisk - If set, partitions that do not fit in memory will be written to disk.
* useMemory - If set, the RDD will be stored in-memory or be directly written to disk.
* useOfHeap - If set, the RDD will be stored outside of the Spark executor in an external system such as Tachyon.
* deserialized - If set, the RDD will be stored as deserialized Java objects.
* replication - Replication is an integer that controls the number of copies of the persisted data to be stored in the cluster.

# Checkpointing 
* writes the RDD to an external storage system such as HDFS or S3, and—in contrast to persisting—forgets the RDD’s lineage


* Usually shuffle files remain in the local directory on the workers for the duration of an application. Thus if the driver program reuses an RDD that has already been shuffled, Spark may be able to avoid recomputing that RDD up to the point of shuffle by using the shuffle files on the mapper.

![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/564ca5c1-ba46-4de6-9022-76d2868f76e8)











