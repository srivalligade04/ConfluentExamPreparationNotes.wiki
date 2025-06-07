Maintaining the ISR (In-Sync Replica) list and handling follower or leader failures is a core part of Kafka's replication and fault-tolerance mechanism. Here's how it works:
## Maintaining the ISR List
* The ISR list includes all replicas (including the leader) that are fully caught up with the leader's log.
* Kafka brokers periodically check if followers are lagging behind using:
 1. replica.lag.time.max.ms: Max time a follower can lag before being removed from ISR.
 2.  replica.lag.max.messages: Max number of messages a follower can lag (deprecated in newer versions).

## If a Follower Fails or Falls Behind
### What Happens:
* The controller detects the lag or failure.
* The follower is removed from the ISR.
* The ISR list is updated and propagated to all brokers.
### When It Recovers:
* The follower catches up with the leader.
* Once fully caught up, it's added back to the ISR.

 ## If the Leader Fails
###  What Happens:
* The controller detects the failure (via ZooKeeper or KRaft).
* It selects a new leader from the ISR list.
* If no ISR is available:
* If unclean.leader.election.enable=true, Kafka may promote an out-of-sync replica (risk of data loss).
* If false, the partition remains unavailable until an ISR replica comes back.

![image](https://github.com/user-attachments/assets/5f7d6671-331e-423d-a5c2-5eb3b22b342d)

##  Kafka Fault Tolerance Rule
* Kafka can tolerate up to n - 1 failures only if all remaining replicas are in the ISR (In-Sync Replica) list.

Example:
Replication factor (n) = 3
ISR = [Broker 1, Broker 2, Broker 3]
Kafka can tolerate:

1 broker failure safely (e.g., Broker 2 goes down → ISR = [Broker 1, Broker 3])
2 broker failures only if unclean leader election is enabled and you're willing to risk data loss