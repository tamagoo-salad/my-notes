# INTRODUCTION
---

| Concept | Explanation                                                                                                                                                                   |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CSV** | - A text file where information is separated by commas, pipes, or colons.<br>- Each line contains the same sequence of data.<br>- Commonly used in databases and spreadsheets |

# I. IMPORTING AND EXPORTING DATA

| **Concept**   | Explanation                                                                                                                                                                                                         |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **LOAD DATA** | - If the first row contains headers, user the `IGNORE 1 ROWS` clause to ignore the first row<br>- If the rows in the file are terminated by a newline character, use the `TERMINATED BY '\n'` clause to indicate so |

#### Importing a CSV Example
```
LOAD DATA INFILE 'c:/tmp/city.csv' INTO TABLE city
FIELDS TERMINIATED BY ' , '
ENCLOSED BY '"' 
LINES TERMINATED BY '\n' IGNORE 1 ROWS;
```

#### Exporting a CSV Example
```
SELECT id, name, countrycode FROM city
INTO OUTFILE '/tmp/mysqlfiles/city.csv'
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n';
```

# II. CLEANING DATA
---

| Concept               | Explanation                                                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Why clean data?**   | - Issues may arise due to database changes over time. <br>- Increases productivity<br>- Improved data quality<br>- Fewer errors |
| **LEFT, RIGHT, TRIM** | Select only certain elements of strings and remove certain characters                                                           |
| **CONCAT**            | Combine strings from several columns and put them together                                                                      |
| **LOWER**             | Force every character in a string to be lowercase                                                                               |
| **UPPER**             | Force every character in a string to be uppercase                                                                               |

# III. DESCRIBE, INSERT, AND NULL STATEMENTS
---

| Concept                | Explanation                                                                                                                                             | **SYNTAX**                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **DESCRIBE STATEMENT** | - Provides a description of the specified table or view                                                                                                 | `DESCRIBE country;`                                                             |
| **INSERT INTO**        | - Fundamental to populating a database table with data<br>- Used in single and multiple records<br>- DML language<br>- The order of column is important | `INSERT INTO tableName (col1, col2, col3)`<br>`VALUES ('val1', 'val2', 'val3')` |
| **NULL**               | - Placeholders <br>- Represents missing values to improve readability                                                                                   | `INSERT INTO tableName(col) values(NULL)`                                       |
