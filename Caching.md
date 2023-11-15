# Disk Cache 
The [Disk cache](https://learn.microsoft.com/en-us/azure/databricks/optimizations/disk-cache) (formerly known as “Delta cache”) stores copies of remote data on the local disks (for example, SSD) of the virtual machines.
The recommended (and easiest) way to use disk caching is to choose a worker type with SSD volumes when you configure your cluster. Such workers are enabled and configured for disk caching.

# Spark Caching
