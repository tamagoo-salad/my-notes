# Chapter 1: What is Amazon VPC?
### I. Amazon VPC
#### Amazon VPC
- Creates private network in the AWS Cloud that uses many of the same concepts and constructs as an on-premises network. 
- Gives you control over your virtual networking resources: 
	- Selecting an IP address range
	- Creating Subnets
	- Configuring route tables and network gateways
- Gives you the ability to customize its network configuration
- Gives you the ability to use multiple layers of security

#### Why use VPC?
- More secured, scalable, reliable, cost-effective, and easy to use than traditional data center
- It works with many other services through AWS Marketplace
- You can create multiple Amazon VPCs and create test environments before they go live.

# Chapter 2: Amazon VPC Features
### I. Amazon VPC Features
#### An Amazon VPC has the following features
- It has a dedicated AWS account, which gives you the access to the AWS Cloud
- It belongs to a single AWS Region
- It can span multiple AZs
- It is logically isolated from other Amazon VPCs
- You can create multiple Amazon VPCs in an AWS account to separate networking environments
- You can create subnets in a VPC; fewer subnets are recommended to reduce complexity of the network topology. 
- Multiple Amazon VPCs can span different Availability Zones in AWS Region


# Chapter 3: IP Addressing in Amazon VPC
### I. How does IP addressing work in Amazon VPC?
#### IP Addressing in Amazon VPC
- When you create a VPC, you must specify the IPv4 address range by choosing a CIDR block such as 10.0.0.0 /16
- VPC address range can range from /16  to / 28
- Private IP ranges should be used according to RFC 1918
- The address range of the Amazon VPC cannot be changed after the VPC is created; however, a secondary VPC CIDR can be assigned to the VPC.
- IP addresses should not overlap with the addresses of other networks to which an Amazon VPC is connected.

#### Private IP Address Range

| RFC 1918 Range              | Example Amazon VPC CIDR Block |
| --------------------------- | ----------------------------- |
| 10.0.0.0–10.255.255.255     | 10.0.0.0/16                   |
| 172.16.0.0–172.31.255.255   | 172.31.0.0/16                 |
| 192.168.0.0–192.268.255.255 | 192.168.0.0/16                |
- The smallest permitted block is /28 and the largest is /16
- A publicly routable CIDR block that falls outside the private range can be used; however it is not recommended. The situation can cause issues  *if you are using publicly routable resources to the internet*
- You can always add a secondary CIDR block to any Amazon VPC

| Reserved IP Address | Purpose             |
| ------------------- | ------------------- |
| 10.0.0.0            | Network Address     |
| 10.0.0.1            | VPC Router          |
| 10.0.0.2            | DNS Server          |
| 10.0.0.3            | Reserved Future Use |
| 10.0.0.255          | Broadcast Address   |

# Chapter 4: Amazon VPC Components
### I. Amazon VPC
#### Amazon VPC
- Is a virtual network that you define that resembles a traditional network in a data center.

| Concepts             | Explanation                                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CIDR Block**       | A private range should be given from /16-/28                                                                                                                                                                                                                                                                                                                                                                                  |
| **Subnets**          | Allocate a range of IP addresses within your VPC. These subnets are either public or private subnets. Public subnets have the route table with the internet gateway associated with them, but the private subnets do not. Like the VPC CIDR block, subnets need a range. A third-party tool can also be used.                                                                                                                 |
| **Route Table**      | It contains rules also known as routes that the VPC uses to route traffic. Targets are services like the internet gateway, VPC endpoint, or NAT gateway. The routes are the specific routes that go to the specific targets. For example, for the internet gateway (internet gateway), the route will be 0.0.0.0/0 because it is routing to the internet, and the target will be IGW-xxxxxxxx.                                |
| **Internet Gateway** | Attaches to your VPC and permits communication from your VPC to your internet. This service must be created and attached to the VPC. After it is attached, it must be added to the route table of the public subnet in order for resources to reach the internet. A public subnet is associated with a route table that has a route to the internet gateway. It will have the route as 0.0.0.0/0 and the target as IGW-xxxxx. |
| **VPC Endpoint**     | A  private connection between AWS services without the need of the internet                                                                                                                                                                                                                                                                                                                                                   |

### II. Amazon VPC Components
#### Internet Gateway
- Permits communication from VPC to the internet. It is horizontally scaled to meet traffic needs, be redundant, and be highly available

