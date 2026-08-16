# SQL Server Practical Interview প্রশ্ন ও বাংলা উত্তর

এই গাইডটি Software Engineer, Backend Developer, .NET Developer, MIS/ERP Developer এবং Database-related চাকরির practical interview প্রস্তুতির জন্য তৈরি। প্রশ্নগুলো সহজ থেকে advanced ক্রমে সাজানো হয়েছে।

> উদাহরণগুলো Microsoft SQL Server বা T-SQL অনুযায়ী লেখা। Production database-এ `UPDATE`, `DELETE` বা schema পরিবর্তন করার আগে backup, transaction এবং যাচাই করা আবশ্যক।

---

## ১. Sample Database Schema

নিচের table-গুলো ব্যবহার করে পরবর্তী সব query অনুশীলন করা যাবে।

```sql
CREATE TABLE Department (
    DeptId       INT PRIMARY KEY,
    DeptName     VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Employee (
    EmpId        INT PRIMARY KEY,
    EmpName      VARCHAR(100) NOT NULL,
    DeptId       INT NULL,
    Salary       DECIMAL(12, 2) NOT NULL CHECK (Salary >= 0),
    ManagerId    INT NULL,
    JoinDate     DATE NOT NULL,
    Email        VARCHAR(150) NULL,
    IsActive     BIT NOT NULL DEFAULT 1,
    CONSTRAINT FK_Employee_Department
        FOREIGN KEY (DeptId) REFERENCES Department(DeptId),
    CONSTRAINT FK_Employee_Manager
        FOREIGN KEY (ManagerId) REFERENCES Employee(EmpId)
);

CREATE TABLE Supplier (
    SupplierId   INT PRIMARY KEY,
    SupplierName VARCHAR(100) NOT NULL,
    Phone        VARCHAR(30) NULL
);

CREATE TABLE Product (
    ProductId    INT PRIMARY KEY,
    ProductName  VARCHAR(100) NOT NULL,
    SupplierId   INT NULL,
    UnitPrice    DECIMAL(12, 2) NOT NULL CHECK (UnitPrice >= 0),
    StockQty     INT NOT NULL DEFAULT 0 CHECK (StockQty >= 0),
    ReorderLevel INT NOT NULL DEFAULT 0 CHECK (ReorderLevel >= 0),
    IsActive     BIT NOT NULL DEFAULT 1,
    CONSTRAINT FK_Product_Supplier
        FOREIGN KEY (SupplierId) REFERENCES Supplier(SupplierId)
);

CREATE TABLE Customer (
    CustomerId   INT PRIMARY KEY,
    CustomerName VARCHAR(100) NOT NULL,
    City         VARCHAR(50) NULL,
    Email        VARCHAR(150) NULL
);

CREATE TABLE SalesOrder (
    OrderId      INT PRIMARY KEY,
    CustomerId   INT NOT NULL,
    OrderDate    DATE NOT NULL,
    Status       VARCHAR(20) NOT NULL,
    CreatedBy    INT NULL,
    CONSTRAINT FK_SalesOrder_Customer
        FOREIGN KEY (CustomerId) REFERENCES Customer(CustomerId),
    CONSTRAINT FK_SalesOrder_Employee
        FOREIGN KEY (CreatedBy) REFERENCES Employee(EmpId),
    CONSTRAINT CK_SalesOrder_Status
        CHECK (Status IN ('Pending', 'Approved', 'Delivered', 'Cancelled'))
);

CREATE TABLE SalesOrderItem (
    OrderItemId  INT PRIMARY KEY,
    OrderId      INT NOT NULL,
    ProductId    INT NOT NULL,
    Qty          INT NOT NULL CHECK (Qty > 0),
    UnitPrice    DECIMAL(12, 2) NOT NULL CHECK (UnitPrice >= 0),
    Discount     DECIMAL(12, 2) NOT NULL DEFAULT 0 CHECK (Discount >= 0),
    CONSTRAINT FK_OrderItem_Order
        FOREIGN KEY (OrderId) REFERENCES SalesOrder(OrderId),
    CONSTRAINT FK_OrderItem_Product
        FOREIGN KEY (ProductId) REFERENCES Product(ProductId)
);

CREATE TABLE SalesTransaction (
    TxnId        INT PRIMARY KEY,
    ProductId    INT NOT NULL,
    TxnDate      DATE NOT NULL,
    Qty          INT NOT NULL CHECK (Qty > 0),
    Amount       DECIMAL(12, 2) NOT NULL CHECK (Amount >= 0),
    CONSTRAINT FK_Transaction_Product
        FOREIGN KEY (ProductId) REFERENCES Product(ProductId)
);

CREATE TABLE Attendance (
    AttendanceId INT PRIMARY KEY,
    EmpId        INT NOT NULL,
    WorkDate     DATE NOT NULL,
    CheckIn      TIME NULL,
    CheckOut     TIME NULL,
    CONSTRAINT FK_Attendance_Employee
        FOREIGN KEY (EmpId) REFERENCES Employee(EmpId),
    CONSTRAINT UQ_Attendance_EmployeeDate UNIQUE (EmpId, WorkDate)
);

CREATE TABLE SalaryHistory (
    SalaryHistoryId INT PRIMARY KEY,
    EmpId           INT NOT NULL,
    OldSalary       DECIMAL(12, 2) NOT NULL,
    NewSalary       DECIMAL(12, 2) NOT NULL,
    EffectiveDate   DATE NOT NULL,
    CONSTRAINT FK_SalaryHistory_Employee
        FOREIGN KEY (EmpId) REFERENCES Employee(EmpId)
);
```

### গুরুত্বপূর্ণ schema observation

- `ManagerId` একই `Employee` table-এর `EmpId` reference করে; এটি self-referencing foreign key।
- Order header ও item আলাদা রাখায় একটি order-এ একাধিক product রাখা যায়।
- `SalesOrderItem.UnitPrice` রাখা হয়েছে, কারণ ভবিষ্যতে product price পরিবর্তন হলেও পুরোনো order-এর price অপরিবর্তিত থাকা দরকার।
- `CHECK`, `UNIQUE`, `DEFAULT` এবং foreign key database level-এ data integrity রক্ষা করে।

---

# অংশ A: Basic SELECT, Filter ও Aggregate

## প্রশ্ন ১: সব active employee দেখান

```sql
SELECT EmpId, EmpName, DeptId, Salary, JoinDate
FROM Employee
WHERE IsActive = 1;
```

**ব্যাখ্যা:** `BIT` column-এ SQL Server সাধারণত `1` দিয়ে true এবং `0` দিয়ে false প্রকাশ করে।

## প্রশ্ন ২: ৫০,০০০ টাকার বেশি salary পাওয়া employee দেখান

```sql
SELECT EmpName, Salary
FROM Employee
WHERE Salary > 50000
ORDER BY Salary DESC;
```

## প্রশ্ন ৩: ২০২৫ সালে join করা employee দেখান

```sql
SELECT EmpId, EmpName, JoinDate
FROM Employee
WHERE JoinDate >= '20250101'
  AND JoinDate <  '20260101';
```

