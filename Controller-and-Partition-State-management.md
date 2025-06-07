The Cluster Controller is a special Kafka broker that is elected to manage cluster-wide administrative tasks.

## Responsibilities:
Leader election for partitions.
Detecting broker failures via ZooKeeper (in older versions) or KRaft (in newer versions).
Reassigning partition leadership when a broker goes offline.
Managing topic metadata and distributing it to other brokers.

## Election:
In ZooKeeper-based Kafka, the controller is elected via ZooKeeper.
In KRaft mode (Kafka Raft Metadata mode), the controller is elected using the Raft consensus protocol.

## 2. Partition State Management
Each Kafka topic is divided into partitions, and each partition has:

* A leader (handles all reads/writes).
* Followers (replicate data from the leader).

## Partition States:
Kafka tracks the state of each partition using a state machine. Key states include:

![image](https://github.com/user-attachments/assets/49b4dda3-03bd-4801-a7b3-29bde4c0841c)

## Transitions:
The controller manages transitions between these states based on broker availability, ISR changes, and topic configurations

### Example Flow:
* A broker goes down.
* The controller detects the failure.
* It reassigns partition leadership to another ISR replica.
* Updates are propagated to all brokers and clients.

## Controller Flow Breakdown:
* Cluster Controller: Central coordinator for cluster-wide tasks.
* Broker Failure Detection: Monitors broker health (via ZooKeeper or KRaft).
* Leader Election: Elects new partition leaders if a broker fails.
* Partition State Transitions: Updates partition states (e.g., online, offline).
* ISR Replicas: In-Sync Replicas that receive updated leadership info.
* Metadata Propagation: Sends updated metadata to all clients.
* Clients: Use the metadata to route requests to the correct brokers.

## What Are Partitions Without Leaders?
A partition without a leader is a partition for which:

* The current leader broker has failed or is unreachable.
* No other in-sync replica (ISR) is available to take over as leader.
* As a result, the partition becomes unavailable.

## Common Causes
* Broker Failure: The broker hosting the leader crashes or is disconnected.
* ISR Shrinkage: All followers fall out of sync, leaving no eligible replicas.
* Unclean Leader Election Disabled: Kafka won't promote out-of-sync replicas to leader, even if no ISR is available.
* Network Partition: Brokers can't communicate with the controller or each other.
* Controller Failure: The controller is down or hasn't reassigned leadership yet.

## How to Detect
* You can use the Kafka CLI: kafka-topics.sh --describe --bootstrap-server <broker>

### Look for partitions where: Look for partitions where:

* Leader: -1 (means no leader)
* OfflineReplicas is non-empty
### Or monitor via JMX metrics:

* kafka.server:type=ReplicaManager,name=UnderReplicatedPartitions
* kafka.controller:type=KafkaController,name=OfflinePartitionsCount