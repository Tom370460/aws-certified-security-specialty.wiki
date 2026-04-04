# 🔹 Application Load Balancer (ALB)

Best for: HTTP/HTTPS (Layer 7 – application layer)

## What it does:

* Routes traffic based on content (URL path, hostname, headers, etc.)
* Understands web requests deeply

## Key features:

* Path-based routing (/api → one service, /images → another)
* Host-based routing (different domains)
* Supports WebSockets, HTTP/2
* Integrates with containers (ECS, Kubernetes)
* Built-in authentication (e.g., Cognito)
* Allows Cross zone load balancing

## Use cases:

* Microservices architectures
* Web apps and APIs
* Container-based apps
# 🔹 Network Load Balancer (NLB)

Best for: TCP/UDP traffic (Layer 4 – transport layer)

## What it does:

*  Routes traffic based on IP address and port
*  Does NOT inspect application data

## Key features:

* Extremely high performance & low latency
* Handles millions of requests per second
* Supports static IP addresses
* Preserves client source IP
* Cross zone load balancing will be charged

## Use cases:

* Real-time systems (gaming, trading)
* High-performance APIs
* When you need static IPs or extreme speed
# 🔹 Gateway Load Balancer (GWLB)

Best for: Network security appliances

## What it does:

* Distributes traffic to security tools (firewalls, intrusion detection systems)
* Acts like a transparent gateway

## Key features:

* Works with third-party virtual appliances
* Uses GENEVE protocol (port 6081)
* Enables inline traffic inspection
* Scales security appliances automatically
* Cross zone load balancing will be charged
## Use cases:

* Centralized security (firewalls, deep packet inspection)
* Traffic monitoring and filtering
* Security VPC architectures