**ব্যাখ্যা:** `YEAR(JoinDate) = 2025`-ও কাজ করবে, কিন্তু column-এর ওপর function না বসিয়ে range ব্যবহার করলে index seek হওয়ার সম্ভাবনা বেশি।

## প্রশ্ন ৪: প্রতি department-এ employee সংখ্যা বের করুন

```sql
SELECT
    d.DeptId,
    d.DeptName,
    COUNT(e.EmpId) AS TotalEmployee
FROM Department AS d
LEFT JOIN Employee AS e
    ON e.DeptId = d.DeptId
GROUP BY d.DeptId, d.DeptName
ORDER BY d.DeptName;
```

**ব্যাখ্যা:** Employee না থাকা department-ও দেখাতে `LEFT JOIN` ব্যবহার করা হয়েছে। `COUNT(e.EmpId)` match না থাকলে ০ দেয়; `COUNT(*)` দিলে সেই department-এর জন্য ১ দেখাতে পারত।

## প্রশ্ন ৫: প্রতি department-এর মোট ও গড় salary বের করুন

```sql
SELECT
    d.DeptName,
    COUNT(e.EmpId) AS TotalEmployee,
    COALESCE(SUM(e.Salary), 0) AS TotalSalary,
    COALESCE(AVG(e.Salary), 0) AS AverageSalary
FROM Department AS d
LEFT JOIN Employee AS e
    ON e.DeptId = d.DeptId
GROUP BY d.DeptName;
```

## প্রশ্ন ৬: যেসব department-এ ৫ জনের বেশি employee আছে

```sql
SELECT
    d.DeptName,
    COUNT(e.EmpId) AS TotalEmployee
FROM Department AS d
JOIN Employee AS e
    ON e.DeptId = d.DeptId
GROUP BY d.DeptName
HAVING COUNT(e.EmpId) > 5;
```

**ব্যাখ্যা:** `WHERE` grouping-এর আগে row filter করে; `HAVING` grouping-এর পরে aggregate result filter করে।

## প্রশ্ন ৭: Reorder level-এর নিচে থাকা product দেখান

```sql
SELECT ProductId, ProductName, StockQty, ReorderLevel
FROM Product
WHERE StockQty < ReorderLevel
ORDER BY StockQty;
```

## প্রশ্ন ৮: Stock status-সহ product দেখান

```sql
SELECT
    ProductName,
    StockQty,
    ReorderLevel,
    CASE
        WHEN StockQty = 0 THEN 'Out of Stock'
        WHEN StockQty < ReorderLevel THEN 'Reorder Required'
        ELSE 'Available'
    END AS StockStatus
FROM Product;
```

## প্রশ্ন ৯: Product name-এ “Thread” থাকা product খুঁজুন

```sql
SELECT ProductId, ProductName
FROM Product
WHERE ProductName LIKE '%Thread%';
```

## প্রশ্ন ১০: সর্বনিম্ন, সর্বোচ্চ ও গড় product price বের করুন

```sql
SELECT
    MIN(UnitPrice) AS MinimumPrice,
    MAX(UnitPrice) AS MaximumPrice,
    AVG(UnitPrice) AS AveragePrice
FROM Product
WHERE IsActive = 1;
```

---

# অংশ B: JOIN ও Relationship

## প্রশ্ন ১১: Employee-এর সঙ্গে department name দেখান

```sql
SELECT
    e.EmpId,
    e.EmpName,
    d.DeptName,
    e.Salary
FROM Employee AS e
LEFT JOIN Department AS d
    ON d.DeptId = e.DeptId;
```

## প্রশ্ন ১২: Manager-employee hierarchy দেখান

```sql
SELECT
    e.EmpName AS Employee,
    COALESCE(m.EmpName, 'No Manager') AS Manager
FROM Employee AS e
LEFT JOIN Employee AS m
    ON m.EmpId = e.ManagerId
ORDER BY Manager, Employee;
```

**ব্যাখ্যা:** একই table দুইবার ব্যবহার করায় এটি self join। `e` employee এবং `m` manager-কে বোঝাচ্ছে।

## প্রশ্ন ১৩: প্রতিটি manager-এর অধীনে কতজন employee আছে

```sql
SELECT
    m.EmpId AS ManagerId,
    m.EmpName AS ManagerName,
    COUNT(e.EmpId) AS DirectReportCount
FROM Employee AS m
JOIN Employee AS e
    ON e.ManagerId = m.EmpId
GROUP BY m.EmpId, m.EmpName
ORDER BY DirectReportCount DESC;
```

## প্রশ্ন ১৪: কোনো order না করা customer দেখান

```sql
SELECT c.CustomerId, c.CustomerName
FROM Customer AS c
LEFT JOIN SalesOrder AS so
    ON so.CustomerId = c.CustomerId
WHERE so.OrderId IS NULL;
```

**বিকল্প উত্তর:**

```sql
SELECT c.CustomerId, c.CustomerName
FROM Customer AS c
WHERE NOT EXISTS (
    SELECT 1
    FROM SalesOrder AS so
    WHERE so.CustomerId = c.CustomerId
);
```

**ব্যাখ্যা:** Existence check-এর ক্ষেত্রে `NOT EXISTS` সাধারণত পরিষ্কার এবং `NULL`-সংক্রান্ত সমস্যামুক্ত।

## প্রশ্ন ১৫: কখনো বিক্রি হয়নি এমন product দেখান

```sql
SELECT p.ProductId, p.ProductName
FROM Product AS p
WHERE NOT EXISTS (
    SELECT 1
    FROM SalesOrderItem AS oi
    WHERE oi.ProductId = p.ProductId
);
```

## প্রশ্ন ১৬: Order-এর total amount বের করুন

```sql
SELECT
    so.OrderId,
    so.OrderDate,
    c.CustomerName,
    SUM((oi.Qty * oi.UnitPrice) - oi.Discount) AS OrderTotal
FROM SalesOrder AS so
JOIN Customer AS c
    ON c.CustomerId = so.CustomerId
JOIN SalesOrderItem AS oi
    ON oi.OrderId = so.OrderId
GROUP BY so.OrderId, so.OrderDate, c.CustomerName;
```

## প্রশ্ন ১৭: Customer অনুযায়ী lifetime sales বের করুন

```sql
SELECT
    c.CustomerId,
    c.CustomerName,
    COALESCE(SUM((oi.Qty * oi.UnitPrice) - oi.Discount), 0) AS LifetimeSales
FROM Customer AS c
LEFT JOIN SalesOrder AS so
    ON so.CustomerId = c.CustomerId
   AND so.Status <> 'Cancelled'
LEFT JOIN SalesOrderItem AS oi
    ON oi.OrderId = so.OrderId
GROUP BY c.CustomerId, c.CustomerName
ORDER BY LifetimeSales DESC;
```

**ব্যাখ্যা:** Cancelled order বাদ দেওয়ার condition `ON` clause-এ রাখা হয়েছে। এটি `WHERE`-এ রাখলে order না থাকা customer বাদ পড়ে যেতে পারত।

## প্রশ্ন ১৮: Supplier-সহ product list এবং unsupplied product-ও দেখান

