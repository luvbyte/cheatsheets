# 📊 SQL Query Cheatsheet

SQL (Structured Query Language) is the standard language for managing and manipulating data in relational database systems.

---

## 🚀 Basic Queries

| Command | Description | Example |
|---------|-------------|---------|
| `SELECT` | Retrieve data from database | `SELECT * FROM users;` |
| `SELECT DISTINCT` | Retrieve unique values | `SELECT DISTINCT city FROM users;` |
| `WHERE` | Filter records | `SELECT * FROM users WHERE age > 25;` |
| `AND/OR` | Combine conditions | `SELECT * FROM users WHERE age > 25 AND city = 'NYC';` |
| `ORDER BY` | Sort results | `SELECT * FROM users ORDER BY last_name ASC;` |
| `LIMIT` | Limit number of results | `SELECT * FROM users LIMIT 10;` |
| `OFFSET` | Skip number of results | `SELECT * FROM users LIMIT 10 OFFSET 20;` |

---

## 📋 Data Manipulation

| Command | Description | Example |
|---------|-------------|---------|
| `INSERT INTO` | Add new records | `INSERT INTO users (name, email) VALUES ('John', 'john@email.com');` |
| `UPDATE` | Modify existing records | `UPDATE users SET email = 'new@email.com' WHERE id = 1;` |
| `DELETE` | Remove records | `DELETE FROM users WHERE id = 1;` |
| `INSERT INTO ... SELECT` | Copy data from another table | `INSERT INTO archive SELECT * FROM users WHERE active = 0;` |

---

## 🔗 Joins & Relations

| Join Type | Description | Example |
|-----------|-------------|---------|
| `INNER JOIN` | Returns matching records from both tables | `SELECT u.name, o.product FROM users u INNER JOIN orders o ON u.id = o.user_id;` |
| `LEFT JOIN` | Returns all records from left table, matching from right | `SELECT u.name, o.product FROM users u LEFT JOIN orders o ON u.id = o.user_id;` |
| `RIGHT JOIN` | Returns all records from right table, matching from left | `SELECT u.name, o.product FROM users u RIGHT JOIN orders o ON u.id = o.user_id;` |
| `FULL OUTER JOIN` | Returns all records when there's a match | `SELECT u.name, o.product FROM users u FULL OUTER JOIN orders o ON u.id = o.user_id;` |
| `CROSS JOIN` | Cartesian product of tables | `SELECT u.name, p.name FROM users u CROSS JOIN products p;` |
| `SELF JOIN` | Join table with itself | `SELECT e1.name, e2.name AS manager FROM employees e1 LEFT JOIN employees e2 ON e1.manager_id = e2.id;` |

---

## 📈 Aggregations

| Function | Description | Example |
|----------|-------------|---------|
| `COUNT()` | Count number of rows | `SELECT COUNT(*) FROM users;` |
| `SUM()` | Sum of values | `SELECT SUM(price) FROM products;` |
| `AVG()` | Average of values | `SELECT AVG(price) FROM products;` |
| `MAX()` | Maximum value | `SELECT MAX(price) FROM products;` |
| `MIN()` | Minimum value | `SELECT MIN(price) FROM products;` |
| `GROUP BY` | Group rows that have same values | `SELECT city, COUNT(*) FROM users GROUP BY city;` |
| `HAVING` | Filter groups | `SELECT city, COUNT(*) FROM users GROUP BY city HAVING COUNT(*) > 5;` |

---

## 🏗️ Database Design

### Create Tables

```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    total DECIMAL(10,2),
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### Constraints

| Constraint | Description | Example |
|------------|-------------|---------|
| `PRIMARY KEY` | Unique identifier for rows | `id INT PRIMARY KEY` |
| `FOREIGN KEY` | References another table | `user_id INT REFERENCES users(id)` |
| `UNIQUE` | All values must be unique | `email VARCHAR(100) UNIQUE` |
| `NOT NULL` | Cannot be empty | `name VARCHAR(50) NOT NULL` |
| `DEFAULT` | Default value if not specified | `status VARCHAR(20) DEFAULT 'active'` |
| `CHECK` | Validate values | `age INT CHECK (age >= 18)` |

---

## 💡 Advanced Features

### Subqueries

```sql
-- Subquery in WHERE clause
SELECT * FROM users WHERE id IN (SELECT user_id FROM orders WHERE total > 1000);

-- Subquery in SELECT clause
SELECT name, (SELECT COUNT(*) FROM orders WHERE user_id = u.id) AS order_count
FROM users u;

-- Subquery in FROM clause
SELECT city, user_count FROM
    (SELECT city, COUNT(*) as user_count FROM users GROUP BY city) AS city_stats
WHERE user_count > 10;
```

### Window Functions

```sql
-- ROW_NUMBER()
SELECT name, salary, ROW_NUMBER() OVER (ORDER BY salary DESC) as rank
FROM employees;

-- RANK()
SELECT name, department, salary, RANK() OVER (PARTITION BY department ORDER BY salary DESC) as dept_rank
FROM employees;

-- SUM() OVER()
SELECT name, salary, SUM(salary) OVER (ORDER BY hire_date) as cumulative_salary
FROM employees;
```

### Common Table Expressions (CTE)

```sql
WITH active_users AS (
    SELECT * FROM users WHERE last_login > DATE_SUB(NOW(), INTERVAL 30 DAY)
),
recent_orders AS (
    SELECT * FROM orders WHERE order_date > DATE_SUB(NOW(), INTERVAL 7 DAY)
)
SELECT u.name, COUNT(o.id) as recent_order_count
FROM active_users u
LEFT JOIN recent_orders o ON u.id = o.user_id
GROUP BY u.id, u.name;
```

---

## ⚡ Performance Tips

| Optimization | Description | Example |
|--------------|-------------|---------|
| `INDEX` | Speed up data retrieval | `CREATE INDEX idx_email ON users(email);` |
| `EXPLAIN` | Analyze query execution | `EXPLAIN SELECT * FROM users WHERE email = 'test@email.com';` |
| `LIMIT` | Reduce result set size | `SELECT * FROM large_table LIMIT 1000;` |
| `Avoid SELECT *` | Select only needed columns | `SELECT id, name FROM users;` |
| `Use appropriate data types` | Optimize storage | `INT` vs `BIGINT`, `VARCHAR` vs `TEXT` |
| `Batch operations` | Process multiple rows at once | `INSERT INTO table VALUES (1,'a'), (2,'b'), (3,'c');` |

---

## 📚 Resources

| Resource | Description |
|----------|-------------|
| [SQL in 100 Seconds – Fireship](https://www.youtube.com/watch?v=FR4QIeZaPeM) | Quick SQL introduction by Fireship |
| [SQL Tutorial – W3Schools](https://www.w3schools.com/sql/) | Comprehensive SQL tutorial with examples |
| [Mode SQL Tutorial](https://mode.com/sql-tutorial/) | Free SQL tutorial for data analysis |
| [SQLBolt](https://sqlbolt.com/) | Interactive SQL lessons |
| [SQL Fiddle](http://sqlfiddle.com/) | Test SQL queries online |
| [PostgreSQL Documentation](https://www.postgresql.org/docs/) | Comprehensive PostgreSQL docs |
| [MySQL Reference](https://dev.mysql.com/doc/) | Official MySQL documentation |
| [LeetCode SQL Problems](https://leetcode.com/problemset/database/) | Practice SQL problems |
| [SQL Style Guide](https://www.sqlstyle.guide/) | SQL formatting conventions |

---