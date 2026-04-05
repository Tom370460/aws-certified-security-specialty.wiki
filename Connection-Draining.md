# Connection Draining
* To allow EC2 instances that are 'draining' or deregistering to complete pending requests.
* New request will not be routed to the instance.
* Values can be set between 0 and 3600. Should be set to a lower value if the requests are quick