# What are Transit Gateways
With a Transit Gateway, you can attach VPCs and VPN connections in the same Region and route traffic between them. Meaning that you are able to connect a VPC and on-prem networks to a single gateway, instead of using multiple VPN connections or using AWS Direct Connect.
> - Transit gateways work across AWS accounts  
> - AWS RAM can be used to share Transit Gateways with other accounts  
> - A routing table inside the transit gateway allows for both IPv4 or IPv6 CIDRs and targets  

The Transit Gateway also provides advanced features such as routing, security, and monitoring, which allow customers to control and monitor network  
 traffic and apply security policies to protect their network.  
 



### Enabling Transit Gateway Multicast 
> This will allow multicast traffic to be sent from a multicast source to a multicast group over VPC attachments that are associated with the domain.