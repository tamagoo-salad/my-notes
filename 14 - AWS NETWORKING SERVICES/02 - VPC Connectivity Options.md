# I. Introduction
---
#### VPC Connectivity scenarios and solutions

| If you must                                                   | Consider Using                                          | Solution Category                      |
| ------------------------------------------------------------- | ------------------------------------------------------- | -------------------------------------- |
| Connect a private subnet to the internet                      | - NAT Gateway<br>- NAT instance                         | - Amazon EC2 instance connectivity     |
| Connect a VPC to another VPC                                  | - VPC Peering                                           | - VPC to VPC                           |
| Connect a VPC to an external network                          | - AWS Site-to-Site VPN<br>- AWS Direct Connect plus VPN | - Network to VPC<br>- VPN connectivity |
| Connect a VPC to AWS services without leaving the AWS Network | - AWS PrivateLink<br>- VPC gateway endpoint             | - VPC to VPC<br>- VPC Gateway endpoint |
| Connect a VPC to multiple VPCs and external networks          | - AWS Transit Gateway                                   | - Network to VPC<br>- VPC to VPC       |

# II. Connect a Private Subnet to the Internet
---
#### NAT 
| Challenge                                                          | Solutions                       |
| ------------------------------------------------------------------ | ------------------------------- |
| - An EC2 instance in a private subnet must connect to the internet | - NAT Gateway<br>- NAT Instance |

- A managed service that is implemented with built-in redundancy within an AZ.
- Requires EIP
- Supports TCP, UDP, ICMP

#### Creation steps
1. Choose the public subnet where the gateway will reside.
2. Assign an EIP to the gateway
3. Update the route tables of the private subnets that will use the gateway

# III. VPC Peering
---
#### VPC Peering Limitations
- No overlapping IP address ranges
- No transitive peering, edge routing, or IgW access
- No NAT routing between VPCs
- No DNS lookup resolution of private IP addresses
- No cross-referencing of peer security groups across regions

#### Creating a VPC peering connection
1. The owner of the requester VPC sends a VPC connection request
2. The owner of the accepter VPC accepts the VPC connection request
3. Both owners add route table entries in both participating VPCs
4. If necessary, owners adjust SG rules in both participating VPCs
5. If necessary, owners turn on DNS hostname resolution for VPC connection