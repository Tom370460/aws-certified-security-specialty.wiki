# Auto Scaling Groups
### Group of EC2 instances created to ensure HA, fault tolerance
### ASG launch templates will include:
1. Security groups
2. Storage
3. Instance Type
4. AMI
5. User Data
6. Memory
7. CPU
***
The instances launched from the ASG can be attached to and ELB and target groups. The ASG will create instances to match the desired capacity, and can increase up to the max capacity. ASG works together with the ELB to automatically replace unhealthy instances
### Scaling Policies
Dynamic Scaling
> Target tracking scaling: Create a metric and a target that the ASG will try to match, e.g. CPU at 40%

> Simple/Step Scaling: When certain conditions are met, scale in or out accordingly, e.g. Remove instance when CPU < 30%

> Scheduled scaling: Scale to meet a known demand pattern

Predictive Scaling
> Forecast load and schedule scaling ahead of time


***

Some good metrics to scale on:
* CPUUtilisation
* RequestCountPerTarget
* Average Network I/O
* Other custom metrics

***
Scaling cooldown by default is 5 min, when the ASG will not scale in or out, allowing for metrics to stabilise. 