#### Public Subnet
- It is associated with a route table that has a route to the internet gateway. 
- It will have the route as 0.0.0.0/0 and the target as IGW-xxxx.
- For an instance to communicate over the internet, it must have a public IPv4 or an Elastic IP address.

#### How  do you enable internet access within the console?
1. Create the internet gateway, and attach it to the VPC
2. Identify the route table that is associated to the subnet that you want your resources to use to communicate with the internet. Add the route of  *0.0.0.0/0 and target of the internet gateway to this route table.*
3. Ensure that the resources in the now public subnet have a public IP address or an EIP
4. Ensure that security groups around the instances and the network ACLs around the subnet allow traffic to and from the instance and subnet. 

#### NAT Gateway
- Permits instances in the private subnet to connect outside the VPC. 
- However, anything outside the VPC cannot initiate a connection. It will be sent a RESET flag.

#### Public Subnet
- The NAT gateway is assigned an Elastic IP address, which is a public IP address and is located in the public subnet. 

#### Private Subnet
- It will have the route as 0.0.0.0/0 and the target as nat-xxxx in the associated route table for the private subnet.

#### Private IP Address
- Due to the NAT gateway, the instances in the private subnet do not need a public IP address.

#### How do you provide internet access to  the private subnet?
1. Create the NAT gateway, and select the public subnet in which to place the NAT gateway. 
2. The two connectivity types are public and private. Public is for instances within the private subnet to connect to resources outside the VPC, and private is to connect only within the VPC
3. If the type is public, allocate EIP
4. Identify the route table that is associated to the private subnet that you want your resources to use to communicate with the internet. Add the route of 0.0.0.0/0 and target of the NAT gateway to this route table.
5. Ensure that security groups around the instances and the network ACLs around the subnets allow traffic to and from the instance and subnet.

#### Important things to keep in mind when working with route tables in the AWS console
1. Associating public route tables to public subnets and naming them the same can assist in organizing when attaching and associating services. 
2. There are destinations and targets. Destinations hold IP addresses and ranges, and targets hold a service.
3. A route table with an internet gateway in it is associated with a subnet that needs internet access and can be accessed by the internet. It will then be called the public subnet.

#### Public and Private Subnet

| Concept               | Explanation                                                                                                              |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Subnet**            | It is a range of IP addresses within the VPC.                                                                            |
| **Availability Zone** | There is one subnet per Availability Zone because a subnet cannot span zones.                                            |
| **Public Subnet**     | Traffic is routed to an internet gateway by having a route table that is associated with an internet gateway as a route. |
| **Private Subnet**    | Traffic is not routed to the internet.                                                                                   |
| **Subnet Sizing**     | If more than one subnet of a VPC is created, the CIDR blocks of the subnets cannot overlap                               |
#### Security Group
- It is a firewall at the EC2 instance level that controls incoming traffic. 
- It is stateful, wherein if requests from your instance are sent, the response traffic is allowed to flow back regardless of the inbound rules. 
- Blocks all traffic by default. You must allow the protocol, port range, ICMP type, and source or destination.

#### Network ACL

| Concept         | Explanation                                                                                                                   |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Network ACL** | It acts as a firewall at the subnet level. Default ACL allows all traffic by default.                                         |
| **Stateless**   | You must write separate rules for traffic going in and traffic coming out.                                                    |
| **Rules**       | Network ACLs have separate inbound and outbound rules. Each rule can either allow or deny traffic by increments of 10 or 100. |

# Chapter 5: Services used with Amazon VPC
### I. What are the services used with VPC
#### AWS Services used with VPC

| Concept                     | Explanation                                                                                                                                             |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Amazon EC2 Auto Scaling** | Offers scaling to a desired capacity. It ensures a correct number of EC2 instances to handle the load or traffic for your application.                  |
| **Elastic Load Balancing**  | ELB  offer fault tolerance by distributing traffic across multiple targets (EC2 instances, IP addresses, or containers) in multiple Availability Zones. |
| **Amazon S3**               | Amazon S3 a scalable, secure, and highly available object storage service                                                                               |
| **Amazon DynamoDB**         | DynamoDB is a database service that is a fully managed NoSQL database. It offers fast, predictable performance, security, and scalability.              |
| **Amazon RDS**              | Amazon RDS is a web service that offers the operation and scalability of a relational database in the AWS Cloud.                                        |
| **Amazon WorkSpaces**       | You can use this service to provision a virtual desktop (Microsoft Windows or Amazon Linux) for users.                                                  |
