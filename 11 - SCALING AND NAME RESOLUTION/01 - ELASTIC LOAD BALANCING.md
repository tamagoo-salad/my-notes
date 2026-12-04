# I. Scaling Overview
---
#### Scaling
- Ability to increase or decrease compute capacity to meet fluctuating demand. 
- You can scale manually or automatically (auto scaling)

#### Benefits of Auto Scaling
- Fault Tolerance
- High availability
- Performance
- Cost optimization

#### Components for scaling
| Component                  | Explanation                                                                                                                                                                                                     |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Amazon Route 53**        | - Highly available and scalable cloud DNS web service.<br>- Gives developers and businesses a reliable way to route users to the internet applications. <br>- Translates DNS to IP addresses                    |
| **Elastic Load Balancing** | - Automatically distributes incoming traffic across multiple targets, such as EC2 instances, containers, and IP addresses                                                                                       |
| **EC2 Auto Scaling Group** | - Each Amazon EC2 Auto Scaling group contains collection of EC2 instances<br>- These instances share similar characteristics and are treated as a logical grouping for the purposes of scaling and management.  |

# II. ELB Service
---
#### ELB
- Automatically distributes your incoming traffic across multiple targets, such as EC2 instances, containers, and IP addresses, in one or more AZs
- Monitors the health of its registered targets and routes traffic to only the healthy targets
- Automatically scales your load balancer capacity in response to changes in incoming traffic.

#### ELB Use Cases
- Secure access to your web servers through a single exposed point of access
- To decouple your environment by using both public and internal load balancers
- To provide high availability and fault tolerance with the ability to distribute traffic across multiple AZs
- To increase elasticity and scalability with minimal overhead

#### ELB Features
- High Availability
- Health checks
- Security Features
- TLS Termination
- Layer 4 or Layer 7 Load balancing
- Operational monitoring

#### Types of ELB Load Balancers
| Application                                  | Gateway                                                                                                   | Network                                                                             | Classic                                                                                             |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Provides advanced load balancing for traffic | Provides load balancing for virtual appliances and network traffic destinations (all types of IP traffic) | Provides load balancing for TCP traffic (TCP, UDP, TLS)                             | Provides support and load balancing for HTTPS, SSL/TLS, and TCP traffic on the EC2-classic platform |
| Is used for flexible application management  | Is used for virtual appliance management                                                                  | It is used for extreme performance and as a static IP address for your applications | Used for existing applications that were built on the EC2-Classic Platform                          |
| Operates at the Layer 7                      | Operates at the network layer and the transport layer                                                     | Operates at the transport layer                                                     | Operates at both the application and transport layer                                                |

#### Application Load Balancer
- Path-based and host-based routing
- Native IPv6 support
- Dynamic ports
- Additional supported request protocols
- Deletion protection and request tracking
- Enhanced metrics and access logs
- Targeted health checks

#### Gateway Load Balancer
- Provides layer 3 gateway and layer 4 load balancing
- Passes all layer 3 traffic through third-party virtual appliances
- Supports IP protocols
- Provides deletion protection and request tracking
- Provides enhanced metrics and access logs 
- Provides targeted health checks

#### Network Load Balancer
- Sudden and volatile traffic patterns
- Single static IP address per AZ
- Good option for applications that require extreme performance
- Visibility into HTTP responses
- Visibility into the number of healthy and unhealthy hosts
- Metric filtering based on AZ or load balancer

#### Classic Load Balancer
- Provides access to servers through a single point
- Decouples the application environment
- Provides high availability and fault tolerance
- Increases elasticity and scalability

