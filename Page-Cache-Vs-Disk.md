##  Page Cache vs. Disk
* Page Cache (in RAM)

1. When Kafka writes data to disk, it first goes through the OS page cache.
2. The page cache holds recently written or read data in memory, allowing fast access without hitting the physical disk.
3. Kafka relies on the OS to flush this data to disk asynchronously.
* Disk

1.Eventually, the OS flushes the page cache to persistent storage (e.g., SSD or HDD).
2.Kafka ensures durability by using fsync (based on log.flush.interval.messages or log.flush.interval.ms) to force data to disk.