min.insync.replicas
This setting defines the minimum number of in-sync replicas (ISRs) that must acknowledge a write for the write to be considered successful when using acks=all.

* If the number of ISRs falls below this threshold, Kafka will reject produce requests with acks=all.
* This helps prevent data loss, because it ensures that data is written to multiple brokers before being acknowledged.

## How insync and unclean leader enable works


![image](https://github.com/user-attachments/assets/d7927385-8c89-4d07-8184-8f35c53ab71b)
