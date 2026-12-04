# I. Securing your network
---
#### Network ACLs
- Allows or denies traffic in and out of subnets and has the following characteristics:
	- It defines traffic rules in an inbound rules table and an outbound rules table.
	- It is stateless

#### Security Groups
- Allows traffic to or from an elastic network interface and has the following characteristics:
	- Denies traffic rules in an inbound rules table and an outbound rules table. 
	- It is configured by default to do the following:
		- Deny all inbound traffic
		- Allow all outbound traffic 
		- Allow traffic between resource that are assigned to the same SG
- It is stateful

#### Bastion host
- Provides secure access from a public subnet to a private subnet to a private subnet and has the following characteristics:
	- It is an EC2 instance
	- It provides a jump point to gain access to instances or resources in a private subnet from the internet
	- It requires a key pair for itself and the private instances that it connects to

# II. Troubleshooting Network Connections on AWS
#### Common troubleshooting tasks
- Verify that the instances is up and running. Check that it has passed both the System Status and Instance Status checks
- Verify that the SGs that are associated with the instance allow connections for the required protocols and ports
- Verify that the network ACLs that are associated with the subnet allow traffic from the necessary ports and protocols. 
- Verify that the route table that is associated with the subnet has destination rules that point to the appropriate targets.

| Troubleshooting          | Steps                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Instance Connections** | Check the following if you cannot connect to an instance through the internet:<br>    - Verify that the public IP address or DNS name that you are using is correct<br>	- Verify that the instance has a public IP address or EIP<br>	- Verify that an IgW is attached to the instance's VPC<br>	- Verify that the route table of the instance's subnet has a route rule for the               destination 0.0.0.0/0 through the IgW |
| **SSH Connections**      | - Verify that the instance's IP address or hostname is correct<br>- Verify the instance connection credentials: instance private key or username and password<br>- Run AWSSupport-TroubleshootSSH automation document to help you find and resolve the problem.                                                                                                                                                                      |
| **Troubleshooting NAT**  | - Verify that the route table has a route to the NAT instance or NAT gateway<br>- If using a NAT instance:<br>    - Verify that the source or destination check is disabled<br>	- Restart the NAT instance<br>                                                                                                                                                                                                                       |
| **VPC Peering**          | - Make sure that the peering request was approved<br>- Verify that the SG rules allow network traffic between the peered VPCs<br>- Check whether the NACLs incorrectly deny all external traffic.                                                                                                                                                                                                                                    |
