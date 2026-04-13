1. Inserting Data
When inserting, you can specify exactly which columns you are filling. If a column is omitted, the database will attempt to insert a NULL or a DEFAULT value.

Standard Insertion
-- Inserting a complete record
INSERT INTO Employees (EmployeeID, FirstName, LastName, Department, Salary)
VALUES (101, 'Jane', 'Doe', 'Engineering', 85000);

-- Inserting multiple rows at once (Efficient)
INSERT INTO Employees (EmployeeID, FirstName, LastName, Department, Salary)
VALUES 
    (102, 'John', 'Smith', 'Marketing', 62000),
    (103, 'Alice', 'Webb', 'Sales', NULL);
    Handling Nulls and Defaults
Explicit NULL: Used when data is currently unknown (e.g., Alice's salary above).

Default Values: If a column has a default (like a JoiningDate set to CURRENT_TIMESTAMP), you simply omit that column from your INSERT statement.

2. Updating Data
The UPDATE statement modifies existing records. Crucial Rule: Always use a WHERE clause unless you intend to change every single row in the table.

Basic Update

-- Updating a single record using a Primary Key
UPDATE Employees
SET Salary = 90000
WHERE EmployeeID = 101;

Handling Nulls in Updates
To fill in a missing value, you look for rows where the column IS NULL. Note that you cannot use = NULL because NULL represents an unknown state, not a value.

-- Providing a salary for those who don't have one
UPDATE Employees
SET Salary = 50000
WHERE Salary IS NULL;

3. Deleting Data
DELETE removes rows permanently. Like updat-- Remove a specific employee
DELETE FROM Employees
WHERE EmployeeID = 102;

-- Remove all employees in a specific department
DELETE FROM Employees
WHERE Department = 'Sales';es, the WHERE clause is your safety net.

Best Practices for Data Integrity
WHERE Clause                      Always double-check your WHERE condition with a SELECT statement first to see exactly which                                      rows will be affected.
NULL vs Empty String              A NULL is the absence of data. An empty string '' is a value (text with zero length). Use NULL                                   for missing data.
Constraints                       If a column is defined as NOT NULL, the database will reject any INSERT or UPDATE that tries                                     to leave it empty.

-- 1. Setup (Optional)
-- CREATE TABLE ...

-- 2. Data Insertion
INSERT INTO Users (Username, Email, Status) VALUES ('DevGuru', 'dev@example.com', 'Active');
INSERT INTO Users (Username, Email, Status) VALUES ('Tester', NULL, 'Pending');

-- 3. Data Maintenance
UPDATE Users SET Status = 'Active' WHERE Status IS NULL;

-- 4. Data Cleanup
DELETE FROM Users WHERE Status = 'Inactive';


