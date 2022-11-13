# What is a VPC?
A Virtual Private Cloud is a virtual network that a user creates. This virtual network is essentially a traditional network with subnets, gateways, IP Addresses, and some additional features.


## VPC Features
### Subnets
- Determine a range of IP addresses for the VPC. A subnet must be in a single Availability Zone. The creation of a public and private subnet is possible within a VPC.  

### IP addressing
- IPs can be assigned to EC2 instances, NAT gateways, and Network Load Balancers.  
#### Network Load Balancer
- A load balancer automatically distributes incoming traffic across multiple targets, such as EC2 instances, containers, and IP addresses. Automatically routing traffic to healthy targets and scaling over time to accommodate the majority of workloads     -    functions on the fourth layer of the OSI model (Transport)
   - Listener: a listener will check for connection requests from clients, using a specific protocol and port that is configured, and forwards requests to a target group.
   - Target Group: Routes requests to one or more registered targets, such as EC2 instances, using the TCP protocol and the port number that is specified. 

## [[ How to create a VPC ]]

