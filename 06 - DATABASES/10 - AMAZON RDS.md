# I. Amazon RDS
---
#### Amazon RDS
- Managed database service
- Sets-up and operates a relational database in the cloud
- Provides cost-efficient and resizable capacity while automating time-consuming administrative tasks

#### Amazon RDS Use Cases
| Web and Mobile Applications | E-commerce Applications | Mobile and Online Games |
| --------------------------- | ----------------------- | ----------------------- |
| High throughput             | Low-cost database       | Rapid growth capacity   |
| Massive storage scalability | Data security           | Automatic scaling       |
| High availability           | Fully managed solution  | Database monitoring     |

#### DB Instance
- Isolated environment that runs in the cloud
- Basic building block of Amazon RDS
- Can contain multiple user-created databases, and you can access it by using the same tools and applications that you use with a standalone database instance
- The resources in a database is determined by the type of storage and type of disks
- When you choose to create a DB instance,  you must first specify which database engine to run

| DB Instance Classs  | DB Instance Storage |
| ------------------- | ------------------- |
| CPU                 | Magnetic            |
| Memory              | General Purpose SSD |
| Network Performance | Provisioned IOPS    |

#### Amazon RDS Backup
| Automatic                                                                                  | Manual                                                |
| ------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| Creates automated backups (data and transaction logs) of DB instances during backup window | Creates storage volume snapshots of your DB instances |

# II. Easy Create Method in Amazon RDS
#### Creating a DB instance in Amazon RDS
- The easiest way to create a DB instance is to use the AWS Management Console.
- After you create the DB instance, you can use standard MySQL Utilities to connect to a database on the DB instance. 

# III. High Availability with Amazon RDS
---
#### High availability with Multi-AZ deployment: Replications
- This configuration automatically generates a standby copy of the database instance in another AZ in the same VPC. 
- After you make the initial full copy, transactions are synchronously replicated to the standby copy. 

#### High availability with Multi-AZ deployment: Failover
- If the primary database instance fails, Amazon RDS automatically brings the standby database instance online as the new primary instance. 
- Requests from both applications are then directed to the new primary instance. 
- The requesting applications use the Amazon RDS DNS endpoint to reference the database by name.
- Failover happens without needing to change the application code.
- No data is loss due to synchronous replication.

# IV. Scalability with Amazon RDS
---
#### Amazon RDS and Read Replicas and Scaling
| Features                                             | Functionality                   |
| ---------------------------------------------------- | ------------------------------- |
| Asynchronous replication                             | Read-heavy database workloads   |
| Ability to promote to the primary instance if needed | Ability to offload read queries |
- Updates to the source DB instance are synchronously copied to the read replica instance. 
- You can reduce the load on your source DB instance by routing read queries from your applications to the read replica.
-  You can also use read replicas to scale out beyond the capacity constraints of a single DB instance for read-heavy database workloads. 
- Read replicas can also be promoted to become the primary DB instance. However because it uses asynchronous replication, this option requires manual action.
- Read replicas can be created in a different Region from the primary DB instance. 
- This feature can direct reads to a read replica in a geographic are that is closer to the user.
- It can help satisfy disaster recovery requirements or reduce latency. 

#### Amazon RDS Scaling
- **Instance Classes:** Change instance class to increase computation and memory capacity. 
- **Storage Capacity:** Scales storage for existing instances and increase storage capacity without incurring downtime. 

# V. Aurora
---
#### Aurora
- Relational database engine
- Stores, processes, and secured data
- Uses the same code, tools, and applications as existing MySQL and PostgreSQL databases
- Includes a high-performance storage subsystem
- Created with clusters
- Has clusters that consist of one or more DB instances and a cluster volume that manages the data for those DB instances. 

#### Aurora DB Cluster
- Consists of one or more DB instances and a cluster volume that manages the data for those DB instances. 

#### Aurora Cluster Volume
- Virtual database storage volume that spans multiple AZs.
- Each AZ has a copy of the DB cluster data

#### Contents of an Aurora DB Cluster
| Contents                | Definition                                                                                                                                                                                |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Primary DB instance** | It is the main instance. This instance allows read and write operations and allows for data modification. A primary DB instance and up to 15 Aurora replicas make up an Aurora DB Cluster |
| **Aurora Replica**      | Connects to the same storage volume as the primary DB instance and supports only read operations.                                                                                         |

#### Use Cases of Amazon Aurora
| Use-Cases                    | Description                                                                                                                                    |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Enterprise Applications**  | Helps cutting down database costs by 90 percent or more while improving the database's reliability and availability.                           |
| **SaaS Applications**        | SaaS companies can now focus on building high-quality applications without worrying about the underlying database that powers the application. |
| **Online and Mobile Gaming** | This helps online and mobile gaming in terms of throughput and storage scalability requirements.                                               |

# Hands-On: Aurora Database with EC2
---
#### Terminologies, Use-Cases, and Edge-Cases
| **Terminologies**                | Explanation                                                                                                                                                                                                                                                                                                      |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Writer Database Instance**     | Handles write operations like INSERT, UPDATE, DELETE                                                                                                                                                                                                                                                             |
| **Amazon Aurora best use-cases** | Large-scale applications requiring peak performance and uptime.                                                                                                                                                                                                                                                  |
| **Use only the IAM user**        | For everyday tasks, it must be used to protect the root user from security breaches.                                                                                                                                                                                                                             |
| **Engine Type**                  | It is used to power the database like an OS of a computer                                                                                                                                                                                                                                                        |
| **Templates**                    | Templates are pre-set settings that help you quickly set up your database environment according to your needs. It's basically AWS helping you make selections for the rest of this set-up page! The Dev/Test template is designed for development and testing environments, helping you pick lower cost options. |
| **Advantage of Using Clusters**  | Using clusters in **Amazon Aurora** separates compute instances from a distributed storage volume, delivering high performance, automatic scaling , and fault tolerance.                                                                                                                                         |
