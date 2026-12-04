# I. Databases on AWS
---

| Concept                                                   | Explanation                                                                                                                                                                                             |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Challenges of running relational database on premises** | - Server maintenance and energy footprint<br>- Software installation and patching<br>- Database backups and availability<br>- Limits on scalability<br>- Data security<br>- OS and installation patches |
| **Advantages of databases on AWS**                        | - Purpose-built<br>- Designed for high performance<br>- Fully managed<br>- Built for business-critical workloads                                                                                        |
| **Choosing a Database Service**                           | - Data structure<br>- Data size<br>- Computational requirements<br>- Cost<br>- Access patterns<br>- Performance                                                                                         |

#### Types of AWS Data Storage Services
|                                     | SQL             | NoSQL              |
| ----------------------------------- | --------------- | ------------------ |
| **Transactional**                   | Amazon RDS      | Amazon DynamoDB    |
| **Data analytics or relationships** | Amazon Redshift | Amazon Neptune     |
| **In-memory data store and cache**  |                 | Amazon ElastiCache |

### SQL and NoSQL Database Comparison
|              | SQL              | NoSQL                                |
| ------------ | ---------------- | ------------------------------------ |
| Data Storage | Rows and columns | Key-value, documents, graphs, others |
| Schemas      | Fixed            | Dynamic                              |
| Querying     | Uses SQL         | Focuses on collection of documents   |
| Scalability  | Vertical         | Horizontal                           |

# II. Differences between unmanaged and managed services
---

| Concept   | Explanation                                                                                                                   |
| --------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Unmanaged | Typically, you provision in an unmanaged service. You manage scaling, fault tolerance, and availability.                      |
| Managed   | You need only to configure a managed service. Scaling, fault tolerance, and availability are typically built into the service |

# III. Use Cases and Recommendation
---

| Database          | Use Cases                                                                                                                                           |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Amazon RDS Aurora | - Transactional applications such as ERP, CRM, and ecommerce<br>- Logs transactions and store structured data                                       |
| Amazon Redshhift  | - Analytical applications for operational reporting and querying terabyte-scale to exabyte-scale data                                               |
| ElastiCache       | - Real-time application uses cases that requires submillisecond latency, such as gaming leaderboards, chat or messaging, streaming, and IoT         |
| Neptune           | - Applications with use cases that require the navigation of highly connected data, such as social news feeds, recommendations, and fraud detection |
| DynamoDB          | - Interned-scale applications<br>- Must serve content and store structured and unstructured data                                                    |

#### AWS Database Recommendations
| If You Need                                                                                | Product Type        | Consider Using  |
| ------------------------------------------------------------------------------------------ | ------------------- | --------------- |
| Managed relational database that is launched with a choice of popular database engines     | Relational database | Amazon RDS      |
| MySQL compatible and PostgreSQL compatible relational database that is built for the cloud | Relational database | Aurora          |
| Fully managed NoSQL Database                                                               | NoSQL databasde     | DynamoDB        |
| Managed graph database                                                                     | NoSQL database      | Neptune         |
| Manages Redis key-value store                                                              | NoSQL database      | ElastiCache     |
| Columnar storage SQL data warehouse                                                        | Relational database | Amazon Redshift |
