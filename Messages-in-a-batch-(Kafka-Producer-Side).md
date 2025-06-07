Kafka producers batch messages together before sending them to the broker to improve throughput and network efficiency.

## How Batching Works
Messages are accumulated in a batch per partition.
## A batch is sent when
It reaches the batch.size (in bytes), or
The linger.ms timeout expires (even if the batch isn't full).
## Key Configs
* batch.size: Max size of a batch (default: 16 KB).
* linger.ms: Max time to wait before sending a batch (default: 0 ms = send immediately).
Example
If batch.size=32KB and linger.ms=10, the producer will wait up to 10 ms to fill the batch before sending it.