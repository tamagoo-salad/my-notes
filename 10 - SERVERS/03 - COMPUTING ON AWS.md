# I. Amazon EC2 Virtualization
---
#### EC2 Instances
- Run as virtual machines on host computers that are located in the AWS AZs.
- Each virtual machine runs an OS
- Virtual machines run on top of a hypervisor layer that AWS maintains.
- Hypervisor is the operating platform layer that provides the EC2 instances with access to the actual hardware that the instances needed to run
- Some EC2 instances use an instance store (ephemeral storage)

#### Ephemeral storage
- Physically attached to the host computer and provides temporary block-level storage for use with an instance. 
- The data in an instance store persists only during the lifetime of the instance that uses it. 
- It an instance reboots, data instance store persists. 
- If the instance stop or terminates, data in the instance store is lost and cannot be recovered 

#### Elastic Block Store
- EC2 uses it for the boot disk and other storage needs instead of instance store.
- You can attach an EBS volume to an instance through a network connection
- Persistent block storage volumes
- Amazon EBS optimized instances minimize I/O contention between Amazon EBS and other traffic from your instance, which provides better performance. 

#### I/O Contention
- Occurs when VMs compete for I/O resources because there is limited network bandwidth

# II. Launch an EC2 Instance
---
#### Provisioning an Instance
1. Choose AMI
2. Select instance types
3. Specify Key Pairs if you want to connect via SSH and RDP
4. Specify network placement and addressing 
5. Assign a security group
6. Specify storage option
7. Attach IAM role to the instance if you intend to run an application on the instance that makes API calls to AWS services
8. Specify user data when you launch an instance.

#### AMI
- Template that contains information used to create an EC2 instance
- You can launch multiple instances with a single AMI when you need multiple instances that have the same configuration
- You can also use AMI that is available in the AWS Marketplace or one of your own AMIs.
- Components:
	- Template for root volume
	- Block device mapping 
	- Launch permissions
- Benefits:
	- Repeatable
	- Reusable
	- Available from multiple sources

#### Instance Types
- Grouped into categories and families and are available for different use cases
- Combinations of hardware resources for your instances. 
- Example: t3.nano, t is the family name, 3 is the generation, and nano is the instance size.

| Category                  | General Purpose          | Compute Optimized              | Memory Optimized                      | Accelerated Computing             | Storage Optimized      | High Performance Computing Optimized |
| ------------------------- | ------------------------ | ------------------------------ | ------------------------------------- | --------------------------------- | ---------------------- | ------------------------------------ |
| **Instance Family Types** | A1, M4, M5n, Mac, and T3 | C4, C5n, C6i, and C7g          | R4, R5a, R6in, and X1                 | F1, G3, Inf1, P2, and VT1         | D3, H1, I3, and Im4gn  | Hpc6a and Hpc6id                     |
| **Use Cases**             | Diverse workloads        | Compute and bound applications | In-memory large data set applications | Hardware accelerated applications | I/O bound applications | HPC workloads                        |

#### Key Pairs
- Used to remotely connect to an instance in a secure manner. 
- A key-pair consists of the public key that AWS stores and private key file that you store. 
- For a Windows AMI, use the private key to obtain the administrator password that you need to log in your instance.
- For a Linux AMI, use the private key to securely connect to your instance using SSH

#### VPC
- Provides the networking environment for an EC2 instance

#### Types of ID Addresses
- Private Addresses
- Public Addresses (Dynamic)
- Elastic Addresses (Static)

#### Security Groups
- Restrict access to an instance based on the the following: 
	- Port range
	- IP address range
	- Resource ID
- Can be associated with multiple instances
- Allow inbound and outbound data
- Can be added or modified after you launch the instance

#### Instance Profile
- You used it to attach an AWS IAM role to an EC2 instance
- The role supplies temporary permissions that applications running on the instance use to authenticate when they make calls to AWS resources
- The following are benefits of an instance profile:
	- You don't have to store credentials locally on the instance, which is a security risk
	- Credentials are temporary and rotated automatically
	- You can use a role for multiple instances 

#### User Data
- You can pass user data to instance to perform customization and configuration tasks when instance starts
- The format of user data varies depending on the OS:
	- A shell script or cloud-init directives on a Linux instance
	- A batch script or a PowerShell script on  a Windows instance
- Be default, a user data script runs only the first time you launch an instance

#### EC2 Instance metadata
- Data about a running EC2 instance
- Instance metadata is divided in categories, including the following:
	- instance-id: The ID of the instance
	- instance-type:: The type of instance
	- ami-id: The AMI ID used to launch the instance
	- public-hostname: The instance public DNS (IPv4) hostname if one was assigned to it.

# III. Best Practices for EC2 Instances
---
#### Instance Security
- Protect the default user account because it has administrative permissions 
	- ec2-user on Linux
	- Administrator on Windows
- Create additional accounts for new users to access the instance
	- Create a key pair or use an existing key pair for the new user
	- For a Linux instance, add new user accounts with SSH access to the instance, and do not use password logins.
	- For a Windows instance, use Active Directory or AWS Directory Service to tightly and centrally control user and group access
- Apply security patches regularly

#### Remote connection to an instance
- Use EC2 instance Connect or Session Manager, a capability of AWS Systems Manager, to connect to your instances without the need to manage SSH keys.

| Instance Remote Connect Tool | Features                                                                                                                                                                                                                                              |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **EC2 Instance Connect**     | - Supports Amazon Linux 2 and Ubuntu instances<br>- Can be accessed through the AWS Management Console<br>- Uses IAM policies to control user access to an instance<br>- Requires opening an SSH port on the instance                                 |
| **Session Manager**          | - Supports Linux, Windows, and macOS <br>- Can be accessed through the AWS Management Console<br>- Uses IAM policies to control user access to an instance<br>- Does not require opening an SSH port on the instance<br>- Does not require a key pair |

#### Additional best practice
- Use the instance console screenshot capability to troubleshoot launch or remote connection problems
- Turn on termination protection to protect an instance from accidental termination
- Turn off source and destination check on NAT instance