```sql
SELECT
    p.ProductName,
    COALESCE(s.SupplierName, 'Supplier Not Assigned') AS SupplierName
FROM Product AS p
LEFT JOIN Supplier AS s
    ON s.SupplierId = p.SupplierId;
```

---

# অংশ C: Subquery, CTE ও Duplicate

## প্রশ্ন ১৯: Company average-এর বেশি salary পাওয়া employee দেখান

```sql
SELECT EmpId, EmpName, Salary
FROM Employee
WHERE Salary > (
    SELECT AVG(Salary)
    FROM Employee
)
ORDER BY Salary DESC;
```

## প্রশ্ন ২০: নিজ department-এর average salary-এর বেশি পাওয়া employee দেখান

```sql
SELECT e.EmpId, e.EmpName, e.DeptId, e.Salary
FROM Employee AS e
WHERE e.Salary > (
    SELECT AVG(e2.Salary)
    FROM Employee AS e2
    WHERE e2.DeptId = e.DeptId
);
```

**ব্যাখ্যা:** Inner query বাইরের row-এর `DeptId` ব্যবহার করছে, তাই এটি correlated subquery।

## প্রশ্ন ২১: ProductName-এর ভিত্তিতে duplicate record খুঁজুন

```sql
SELECT ProductName, COUNT(*) AS DuplicateCount
FROM Product
GROUP BY ProductName
HAVING COUNT(*) > 1;
```

## প্রশ্ন ২২: Duplicate row-গুলোর বিস্তারিত দেখান

```sql
WITH DuplicateProduct AS (
    SELECT
        p.*,
        ROW_NUMBER() OVER (
            PARTITION BY ProductName
            ORDER BY ProductId
        ) AS RowNumber
    FROM Product AS p
)
SELECT *
FROM DuplicateProduct
WHERE RowNumber > 1;
```

## প্রশ্ন ২৩: প্রথম record রেখে duplicate delete করুন

```sql
BEGIN TRANSACTION;

WITH DuplicateProduct AS (
    SELECT
        ProductId,
        ROW_NUMBER() OVER (
            PARTITION BY ProductName
            ORDER BY ProductId
        ) AS RowNumber
    FROM Product
)
DELETE FROM DuplicateProduct
WHERE RowNumber > 1;

-- ফলাফল যাচাই করুন
SELECT ProductId, ProductName
FROM Product
ORDER BY ProductName, ProductId;

-- সবকিছু ঠিক থাকলে COMMIT; অন্যথায় ROLLBACK;
ROLLBACK TRANSACTION;
```

**সতর্কতা:** Child table-এ duplicate `ProductId` reference থাকলে foreign key-এর কারণে delete ব্যর্থ হতে পারে বা data mapping আগে ঠিক করতে হবে। শুধু নাম একই হলেই সবসময় product duplicate নয়। Business key নিশ্চিত করে তারপর delete করতে হবে। যাচাই শেষে বাস্তবে `ROLLBACK`-এর পরিবর্তে `COMMIT` ব্যবহার করা হবে।

## প্রশ্ন ২৪: Recursive CTE দিয়ে সম্পূর্ণ employee hierarchy দেখান

```sql
WITH EmployeeHierarchy AS (
    SELECT
        EmpId,
        EmpName,
        ManagerId,
        0 AS HierarchyLevel,
        CAST(EmpName AS VARCHAR(MAX)) AS HierarchyPath
    FROM Employee
    WHERE ManagerId IS NULL

    UNION ALL

    SELECT
        e.EmpId,
        e.EmpName,
        e.ManagerId,
        h.HierarchyLevel + 1,
        CAST(h.HierarchyPath + ' > ' + e.EmpName AS VARCHAR(MAX))
    FROM Employee AS e
    JOIN EmployeeHierarchy AS h
        ON e.ManagerId = h.EmpId
)
SELECT EmpId, EmpName, ManagerId, HierarchyLevel, HierarchyPath
FROM EmployeeHierarchy
ORDER BY HierarchyPath
OPTION (MAXRECURSION 100);
```

---

# অংশ D: Window Function

## প্রশ্ন ২৫: দ্বিতীয় সর্বোচ্চ distinct salary বের করুন

```sql
WITH RankedSalary AS (
    SELECT
        Salary,
        DENSE_RANK() OVER (ORDER BY Salary DESC) AS SalaryRank
    FROM Employee
)
SELECT DISTINCT Salary
FROM RankedSalary
WHERE SalaryRank = 2;
```

**ব্যাখ্যা:** একই salary একাধিক employee পেলে `DENSE_RANK` তাদের একই rank দেয়। দ্বিতীয় distinct salary পেতে এটি উপযুক্ত।

## প্রশ্ন ২৬: N-th highest salary বের করার parameterized pattern

```sql
DECLARE @N INT = 3;

WITH RankedSalary AS (
    SELECT
        EmpId,
        EmpName,
        Salary,
        DENSE_RANK() OVER (ORDER BY Salary DESC) AS SalaryRank
    FROM Employee
)
SELECT EmpId, EmpName, Salary
FROM RankedSalary
WHERE SalaryRank = @N;
```

## প্রশ্ন ২৭: প্রতি department-এর সর্বোচ্চ salary পাওয়া employee দেখান

```sql
WITH DepartmentSalaryRank AS (
    SELECT
        e.EmpId,
        e.EmpName,
        e.DeptId,
        e.Salary,
        DENSE_RANK() OVER (
            PARTITION BY e.DeptId
            ORDER BY e.Salary DESC
        ) AS SalaryRank
    FROM Employee AS e
)
SELECT
    d.DeptName,
    r.EmpName,
    r.Salary
FROM DepartmentSalaryRank AS r
JOIN Department AS d
    ON d.DeptId = r.DeptId
WHERE r.SalaryRank = 1;
```

**ব্যাখ্যা:** সর্বোচ্চ salary tie হলে সংশ্লিষ্ট সবাই result-এ আসবে। একজনই প্রয়োজন হলে deterministic tie-breaker-সহ `ROW_NUMBER()` ব্যবহার করা যায়।

## প্রশ্ন ২৮: প্রতি department-এর top 3 salary পাওয়া employee

```sql
WITH DepartmentSalaryRank AS (
    SELECT
        EmpId,
        EmpName,
        DeptId,
        Salary,
        DENSE_RANK() OVER (
            PARTITION BY DeptId
            ORDER BY Salary DESC
        ) AS SalaryRank
    FROM Employee
)
SELECT EmpId, EmpName, DeptId, Salary, SalaryRank
FROM DepartmentSalaryRank
WHERE SalaryRank <= 3
ORDER BY DeptId, SalaryRank, EmpName;
```

## প্রশ্ন ২৯: `ROW_NUMBER`, `RANK` ও `DENSE_RANK`-এর পার্থক্য কী?

**উত্তর:** Salary `100, 100, 90` হলে:

- `ROW_NUMBER()` ফল: `1, 2, 3`—প্রতিটি row আলাদা number।
- `RANK()` ফল: `1, 1, 3`—tie-এর পরে rank gap থাকে।
- `DENSE_RANK()` ফল: `1, 1, 2`—tie-এর পরে gap থাকে না।

## প্রশ্ন ৩০: Transaction amount-এর running total বের করুন

