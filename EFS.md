# EFS modes

* ## Performance mode
*  General Purpose: For latency sensitive use 
*  Max IO: Higher latency, higher throughput, use for data processing 

* ## Throughput mode
* Bursting: 1TB - 50mb/s with burst of 100 mb/s 
* Provisioned : Set your throughput regardless of size 
* Elastic : Rescale based on workload, good for unpredictable works


***
# EFS storage class

* Standard: For frequently accessed files
* Infrequent access (IA) : Lower price to store files but costs money to retrieve them
* Archive : Rarely accessed files, 50% cheaper

### Recommended to set up a lifecycle  for file storage. Move them between tiers based on usage
# Availability 
* Standard: Multi AZ, for production
* Single AZ: For dev backup, compatible with One Zone IA