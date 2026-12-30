This SQL essentials question and answer can help you revise your SQL basics. You can use it to prepare for interviews. I only ask questions regarding more tricky SQL concepts. These questions are based of a cheatsheet. The link is provided here for a more comprehensive set of concepts:
[link]
## **1. Selecting, sorting and limiting data**

**1. What does** `SELECT DISTINCT` **mean?**

Returns only unique values, removing duplicates from the results.

Example:

```
SELECT DISTINCT country
FROM customers;
```

Returns each country only once.

**2. What does** `ORDER BY col1 ASC` **mean?**

Sorts the results by column 1 in ascending order (smallest to largest, A to Z).

- `ASC` = ascending
    
- `DESC` = descending
    

**3. What does** `LIMIT 10 OFFSET 20` **mean?**

- `LIMIT 10` = returns a maximum of 10 rows.
    
- `OFFSET 20` = skips the first 20 rows.
    

Together, it skips 20 rows and returns the next 10.

**4. What does** `AS` **mean?**

Creates an alias (temporary alternative name) for a column or table.

Example:

```
SELECT first_name AS name
FROM customers;
```

Displays `first_name` as `name` in the results.

## **2. Filtering data**

**5. What does** `WHERE` **mean?**

Filters rows based on a condition. Only rows that meet the condition are returned.

Example:

```
WHERE age > 25
```

Only returns customers older than 25.

**6. What does** `WHERE col IN (1, 2, 3)` **mean?**

Checks whether a column's value matches one of the values in a list.

Example:

```
WHERE age IN (18, 21, 25)
```

Returns rows where age is 18, 21 or 25.

**7. What does** `NOT IN` **mean?**

The opposite of `IN`. Returns rows where the value does not match any value in the list.

Example:

```
WHERE country NOT IN ('UK', 'USA')
```

Excludes rows from the UK and USA.

Note: `NOT IN` can behave unexpectedly if the list or subquery contains NULL.

**8. What does** `LIKE` **mean?**

Searches for a particular text pattern.

Two important wildcards:

- `%` = any number of characters.
    
- `_` = exactly one character.
    

Example:

```
WHERE name LIKE 'A%'
```

Returns names starting with A.

| Pattern   | Matches                  | Example         |
| --------- | ------------------------ | --------------- |
| `'%son'`  | ends with "son"          | Jackson, Wilson |
| `'%ann%'` | contains "ann"           | Joanne, Hannah  |
| `'_at'`   | one character, then "at" | cat, hat        |

**9. What does** `NOT LIKE` **mean?**

Finds values that do not match a particular text pattern.

Example:

```
WHERE name NOT LIKE 'A%'
```

Returns names that don't start with A.

**10. What does** `BETWEEN` **mean?**

Filters values within a specified range, including both endpoints.

Example:

```
WHERE age BETWEEN 18 AND 30
```

Returns ages from 18 to 30, including 18 and 30.

**11. What does** `IS NULL` **mean?**

Checks whether a column has a NULL value (a missing or unknown value).

Example:

```
WHERE email IS NULL
```

Returns customers without an email value recorded.

**12. What does** `IS NOT NULL` **mean?**

Checks whether a column contains a value rather than NULL.

Example:

```
WHERE email IS NOT NULL
```

Returns customers who have an email value recorded.

**13. What is the difference between** `AND` **and** `OR`**?**

- `AND` = both conditions must be true.
    
- `OR` = at least one condition must be true.
    

Example:

```
WHERE age > 18 AND country = 'UK'
```

Must be over 18 AND from the UK.

**14. What does** `EXISTS` **mean?**

In SQL, `EXISTS` checks whether a subquery returns **at least one row**. It's true if it does and false if it doesn't.

sql

```sql
SELECT name FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o
    WHERE o.customer_id = c.id
);
```

This returns every customer who has placed at least one order. For each customer, the database looks for a matching row in `orders`, and it can stop as soon as it finds one.

The `SELECT 1` is a convention. `EXISTS` only cares whether a row is there, not what's in it.

`NOT EXISTS` does the opposite, so in this example it would return customers with no orders.

