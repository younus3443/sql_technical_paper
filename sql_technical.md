# SQL Technical Paper


## 1. ACID Properties
ACID ensures reliable transaction processing.

### Atomicity

A transaction must execute as a single, indivisible unit.

#### Example: Money transfer

    BEGIN;
    UPDATE accounts SET balance = balance - 500 WHERE id = 1;
    UPDATE accounts SET balance = balance + 500 WHERE id = 2;
    COMMIT;

If the second update fails, the entire transaction rolls back.

### Consistency

A transaction must leave the database in a valid state.

#### Example:
 If a column must always be positive, any invalid update fails

        UPDATE accounts SET balance = -100 WHERE id = 5; -- Fails due to constraint

### Isolation

Concurrent transactions should not affect each other.

#### Example: 
Two users booking the last ticket should not get duplicate bookings.

### Durability

Once committed, changes stay even after power loss or crash.

## 2.CAP Theorem

Distributed systems must choose any two of the following three:

### Consistency

Every read receives the most recent and correct data, regardless of which node is queried.

👉 All nodes return the same up-to-date value.

**Example:**

If you write balance = 500 on Node A,
a read from Node B must also return 500 immediately.

### Availability

Every request receives a non-error response, even if some nodes are down.

👉 The system always responds, even if it is with older (stale) data.

**Example:**

If a node is down, another node must still handle read/write requests.

Every request gets a response—even if outdated.

### Partition Tolerance

The system continues to operate even if network communication fails between nodes.

👉 The database must still work during network splits.

**Example:** 

Node A cannot communicate with Node B,
but both must still work independently.

The system functions even when network communication between nodes fails.

Examples of Combinations

    Model	Databases	           Description
    CP	MongoDB, HBase	           Gives up availability during partitions
    AP	Cassandra, DynamoDB	   Returns stale data but remains available
    CA	Single-node systems only   Cannot exist in real distributed environments

## 3. SQL Joins

Joins help combine data from multiple tables.

    Sample Tables

    employees

    id	name	dept_id
    1	Alice	10
    2	Bob	20

    departments

    id	dept_name
    10	HR
    20	Finance
    30	Admin

**Inner Join**

Returns only matching rows from both tables.

    SELECT e.name, d.dept_name
    FROM employees e
    INNER JOIN departments d ON e.dept_id = d.id;

Result includes only matching dept_id values.

**Left Join**

* All rows from the left table

* Matching rows from the right table

* NULL where match is not found

        SELECT e.name, d.dept_name
        FROM employees e
        LEFT JOIN departments d ON e.dept_id = d.id;

Returns all employees even if no matching department.

**Right join**

* All rows from the right table

* Matching from the left

* NULL where no match

        SELECT s.name, m.marks
        FROM students s
        RIGHT JOIN marks m
        ON s.student_id = m.student_id;


**Full Join**

Returns all rows from both tables with missing values filled as NULL.

    SELECT s.name, m.marks
    FROM students s
    FULL OUTER JOIN marks m
    ON s.student_id = m.student_id;


**Cross Join**

Cartesian product of both tables (every row of table A × every row of table B).

    SELECT *
    FROM A
    CROSS JOIN B;


**Self Join Example**

Find each employee’s manager.

    SELECT e.name AS employee, m.name AS manager
    FROM employees e
    JOIN employees m ON e.manager_id = m.id;

## 4. Aggregations and Filters

Aggregation performs calculations on row groups.



**1. COUNT() – Count Rows**

Counts rows, including duplicates.

    SELECT COUNT(*) FROM employees;

Count only non-null emails:

    SELECT COUNT(email) FROM employees;


**SUM() — Add Values**

    SELECT SUM(salary) FROM employees;

**AVG() — Average**

    SELECT AVG(age) FROM users;

**MIN() — Minimum Value**

    SELECT MIN(price) FROM products;

**MAX() — Maximum Value**

    SELECT MAX(salary) FROM employees;

**GROUP BY**

    SELECT department, COUNT(*)  
    FROM employees  
    GROUP BY department;

