### AWS SHARED RESPONSIBILITY MODEL
#### Customer Responsibility
- Customer data
- Applications, IAM
- OS, Network, Firewall configuration
- Client-side data encryption and data integrity authentication
- Server-side encryption (file system or data)
- Network traffic protection (encryption, integrity, identity)

#### AWS Responsibility
- **AWS Foundational Services**
	- Compute
	- Storage
	- Database
	- Networking

- **AWS Global Infrastructure**
	- Regions
	- Availability Zones
	- Edge Locations

### AWS SECURITY RESPONSIBILITIES
#### Security of the Cloud
- **Physical Security of data centers**
	- Controlled, need-based access
- **Hardware and Software Infrastructure**
	- Storage decommissioning, host OS access logging, and auditing
	- Includes servers, storage devices, and other appliances that AWS services rely on
- **Network Infrastructure**
	- Intrusion detection
	- Includes internetworking devices. 
	- This facet of security includes nearly continuous network monitoring at external boundaries, secure access points, and redundant infrastructure with intrusion detection.
- **Virtualization Infrastructure**
	- Instance isolation

### CUSTOMER SECURITY RESPONSIBILITIES
#### Security in the cloud
- **Amazon EC2 Instance OS**
	- Including patching and maintenance
- **Applications**
	- Passwords, role-based access, and others
- **Security group configuration**
- **OS-based or host-based firewalls**
	- Including intrusion detection or prevention systems
- **Network configurations**
- **Account Management**
	- Login and permission settings for each user

### SERVICE CHARACTERISTICS AND SECURITY RESPONSIBILITY
#### IaaS
- The customer has more flexibility over configuring networking and storage settings
- The customer is responsible for managing more aspects of the security
- The customer configures the access controls
- *Example of Services managed by customer:* Amazon EC2, Elastic Block Storage, VPC

#### PaaS
- The customer does not need to manage the underlying infrastructure
- AWS handles the OS, database patching, firewall configuration, and disaster recovery
- The customer can focus on managing code or data
- *Example of services managed by AWS:* AWS Lambda, Amazon RDS, Amazon Elastic Beanstalk

#### SaaS
- Software is centrally hosted
- It is licensed on a subscription model or pay-as-you go basis.
- Services are typically accessed through a web browser, mobile app, API
- Customer do not need to manage the infrastructure that supports the service
- *SaaS examples:* AWS Trusted Advisor, AWS Shield, Amazon Chime

#### AWS Trusted Advisor
- Analyzes your AWS environment
- Provides real-time guidance and recommendations to help you provision your resources by following AWS best practices.
- Offered as part of your AWS support plan

#### AWS Shield
- Managed DDoS protection service that safeguards applications that run on AWS
- Provides always-on detection and automatic inline mitigations that minimize application downtime and latency. 

#### Amazon Chime
- Communications service that you can use to meet, chat, and place business calls inside and outside your organization. 