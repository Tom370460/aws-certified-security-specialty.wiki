# AWS Aurora

## HA
* Stores 6 copies across 3 AZ
* 4 copies needed for write, 3 for read
* Storage is self-healing with replication and auto expansion
* 1 Master that takes writes, up to 15 replicas that serves read
* Support cross region replications

## Aurora Cluster
* The replicas also have auto scaling.
* Write Endpoints on the Master
* Read endpoint on all the replicas. It will also extend to cover new endpoints in the case of scaling
* Custom read endpoints can be defined to run specific queries. Usually the default read endpoint will not be used after the creation of the custom endpoint
* Load balance connections to one of the read replicas

### Global Aurora
* 1 Primary Region
* 10 secondary region
* Up to 16 read replicas per secondary region
* Replication lag is < 1sec

### Aurora has integration with AWS ML services like SageMaker and Comprehend
### Babelfish allows applications to use T-SQL language to communicate with PostgreSQL