```sql
SELECT
    TxnId,
    TxnDate,
    Amount,
    SUM(Amount) OVER (
        ORDER BY TxnDate, TxnId
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS RunningTotal
FROM SalesTransaction
ORDER BY TxnDate, TxnId;
```

**ব্যাখ্যা:** একই তারিখে একাধিক transaction থাকতে পারে, তাই deterministic order-এর জন্য `TxnId` যোগ করা হয়েছে। Explicit `ROWS` frame duplicate date-এর সময় প্রত্যাশিত row-by-row total নিশ্চিত করে।

## প্রশ্ন ৩১: Product অনুযায়ী আলাদা running sales total

```sql
SELECT
    ProductId,
    TxnId,
    TxnDate,
    Amount,
    SUM(Amount) OVER (
        PARTITION BY ProductId
        ORDER BY TxnDate, TxnId
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS ProductRunningTotal
FROM SalesTransaction;
```

## প্রশ্ন ৩২: আগের transaction-এর amount দেখান

```sql
SELECT
    ProductId,
    TxnDate,
    Amount,
    LAG(Amount) OVER (
        PARTITION BY ProductId
        ORDER BY TxnDate, TxnId
    ) AS PreviousAmount
FROM SalesTransaction;
```

## প্রশ্ন ৩৩: আগের transaction থেকে amount কত পরিবর্তন হয়েছে

```sql
WITH TransactionComparison AS (
    SELECT
        ProductId,
        TxnDate,
        Amount,
        LAG(Amount) OVER (
            PARTITION BY ProductId
            ORDER BY TxnDate, TxnId
        ) AS PreviousAmount
    FROM SalesTransaction
)
SELECT
    ProductId,
    TxnDate,
    Amount,
    PreviousAmount,
    Amount - PreviousAmount AS AmountChange
FROM TransactionComparison;
```

## প্রশ্ন ৩৪: মোট sales-এর কত শতাংশ প্রতিটি product থেকে এসেছে

```sql
WITH ProductSales AS (
    SELECT ProductId, SUM(Amount) AS TotalAmount
    FROM SalesTransaction
    GROUP BY ProductId
)
SELECT
    ProductId,
    TotalAmount,
    CAST(
        100.0 * TotalAmount / NULLIF(SUM(TotalAmount) OVER (), 0)
        AS DECIMAL(6, 2)
    ) AS SalesPercentage
FROM ProductSales
ORDER BY SalesPercentage DESC;
```

---

# অংশ E: Date ও Sales Analysis

## প্রশ্ন ৩৫: মাসভিত্তিক total sales বের করুন

```sql
SELECT
    YEAR(TxnDate) AS SalesYear,
    MONTH(TxnDate) AS SalesMonth,
    SUM(Qty) AS TotalQty,
    SUM(Amount) AS TotalAmount
FROM SalesTransaction
GROUP BY YEAR(TxnDate), MONTH(TxnDate)
ORDER BY SalesYear, SalesMonth;
```

## প্রশ্ন ৩৬: প্রতি মাসে সর্বাধিক quantity বিক্রি হওয়া product

```sql
WITH MonthlyProductSales AS (
    SELECT
        YEAR(st.TxnDate) AS SalesYear,
        MONTH(st.TxnDate) AS SalesMonth,
        st.ProductId,
        SUM(st.Qty) AS TotalQty
    FROM SalesTransaction AS st
    GROUP BY
        YEAR(st.TxnDate),
        MONTH(st.TxnDate),
        st.ProductId
),
RankedSales AS (
    SELECT
        *,
        DENSE_RANK() OVER (
            PARTITION BY SalesYear, SalesMonth
            ORDER BY TotalQty DESC
        ) AS SalesRank
    FROM MonthlyProductSales
)
SELECT
    r.SalesYear,
    r.SalesMonth,
    p.ProductName,
    r.TotalQty
FROM RankedSales AS r
JOIN Product AS p
    ON p.ProductId = r.ProductId
WHERE r.SalesRank = 1
ORDER BY r.SalesYear, r.SalesMonth;
```

**ব্যাখ্যা:** শুধু `MONTH()` দিয়ে partition করলে ভিন্ন বছরের একই মাস একসঙ্গে মিশে যাবে। তাই year ও month দুটোই ব্যবহার করা হয়েছে। Tie হলে একাধিক product দেখাবে।

## প্রশ্ন ৩৭: গত ৩০ দিনের sales দেখান

```sql
SELECT TxnId, ProductId, TxnDate, Qty, Amount
FROM SalesTransaction
WHERE TxnDate >= DATEADD(DAY, -30, CAST(GETDATE() AS DATE))
  AND TxnDate <= CAST(GETDATE() AS DATE);
```

## প্রশ্ন ৩৮: যেসব মাসে কোনো sales হয়নি সেগুলো কীভাবে দেখাবেন?

**উত্তর:** Calendar table তৈরি করা সবচেয়ে ভালো। Calendar-এর month list-এর সঙ্গে monthly sales `LEFT JOIN` করলে sales না থাকা মাসে ০ দেখানো যায়।

```sql
WITH Months AS (
    SELECT CAST('20260101' AS DATE) AS MonthStart
    UNION ALL
    SELECT DATEADD(MONTH, 1, MonthStart)
    FROM Months
    WHERE MonthStart < '20261201'
),
MonthlySales AS (
    SELECT
        DATEFROMPARTS(YEAR(TxnDate), MONTH(TxnDate), 1) AS MonthStart,
        SUM(Amount) AS TotalAmount
    FROM SalesTransaction
    GROUP BY DATEFROMPARTS(YEAR(TxnDate), MONTH(TxnDate), 1)
)
SELECT
    m.MonthStart,
    COALESCE(s.TotalAmount, 0) AS TotalAmount
FROM Months AS m
LEFT JOIN MonthlySales AS s
    ON s.MonthStart = m.MonthStart
ORDER BY m.MonthStart
OPTION (MAXRECURSION 12);
```

## প্রশ্ন ৩৯: প্রতিদিনের sales এবং সাত দিনের moving average বের করুন

```sql
WITH DailySales AS (
    SELECT TxnDate, SUM(Amount) AS DailyAmount
    FROM SalesTransaction
    GROUP BY TxnDate
)
SELECT
    TxnDate,
    DailyAmount,
    AVG(DailyAmount) OVER (
        ORDER BY TxnDate
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) AS SevenRowMovingAverage
FROM DailySales
ORDER BY TxnDate;
```

**সতর্কতা:** এটি সাতটি available sales date-এর average। Calendar-এর প্রতিদিনসহ প্রকৃত সাত calendar day average প্রয়োজন হলে Calendar table-এর সঙ্গে join করতে হবে।

---

# অংশ F: NULL, String ও Conditional Query

## প্রশ্ন ৪০: Department assign না হওয়া employee দেখান

```sql
SELECT EmpId, EmpName
FROM Employee
WHERE DeptId IS NULL;
```

**ব্যাখ্যা:** `DeptId = NULL` ভুল; `NULL` যাচাই করতে `IS NULL` বা `IS NOT NULL` ব্যবহার করতে হয়।

## প্রশ্ন ৪১: NULL email-এর জায়গায় default text দেখান

