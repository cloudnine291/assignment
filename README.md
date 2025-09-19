
-- Assignment: Database Design and Normalization
-- ------------------------------------------------
-- Question 1: Achieving 1NF
-- ------------------------------------------------
-- Original table (ProductDetail) has repeating groups in the Products column.
-- We need to separate each product into its own row.

-- 1NF Transformation
CREATE TABLE ProductDetail_1NF (
    OrderID INT,
    CustomerName VARCHAR(100),
    Product VARCHAR(100)
);

INSERT INTO ProductDetail_1NF (OrderID, CustomerName, Product) VALUES
(101, 'John Doe', 'Laptop'),
(101, 'John Doe', 'Mouse'),
(102, 'Jane Smith', 'Tablet'),
(102, 'Jane Smith', 'Keyboard'),
(102, 'Jane Smith', 'Mouse'),
(103, 'Emily Clark', 'Phone');

-- Now each row has only one product, satisfying 1NF.


-- ------------------------------------------------
-- Question 2: Achieving 2NF
-- ------------------------------------------------
-- The table OrderDetails_1NF is in 1NF but not in 2NF.
-- Issue: CustomerName depends only on OrderID (partial dependency).
-- Solution: Split into two tables: Orders and OrderProducts.

-- Table 1: Orders (stores OrderID and CustomerName)
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerName VARCHAR(100)
);

INSERT INTO Orders (OrderID, CustomerName) VALUES
(101, 'John Doe'),
(102, 'Jane Smith'),
(103, 'Emily Clark');

-- Table 2: OrderProducts (stores the product details per order)
CREATE TABLE OrderProducts (
    OrderID INT,
    Product VARCHAR(100),
    Quantity INT,
    PRIMARY KEY (OrderID, Product),
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
);

INSERT INTO OrderProducts (OrderID, Product, Quantity) VALUES
(101, 'Laptop', 2),
(101, 'Mouse', 1),
(102, 'Tablet', 3),
(102, 'Keyboard', 1),
(102, 'Mouse', 2),
(103, 'Phone', 1);

-- Now all non-key attributes fully depend on the primary key.
-- Partial dependency removed, satisfying 2NF.
