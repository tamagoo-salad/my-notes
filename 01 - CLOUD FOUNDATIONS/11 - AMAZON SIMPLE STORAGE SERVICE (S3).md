### I. Introduction to Amazon S3
#### Amazon S3
- A managed cloud storage solution that you can use to store data as objects in a bucket.
- An **object** can be any file such as images, document, or videos.
- When you add objects to a bucket, you must give them a unique name, which is called an object key. 
- Amazon S3 is an object level storage. 
- If you want to change a part of a file, you must make the change and then re-upload the entire modified file. 
- You can control access to your buckets. 
- Designed to scale seamlessly and provide over 11 9s (99.999999999 percent) of durability
- The data that you store in Amazon S3 is not associated with any particular server, and you do not need to manage any infrastructure yourself. 
- A single object can be up to 5 TB in size. 
- Can be used for static web hosting

#### Amazon S3 Features
- You can virtually store as many objects as you want. 
- By default, your data is private, and you can optionally encrypt it. 
- Data is stored redundantly
- You can retrieve data anytime from anywhere over the internet. 
- Bucket names must be unique across all existing bucket names in Amazon S3
- Holds trillions of objects and regularly peaks at millions of requests per second.
- Provides low-latency access to the data over the internet by HTTP or HTTPS, so you can retrieve data anytime from anywhere. 
- Bucket names are universal and must be unique across all existing bucket names in Amazon S3

### II. Object-level Storage Classes 
#### Amazon S3 Standard
- Provides high-durability, high-availability, and high performance object storage for frequently accessed data.
- Delivers low latency and high throughput
- Use cases: *Cloud Applications, Dynamic Websites, Content Distribution, Mobile and Gaming Applications, Big data Analytics*

#### Amazon S3 Intelligent-Tiering
- Designed to optimize cost.
- Automatically moves data to the most cost-effective access tier without affecting performance or operational overhead. 
- For a small monthly monitoring and automation fee per object, Amazon S3 monitor access patterns of the objects in Amazon S3 Intelligent-Tiering. 
- It then moves the objects that have not been accessed for 30 consecutive days to the Infrequent Access Tier. 
- If an object in the Infrequent Access tier is accessed, it is automatically moved back to the Frequent Access tier.
- The Amazon S3 Intelligent-Tiering storage class does not charge retrieval feed when you use it. 
- Also it does not charge additional feed when objects are moved between access tiers. 
- *It works well for long-lived data with access patterns that are unknown or unpredictable.*

#### Amazon S3 Standard-Infrequent Access (Amazon S3 Standard-IA)
- Used for data that is accessed less frequently but requires rapid access when needed. 
- Provides high durability, high throughput, low latency of Amazon S3 Standard.
- Per GB storage and  per GB retrieval fee. 
- *Good choice for long term storage and backups.*
- *Works well as data store for disaster recovery files*

#### Amazon S3 One Zone-Infrequent Access (Amazon S3 One Zone-IA)
- For data that is accessed less frequently but requires rapid access when needed. 
- Stores data in one AZ
- Costs less than Amazon S3 Standard-IA
- Works well for customers who want a lower-cost option for infrequently accessed data, but don't require the availability and resilience of Amazon S3 Standard or S3 Standard-IA
- Use cases: *Cost-effective storage for data that is replicated from another AWS Region by Using Amazon S3 Cross-Region Replication*

#### Amazon Simple Storage Service Glacier
- Secure, durable, and low-cost storage class for data archiving. 
- You can reliably store virtually any amount of data at costs that are competitive with or cheaper than on-premises solutions.
- Amazon S3 Glacier provides three retrieval options that range from a few minutes to hours. You can upload objects directly to Amazon S3 Glacier.

