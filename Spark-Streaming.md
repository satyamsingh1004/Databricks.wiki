# Read/Write
from pyspark.sql import functions as F

def update_silver():
    query = (spark.readStream
                  .table("bronze")
                  .withColumn("processed_time", F.current_timestamp())
                  .writeStream.option("checkpointLocation", f"{DA.paths.checkpoints}/silver")
                  .trigger(availableNow=True)
                  .table("silver"))
    query.awaitTermination()

def write_twice(microBatchDF, batchId):
    appId = "write_twice"
    microBatchDF.select("id", "name", F.current_timestamp().alias("processed_time")).write.option("txnVersion", batchId).option("txnAppId", appId).mode("append").saveAsTable("silver_name")
    microBatchDF.select("id", "value", F.current_timestamp().alias("processed_time")).write.option("txnVersion", batchId).option("txnAppId", appId).mode("append").saveAsTable("silver_value")


def split_stream():
    query = (spark.readStream.table("bronze")
                 .writeStream
                 .foreachBatch(write_twice)
                 .option("checkpointLocation", f"{DA.paths.checkpoints}/split_stream")
                 .trigger(availableNow=True)
                 .start()) 
    query.awaitTermination()

# Trigger
* trigger-available-now is very similar to trigger-once but can run multiple batches until all available data is consumed instead of once big batch and is introduced in Spark 3.3.0 and Databricks Runtime 10.4 LTS
* If there are no trigger defined, stream will run in continuous execution mode, triggering every 500ms by default.

# foreachBatch
* The Databricks Runtime provides guarantees that these streaming Delta Lake writes will be idempotent, even when writing to multiple tables, IF you set the "txnVersion" and "txnAppId" options. This is especially useful when data for multiple tables might be contained within a single record.
* There is some debate as to whether you should use foreachBatch to write to multiple tables or to simply use multiple streams. Generally multiple streams is the simpler and more efficient design because it allows streaming jobs writing to each table to run independently of each other. Whereas using foreachBatch to write to multiple tables has the advantage of keeping writes to the two tables in sync.
* the two writes contained within the write_twice function are using Spark batch syntax. This will always be the case for writers called by foreachBatch.