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

## How the Broker Processes Batches
### When a batch arrives at the broker:

The broker appends the batch to the partition log.
It replicates the batch to follower replicas (if acks=all).
Once replication is confirmed (based on acks), the broker sends an acknowledgment to the producer.
Kafka brokers are optimized to handle batches efficiently, reducing disk I/O and improving throughput.

## max.in.flight.requests.per.connection
This setting controls how many unacknowledged requests the producer can send in parallel to a broker.

### Why It Matters:
If set > 1, the producer can send multiple batches without waiting for the previous one to be acknowledged.
This improves throughput but can cause out-of-order delivery if retries happen.

For Ordering Guarantees: max.in.flight.requests.per.connection=1
This ensures when combined with enable.idempotence=true acks=all

<html>
<body>
<!--StartFragment--><h3 style="font-weight: 600; margin: 13px 0px 3px; max-width: 590px; font-size: 20px; line-height: 28px; color: rgb(66, 66, 66); font-family: &quot;Segoe Sans&quot;, &quot;Segoe UI&quot;, &quot;Segoe UI Web (West European)&quot;, -apple-system, BlinkMacSystemFont, Roboto, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(250, 250, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Summary Table:</h3>
Setting | Purpose | Trade-off
-- | -- | --
batch.size | Max size of a batch | Larger = better throughput
linger.ms | Wait time to fill batch | Higher = more batching, more latency
max.in.flight.requests.per.connection | Parallel in-flight requests | Higher = better throughput, but may break order
enable.idempotence | Prevent duplicates + preserve order | Slight overhead, but safer

<!--EndFragment-->
</body>
</html>