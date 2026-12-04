## Chapter 1: AWS Pricing Model
### I. Three Fundamental Drivers of Cost with AWS
#### Compute
- Calculated either by the hour or the second.
- Varies by instance type

#### Storage
- Charged typically per GB

#### Data Transfer
- Outbound is aggregated and charged - *Outbound refers to downloading of resources*
- Inbound has no charge (with some exceptions) - *Inbound is when you upload your files to the cloud*
- Charged typically per GB
- Free data transfers for Amazon S3: *Inbound data transfer from the internet to Amazon S3, Outbound data transfer from Amazon S3 to Amazon CloudFront in the same Region*

### II. AWS Pricing Models
#### Pay for what you use (Default)
- You pay only for the services that you consume with no large upfront expenses.
- All AWS services are available on demand, require no long-term contracts, and have no complex licensing dependencies. 
- Compare to the on-premise models, your expenses vary.

#### Pay less when you reserve (1 year or 3 year option)
- Reserved instances are available in three options:
1. All Upfront Reserved Instance (AURI) provides the largest discount. 
2. A Partial Upfront Reserved Instance (PURI) provides lower discounts
3. A No Upfront Payments Reserved Instance (NURI) provides smaller discounts

Note: You can use it for unknown instances

#### Pay less when you use more and as AWS grows
- The more data that you put in the cloud, the more your discount is. 
- Realize volume-based discounts
- Save more as usage increases
- S3, EBS, EFS have tiered pricing
- Multiple storage services deliver lower storage costs based on needs

### III. AWS Free Tier
#### AWS Free Tier
- You can use AWS Free Tier to gain hands-on experience with the AWS Cloud products, and services at no charge. This is available for 1 year to new customers. 

#### Services with no charge
1. **Amazon Virtual Private Cloud (VPC)** - You can provision a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network that you define. -- *Always Free*
2. **AWS Elastic Beanstalk** - You can quickly deploy and manage applications in the AWS cloud.
3. **Amazon EC2 Auto Scaling** - This service automatically adds or removes resources according to conditions that you define. The resources that you are using increase seamlessly during demand spikes to maintain performance and decrease automatically during demand lulls to minimize costs.
4. **AWS CloudFormation** -   Developers and systems administrators can use this service to create a collection of related AWS resources and provision them in an orderly and predictable fashion.
5. **AWS Identity and Access Management (IAM)** - You can use this service to control your users’ access to AWS services and resources. -- *Always Free*

Note: Some charges might be associated with other AWS services that are used with these services

### IV. AWS Pricing Calculator
#### AWS Pricing Calculator
- Estimate monthly costs
- Identify opportunities to reduce monthly costs
- Use templates to compare services and deployment models.
- Gives customers the ability to create estimates for their AWS use cases

## Chapter 2: Total Cost of Ownership
#### Total Cost of Ownership
- Financial estimate to help identify direct and indirect costs of a system
- It is used **to compare the costs** of running an entire infrastructure environment or specific workload on **premises as compared to the AWS Cloud**
- Budget and **build the business case** for moving to the cloud

#### TCO Considerations
1. Server costs 
2. Storage costs
3. Network costs
4. IT Labor costs