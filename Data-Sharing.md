# Data Sharing Scenarios
## Provider and Recipient uses the same UC metastore (same region)
Permission based access control

## Provider and Recipient uses metastores in different regions
Delta Sharing - Databricks to Databricks

## Recipient does not use Databricks
Delta Sharing - 3rd Party Recipient
?? Sharing whole catalog Schemas and Tables (Views and Volumes are not supported in this case)
* A token can be downloaded (only once) from a link provided with the sharing and it can be used with a Delta Sharing library to read the data. (Works also in non Databricks environments)
* Compute resources are only used at the recipient’s side 

## Provider does not use Databricks
Query Federation





Ref 
* https://www.databricks.com/blog/architecting-global-data-collaboration-delta-sharing?utm_source=bambu&utm_medium=social&utm_campaign=advocacy&blaid=5512011
*

* share live data across platforms, clouds and regions with strong security and governance.
* two common architectural patterns where Delta Sharing has played a pivotal role-
  * Intra-Enterprise Cross-Regional Data Sharing
    * Live Sharing Vs Local replication to manage egrees cost and performance
    * Local replication: To enhance performance and better manage egress cost, some data should be replicated to create a local copy of the data especially when the recipient's region has a significant number of users who frequently access these tables.
      * Change data feed on a shared table
        delta.enableChangeDataFeed = true
        when adding the table to the Share, ensure that it is added with the CDF option
        ALTER SHARE flights_data_share
        ADD TABLE db_flights.flights
        AS db_flights.flights_with_cdf
        WITH CHANGE DATA FEED;

        Once Data is added or updated, Changes can be accessed as in this example
        SELECT * FROM table_changes('db_flights.flights', 1)
      * Cloudflare [R2](https://www.databricks.com/company/newsroom/press-releases/databricks-announces-new-partners-accelerate-data-sharing) with Databricks
      * Delta Deep Clone
        deep clone command has the ability to identify new data and refresh accordingly. 



     
![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/74a6517b-fdf6-40df-b386-8253c0f3cf9b)

  * Data Aggregator (Hub and Spoke) Model


- Can we use Dynamic Views for D2D & D2O sharing ?

# D2D sharing

## Same Region, Across Catalog
* Share Table's View

## Different Region, Across Catalog
* Delta Sharing
* This will add to cost & performance

## Different Account
* Delta Sharing


# D2O sharing
* D2O recepients can consume share with any arbitrary tool that supports Delta Sharing. Even Excel.

## Non databricks User
* Token based, Delta Sharing

# Delta Sharing
* File based sharing

![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/d3cf0955-a61e-43e6-88f5-599386384850)

![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/a5877b6d-760d-46f0-b6e2-9597a4d1782a)