#### Amazon S3 Glacier Deep Archive
- **Lowest cost storage class for Amazon S3**
- Supports long-term retention and digital preservation for data that might be accessed once or twice in a year. 
- Designed for customers, particularly in highly regulated industries, such as *financial services, healthcare, and public sectors*
- These customers typically retain datasets for 7–10 years (or more) to meet regulatory compliance requirements.
- Cost-effective and easy-to-manage alternative to magnetic tape systems
- All objects that are stored in Amazon S3 Glacier Deep Archive are replicated and stored across at least three geographically dispersed AZs. - These objects can be restored within 12 hours.

#### Summary of Storage Classes

| Storage Class                     | Typical Use Case                                                                                           | Availability      | Redundancy | Retrieval Time   |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------- | ----------------- | ---------- | ---------------- |
| **S3 Standard**                   | Frequently accessed data, website hosting, and content distribution.                                       | 99.99%            | ≥3 AZs     | Milliseconds     |
| **S3 Intelligent-Tiering**        | Data with unpredictable or changing access patterns; automatically moves data between tiers to save costs. | 99.9%             | ≥3 AZs     | Milliseconds     |
| **S3 Express One Zone**           | High-performance, latency-sensitive workloads like real-time analytics and ML training.                    | Lower (Single AZ) | 1 AZ       | Sub-millisecond  |
| **S3 Standard-IA**                | Data accessed less than once a month but requires millisecond access when needed (e.g., backups).          | 99.9%             | ≥3 AZs     | Milliseconds     |
| **S3 One Zone-IA**                | Infrequently accessed, non-critical data that does not require cross-AZ resilience.                        | 99.5%             | 1 AZ       | Milliseconds     |
| **S3 Glacier Instant Retrieval**  | Long-term archives (accessed ~once a quarter) requiring immediate access.                                  | High (Multi-AZ)   | ≥3 AZs     | Milliseconds     |
| **S3 Glacier Flexible Retrieval** | Archived data where minutes-to-hours retrieval is acceptable (e.g., non-time-sensitive backups).           | High (Multi-AZ)   | ≥3 AZs     | Minutes to Hours |
| **S3 Glacier Deep Archive**       | Long-term data retention (years) accessed very rarely, such as for legal or compliance records.            | High (Multi-AZ)   | ≥3 AZs     | 12 to 48 Hours   |

### III. More of Amazon S3
#### Access the data anywhere
- AWS Management Console
- AWS CLI
- AWS SDKs
- REST endpoints

#### S3 Bucket and Object URL Structure
**Bucket:** https://s3-ap-northeast-1-amazonaws.com[bucket_name]/
**Object:** https://s3-ap-northeast-1-amazonaws.com[bucket_name]/[Preview2.mp4]

```
Preview2.mp4 -> This refers to a key
```

#### Redundancy
- When you create a bucket in Amazon S3, it is associated with a specific AWS Region.
- Whenever you store data in a bucket, it is redundantly stored across multiple AWS facilities in your selected Region.
- Amazon S3 is designed to durably store your data even if two AWS experience concurrent data loss. 

#### Seamless Scaling
- Automatically manages the storage behind your bucket even when your data grows.
- Because of this system, you can get started immediately and have your data storage grow with your application needs.
- Also scales to handles a high volume of requests. You do not need to provision the storage or throughput, and you are billed for only what you use. 

#### Common use cases for Amazon S3
- Storage for application assets
- Static web hosting
- Backup and disaster recovery (DR)
- Staging area for big data

#### Amazon S3 Pricing

| Pay only for what you use               | You do not have to pay for the following                                          |
| --------------------------------------- | --------------------------------------------------------------------------------- |
| GBs per month                           | Transfer to Amazon S3                                                             |
| Transfer out to other Regions           | Transfer out from Amazon S3 to Amazon CloudFront or Amazon EC2 in the same Region |
| PUT, COPY, POST, LIST, and GET requests |                                                                                   |
- As a general rule, you pay only for the transfers that cross the boundary of your region.
- You don't pay for transfers in to Amazon S3 or for transfers out from Amazon S3 to Amazon CloudFront Edge locations in that same Region

#### Amazon S3 Cost Estimation
1. Storage class type
2. Amount of Storage
3. Request
4. Data Transfer