**15. What does** `CASE WHEN` **mean?**

Allows you to create conditional logic, similar to IF/ELSE statements.

Example:

```
CASE
    WHEN age < 18 THEN 'Minor'
    WHEN age >= 18 THEN 'Adult'
END
```

Creates a category based on age.

**16. What does** `COALESCE()` **mean?**

Returns the first non-NULL value from a list of values.

Example:

```
SELECT COALESCE(NULL, NULL, NULL, 'W3Schools.com', NULL, 'Example.com');
```
This would return `W3Schools.com`. 

## **3. Joining tables**

**17. What does** `INNER JOIN` **mean?**

Returns only rows where there is a matching value in BOTH tables.

**18. What does** `LEFT JOIN` **mean?**

Returns ALL rows from the left table and matching rows from the right table.

If there is no match, the right table's columns contain NULL.

**19. What does** `RIGHT JOIN` **mean?**

Returns ALL rows from the right table and matching rows from the left table.

If there is no match, the left table's columns contain NULL.

**20. What does** `FULL OUTER JOIN` **mean?**

Returns ALL rows from both tables, whether they match or not.

Where there is no match, the missing side contains NULL.

**21. What does** `CROSS JOIN` **mean?**

Combines every row from the first table with every row from the second table.

For example, 3 rows in one table and 4 in another produce 12 combinations.

**22. What does** `ON` **mean in a JOIN?**

Specifies the condition used to match rows between two tables.

Example:

```
SELECT *
FROM customers
INNER JOIN orders
ON customers.id = orders.customer_id;
```

Matches customers to their orders using their IDs.

**23. What is a table alias?**

A temporary, shorter name given to a table to make queries easier to read.

Example:

```
SELECT c.name
FROM customers AS c;
```

Here, `c` represents the customers table.

**24. What is a self join?**

Joining a table to itself.

Useful when comparing or connecting records within the same table.

For example, matching employees to their managers.

```
SELECT e.name AS employee, m.name AS manager
FROM employees e
JOIN employees m ON e.manager_id = m.id;
```
## **4. Counting and aggregate functions**

**25. What does** `COUNT()` **mean?**

Counts the number of rows or non-NULL values.

Example:

```
SELECT COUNT(*)
FROM customers;
```

Counts all rows in the customers table.

**26. What is the difference between** `COUNT(*)` **and** `COUNT(column)`**?**

- `COUNT(*)` = counts all rows.
    
- `COUNT(column)` = counts all non-null values in the column.
    

**27. What does** `COUNT(DISTINCT column)` **mean?**

Counts the number of unique, non-NULL values in a column.

Example:

```
COUNT(DISTINCT country)
```

Counts how many different countries appear.

**28. What does** `SUM()` **mean?**

Adds together all the numerical values in a column.

Example:

```
SUM(sales)
```

Returns the total sales.

**29. What does** `AVG()` **mean?**

Calculates the average of numerical values in a column.

Example:

```
AVG(salary)
```

Returns the average salary, ignoring NULL values.

**30. What does** `MIN()` **mean?**

Returns the smallest value in a column.

Example:

```
MIN(price)
```

Returns the lowest price.

**31. What does** `MAX()` **mean?**

Returns the largest value in a column.

Example:

```
MAX(price)
```

Returns the highest price.

**32. What does** `ROUND()` **mean?**

Rounds a numerical value to a specified number of decimal places.

Example:

```
ROUND(AVG(price), 2)
```

Rounds the average price to two decimal places.

**33. What does** `CONCAT()` **mean?**

Combines two or more strings (pieces of text) into one.

Example:

```
CONCAT(first_name, ' ', last_name)
```

Combines first and last names into a full name.

## **5. Grouping data**

**34. What does** `GROUP BY` **mean?**

Groups rows that have the same value in a particular column.

Often used with aggregate functions such as COUNT, SUM and AVG.

Example:

```
SELECT country, COUNT(*)
FROM customers
GROUP BY country;
```

Counts how many customers belong to each country.

**35. What does** `HAVING` **mean?**

Filters groups after they have been created using GROUP BY.

