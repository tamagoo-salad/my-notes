# I . Aggregate Functions
---
#### Common Aggregate Functions

| Aggregate Functions | Use Case and Example                       |
| ------------------- | ------------------------------------------ |
| **AVG**             | - Returns the average of a set             |
| **COUNT**           | - Returns the number of items in a set     |
| **MAX**             | - Returns the maximum value in a set       |
| **MIN**             | - Returns the minimum value in a set       |
| **SUM**             | - Returns the total of all values in a set |

# II. DISTINCT Keyword
---
#### DISTINCT (different) Keyword

```
SELECT DISTINCT CountryCode, District
FROM city; 
```

#### DISTINCT in a COUNT Function

```
SELECT COUNT(DISTINCT CountryCode) AS Unique_Country_Codes
FROM city;
```

# III. Character string and string functions
---
#### CHAR_LENGTH()

```
-- Returns the length of the string measured in characters
SELECT CHAR_LENGTH('District'); 
```

#### INSERT()

```
-- Population: String to be modified
-- 1: Position where to insert the second string
-- 2: Number of characters to replace
-- Mani: String to be inserted
SELECT INSERT ("Population", 1, 2, "Mani")
```

#### TRIM FUNCTIONS
- `RTRIM()` removes the blank spaces to the right of the string
- `LTRIM()` removes the blank spaces to the left of a string. 