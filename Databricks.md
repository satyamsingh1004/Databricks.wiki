# Cluster Design and Sizing
* Photon will intelligently accelerate parts of a workload through a vectorized Spark engine with which customers see a 3x to 8x increase in performance. The massive increase in performance leads to quicker jobs and consequently lower total costs.
*  Workloads with smaller amounts of data should only require lower memory instance types 
* scaling vertically (using more powerful instance types) over scaling horizontally (adding more nodes) is recommended for complex workloads consisting of a lot of wide transformations requiring data shuffling.
* Spot instances are spare VMs offered by the underlying cloud provider which are put up for bidding in a live marketplace. These instances can enable steep discounts, sometimes offering up to 90% reductions in instance compute costs. The trade off with spot instances is that they can be taken back by the underlying cloud provider at any time with a short notice period (2 minutes for AWS, 30 seconds for Azure and GCP).
spot instances are best suited for development and staging environments.
* Analyze past workloads
  * Export Cluster metrics into delta table for a period of time. [Steps](https://github.com/howardwong-db/GangliaExport/blob/main/README.md)
  * Analyze Cluster load (CPU/Memory/Driver) against Data volume/No of files
  * Identify skew, spills
  * T-Shirt size ETL to Small, Medium, Large load
  * Provision clusters accordingly
* Memory - D/E Series VM, Compute - F Series, Storage - F Series
* Use Spot instances for Dev/Testing and Exploratory workspace
* Cluster Policy to enforce VM, DBR, Scaling and other properties
* Use tagging: Ex: Tag each job by engagement to determine cost by runs
*When sizing your cluster, consider:
How much data will your workload consume?
What’s the computational complexity of your workload?
Where are you reading data from?
How is the data partitioned in external storage?
How much parallelism do you need?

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
* Analyze power bi query pattern and alter curated layer Zorder by

# CI/CD for databricks
* https://github.com/alexott/databricks-nutter-repos-demo
* Split code into testable chunks
   * Individual functions: DataFrame+Configuration in, DataFrame out

# PowerBI/DBSQL
* Best Practices MS Article on PowerBI/DBSQL: [blog 1](https://techcommunity.microsoft.com/t5/analytics-on-azure-blog/power-up-your-bi-with-microsoft-power-bi-and-lakehouse-in-azure/ba-p/3810649), [blog 2](https://techcommunity.microsoft.com/t5/analytics-on-azure-blog/power-up-your-bi-with-microsoft-power-bi-and-lakehouse-in-azure/ba-p/3816771), [blog 3](https://techcommunity.microsoft.com/t5/analytics-on-azure-blog/power-up-with-power-bi-and-lakehouse-in-azure-databricks-part-3/ba-p/3825010)


# Unity Catalog 
## Permission Model
![271813287-f817e182-2af6-4371-a840-ab35e54e5996](https://github.com/satyamsingh1004/Databricks/assets/18613788/78074320-c399-44cf-9ed7-55dbffd19302)

## Delta Sharing
![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/7a3f4f58-2188-4f6e-b959-48c830856322)

## Other
* There will only be one Metastore per cloud region




