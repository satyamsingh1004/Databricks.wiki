# Databricks ETL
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


