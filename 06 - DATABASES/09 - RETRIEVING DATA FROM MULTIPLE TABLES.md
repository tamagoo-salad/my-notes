# I. Set Operators
---
#### Set Operators
- Combines the result of multiple queries into a single result set
- You can use different tables to compare or unite the result into one result set. Queries that contain set operations are referred to as compound queries.

| Set Operators | Use                                                                                                                          |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **UNION**     | - Combines two or more result sets into a single set (without duplicates)                                                    |
| **UNION ALL** | - Used to combine two or more result sets into a single set (including duplicates)                                           |
| **INTERSECT** | - Used to combine two result sets and return the data that is common in both of the result sets                              |
| **MINUS**     | - Used to combine two result sets and return the data from the first result set that is not present in the second result set |

#### Examples

```
SELECT Name FROM country
UNION
SELECT Name FROM city;
```

# II. JOINS
---
#### JOINS
- Are used to combine rows from two or more tables

| JOIN Clauses   | Use                                       |
| -------------- | ----------------------------------------- |
| **INNER JOIN** | Return the rows that match in both tables |
| **LEFT JOIN**  | Returns all rows from left table          |
| **RIGHT JOIN** | Returns all rows from the right table     |
| **FULL JOIN**  | Returns all the rows from both table      |

##### Example

```
SELECT ci.ID AS 'City ID', ci.Name AS 'City Name', co.Name AS 'Country Name'
FROM city ci
JOIN country co
ON ci.CountryCode = co.Code
```