**WHERE**

    SELECT department, COUNT(*)  
    FROM employees  
    WHERE active = TRUE  
    GROUP BY department;

**HAVING**

    SELECT department, COUNT(*) AS total  
    FROM employees  
    GROUP BY department  
    HAVING COUNT(*) > 10;





**Example: Count employees per department**
  
    SELECT dept_id, COUNT(*) AS total_employees
    FROM employees
    GROUP BY dept_id;

**WHERE vs HAVING**

    SELECT dept_id, AVG(salary)
    FROM employees
    WHERE active = TRUE
    GROUP BY dept_id
    HAVING AVG(salary) > 50000; -- filter after aggregation


## 5. Normalization

Normalization removes duplication and ensures data integrity.

**1NF Example**

Bad (not atomic):

    id	phones
    1	"123,456"

Good (1NF):

    id	phone
    1	123
    1	456

**2NF Example**

Remove partial dependencies.

**3NF Example**

Bad 

    (transitive dependency): | emp_id | dept_id | dept_name |

Good:

* employees(emp_id, dept_id)

* departments(dept_id, dept_name)

## 6. Indexes

Indexes accelerate queries but slow writes.

**Create Index**

    CREATE INDEX idx_users_email ON users(email);

### Use Case for Each Index Type

**B-Tree** → general purpose (default)

**Hash Index** → equality checks (=)

**Bitmap Index** → columns with few unique values

**Full-text Index** → search paragraphs or sentences

### Explain Query Performance

    EXPLAIN SELECT * FROM users WHERE email = 'test@example.com';

Shows whether index is being used.

## 7. Transactions

Ensure reliability in multi-step operations.

**Example with Rollback**

    BEGIN;
    UPDATE stock SET qty = qty - 1 WHERE item_id = 50;
    UPDATE orders SET status = 'PAID' WHERE id = 100;
    -- Error occurs here
    ROLLBACK;

## 8. Locking Mechanisms

Locks prevent data corruption during concurrent writes.

**Shared Lock Example**

    SELECT * FROM products FOR SHARE;

Allows other transactions to read but not write.

**Exclusive Lock Example**

    SELECT * FROM products FOR UPDATE;

Prevents other transactions from reading or writing.

### Deadlock Example Scenario

* Transaction A locks row 1

* Transaction B locks row 2

* A waits for 2; B waits for 1 → deadlock

Databases automatically detect and kill one transaction.


## 9. Isolation Levels with Examples

Database Isolation Levels determine how transactions interact when running at the same time.
They control what one transaction is allowed to see from another transaction that has not yet committed.

Isolation levels define protection against issues like:

* Dirty Reads – reading uncommitted data

* Non-repeatable Reads – same query returns different results inside one transaction

* Phantom Reads – new rows appear when running the same query again

The SQL standard defines four isolation levels:

**1. Read Uncommitted (Dirty reads allowed)**

Transaction A (uncommitted):

    UPDATE accounts SET balance = 0 WHERE id = 1;

Transaction B:

    SELECT balance FROM accounts WHERE id = 1; -- Reads 0
**2. Read Committed**

Each query sees only committed data.

**3. Repeatable Read**

Prevents non-repeatable reads:

Querying same row twice returns same result

**4. Serializable**

Strictest level; transactions run as if sequential.

## 10. Triggers

A Trigger is a database object that automatically executes a block of SQL code when a specific event happens on a table or view.

Triggers automate actions based on database events.

**Purpose of Triggers**

Triggers are used for:

* Automatically updating timestamp fields

* Enforcing business rules

* Maintaining audit logs

* Preventing invalid data

* Cascading changes

**Example: Auto-update timestamp**

    CREATE TRIGGER update_timestamp
    BEFORE UPDATE ON users
    FOR EACH ROW
    EXECUTE FUNCTION set_updated_timestamp();


**Example: Log deleted rows**

    CREATE TRIGGER log_delete
    AFTER DELETE ON orders
    FOR EACH ROW
    INSERT INTO deleted_orders_log(order_id, deleted_at)
    VALUES (OLD.id, NOW());