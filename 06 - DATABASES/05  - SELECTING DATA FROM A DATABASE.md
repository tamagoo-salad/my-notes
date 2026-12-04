# I. SELECT STATEMENT
---

| Concept            | Explanation                                                                                        | **SYNTAX**                                                              |
| ------------------ | -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **SELECT**         | - Used to access a subset of rows, columns, or both<br>- The result of SELECT is called result set | `SELECT id, name, countrycode`<br>`FROM city;`                          |
| **Considerations** | - Enclose literal strings, text,, and literal dates with quotation marks                           | `SELECT name, countrycode`<br>`FROM city`<br>`WHERE district = 'Manila` |

#### SELECT Syntax Structure
```
SELECT colname1, colname2, colname3
FROM tablename
WHERE condition
GROUP BY colname 1, colname2, colname3
HAVING condition
ORDER BY colname1, colname2, colname3
```

#### Different Ways of Using SELECT columns
```
-- Selecting a single column
SELECT colname1
FROM table_name;

-- Selecting a single column and optional columns
SELECT colname1[, colname2, colname3]
FROM table_name;

-- Selecting all columns
SELECT*
FROM table_name; 
```

# II. OPTIONAL CLAUSES
---

| Concept      | Explanation                                                                                                                   |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| **WHERE**    | - Applies a filter that selects only certain rows from a table<br>- Locates certain information in rows if combined with FROM |
| **GROUP BY** | - Requires an aggregate function in the SELECT clause.                                                                        |
| **HAVING**   | - Filters the result of GROUP BY clause in a SELECT statement                                                                 |
| **ORDER BY** | - Sorts the query results by one or more columns in ascending or descending order                                             |


# III. COMMENTS
---

| Concept                 | Explanation               |
| ----------------------- | ------------------------- |
| **Single-line comment** | `-- This is a comment`    |
| **In-line comment**     | `-- This is a comment`    |
| **Multi-line comments** | `/* This is a comment */` |
