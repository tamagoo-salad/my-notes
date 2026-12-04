# Transitioning a Data Center to the Cloud
---
#### Application Server
- Component-based product that resides in the middle tier of a server-centric architecture. 
- Provides middleware services for security and state maintenance
- Provides data access and persistence
- Contains business logic
- Contains Network-Attached Storage (NAS)

#### NAS
- File servers that provide a centralized location for users on a network to store, access, edit, and share files. 

#### Web Servers
- Responsible for presentation logic. 
- Accompanied by load balancers. Load balancers are responsible for efficiently distributing incoming network traffic across a group of backend servers. 

#### Storage Area Network (SAN)
- Specialized, high-speed network that provides block-level network access to storage. 
- Improves application availability. 
- Enhances network performance

#### Transitioning a Corporate Data Center to the Cloud
| On-Premises Item              | AWS Service or Resource |
| ----------------------------- | ----------------------- |
| Server                        | EC2                     |
| LDAP                          | AWS Directory Service   |
| Software-based load balancers | ELB                     |
| SAN Solutions                 | EBS                     |
| NAS File Server               | EFS                     |
| Databases                     | RDS                     |
| Tape backup storage           | S3                      |
