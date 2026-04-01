# EBS Volume types 
##  gp2/3 (SSD): General SSD used for variety of workloads. 
### gp3
* > 1Gb-6Tb
* > IOPS 3k, throughput 125 Mb/s. Increase IOPS up to 16k, throughput up to 100Mb/s independently 
### gp2 (older)
* > 1Gb-6Tb
* > IOPS 3k, throughput 125 Mb/s. Size of volume and IOPS are linked. Reaches max IOPS at 5334 Gb
## io1/2 Block Express SSD: High performance SSD with low latency and for mission critical works
For applications that need more than 16K IOPS such as database. This PIOP (Provisioned IOPS) can be attached to up to 16 instances
Use case: Higher application availability in clustered Linux applications
Must use file systems that are cluster aware i.e. not XFS, EXT4

### io1
* > 4Gb-16Tb
* > IOPS 64k for Nitro EC2, 32k for others.
* > Throughput 100Mb/s
### io2
* > 4Gb-64Tb
* > IOPS 256k, sub millisecond latency. IOPS:Gb ratio of 1000:1
* > Throughput 400Mb/s

##  HDD: cannot be used as boot volumes, cheaper, smaller, lower throughput
* st1 (HDD): Low cost HDD for throughput intensive workloads. Max throughput 500Mb/s, max IOPS 500
* sc1 (HDD): Lowest cost HDD for infrequently accessed workloads. Max throughput 250Mb/s, max IOPS 250

## Only SSD can be used as boot volumes, ie. where the OS runs  
