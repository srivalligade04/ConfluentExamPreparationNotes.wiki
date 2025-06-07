In Apache Kafka, Exactly Once Semantics (EOS) ensures that each message is processed once and only once, even in the face of failures. This is critical for applications like financial transactions, inventory systems, or any system where duplicate processing is unacceptable.

## What Does "Exactly Once" Mean in Kafka?
### It guarantees that:

* Producers don’t send duplicate messages.
* Consumers don’t process the same message more than once.
* Messages are not lost or reordered during retries or failures.

## How Kafka Achieves Exactly Once Semantics
### Kafka uses a combination of features:

### 1. Idempotent Producer
* Enabled with: enable.idempotence=true
* Ensures that retries don’t result in duplicate messages.
* Kafka assigns a sequence number to each message to detect duplicates.
### 2. Transactional Producer
* Allows grouping multiple writes (to topics and offsets) into a single atomic transaction.
* Enabled with:

* transactional.id=my-transactional-id
* enable.idempotence=true
* Use initTransactions(), beginTransaction(), send(), commitTransaction() in producer code.
###  Transactional Consumer (Read-Process-Write)
* Consumers read messages, process them, and write results + commit offsets in the same transaction.
* This avoids the classic problem of processing a message but crashing before committing the offset.

### EOS Flow: Read → Process → Write → Commit
* Consumer reads messages.
* Producer starts a transaction.
* Producer sends output messages.
* Producer sends offsets to Kafka.
* Producer commits the transaction.
* All steps succeed or fail together.

### Requirements & Limitations
* Kafka version 2.5+ recommended for stable EOS.
* Works only with Kafka brokers and clients that support transactions.
* Slight performance overhead due to coordination and state tracking.
* Requires acks=all, min.insync.replicas ≥ 2, and replication factor ≥ 3 for durability.