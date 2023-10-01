# Tiny File Problem
* When a table has too many underlying tiny files, read latency suffers as a result of the time spent for just opening and closing those tiny files.
* Recommendation - To avoid this problem, it’s best to have a file size between 16MB and 1GB

# bin packing (compaction) features
## Optimize & Z-order

