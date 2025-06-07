Maintaining the ISR (In-Sync Replica) list and handling follower or leader failures is a core part of Kafka's replication and fault-tolerance mechanism. Here's how it works:
## Maintaining the ISR List
* The ISR list includes all replicas (including the leader) that are fully caught up with the leader's log.
* Kafka brokers periodically check if followers are lagging behind using:
 1. replica.lag.time.max.ms: Max time a follower can lag before being removed from ISR.
 2.  replica.lag.max.messages: Max number of messages a follower can lag (deprecated in newer versions).