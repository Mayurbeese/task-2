# task-2
1.Use INSERT INTO for adding rows  2.Handle missing values using NULL or default  3.Use UPDATE and DELETE with WHERE conditions  Outcome:  A populated database with clean and consistent data.

-- Create table with default values and allowing NULLs
CREATE TABLE Products (
    ProductID INTEGER PRIMARY KEY,
    ProductName TEXT NOT NULL,
    Category TEXT DEFAULT 'Misc',
    Price REAL,
    Stock INTEGER DEFAULT 0
);

-- Insert rows using INSERT INTO
-- Handling missing values using NULL or DEFAULT
INSERT INTO Products (ProductID, ProductName, Category, Price, Stock)
VALUES
(1, 'Laptop', 'Electronics', 75000, 10),
(2, 'Mouse', NULL, 500, 50),           -- Category will be updated later
(3, 'Chair', 'Furniture', NULL, 20),   -- Price is NULL (will update)
(4, 'Notebook', 'Stationery', 50, NULL), -- Stock is NULL
(5, 'Pen', NULL, NULL, NULL);          -- Multiple NULLs

-- UPDATE: Set default category where NULL
UPDATE Products
SET Category = 'General'
WHERE Category IS NULL;

-- UPDATE: Set Price = 100 where NULL
UPDATE Products
SET Price = 100
WHERE Price IS NULL;

-- UPDATE: Set Stock = 5 where NULL
UPDATE Products
SET Stock = 5
WHERE Stock IS NULL;

-- DELETE: Remove products with price less than 60
DELETE FROM Products
WHERE Price < 60;

-- Final SELECT to check clean and consistent data
SELECT * FROM Products;
