# I. Simple Search Conditionals
---

| Concept      | Explanation                                                         |
| ------------ | ------------------------------------------------------------------- |
| **FROM**     | This is used to retrieve the source table where we perform queries. |
| **WHERE**    | It is used when performing  conditions                              |
| **GROUP BY** | It is used when grouping parts of the table                         |
| **HAVING **  | It performs like WHERE, but used in aggregation purposes.           |
| **ORDER BY** | Used to order the results either by ascending or descending         |


# II. Operators
---
#### Logical Operators
| **Logical Operators** | **Description**                                                                                                                                          |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **AND**               | - Joins two or more conditions in a where clause<br>- All conditions must be true for data items to be affected by the SQL statement.                    |
| **OR**                | - Joins two or more conditions in a WHERE clause.<br>- At least one of the conditions must be true for data items to be affected by the SQL statement.   |
| **IN**                | - Used for matching on multiple data items in a single WHERE clause by using a list of conditional values                                                |
| **LIKE**              | - Matching on multiple data items in a single WHERE clause <br>- Using partially matching conditional values referred to as wildcards denoted by _ or %. |
| **BETWEEN**           | - Used for matching on multiple data items in a single WHERE clause by specifying a range on matching conditional values                                 |
| **NOT**               | - Is used to reverse the effect of IN, LIKE, and BETWEEN operators                                                                                       |

#### Examples

```
-- Using IN Logical Operator
SELECT name, district, population
FROM city
WHERE district IN ('Delhi', 'Punjab', 'Kerala');

-- LIKE logical operator using the % Wildcard
--'A%' for beginning search
-- '%B' for end search
-- '%A%' for anywhere search
-- '_B_' for substitution

SELECT name, district, population
FROM city
WHERE district LIKE 'West%'

-- Using BETWEEN Logical Operator
SELECT countrycode, name, district, population
FROM city
WHERE population BETWEEN 10000 AND 50000; 


```



# III. Operator Precedence
---
#### Operator Precedence
- Operators enclosed in parentheses
- Operators for multiplication or division
- Operators for addition or subtraction
- Comparison operators
- NOT operators
- AND operators
- OR, BETWEEN, IN, and LIKE operators


# IV. Aliases
---
#### Aliases
- Assigns a temporary name to a table or column within an SQL query.
- Exists only while the SQL statement is running
- Useful for assigning name to obscurely named tables and values.
- Use AS keyword for creating aliases

# V. Null Values
---
#### Null Values
- Represents the absence of value for a data item
- Cannot be compared to each other by using comparison operators
- Null values are not equal to each other
- Tables can be designed so that the NULL values are not allowed.


