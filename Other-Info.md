* Repartitioning uses RoundRobinPartitioning Scheme
* Predicate pushdown does not work in case of Complex Data types like array, map, struct
* Memory required for each core = 4 * partition size
* By default, Spark’s scheduler runs jobs in FIFO fashion. It can be configured to run on Fair scheduling mode.
* Photon - Vectorized Spark Engine