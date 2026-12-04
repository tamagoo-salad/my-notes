# I. Introduction
---

| Concept           | Explanation                                                                                                                                                                                          | **Notes**                         |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| **Data**          | - Raw bits and pieces of information<br>- It can be images, words, and phone numbers                                                                                                                 |                                   |
| **Database**      | - Collection of data that is organized into files that are called tables.<br>- Tables are logical way of accessing, managing, and updating data.                                                     | - An organized collection of data |
| **Data Model**    | - Represents the logical structure of the data that is stored in a database<br>- Determines how data can be stored and organized<br>- Relational, Semi-structured, Entity relationship, Object-based |                                   |
| **Schema**        | - Defines the organization of a database<br>- Based on the data model<br>- Elements of a database design such as tables, columns, relationships, and constraints                                     |                                   |
| **Tables**        | - Represents objects in the data model                                                                                                                                                               |                                   |
| **Columns**       | - Represent the attributes of the objects in a table                                                                                                                                                 |                                   |
| **Relationships** | - Relationships that exist between tables                                                                                                                                                            |                                   |
| **Constraints**   | - Rules that affect the types of data or object relationships in the database                                                                                                                        |                                   |

# II. Relational Databases
---

| Concept                  | Explanation                                                                                                                                                                                                            |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Relational Database**  | - A collection of data items that have predefined relationships between them<br>- Referred to a SQL database<br>- Requires a fixed definition of the structure of the data<br>- Stored in tables with rows and columns |
| **Relational Databases** | - MySQL<br>- Amazon Aurora<br>- PostgreSQL<br>- Microsoft SQL Server<br>- Oracle                                                                                                                                       |

# III. Nonrelational Databases
---

| Concept                        | Explanation                                                                                                                                                                      |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nonrelational Database**     | - Does not follow a relational model<br>- Does not require a fixed definition of the structure of the data<br>- NoSQL Database<br>- Does not use a table structure to store data |
| **Example of NoSQL Databases** | - Amazon DynamoDB<br>- MongoDB<br>- Apache Hbase                                                                                                                                 |

#### Relational Databases Pros and Cons
| Pros                            | Cons                 |
| ------------------------------- | -------------------- |
| Known and reliable technology   | Use vertical scaling |
| Simple to write complex queries | Include a fixed data |
| Well-known SQL language         |                      |
| Well-supported transactions     |                      |

#### Nonrelational Databases
| Pros                                                                                  | Cons                                                              |
| ------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Flexible schema                                                                       | Relatively new technology                                         |
| Good fit for storing and fast retrieval of massive amounts of data of different types | Do not guarantee data integrity                                   |
| Horizontal Scaling                                                                    | Are not good fit for complex queries or transactional application |
| Good fit for hierarchical data                                                        |                                                                   |

# IV. Database Management System
---

| Concept             | Explanation                                                                                                                                                                               |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **DBMS**            | - Software or database as a service (DBaaS) <br>- Used mainly for creating databases; inserting data into a database<br>- Storing, retrieving, updating, or deleting data in the database |
| **Amazon RDS**      | - Manages common relational database administrative tasks                                                                                                                                 |
| **Amazon Aurora**   | - A part of Amazon RDS<br>- A fully managed relational database engine                                                                                                                    |
| **Amazon DynamoDB** | - Fully managed<br>- NoSQL Database Service                                                                                                                                               |





