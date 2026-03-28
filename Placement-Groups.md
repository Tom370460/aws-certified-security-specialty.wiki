## # Controls strategy in instance deployment
### * Cluster strategy
* Clusters all instances into a low latency AZ
* High performance 
* High risk
### * Spread strategy
* Spread instances over different hardware, max 7 instances per AZ per group
* For critical applications 
### * Partition strategy
* Spread instances across partitions
* Scale 100s instances per group to run applications such as Hadoop, Cassandra, Kafka 
* Failure will affect within the partition and not to others