Example:

```
GROUP BY country
HAVING COUNT(*) > 10
```

Only shows countries with more than 10 customers.

**36. What is the difference between** `WHERE` **and** `HAVING`**?**

- `WHERE` filters individual rows BEFORE grouping.
    
- `HAVING` filters groups AFTER grouping.

```
SELECT Country, COUNT(CustomerID) AS [Number of Customers]  
FROM Customers  
GROUP BY Country  
HAVING COUNT(CustomerID) > 5;
```
    
**37. What is the difference between** `UNION` **and** `UNION ALL`**?**

Both combine the results of two or more SELECT statements.

- `UNION` = combines results and removes duplicates.
    
- `UNION ALL` = combines results and keeps duplicates.
    
## **6. More advanced SQL structure**

**38. What is a subquery?**

A query inside another query.

Useful when you need the result of one query to help answer another.

Example:

```
SELECT *
FROM customers
WHERE age > (
    SELECT AVG(age)
    FROM customers
);
```

Returns customers older than the average customer age.

**39. What does** `WITH` **mean?**

Creates a temporary named result set called a CTE (Common Table Expression).

It makes complicated queries easier to organise and read.

Example:

```
WITH high_value AS (
    SELECT *
    FROM orders
    WHERE amount > 1000
)
SELECT *
FROM high_value;
```

**40. What is the difference between a CTE and a subquery?**

Both allow you to use one query inside another.

- A subquery is nested inside another query.
    
- A CTE is defined at the beginning using WITH and can make longer queries easier to understand.
    

**41. What does** `INSERT INTO` **mean?**

Adds new rows of data to a table.

Example:

```
INSERT INTO customers (name, age)
VALUES ('John', 25);
```

**42. What does** `UPDATE` **mean?**

Changes existing data in a table.

Example:

```
UPDATE customers
SET age = 26
WHERE name = 'John';
```

**43. What does** `DELETE` **mean?**

Deletes rows from a table.

Example:

```
DELETE FROM customers
WHERE age < 18;
```

**44. What does** `CREATE TABLE` **mean?**

Creates a new table in a database, including its columns and data types.

**45. What does** `DROP TABLE` **mean?**

Deletes an entire table, including its structure and data.

## **7. Database concepts and keys**

**46. What is a PRIMARY KEY?**

A column (or combination of columns) that uniquely identifies every row in a table.

A primary key cannot contain NULL values or duplicate values.

**47. What is a FOREIGN KEY?**

A column (or combination of columns) that references a key in another table.

It creates a relationship between tables.

**48. What is a composite primary key?**

A primary key made up of two or more columns working together to uniquely identify a row.

**49. What does UNIQUE mean?**

A constraint that ensures values in a column (or combination of columns) are not duplicated.

**50. What does NOT NULL mean?**

A constraint that prevents a column from containing NULL values.

**51. What is an index?**

A database structure that helps SQL find rows more quickly, similar to an index in a book.

It can improve searching but requires storage and can slow down data changes.

**52. What is a data type?**

Defines what kind of data a column can store.

Common examples:

- `INT` = whole numbers.
    
- `VARCHAR` = text.
    
- `DATE` = dates.
    
- `DECIMAL` = precise decimal numbers.
    
- `BOOLEAN` = true or false.
    

## **8. Quick reference: SQL keywords**

|Keyword|Meaning|
|---|---|
|SELECT|Choose columns|
|FROM|Choose a table|
|DISTINCT|Remove duplicates|
|WHERE|Filter rows|
|AND|Both conditions|
|OR|Either condition|
|IN|Match a list|
|NOT IN|Exclude a list|
|LIKE|Match a text pattern|
|BETWEEN|Filter a range|
|IS NULL|Check for missing values|
|ORDER BY|Sort results|
|ASC|Ascending order|
|DESC|Descending order|
|LIMIT|Restrict number of rows|
|OFFSET|Skip rows|
|JOIN|Combine tables|
|ON|Define matching conditions|
|GROUP BY|Group rows|
|HAVING|Filter groups|
|AS|Rename temporarily|
|WITH|Create a CTE|

