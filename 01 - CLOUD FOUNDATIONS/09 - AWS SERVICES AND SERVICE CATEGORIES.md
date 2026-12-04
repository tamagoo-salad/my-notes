## Introduction
#### AWS Service Categories (Common)
1. AWS Cost Management
2. Compute
3. Containers
4. Database
5. Management and Governance
6. Networking and Content Delivery
7. Security, Identity, and Compliance
8. Storage

## Chapter 1: Storage Service Category
#### Amazon Simple Storage Service (Amazon S3)
- Is an object storage service that offers scalability, data availability, security, and performance. 
- Stores and protect any amount of data for websites and mobile apps
- Used for backup and restore, archive, enterprise applications, IoT devices, and big data analytics

#### Amazon Elastic Block Store (Amazon EBS)
- High performance block storage that is designed for use with Amazon EC2 for both throughput-intensive and transaction-intensive workloads. 
- Used for various workloads, such as relational and non-relational databases, enterprise applications, containerized applications, big data analytics engines, file systems, and media workflows. 

#### Amazon Elastic File System (EFS)
- Provides a scalable, fully managed elastic Network File System (NFS) file system for AWS Cloud services and on-premises resources. 
- It is built to scale on demand to petabytes, growing and shrinking automatically as you add and remove files. 
- Using Amazon EFS reduces the need to provision and manage capacity to accommodate growth. 

#### Amazon Simple Storage Service Glacier
- Secure, durable, and low-cost Amazon S3 cloud storage class for data archiving and long-term backup. 
- Deliver 11 9s of durability and to provide comprehensive security and compliance capabilities to meet stringent regulatory requirements. 

## Chapter 2: Compute Service Category
#### Amazon EC2
- Provides resizable compute capacity as virtual machines in the cloud

#### Amazon EC2 Auto Scaling
- Gives you the ability to automatically add or remove EC2 instances according to conditions that you define. 

#### AWS Elastic Beanstalk
- For deploying and scaling web apps and services. 
- It deploys them on familiar servers such as Apache HTTP Server and Microsoft Internet Information Services (IIS)

#### AWS Lambda
- Gives you the ability to run code without provisioning or managing servers. 
- You pay only for the compute time that you consume, so you will not be charged when code is not running. 

## Chapter 3: Containers Service Category
#### Amazon Elastic Container Service (ECS)
- Is a highly scalable, high-performance container orchestration service that supports Docker containers

#### Amazon Elastic Container Registry (ECR)
- Is a fully managed Docker container registry that facilitates storing, managing, and deploying Docker container. 

#### Amazon Elastic Kubernetes Service (EKS) 
- Facilitates deploying, managing, and scaling containerized applications that use Kubernetes on AWS. 

#### AWS Fargate
- Is a compute engine for Amazon ECS that you use to run containers without managing servers or clusters. 

## Chapter 4: Database Service Category
#### Amazon Relational Database Service (Amazon RDS)
- Facilitates setting up, operating, and scaling a relational database in the cloud. 
- It provides resizable capacity while automating time-consuming administration tasks, such as hardware provisioning, database setup, patching, and backups. 

#### Amazon Aurora
- A relational database that is compatible with MySQL and PostgreSQL.. 
- Five times faster than MySQL and three times faster than standard PostgreSQL databases.

#### Amazon Redshift
- Gives you the ability to run analytic queries against petabytes of data that is stored locally in Amazon Redshift. 
- You can also run queries directly against exabytes of data that are stored in Amazon S3. 
- Delivers fast performance at any scale. 

#### Amazon DynamoDB
- Is a key-value and document database that delivers single-digit millisecond performance at any scale with built-in security, backup and restore, and in-memory caching.

## Chapter 5: Networking and Content Service Category
#### Amazon Virtual Private Cloud (VPC)
- Gives you the ability to provision logically isolated sections of the AWS Cloud

#### Elastic Load Balancing
- Automatically distributes incoming applications traffic across multiple targets such as Amazon EC2 instances, containers, IP addresses, and Lambda functions

#### Amazon CloudFront
- Fast CDN service that securely delivers data, videos, applications, and API to customers globally. 
- It has low latency and high transfer speeds.

#### AWS Transit Gateway
- Is a service that customers can use to connect their VPC and their on-premises networks to a single gateway.

#### Amazon Route 53
- Is a scalable, cloud DNS web service. It is designed to give you a reliable way to route end users to internet applications.
- Route 53 translates names into IP addresses that computers use to connect to each other.

#### AWS Direct Connect
- Provides a way to establish a dedicated private network connection from your data center or office to AWS. 
- Reduces network costs and increase bandwidth throughput. 

#### AWS Client VPN
- Provides a secure private tunnel from your network or device to the AWS global network

## Chapter 6: Security, Identity, and Compliance Service Category
#### AWS Identity and Access Management (IAM)
- Gives you the ability to manage access to AWS services and resources securely. 
- You can create and manage users and groups.
- You can use IAM permissions to allow and deny user and group access to AWS resources.

#### AWS Organizations
- Permits you to restrict what services and actions are allowed in your accounts.

#### Amazon Cognito
- Gives you an ability to add user sign-up, sign-in, and access control to your web and mobile apps. 

#### AWS Artifact
- Provides on-demand access to AWS security and compliance reports and select online agreements. 

#### AWS Key Management Service (AWS KMS)
- Provides the ability to create and manage keys.
- Controls the use of encryption across a wide range of AWS services and in your applications

#### AWS Shield
- Is a managed DDoS protection service that safeguards applications running on AWS.

## Chapter 7: AWS Cost Management Service Category
#### AWS Cost and Usage Report
- Contains the most comprehensive set of AWS cost and usage data available. 
- It includes additional metadata about AWS services, pricing, and reservations.

#### AWS Budgets
- Provides the ability to set custom budgets that alert you when your costs or usage exceeds your budget amount.

#### AWS Cost Explorer
- Has an easy-to-use interface that you can use to visualize, understand, and manage your AWS costs and usage over time. 

## Chapter 8: Management and Governance service category
#### AWS Management Console  
- Provides a web-based UI for accessing your AWS account

#### AWS Config
- Provides a service that helps you track resource inventory and changes

#### Amazon CloudWatch
- Gives you the ability to monitor resources and applications. 

#### AWS Auto Scaling
- Provides features that you can use to scale multiple resources to meet demand

#### AWS CLI
- Provides a unified tool to manage AWS services

#### AWS Trust Advisor
- Helps you optimize performance and security

#### AWS Well-Architected Tool
- Provides help in reviewing and improving workloads

#### AWS Cloudtrail
- Tracks user activity and API usage

