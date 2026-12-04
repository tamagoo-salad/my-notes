# AWS Cloud Networking and Amazon VPC
#### AWS Networking Components
| Concepts                      | Explanation                                                                                                                                                            |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Subnet**                    | - Logical network segments in VPC<br>- Subdivides the network intro smaller networks inside a single AZ<br>- Public if attached to IgW<br>- Private if attached to NAT |
| **Security Group**            | - Set of firewall rules that secure instances<br>- Allow or block inbound and outbound traffic into an instance<br>- Associated with an instance                       |
| **Primary Network Interface** | - AKA Elastic Network Interface<br>- Connects an instance to a network                                                                                                 |
| **Router**                    | - Routes traffic within the VPC                                                                                                                                        |
| **Internet Gateway**          | - Enables a duplex communication between the VPC and the internet                                                                                                      |
| **Virtual Private Gateway**   | - Defined on the AWS side of VPN connection<br>- VPN provides a secure and encrypted tunnel between two network endpoints.                                             |
| **Customer Gateway**          | - Physical device/software application <br>- Defined on the client side of a VPN connection                                                                            |

#### VPC
- Isolated portion of the AWS Cloud
- In a VPC, you can only define the networks between /16 and /28
- Can span multiple AZs in an AWS Region
- Have an implicit router that routes all traffic in the VPC
- Have a default route table that specifies the allowed routes out of the VPC. It has a route that allows all traffic that is for its CIDR IP address range to be routed logically. 

#### CIDR
- Specifies IP address ranges when you create a VPC or a subnet

#### Amazon VPC Reserved IP address
| CIDR Block | Rationale                                                                                                                                                    |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 10.0.0.0   | Network address                                                                                                                                              |
| 10.0.0.1   | Reserved by AWS for the VPC router address                                                                                                                   |
| 10.0.0.2   | The IP address of the DNS server is always the base of the VPC network range plus two. However, the VPC also reserves the base of each subnet range plus two |
| 10.0.0.3   | Reserved by AWS for future use                                                                                                                               |
| 10.0.0.255 | Network broadcast address. AWS does not support broadcast in a VPC. Therefore, this address  is reserved.                                                    |

#### Auto-assign public IP subnet feature
- Only instances that are launched in a default Amazon VPC receive a public IP address during creation
- Instances that are created in custom VPCs require overriding the default setting to receive public IP addresses
- Configure the Modify auto-assign IP settings on subnets to automatically assign public IP address to instances.
- Unlike Elastic IP addresses, public IP addresses are not static

#### Route Table
- Routing traffic that originates from an associated subnet in a VPC
- Contains rules that determine where traffic is sent. 
- Contains destination and target.
- When a VPC is created, a default route table is also created. 
- The default route table has a rule that routes local traffic anywhere within the IP address range of the VPC. You can add more routes to the route table.

#### Elastic Network Interface
- Virtual NIC that is attached to EC2 instance
- Provides the connection point that enables an instance to communicate within a network.
- Each network interface has one primary IP address, plus additional secondary IP addresses
- It also has its own MAC address and SGs

#### DNS Options for a VPC
- DNS server provided by Amazon (Amazon Route 53 Resolver)
- Your own DNS server
- Amazon Route 53 private hosted zones