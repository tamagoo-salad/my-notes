# I. Introduction
---
### Anatomy of a Relational Database 
- Relational database is a collection of data items that have predefined relationships between them.
- Tables are analogous to spreadsheets, and are a collection of related information about a particular concept.
- Field or attributes (columns) contain one type of information 
- Records (rows) contain information for one entity in the table


# II. SQL
---

| Concept                       | Explanation                                                                                                                                                                |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **SQL**                       | Can perform many of the necessary actions on a database                                                                                                                    |
| **Sublanguage groups of SQL** | - Data manipulation language (DML)<br>- Data definition language (DDL)<br>- Data control language (DCL)                                                                    |
| **DML**                       | - Views, add, change, or delete data in a table<br>- SELECT, INSERT, UPDATE, DELETE                                                                                        |
| **DDL**                       | - Defines and maintains the objects in your database (its schema). The schema includes the tables, columns, and data types in your database<br>- CREATE, ALTER TABLE, DROP |
| **DCL**                       | - Control access to the data in a database<br>- REVOKE, GRANT                                                                                                              |


# III. Basic SQL Elements
---

| Concept                 | Explanation                                                                                                                                                                                                                                          |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **INT**                 | Represents an integer                                                                                                                                                                                                                                |
| **CHAR**                | Represents a fixed-length character string                                                                                                                                                                                                           |
| **FLOAT**               | Represents a floating point number                                                                                                                                                                                                                   |
| **DATETIME**            | Represents a date and time combination                                                                                                                                                                                                               |
| **Identifiers**         | - Represent the names of the objects that user creates, in contrast to language keywords or statements<br>- Capitalize language keywords and commands , and define identifiers in  lowercase<br>- DBMS handle capitalization conventions differently |
| **Constraints on data** | Enforce limits on the type of data that can go into a table                                                                                                                                                                                          |
| **NOT NULL**            | Enforces a column to not hold a NULL value.                                                                                                                                                                                                          |
| **UNIQUE**              | Requires a column or set of columns to have values that are unique to those columns.                                                                                                                                                                 |
| **DEFAULT**             | If no value was provided for the column, it provides  a value when the DBMS inserts a row into a table.                                                                                                                                              |
| **Reserved Symbols**    | - #<br>- ;<br>- :<br>- @                                                                                                                                                                                                                             |
| **Reserved Keywords**   | - ADD<br>- CLOSE<br>- DATABASE<br>- EXISTING                                                                                                                                                                                                         |

# IV. Tables
---

| **Concept**               | **Explanation**                                                                                                                            |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Primary Key**           | A special column in a table that has a unique value for each row and uniquely identifies the row                                           |
| **Foreign Key**           | - Is a special column in a table that holds the primary key value from another table. <br>- Creates a relationship between the two tables. |
| **Referential Integrity** | A database quality where every non-NULL foreign key value matches an existing, primary key value.                                          |

# V. Data Types
---

| Concept                         | Explanation                                                                                                                                                                                  |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Character String Data Types** | - CHAR (length)<br>- VARCAHAR (length)<br>- CLOB (length)                                                                                                                                    |
| **CHAR**                        | - String with a fixed length<br>- Must be enclosed with quotation marks                                                                                                                      |
| **VARCHAR**                     | - Variable length character string<br>- Maximum length is fixed                                                                                                                              |
| **CLOB**                        | - Character Large Object<br>- Large character string or text data that can have a length in the order of gigabytes<br>- Stored in a separate location that is referenced in the table itself |
| **Numeric Data Types**          | - INTEGER<br>- SMALLINT<br>- BIGINT                                                                                                                                                          |
| **INTEGER**                     | Represents an integer. The minimum and maximum values depend on the DBMS.                                                                                                                    |
| **SMALLINT**                    | Is the same as the INTEGER type except that it might hold a smaller range of values                                                                                                          |
| **BIGINT**                      | Is the same as the INTEGER type except that it might hold a large range of values                                                                                                            |
| **DECIMAL (p, s)**              | - Represent an exact number with a precision p and a scale of s<br>- p represents the maximum length of whole number and s represents the maximum length of the decimal.                     |
| **FLOAT**                       | - A floating point number<br>- Precision is greater than or equal to one, and the maximum precision depends on the DBMS.                                                                     |
| **REAL**                        | - Same a s float<br>- Defines the precision                                                                                                                                                  |
| **Date and Time Data Types**    | - DATE<br>- TIME<br>- TIMESTAMP                                                                                                                                                              |
| **DATE**                        | - yyyy-mm-dd                                                                                                                                                                                 |
| **TIME**                        | - hh:mm:ss                                                                                                                                                                                   |
| **TIMESTAMP**                   | - yyyy-mm-dd hh:mm:ss                                                                                                                                                                        |

