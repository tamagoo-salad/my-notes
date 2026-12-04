## Chapter 1: AWS Global Infrastructure
### I. AWS Global Infrastructure
#### Definition
- The AWS Global Infrastructure is designed and built to deliver a flexible, reliable, scalable, and secure cloud computing  environment with high-quality global network performance. 

#### AWS Global Infrastructure Elements
1. Regions
2. Availability Zones
3. Points of Presence (PoPs)

## Chapter 2: AWS Data Centers
### I. AWS Data Centers
#### AWS Data Centers
- The foundation for the AWS infrastructure is the data centers

#### Characteristics of Data Centers
- They are a location where the actual physical data resides and data processing occurs. 
- They house physical servers (typically 50,000-80,000 servers)
- They are online

##### Also, data centers contain AWS custom network equipment, such as the following
- Multi-original design manufacturer (ODM) sourced hardware
- Amazon custom network protocol stack

## Chapter 3: AWS Availability Zones, Regions, Points of Presence (Edge Location)
### I. AZ
#### Availability Zones
- Made up of three or more data centers
- Designed for fault isolation
- Interconnected with other AZs by using high-speed private links
- You choose your AZ
- AWS recommends replicating across AZ for resiliency
- Have redundant power, networking, and connectivity resources that are housed in separate facilities. 

### II. Regions
#### AWS Regions
- An AWS Region is a geographical area
- Each Region is made up of two or more AZs
- You activate and control data replication across Regions
- Communication between Regions uses AWS backbone network connections infrastructure. 

#### Selecting a region
1. Data Governance and Legal Requirements
2. Proximity to Customers
3. Services available within the region
4. Costs (Vary by Region)

### III. Points of Presence
#### Points of Presence
- Regional edge caches are used for content with infrequent access
- Are used with Amazon CloudFront, a global CDN that delivers content to end users with reduced latency. 

### IV. AWS Infrastructure Features
#### AWS Infrastructure Features
- **Elastic and Scalable**
	-  Elastic infrastructure that dynamically adapts to capacity
	- Scalable infrastructure that adjusts to accommodate growth

- **Fault Tolerant**
	- Continues to operate properly in the presence of a failure
	- Includes built-in redundancy of components

- **Highly Available**
	- High level of operational performance with reduced downtime