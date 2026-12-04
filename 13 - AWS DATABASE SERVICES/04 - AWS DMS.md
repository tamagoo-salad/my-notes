# I. AWS DMS Overview
---

| Concept                   | Explanation                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **AWS DMS**               | - A service that migrates databases to AWS quickly and securely<br>- Migrate data to and from most database<br>- Keep the source database operational during migration<br>- Keep applications live or running during migration<br>- Conduct syntax migration conversion<br>- Replicate data near-continuously<br>- Consolidate database<br>- Deploy to multiple AZs for high availability and failover support |
| **Components of AWS DMS** | - Replica instance<br>- Task<br>- Source<br>- Target                                                                                                                                                                                                                                                                                                                                                           |

# II. Types of Database Migrations
---

| Concept                              | Explanation                                                                                       |
| ------------------------------------ | ------------------------------------------------------------------------------------------------- |
| **Homogenous Database Migrations**   | - The source and the target database engines are the same or are compatible                       |
| **Heterogenous Database Migrations** | - Two step process<br>- Moves data between two fundamentally different database management system |

# III. AWS SCT
---
#### AWS SCT
- Converts existing database schema and code objects from one database engine to another. 
- Used for heterogenous migrations
- You can convert relational schema or a data warehouse schema
- The database objects that the AWS SCT converts include the source database schema, views, stored procedures, and functions
- Scans your application source code for embedded SQL statements and convert them so that they are compatible with the target database.