```sql
SELECT
    EmpName,
    COALESCE(Email, 'Email Not Available') AS Email
FROM Employee;
```

## প্রশ্ন ৪২: First ও last name আলাদা করুন

ধরা যাক `EmpName`-এর প্রথম space-এর আগের অংশ first name এবং বাকি অংশ last name:

```sql
SELECT
    EmpName,
    CASE
        WHEN CHARINDEX(' ', EmpName) > 0
        THEN LEFT(EmpName, CHARINDEX(' ', EmpName) - 1)
        ELSE EmpName
    END AS FirstName,
    CASE
        WHEN CHARINDEX(' ', EmpName) > 0
        THEN SUBSTRING(EmpName, CHARINDEX(' ', EmpName) + 1, LEN(EmpName))
        ELSE ''
    END AS RemainingName
FROM Employee;
```

**ব্যাখ্যা:** বাস্তব system-এ full name থেকে নির্ভুলভাবে first/last name অনুমান করা যায় না। প্রয়োজন হলে schema-তেই আলাদা column রাখা ভালো।

## প্রশ্ন ৪৩: একই email থাকা employee খুঁজুন, কিন্তু NULL বাদ দিন

```sql
SELECT Email, COUNT(*) AS Total
FROM Employee
WHERE Email IS NOT NULL
GROUP BY Email
HAVING COUNT(*) > 1;
```

## প্রশ্ন ৪৪: Salary range অনুযায়ী employee category তৈরি করুন

```sql
SELECT
    EmpName,
    Salary,
    CASE
        WHEN Salary >= 100000 THEN 'High'
        WHEN Salary >= 50000  THEN 'Medium'
        ELSE 'Entry'
    END AS SalaryCategory
FROM Employee;
```

---

# অংশ G: UPDATE, DELETE ও Transaction

## প্রশ্ন ৪৫: একটি department-এর সব employee-র salary ১০% বাড়ান

```sql
DECLARE @DeptId INT = 2;

UPDATE Employee
SET Salary = Salary * 1.10
WHERE DeptId = @DeptId;
```

**Interview explanation:** আগে একই `WHERE` দিয়ে `SELECT` চালিয়ে affected row যাচাই করব। Production-এ transaction ও approval process ব্যবহার করব।

## প্রশ্ন ৪৬: Salary update এবং history একই transaction-এ রাখুন

```sql
DECLARE @EmpId INT = 101;
DECLARE @NewSalary DECIMAL(12, 2) = 65000;
DECLARE @OldSalary DECIMAL(12, 2);

BEGIN TRY
    BEGIN TRANSACTION;

    SELECT @OldSalary = Salary
    FROM Employee WITH (UPDLOCK, HOLDLOCK)
    WHERE EmpId = @EmpId;

    IF @OldSalary IS NULL
        THROW 50001, 'Employee পাওয়া যায়নি।', 1;

    UPDATE Employee
    SET Salary = @NewSalary
    WHERE EmpId = @EmpId;

    INSERT INTO SalaryHistory
        (SalaryHistoryId, EmpId, OldSalary, NewSalary, EffectiveDate)
    VALUES
        (NEXT VALUE FOR dbo.SalaryHistorySequence,
         @EmpId, @OldSalary, @NewSalary, CAST(GETDATE() AS DATE));

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRANSACTION;
    THROW;
END CATCH;
```

এই query চালাতে নিচের sequence আগে প্রয়োজন:

```sql
CREATE SEQUENCE dbo.SalaryHistorySequence
    AS INT
    START WITH 1
    INCREMENT BY 1;
```

**ব্যাখ্যা:** Employee update সফল কিন্তু history insert ব্যর্থ হলে পুরো transaction rollback হবে। বাস্তব schema-তে `SalaryHistoryId IDENTITY` ব্যবহার করলে sequence প্রয়োজন হবে না।

## প্রশ্ন ৪৭: কোনো order না থাকা customer delete করুন

```sql
DELETE FROM Customer
WHERE NOT EXISTS (
    SELECT 1
    FROM SalesOrder
    WHERE SalesOrder.CustomerId = Customer.CustomerId
);
```

## প্রশ্ন ৪৮: `DELETE`, `TRUNCATE` ও `DROP`-এর পার্থক্য কী?

**উত্তর:**

- `DELETE`: নির্দিষ্ট row মুছতে পারে, `WHERE` ব্যবহার করা যায় এবং প্রতিটি row deletion log হয়।
- `TRUNCATE TABLE`: table-এর সব row দ্রুত সরায়, `WHERE` চলে না এবং identity seed reset করে; foreign key restriction থাকতে পারে।
- `DROP TABLE`: data-সহ সম্পূর্ণ table definition মুছে দেয়।

তিনটিই destructive operation; production-এ permission, backup ও impact যাচাই জরুরি।

---

# অংশ H: Stored Procedure, Function, View ও Trigger

## প্রশ্ন ৪৯: Department অনুযায়ী employee দেখানোর stored procedure লিখুন

```sql
CREATE OR ALTER PROCEDURE dbo.GetEmployeesByDepartment
    @DeptId INT
AS
BEGIN
    SET NOCOUNT ON;

    SELECT EmpId, EmpName, Salary, JoinDate
    FROM Employee
    WHERE DeptId = @DeptId
      AND IsActive = 1
    ORDER BY EmpName;
END;
```

চালানোর নিয়ম:

```sql
EXEC dbo.GetEmployeesByDepartment @DeptId = 2;
```

## প্রশ্ন ৫০: Optional filter ও pagination-সহ stored procedure লিখুন

```sql
CREATE OR ALTER PROCEDURE dbo.SearchProducts
    @SearchText VARCHAR(100) = NULL,
    @SupplierId INT = NULL,
    @PageNumber INT = 1,
    @PageSize INT = 20
AS
BEGIN
    SET NOCOUNT ON;

    IF @PageNumber < 1 SET @PageNumber = 1;
    IF @PageSize < 1 OR @PageSize > 100 SET @PageSize = 20;

    SELECT
        ProductId,
        ProductName,
        UnitPrice,
        StockQty
    FROM Product
    WHERE (@SearchText IS NULL OR ProductName LIKE '%' + @SearchText + '%')
      AND (@SupplierId IS NULL OR SupplierId = @SupplierId)
    ORDER BY ProductId
    OFFSET (@PageNumber - 1) * @PageSize ROWS
    FETCH NEXT @PageSize ROWS ONLY;
END;
```

**Interview note:** অনেক optional parameter ও বড় table হলে এই pattern parameter sniffing বা poor plan তৈরি করতে পারে। প্রয়োজন অনুযায়ী dynamic parameterized SQL, `OPTION (RECOMPILE)` বা আলাদা query strategy বিবেচনা করা যায়।

## প্রশ্ন ৫১: Employee-এর service year বের করার function লিখুন

```sql
CREATE OR ALTER FUNCTION dbo.GetServiceYears
(
    @JoinDate DATE,
    @AsOfDate DATE
)
RETURNS INT
AS
BEGIN
    DECLARE @Years INT = DATEDIFF(YEAR, @JoinDate, @AsOfDate);

    IF DATEADD(YEAR, @Years, @JoinDate) > @AsOfDate
        SET @Years = @Years - 1;

    RETURN @Years;
END;
```

