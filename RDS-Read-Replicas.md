
# RDS Read Replicas
* Can have up to 15 read replicas
* Within AZ, Across AZ, Across Regions
* ASYNC replication between the Main and Replicas, meaning changes will not be immediately consistent.
* Can be promoted to be its own database

### Use case 
 Running separate workload on the replica instead of on the main to not slow it down. Since it a read replica, it can only perform select statements not (INSERT, DELETE, UPDATE)

### Pricing
Free to transfer data to read replicas in the same region

### Disaster Recovery
* SYNC replication, every single change will be replicated immediately to the replica
* Single DNS for automatic failover
* No read or write to the standby, purely for failover

### Changing from single AZ to multi AZ takes no downtime
