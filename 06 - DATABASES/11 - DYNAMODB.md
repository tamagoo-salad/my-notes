# I. INTRODUCTION TO DYNAMODB
---
#### Relational and Nonrelational Databases
| Relational Databases                                                                             | Nonrelational NoSQL Databases                                                                  |
| ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| Data is stored in tables by using predefined columns of specific data types                      | Data is stored in tables with in tables with a flexible column structure.                      |
| Relationships can be defined between table by using table foreign keys                           | Each item stored in a table can have a different number and type of data elements.             |
| Better performance is achieved by adding compute or memory capacity to a single database server. | Better performance is achieved by adding a new server to an existing pool of database servers. |

#### Relational Databases
- Store data for a wide variety of applications. 
- Use normalized database table designs, which means that data is stored across multiple tables with defined relationships between tables.

#### Nonrelational Databases
- More flexible
- Data for one record in the database can be of a different layout, type, and size from data for another record in a database.
- Run on a group of servers called clusters, each with own fixed amount of memory and compute capacity.
- Scales horizontally

#### DynamoDB
- Fully-managed, serverless, key-value NoSQL database that improves performance by keeping data in memory, keeps data secure by encrypting data at rest, and protects data with backups and automated copying of data between AWS regions. 
- Automatically adds more compute and storage capacity as your data grows.
- Copies your data across multiple AWS Regions to avoid data loss
- Restores data from automatic backup operations
- Can be used with IAM to control access
- Flexible since it can store several data types of data, and each record can have varying numbers and types of data. 
- JSON is one popular way to store data in DynamoDB



# II. HOW IT WORKS
---
#### Concepts behind DynamoDB
- Similar to relational database systems
- Stores data in tables
	- The table name and primary key must be specified at table creation
	- Each DynamoDB table has at least one column that acts as a primary key.
- The primary key is the only data that is required when storing a row in a DynamoDB table. Any data is optional. 

#### Attributes
- Represents a fundamental data element, something that does not need to be broken down any further. 
- A primary key consists of two attributes

#### Items
- Is a group of attributes that is uniquely identifiable among all of the other items
	- Each item consists of one or more attributes
	- Each item is uniquely identifiable by its primary key attribute
	- This concept is similar to a table row in a relational database
- The number and type of non-primary key attributes can be different for each item in a table. 

#### Primary Keys
| Simple Primary Key                                    | Composite Primary Key                                   |
| ----------------------------------------------------- | ------------------------------------------------------- |
| Consists of one attribute                             | Consists of two attributtes                             |
| The attribute is called the partition key or hash key | The first attribute is the partition key or hash key    |
|                                                       | The second attribute is the sort key or range attribute |

# III. THE CONCEPT OF PARTITIONING
---
#### Partitions
- Table data is partitioned and indexed by the primary key.
- Each table has one or more partitions. 
- New partitions are added as data is added to the table
- Tables whose data is distributed evenly across multiple partitions generally deliver the best performance

# IV. DYNAMODB GLOBAL TABLES
---
#### Global Table
- Collection of one or more DynamoDB tables, which must all be owned by a single AWS account.
- The tables in the collection are AKS replica tables. Each replica stores the same set of data items. 
- When you create a global table, specify the AWS Regions where you want the table to be available
- DynamoDB performs necessary tasks to create identical table in these Regions. 
- Global tables work well for large-scale applications with globally dispersed users by accessing the replica that is closest to them,
- Creates a DynamoDB table that is automatically replicated across your choice of AWS Regions worldwide
- Delivers fast, local read and write performance for global applications
- Your applications can stay highly available in the unlikely event of isolation or degradation of an entire AWS Region
- Eliminates the difficult work of replicating data between Regions and resolving update conflicts between copies.

# GETTING MY HANDS DIRTY
---

| Concept                                      | Explanation                               |
| -------------------------------------------- | ----------------------------------------- |
| **Primary Purpose of Partition Keys**        | Efficiently find and grab items           |
| **Purpose of aws dynamodb batch-write item** | Loads multiple items into DynamoDB tables |