ব্যবহার:

```sql
SELECT
    EmpName,
    dbo.GetServiceYears(JoinDate, CAST(GETDATE() AS DATE)) AS ServiceYears
FROM Employee;
```

## প্রশ্ন ৫২: Order summary view তৈরি করুন

```sql
CREATE OR ALTER VIEW dbo.vw_OrderSummary
AS
SELECT
    so.OrderId,
    so.OrderDate,
    so.Status,
    c.CustomerName,
    SUM((oi.Qty * oi.UnitPrice) - oi.Discount) AS OrderTotal
FROM SalesOrder AS so
JOIN Customer AS c
    ON c.CustomerId = so.CustomerId
JOIN SalesOrderItem AS oi
    ON oi.OrderId = so.OrderId
GROUP BY
    so.OrderId,
    so.OrderDate,
    so.Status,
    c.CustomerName;
```

## প্রশ্ন ৫৩: Salary পরিবর্তন audit করার trigger লিখুন

```sql
CREATE OR ALTER TRIGGER dbo.trg_Employee_SalaryAudit
ON dbo.Employee
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;

    INSERT INTO SalaryHistory
        (SalaryHistoryId, EmpId, OldSalary, NewSalary, EffectiveDate)
    SELECT
        NEXT VALUE FOR dbo.SalaryHistorySequence,
        i.EmpId,
        d.Salary,
        i.Salary,
        CAST(GETDATE() AS DATE)
    FROM inserted AS i
    JOIN deleted AS d
        ON d.EmpId = i.EmpId
    WHERE i.Salary <> d.Salary;
END;
```

**ব্যাখ্যা:** Trigger অবশ্যই multi-row update সামলাতে set-based হতে হবে। Cursor বা একটি scalar variable ধরে লেখা trigger ভুল ফল দিতে পারে। Trigger hidden side effect তৈরি করে, তাই documentation ও test জরুরি।

---

# অংশ I: Index ও Performance

## প্রশ্ন ৫৪: এই schema-তে কোন index উপকারী হতে পারে?

```sql
CREATE INDEX IX_Employee_DeptId
ON Employee (DeptId)
INCLUDE (EmpName, Salary, IsActive);

CREATE INDEX IX_SalesTransaction_ProductId_TxnDate
ON SalesTransaction (ProductId, TxnDate)
INCLUDE (Qty, Amount);

CREATE INDEX IX_SalesOrder_CustomerId_OrderDate
ON SalesOrder (CustomerId, OrderDate)
INCLUDE (Status);
```

**ব্যাখ্যা:** Foreign key তৈরি করলেই SQL Server স্বয়ংক্রিয়ভাবে supporting index তৈরি করে না। Frequently joined ও filtered foreign-key column-এ index উপকারী হতে পারে। তবে workload ও execution plan না দেখে index যোগ করা উচিত নয়।

## প্রশ্ন ৫৫: SARGable query কী?

**খারাপ উদাহরণ:**

```sql
SELECT *
FROM SalesTransaction
WHERE YEAR(TxnDate) = 2026;
```

**ভালো উদাহরণ:**

```sql
SELECT *
FROM SalesTransaction
WHERE TxnDate >= '20260101'
  AND TxnDate <  '20270101';
```

**ব্যাখ্যা:** Indexed column-এর ওপর function ব্যবহার করলে অনেক ক্ষেত্রে index seek সম্ভব হয় না। Search argument ব্যবহারযোগ্য query-কে SARGable বলা হয়।

## প্রশ্ন ৫৬: একটি slow query কীভাবে investigate করবেন?

**উত্তর:**

1. Actual execution plan দেখব।
2. Logical read ও time পরিমাপ করতে `SET STATISTICS IO, TIME ON` ব্যবহার করব।
3. Table/index scan, key lookup, sort, spill ও inaccurate row estimate দেখব।
4. Filter, join এবং returned column প্রয়োজনীয় কি না যাচাই করব।
5. Index, statistics, blocking ও parameter sniffing পরীক্ষা করব।
6. পরিবর্তনের আগে-পরে একই ধরনের data ও workload-এ benchmark করব।

## প্রশ্ন ৫৭: `SELECT *` এড়িয়ে চলা ভালো কেন?

**উত্তর:** অপ্রয়োজনীয় column network ও memory ব্যবহার বাড়ায়, covering index-এর সুবিধা নষ্ট করতে পারে এবং schema পরিবর্তনে application ভাঙতে পারে। প্রয়োজনীয় column স্পষ্টভাবে select করলে code ও performance দুটোই ভালো হয়। তবে ad-hoc investigation-এ সীমিতভাবে `SELECT *` ব্যবহার করা যায়।

## প্রশ্ন ৫৮: Clustered ও non-clustered index-এর পার্থক্য কী?

**উত্তর:** Clustered index-এর leaf level-এই table data থাকে; তাই একটি table-এ একটি clustered index থাকে। Non-clustered index আলাদা B-tree structure-এ key ও row locator রাখে এবং একাধিক হতে পারে। Frequently used range ও stable, narrow key clustered index-এর ভালো candidate হতে পারে। প্রতিটি অতিরিক্ত index insert/update/delete-এর খরচ বাড়ায়।

## প্রশ্ন ৫৯: Composite index-এ column order কেন গুরুত্বপূর্ণ?

**উত্তর:** `(ProductId, TxnDate)` index সাধারণত `ProductId` অথবা `ProductId + TxnDate` filter-এ কার্যকর। শুধু `TxnDate` filter করলে leading column অনুপস্থিত হওয়ায় একইভাবে seek সুবিধা নাও পাওয়া যেতে পারে। Equality predicate সাধারণত আগে এবং range predicate পরে রাখা একটি প্রচলিত starting point, তবে workload ও execution plan অনুযায়ী সিদ্ধান্ত নিতে হয়।

---

# অংশ J: Advanced Scenario Questions

## প্রশ্ন ৬০: Stock issue করার সময় negative stock কীভাবে আটকাবেন?

```sql
DECLARE @ProductId INT = 10;
DECLARE @IssueQty INT = 5;

BEGIN TRY
    BEGIN TRANSACTION;

    UPDATE Product WITH (UPDLOCK)
    SET StockQty = StockQty - @IssueQty
    WHERE ProductId = @ProductId
      AND StockQty >= @IssueQty;

    IF @@ROWCOUNT = 0
        THROW 50002, 'পর্যাপ্ত stock নেই অথবা product পাওয়া যায়নি।', 1;

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRANSACTION;
    THROW;
END CATCH;
```

**ব্যাখ্যা:** Check ও update একই atomic statement-এ করা হয়েছে। আগে stock select করে পরে আলাদা update করলে concurrent request একই stock ব্যবহার করতে পারে।

## প্রশ্ন ৬১: Order cancel করলে stock ফেরত দেওয়ার logic কী হবে?

