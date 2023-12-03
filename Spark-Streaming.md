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

# Trigger
* trigger-available-now is very similar to trigger-once but can run multiple batches until all available data is consumed instead of once big batch and is introduced in Spark 3.3.0 and Databricks Runtime 10.4 LTS