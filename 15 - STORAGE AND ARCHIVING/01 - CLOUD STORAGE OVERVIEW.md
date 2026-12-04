# I. Cloud Storage
---
#### Cloud Storage
| Concept                         | Description                                                                                                                         |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Cloud Storage**               | - A service that stores data on the internet through a cloud computing provider that manages and operates data storage as a service |
| **Cloud Storage Formats**       | - Object<br>- File<br>- Block                                                                                                       |
| **Object**                      | - Each piece of data is an object with a unique identifier                                                                          |
| **File**                        | - Data is organized in a hierarchical formats with files and folders                                                                |
| **Block**                       | - Each piece of data is broken down into blocks with unique identifiers                                                             |
| **Use cases for cloud storage** | - Big data analytics<br>- Data warehouse<br>- IoT<br>- Databases<br>- Backup and archive                                            |

# II. AWS Cloud Storage
---

| Concept                                            | Explanation                                                                                               |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Categories of AWS Storage Services**             | - Object storage<br>- Block storage<br>- Hybrid storage                                                   |
| **Object, File, and Block Storage on AWS**         | - Amazon S3<br>- Amazon S3 Glacier<br>- Amazon File Cache<br>- Amazon EFS<br>- Amazon FSx<br>- Amazon EBS |
| **Hybrid Cloud Storage and Edge Computing on AWS** | - AWS Storage Gateway<br>- AWS Snow Family                                                                |

#### AWS Cloud Storage Scenarios
| If you need                                                                                                                                                                                                 | Consider Using         |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| - Scalable, durable platform that makes data accessible from any internet location.<br>- Storage for user-generated content, active archive, serverless computing, big data storage, or backup and recovery | Amazon S3              |
| - Secure, durable, and extremely low-cost cloud storage service for data archiving and long-term backup                                                                                                     | Amazon S3-Glacier      |
| - Simple, scalable network file system for Linux workloads that uses both AWS Cloud services and on-premises resources                                                                                      | Amazon EFS             |
| - Provides file systems for various workloads such as storage for Windows applications, ML, electronics design automation, and high-performance computing                                                   | Amazon FSx             |
| - Persistent block storage for Amazon EC2<br>- Storage that works well for databases and applications                                                                                                       | Amazon EBS             |
| - Hybrid storage that augments your on-premises environment with AWS Cloud storage<br>- Hybrid storage for disaster recovery, price tiering, or migration                                                   | Amazon Storage Gateway |