**উত্তর:** Transaction-এর মধ্যে order lock করে বর্তমান status যাচাই করব। শুধু cancellable status হলে item quantity product stock-এ ফেরত দেব এবং order status `Cancelled` করব। একই order দ্বিতীয়বার cancel হলে stock যেন আবার না বাড়ে, তাই status validation জরুরি। সব update সফল হলে commit, অন্যথায় rollback করব। Audit log রাখাও প্রয়োজন।

## প্রশ্ন ৬২: একই employee-এর একই দিনে duplicate attendance কীভাবে আটকাবেন?

```sql
ALTER TABLE Attendance
ADD CONSTRAINT UQ_Attendance_EmpId_WorkDate
UNIQUE (EmpId, WorkDate);
```

**ব্যাখ্যা:** Application validation user-friendly message দেয়, কিন্তু concurrency-safe guarantee-এর জন্য database unique constraint প্রয়োজন। Sample schema-তে constraint আগেই আছে, তাই আবার চালাতে হবে না।

## প্রশ্ন ৬৩: দ্বিতীয় সর্বশেষ order কীভাবে বের করবেন?

```sql
SELECT OrderId, CustomerId, OrderDate
FROM SalesOrder
ORDER BY OrderDate DESC, OrderId DESC
OFFSET 1 ROWS FETCH NEXT 1 ROWS ONLY;
```

**ব্যাখ্যা:** একই date হলে consistent result-এর জন্য `OrderId` tie-breaker হিসেবে ব্যবহার করা হয়েছে। দ্বিতীয় distinct order date চাইলে `DENSE_RANK()` ব্যবহার করতে হবে।

## প্রশ্ন ৬৪: প্রতিটি customer-এর সর্বশেষ order দেখান

```sql
WITH LatestOrder AS (
    SELECT
        so.*,
        ROW_NUMBER() OVER (
            PARTITION BY CustomerId
            ORDER BY OrderDate DESC, OrderId DESC
        ) AS RowNumber
    FROM SalesOrder AS so
)
SELECT OrderId, CustomerId, OrderDate, Status
FROM LatestOrder
WHERE RowNumber = 1;
```

## প্রশ্ন ৬৫: Consecutive absence বা gaps-and-islands প্রশ্ন কীভাবে সমাধান করবেন?

ধরা যাক উপস্থিতির table থেকে একটি employee-এর উপস্থিত দিনগুলোকে ধারাবাহিক group করতে হবে:

```sql
WITH NumberedAttendance AS (
    SELECT
        EmpId,
        WorkDate,
        DATEADD(
            DAY,
            -ROW_NUMBER() OVER (PARTITION BY EmpId ORDER BY WorkDate),
            WorkDate
        ) AS GroupKey
    FROM Attendance
),
AttendanceGroups AS (
    SELECT
        EmpId,
        MIN(WorkDate) AS StartDate,
        MAX(WorkDate) AS EndDate,
        COUNT(*) AS ConsecutiveDays
    FROM NumberedAttendance
    GROUP BY EmpId, GroupKey
)
SELECT *
FROM AttendanceGroups
ORDER BY EmpId, StartDate;
```

**সতর্কতা:** এটি পরপর calendar date ধরে। Weekly holiday ও official holiday বাদ দিতে Calendar table প্রয়োজন।

## প্রশ্ন ৬৬: একই table-এর দুই result set-এর পার্থক্য কীভাবে বের করবেন?

```sql
SELECT ProductId
FROM Product
WHERE IsActive = 1

EXCEPT

SELECT DISTINCT ProductId
FROM SalesOrderItem;
```

**ব্যাখ্যা:** এটি active কিন্তু কখনো order না হওয়া product ID দেবে। `EXCEPT` duplicate বাদ দেয়। দুই query-তে column সংখ্যা ও compatible data type একই হতে হবে।

## প্রশ্ন ৬৭: `UNION` ও `UNION ALL`-এর পার্থক্য কী?

**উত্তর:** `UNION` দুই result set যুক্ত করে duplicate বাদ দেয়; duplicate removal-এর জন্য sort/hash লাগায়। `UNION ALL` সব row রাখে এবং সাধারণত দ্রুত। Duplicate বাদ দেওয়ার business requirement না থাকলে `UNION ALL` ব্যবহার করা ভালো।

## প্রশ্ন ৬৮: `EXISTS` ও `IN` কখন ব্যবহার করবেন?

**উত্তর:** `EXISTS` matching row আছে কি না যাচাই করে এবং correlated condition-এ পরিষ্কার। ছোট স্থির value list-এর জন্য `IN` সুবিধাজনক। `NOT IN` subquery-তে `NULL` থাকলে অপ্রত্যাশিতভাবে কোনো row না-ও আসতে পারে; তাই anti-join-এর জন্য `NOT EXISTS` বেশি নিরাপদ। Optimizer অনেক ক্ষেত্রে সমমানের query-কে একই plan-এ রূপান্তর করতে পারে।

## প্রশ্ন ৬৯: `WHERE` ও `HAVING`-এর পার্থক্য কী?

**উত্তর:** `WHERE` grouping-এর আগে individual row filter করে; `HAVING` `GROUP BY`-এর পরে aggregate group filter করে। Aggregate নয় এমন condition সম্ভব হলে `WHERE`-এ দিলে আগে row কমে এবং query efficient হতে পারে।

## প্রশ্ন ৭০: ACID properties ব্যাখ্যা করুন

**উত্তর:**

- **Atomicity:** transaction-এর সব operation সফল হবে অথবা একটিও স্থায়ী হবে না।
- **Consistency:** constraint ও business rule বজায় রেখে database valid state-এ থাকবে।
- **Isolation:** concurrent transaction-এর অসম্পূর্ণ কাজ অন্য transaction অনুচিতভাবে দেখবে না।
- **Durability:** commit হওয়া data system failure-এর পরও স্থায়ী থাকবে।

---

# অংশ K: দ্রুত Conceptual Interview প্রশ্ন

## প্রশ্ন ৭১: Primary key ও unique key-এর পার্থক্য কী?

**উত্তর:** Primary key প্রতিটি row-এর প্রধান পরিচয়, `NULL` গ্রহণ করে না এবং table-এ একটি primary key constraint থাকে। একাধিক column নিয়ে composite primary key হতে পারে। একটি table-এ একাধিক unique constraint থাকতে পারে। SQL Server-এ nullable unique constraint সাধারণত একটি `NULL` value অনুমোদন করে।

## প্রশ্ন ৭২: Foreign key-এর সুবিধা কী?

**উত্তর:** Foreign key orphan record ঠেকায় এবং parent-child relationship-এর integrity নিশ্চিত করে। তবে foreign key column-এ index স্বয়ংক্রিয়ভাবে তৈরি হয় না; join, delete/update validation ও performance অনুযায়ী index বিবেচনা করা উচিত।

## প্রশ্ন ৭৩: Normalization কী?

**উত্তর:** Repeated data ও insert/update/delete anomaly কমাতে data-কে সম্পর্কিত table-এ ভাগ করাকে normalization বলে। 1NF atomic value, 2NF partial dependency removal এবং 3NF transitive dependency removal নিশ্চিত করে। Reporting performance-এর জন্য কখনো controlled denormalization করা যায়।

## প্রশ্ন ৭৪: Deadlock কী?

**উত্তর:** দুই বা ততোধিক transaction একে অপরের locked resource-এর জন্য অপেক্ষা করলে deadlock হয়। SQL Server একটি transaction-কে victim করে rollback করে। Consistent resource access order, ছোট transaction, উপযুক্ত index এবং retry strategy deadlock কমাতে সাহায্য করে। শুধু `NOLOCK` দিয়ে deadlock সমাধান করা নিরাপদ নয়।

## প্রশ্ন ৭৫: `NOLOCK` ব্যবহার করার ঝুঁকি কী?

**উত্তর:** `NOLOCK` বা `READ UNCOMMITTED` dirty, missing, duplicate বা rollback হয়ে যাবে এমন row পড়তে পারে। Financial, inventory বা critical report-এ এটি ভুল ফল দিতে পারে। Blocking সমস্যা হলে query/index optimize করা বা প্রয়োজন অনুযায়ী Read Committed Snapshot Isolation বিবেচনা করা উচিত।

## প্রশ্ন ৭৬: View ও stored procedure-এর পার্থক্য কী?

**উত্তর:** View একটি reusable virtual table-এর মতো এবং সাধারণত query-এর অংশ হিসেবে ব্যবহার হয়। Stored procedure parameter নিতে, একাধিক statement চালাতে, transaction/error handling করতে এবং একাধিক result set দিতে পারে। View-তে `ORDER BY` নির্ভরযোগ্য presentation order নিশ্চিত করে না; final query-তে `ORDER BY` দিতে হয়।

## প্রশ্ন ৭৭: Identity ও Sequence-এর পার্থক্য কী?

**উত্তর:** Identity একটি নির্দিষ্ট table-এর column-এর সঙ্গে যুক্ত। Sequence আলাদা database object এবং একাধিক table থেকে ব্যবহার করা যায়; insert-এর আগেও next value নেওয়া সম্ভব। উভয়ের number-এ gap হতে পারে, তাই ধারাবাহিক gap-free business document number হিসেবে সরাসরি ধরে নেওয়া ঠিক নয়।

## প্রশ্ন ৭৮: Temp table ও table variable-এর পার্থক্য কী?

**উত্তর:** `#TempTable` tempdb-তে থাকে, index/statistics সুবিধা বেশি এবং বড় intermediate data বা complex query-তে সাধারণত ভালো। `@TableVariable` ছোট data ও সীমিত scope-এর জন্য সুবিধাজনক। আধুনিক SQL Server version table variable estimation উন্নত করলেও data volume ও execution plan পরীক্ষা করে সিদ্ধান্ত নেওয়া উচিত।

## প্রশ্ন ৭৯: `CHAR` ও `VARCHAR`; `VARCHAR` ও `NVARCHAR`-এর পার্থক্য কী?

**উত্তর:** `CHAR` fixed-length এবং `VARCHAR` variable-length। `NVARCHAR` Unicode text রাখে, তাই বাংলা-সহ বহু ভাষার text-এর জন্য উপযুক্ত। বাংলা নাম বা description রাখলে `NVARCHAR` এবং Unicode string literal-এর আগে `N` ব্যবহার করতে হয়, যেমন `N'বাংলা'`।

## প্রশ্ন ৮০: `DECIMAL` কেন financial amount-এর জন্য `FLOAT` থেকে ভালো?

**উত্তর:** `DECIMAL` exact precision রাখে, কিন্তু `FLOAT` approximate binary floating-point value। টাকা, salary ও invoice total-এর মতো exact calculation-এর জন্য `DECIMAL(p,s)` ব্যবহার করা উচিত।

---

# অংশ L: Interview Practice Tasks — নিজে আগে চেষ্টা করুন

নিচের প্রশ্নগুলোর solution উপরের pattern ব্যবহার করে নিজে লিখুন:

1. প্রতি department-এর সর্বনিম্ন salary পাওয়া employee বের করুন।
2. একই salary পাওয়া employee pair বের করুন।
3. Manager-এর চেয়ে বেশি salary পাওয়া employee দেখান।
4. গত ছয় মাসে কোনো order না করা customer দেখান।
5. সবচেয়ে বেশি revenue দেওয়া top 5 product বের করুন।
6. প্রতি customer-এর দ্বিতীয় সর্বশেষ order বের করুন।
7. মাসভিত্তিক sales growth percentage বের করুন।
8. Stock value হিসেবে `StockQty * UnitPrice` এবং grand total বের করুন।
9. Department-wise salary running total তৈরি করুন।
10. প্রতিটি employee-এর salary এবং department average-এর পার্থক্য দেখান।
11. একই দিনে একাধিক order করা customer দেখান।
12. টানা তিন মাস sales না হওয়া product খুঁজুন।
13. একটি order-এ সবচেয়ে দামি item দেখান।
14. Customer-এর first ও last order date দেখান।
15. প্রতি supplier-এর product সংখ্যা ও total stock value দেখান।
16. Orphan data কেন foreign key ছাড়া তৈরি হয়—query দিয়ে খুঁজুন।
17. Soft delete এবং hard delete-এর design ব্যাখ্যা করুন।
18. Optimistic concurrency দিয়ে stock update-এর পদ্ধতি লিখুন।
19. Dynamic sorting-সহ paginated product search procedure লিখুন।
20. Daily sales report-এর জন্য উপযুক্ত index design করুন এবং কারণ ব্যাখ্যা করুন।

---

## Interview-এ Query লেখার সেরা পদ্ধতি

1. প্রথমে table relationship মুখে ব্যাখ্যা করুন।
2. Expected output কী হবে তা পরিষ্কার করুন।
3. Tie, `NULL`, duplicate এবং date boundary সম্পর্কে interviewer-কে প্রশ্ন করুন।
4. প্রথমে correct query লিখুন, এরপর performance improvement বলুন।
5. `UPDATE` বা `DELETE`-এর আগে একই condition দিয়ে `SELECT` দেখান।
6. Window function-এ deterministic `ORDER BY` রাখুন।
7. মাসভিত্তিক report-এ year বাদ দেবেন না।
8. Parameter ব্যবহার করুন; user input দিয়ে query string concatenate করবেন না।
9. Query শেষে index ও edge case সম্পর্কে সংক্ষেপে বলুন।
10. উত্তর না জানলে syntax বানিয়ে না বলে approach, expected steps ও যাচাইয়ের পদ্ধতি ব্যাখ্যা করুন।

## এক সপ্তাহের প্রস্তুতি পরিকল্পনা

- **দিন ১:** SELECT, WHERE, CASE, aggregate, GROUP BY ও HAVING।
- **দিন ২:** INNER/LEFT/SELF JOIN এবং `EXISTS`/`NOT EXISTS`।
- **দিন ৩:** Subquery, CTE, recursive CTE ও duplicate handling।
- **দিন ৪:** `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG` ও running total।
- **দিন ৫:** Stored procedure, function, view, trigger ও transaction।
- **দিন ৬:** Index, execution plan, SARGability, locking ও deadlock।
- **দিন ৭:** সময় ধরে mock test—কোনো সাহায্য ছাড়া অন্তত ১৫টি query লিখুন এবং প্রতিটির edge case ব্যাখ্যা করুন।

