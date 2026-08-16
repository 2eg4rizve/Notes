# SQL Server Interview Query Workbook — বাংলা ব্যাখ্যা, Sample Data ও Advanced Practice

> এই workbook-এ SQL Server syntax ব্যবহার করা হয়েছে। প্রতিটি query শুধু মুখস্থ করার জন্য নয়; **কেন কাজ করে, duplicate/tie/null হলে কী হবে, alternative solution এবং interview trap**-সহ ব্যাখ্যা করা হয়েছে।

## কীভাবে practice করবেন

1. প্রথমে প্রশ্ন দেখে নিজে query লেখার চেষ্টা করুন।
2. তারপর solution চালিয়ে expected output মিলান।
3. `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `GROUP BY`, `HAVING`, `EXISTS`, `JOIN`—কোনটি কেন নেওয়া হয়েছে বলুন।
4. Duplicate salary, `NULL`, empty table এবং tie—এই edge case পরীক্ষা করুন।
5. `SELECT` দিয়ে target row যাচাই না করে production-এ `DELETE`/`UPDATE` চালাবেন না।

## গুরুত্বপূর্ণ SQL Server syntax correction

- SQL Server-এ `LIMIT 1 OFFSET 1` নয়; `OFFSET ... FETCH`, `TOP` বা window function ব্যবহার হয়।
- SQL Server-এ একই query level-এর `SELECT` alias সাধারণত `HAVING`-এ ব্যবহার করা যায় না; `HAVING COUNT(*) < 4` লিখুন।
- `DATEDIFF` syntax: `DATEDIFF(day, start_date, end_date)`।
- Nth highest **distinct salary** চাইলে `DENSE_RANK`; ঠিক Nটি employee row চাইলে `ROW_NUMBER`।
- `NOT IN` subquery-তে `NULL` থাকলে unexpected result হতে পারে; missing relationship query-তে `NOT EXISTS` নিরাপদ default।

---

# Part 1: Practice Database Setup

নিচের table/data দিয়ে অধিকাংশ query practice করা যাবে।

```sql
CREATE TABLE Departments
(
    DepartmentId int PRIMARY KEY,
    DepartmentName varchar(50) NOT NULL UNIQUE
);

CREATE TABLE Employees
(
    EmployeeId int PRIMARY KEY,
    EmployeeName varchar(50) NOT NULL,
    Email varchar(100) NULL,
    Salary decimal(12,2) NOT NULL,
    DepartmentId int NULL,
    ManagerId int NULL,
    HireDate date NOT NULL,
    Gender char(1) NULL,
    IsActive bit NOT NULL DEFAULT 1,
    CONSTRAINT FK_Employees_Departments
        FOREIGN KEY (DepartmentId) REFERENCES Departments(DepartmentId),
    CONSTRAINT FK_Employees_Manager
        FOREIGN KEY (ManagerId) REFERENCES Employees(EmployeeId)
);

INSERT INTO Departments (DepartmentId, DepartmentName)
VALUES
(1, 'IT'),
(2, 'HR'),
(3, 'Sales'),
(4, 'Accounts'),
(5, 'Legal');

INSERT INTO Employees
(EmployeeId, EmployeeName, Email, Salary, DepartmentId, ManagerId, HireDate, Gender)
VALUES
(1,  'Rahim',  'rahim@example.com',  120000, 1, NULL, '2018-01-10', 'M'),
(2,  'Karim',  'karim@example.com',   90000, 1, 1,    '2020-03-15', 'M'),
(3,  'Rafi',   'rafi@example.com',    90000, 1, 1,    '2021-06-01', 'M'),
(4,  'Nila',   'nila@example.com',   100000, 2, NULL, '2019-09-20', 'F'),
(5,  'Sakib',  'sakib@example.com',   60000, 2, 4,    '2022-01-05', 'M'),
(6,  'Mitu',   'mitu@example.com',    85000, 3, NULL, '2019-11-12', 'F'),
(7,  'Jamal',  'jamal@example.com',   55000, 3, 6,    '2023-04-18', 'M'),
(8,  'Tania',  'tania@example.com',   55000, 3, 6,    '2023-05-10', 'F'),
(9,  'Ayan',   'ayan@example.com',    45000, NULL, 1, '2024-02-01', 'M'),
(10, 'Rupa',   'rupa@example.com',    70000, 4, NULL, '2021-12-22', 'F');
```

---

# Part 2: Salary ও Ranking Queries

## প্রশ্ন ১: CTE ব্যবহার করে 2nd Highest distinct Salary বের করুন

```sql
WITH SalaryRank AS
(
    SELECT
        EmployeeId,
        EmployeeName,
        Salary,
        DENSE_RANK() OVER (ORDER BY Salary DESC) AS RankNo
    FROM Employees
)
SELECT
    EmployeeId,
    EmployeeName,
    Salary
FROM SalaryRank
WHERE RankNo = 2;
```

### কীভাবে কাজ করে

1. সবচেয়ে বেশি salary পায় `RankNo = 1`।
2. দ্বিতীয় ভিন্ন salary পায় `RankNo = 2`।
3. দ্বিতীয় salary একাধিক employee পেলে সবাই result-এ আসে।

Sample data অনুযায়ী সর্বোচ্চ 120000, দ্বিতীয় সর্বোচ্চ 100000; তাই Nila আসবে।

### `ROW_NUMBER` কেন নয়?

`ROW_NUMBER` প্রতিটি row-কে আলাদা number দেয়। একই salary হলে একজন 2 এবং আরেকজন 3 পেতে পারে। Nth **distinct salary level**-এর জন্য `DENSE_RANK` সঠিক।

### শুধু salary value চাইলে

```sql
SELECT MAX(Salary) AS SecondHighestSalary
FROM Employees
WHERE Salary < (SELECT MAX(Salary) FROM Employees);
```

দুইটির কম distinct salary থাকলে `NULL` আসে।

---

## প্রশ্ন ২: Parameter দিয়ে Nth Highest Salary বের করুন

```sql
DECLARE @N int = 5;

WITH SalaryRank AS
(
    SELECT
        EmployeeId,
        EmployeeName,
        Salary,
        DENSE_RANK() OVER (ORDER BY Salary DESC) AS SalaryRank
    FROM Employees
)
SELECT
    EmployeeId,
    EmployeeName,
    Salary
FROM SalaryRank
WHERE SalaryRank = @N;
```

`@N = 5` দিলে পঞ্চম সর্বোচ্চ distinct salary পাওয়া যায়। ঐ rank না থাকলে empty result। Stored procedure-এ `@N > 0` validation যোগ করা উচিত।

---

## প্রশ্ন ৩: 5th Lowest distinct Salary বের করুন

```sql
WITH SalaryRank AS
(
    SELECT
        EmployeeId,
        EmployeeName,
        Salary,
        DENSE_RANK() OVER (ORDER BY Salary ASC) AS RankNo
    FROM Employees
)
SELECT EmployeeId, EmployeeName, Salary
FROM SalaryRank
WHERE RankNo = 5;
```

Highest-এর query থেকে মূল পরিবর্তন `ORDER BY Salary ASC`। Lowest value rank 1, পরের distinct value rank 2। “Last 5th” phrase ambiguous; interviewer-এর কাছে জিজ্ঞেস করুন তিনি fifth-lowest নাকি descending list-এর fifth row চান।

---

## প্রশ্ন ৪: সবচেয়ে বেশি Salary পাওয়া Top 5 employee row বের করুন

```sql
WITH RankedEmployees AS
(
    SELECT
        EmployeeId,
        EmployeeName,
        Salary,
        ROW_NUMBER() OVER
        (
            ORDER BY Salary DESC, EmployeeId ASC
        ) AS RowNo
    FROM Employees
)
SELECT EmployeeId, EmployeeName, Salary
FROM RankedEmployees
WHERE RowNo <= 5
ORDER BY RowNo;
```

এটি ঠিক পাঁচটি row দেয়, যদি অন্তত পাঁচ employee থাকে। `EmployeeId` tie-breaker দেওয়ায় order deterministic। Tie থাকা সব employee দরকার হলে `DENSE_RANK() <= 5` ব্যবহার করুন; তখন পাঁচটির বেশি row আসতে পারে।

### সহজ SQL Server solution

```sql
SELECT TOP (5)
    EmployeeId,
    EmployeeName,
    Salary
FROM Employees
ORDER BY Salary DESC, EmployeeId ASC;
```

Tie-সহ সবাই চাইলে `TOP (5) WITH TIES` এবং salary-only ordering বিবেচনা করা যায়।

---

## প্রশ্ন ৫: সবচেয়ে কম Salary পাওয়া 5 employee বের করুন

```sql
SELECT TOP (5)
    EmployeeId,
    EmployeeName,
    Salary
FROM Employees
ORDER BY Salary ASC, EmployeeId ASC;
```

Ascending order-এ lowest প্রথম। Stable tie-breaker ছাড়া একই salary-র row order execution ভেদে বদলাতে পারে।

---

## প্রশ্ন ৬: `ROW_NUMBER`, `RANK`, `DENSE_RANK`-এর পার্থক্য দেখান

```sql
SELECT
    EmployeeName,
    Salary,
    ROW_NUMBER() OVER (ORDER BY Salary DESC) AS RowNo,
    RANK()       OVER (ORDER BY Salary DESC) AS RankNo,
    DENSE_RANK() OVER (ORDER BY Salary DESC) AS DenseRankNo
FROM Employees;
```

ধরি salary: 90000, 80000, 80000, 70000, 60000।

| Salary | ROW_NUMBER | RANK | DENSE_RANK |
|---:|---:|---:|---:|
| 90000 | 1 | 1 | 1 |
| 80000 | 2 | 2 | 2 |
| 80000 | 3 | 2 | 2 |
| 70000 | 4 | 4 | 3 |
| 60000 | 5 | 5 | 4 |

- `ROW_NUMBER`: প্রতিটি row unique sequence।
- `RANK`: tie একই rank, পরের rank gap।
- `DENSE_RANK`: tie একই rank, gap নেই।

Pagination/deduplication-এ `ROW_NUMBER`; competition rank-এ `RANK`; Nth distinct value-এ `DENSE_RANK`।

---

## প্রশ্ন ৭: Department-wise Highest Salary পাওয়া সব employee বের করুন

```sql
WITH DepartmentSalaryRank AS
(
    SELECT
        EmployeeId,
        EmployeeName,
        DepartmentId,
        Salary,
        DENSE_RANK() OVER
        (
            PARTITION BY DepartmentId
            ORDER BY Salary DESC
        ) AS RankNo
    FROM Employees
)
SELECT
    EmployeeId,
    EmployeeName,
    DepartmentId,
    Salary
FROM DepartmentSalaryRank
WHERE RankNo = 1
ORDER BY DepartmentId, EmployeeId;
```

`PARTITION BY DepartmentId` প্রতিটি department-এর ranking আবার 1 থেকে শুরু করে। একই highest salary পাওয়া দুই employee-ই আসে।

### Aggregate + Join alternative

```sql
WITH DepartmentMaximum AS
(
    SELECT DepartmentId, MAX(Salary) AS MaximumSalary
    FROM Employees
    GROUP BY DepartmentId
)
SELECT e.EmployeeId, e.EmployeeName, e.DepartmentId, e.Salary
FROM Employees e
INNER JOIN DepartmentMaximum dm
    ON dm.DepartmentId = e.DepartmentId
   AND dm.MaximumSalary = e.Salary;
```

`DepartmentId NULL` employee aggregate-এ group হলেও `NULL = NULL` true নয়, তাই join-এ আসবে না। Unassigned employees আলাদাভাবে চাইলে null-safe condition দরকার।

---

## প্রশ্ন ৮: Department-wise 2nd Highest Salary বের করুন

```sql
WITH DepartmentSalaryRank AS
(
    SELECT
        EmployeeId,
        EmployeeName,
        DepartmentId,
        Salary,
        DENSE_RANK() OVER
        (
            PARTITION BY DepartmentId
            ORDER BY Salary DESC
        ) AS RankNo
    FROM Employees
)
SELECT EmployeeId, EmployeeName, DepartmentId, Salary
FROM DepartmentSalaryRank
WHERE RankNo = 2;
```

কোনো department-এ একটিই distinct salary থাকলে সেই department-এর result থাকবে না। Interviewer null row চান কি না clarify করুন।

---

## প্রশ্ন ৯: প্রত্যেক employee-এর Salary তার department average-এর চেয়ে বেশি কি না বের করুন

```sql
WITH EmployeeWithAverage AS
(
    SELECT
        EmployeeId,
        EmployeeName,
        DepartmentId,
        Salary,
        AVG(Salary) OVER (PARTITION BY DepartmentId) AS DepartmentAverage
    FROM Employees
)
SELECT
    EmployeeId,
    EmployeeName,
    DepartmentId,
    Salary,
    DepartmentAverage
FROM EmployeeWithAverage
WHERE Salary > DepartmentAverage;
```

Window aggregate row collapse করে না; employee detail-এর পাশে department average দেয়। `decimal` scale result DB type অনুযায়ী হতে পারে।

---

## প্রশ্ন ১০: Employee Salary-কে High, Medium, Low category-তে ভাগ করুন

```sql
SELECT
    EmployeeId,
    EmployeeName,
    Salary,
    CASE
        WHEN Salary >= 100000 THEN 'High'
        WHEN Salary >= 50000  THEN 'Medium'
        ELSE 'Low'
    END AS SalaryLevel
FROM Employees
ORDER BY Salary DESC;
```

`CASE` top-to-bottom evaluate করে। তাই `>= 100000` আগে। `>= 50000` আগে দিলে 120000-ও Medium হয়ে যেত, কারণ প্রথম matching branch-এ থামে। Production-এ threshold frequently বদলালে configuration table ভালো।

---

## প্রশ্ন ১১: প্রত্যেক Department-এর মোট Salary, Average Salary ও employee count বের করুন

```sql
SELECT
    d.DepartmentId,
    d.DepartmentName,
    COUNT(e.EmployeeId) AS EmployeeCount,
    COALESCE(SUM(e.Salary), 0) AS TotalSalary,
    COALESCE(AVG(e.Salary), 0) AS AverageSalary
FROM Departments d
LEFT JOIN Employees e
    ON e.DepartmentId = d.DepartmentId
GROUP BY
    d.DepartmentId,
    d.DepartmentName
ORDER BY d.DepartmentId;
```

`LEFT JOIN`-এ employee না থাকা Legal department-ও আসে। `COUNT(e.EmployeeId)` zero দেয়; `COUNT(*)` দিলে outer row-এর কারণে 1 দেখাতে পারত। `SUM/AVG` null হলে `COALESCE` zero করেছে।

---

## প্রশ্ন ১২: Running Total Salary বের করুন

```sql
SELECT
    EmployeeId,
    EmployeeName,
    HireDate,
    Salary,
    SUM(Salary) OVER
    (
        ORDER BY HireDate, EmployeeId
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS RunningSalaryTotal
FROM Employees
ORDER BY HireDate, EmployeeId;
```

প্রথম row থেকে current row পর্যন্ত salary যোগ হয়। `ROWS` frame explicit করা এবং unique tie-breaker ব্যবহার predictable behavior দেয়। Department-wise চাইলে `PARTITION BY DepartmentId` যোগ করুন।

---

## প্রশ্ন ১৩: আগের employee Salary-এর সঙ্গে বর্তমান Salary compare করুন

```sql
WITH SalaryHistory AS
(
    SELECT
        EmployeeId,
        EmployeeName,
        HireDate,
        Salary,
        LAG(Salary) OVER
        (
            ORDER BY HireDate, EmployeeId
        ) AS PreviousEmployeeSalary
    FROM Employees
)
SELECT
    EmployeeId,
    EmployeeName,
    Salary,
    PreviousEmployeeSalary,
    Salary - PreviousEmployeeSalary AS Difference
FROM SalaryHistory;
```

`LAG` আগের ordered row-এর value দেয়; self join ছাড়াই comparison। প্রথম row-এর previous value null, তাই difference null। এটি employee-এর historical salary table নয়—এখানে hire-date ordering-এর previous employee compare হচ্ছে। Requirement language পরিষ্কার করুন।

---

## প্রশ্ন ১৪: Salary distribution-এর top 10 percent employee বের করুন

```sql
WITH SalaryPercentile AS
(
    SELECT
        EmployeeId,
        EmployeeName,
        Salary,
        CUME_DIST() OVER (ORDER BY Salary DESC) AS Distribution
    FROM Employees
)
SELECT EmployeeId, EmployeeName, Salary
FROM SalaryPercentile
WHERE Distribution <= 0.10;
```

Tie ও ছোট dataset-এ result expectation আলাদা হতে পারে। ঠিক row count চাইলে `TOP (10) PERCENT`; distribution-based rank চাইলে `CUME_DIST`/`PERCENT_RANK`। Interviewer-এর definition জিজ্ঞেস করুন।

---

# Part 3: Self Join ও Hierarchy

## প্রশ্ন ১৫: Manager-এর চেয়ে বেশি Salary পাওয়া employee বের করুন

```sql
SELECT
    e.EmployeeId,
    e.EmployeeName AS Employee,
    e.Salary AS EmployeeSalary,
    m.EmployeeName AS Manager,
    m.Salary AS ManagerSalary
FROM Employees e
INNER JOIN Employees m
    ON e.ManagerId = m.EmployeeId
WHERE e.Salary > m.Salary;
```

একই table দুই role-এ ব্যবহৃত: `e` employee row, `m` manager row। এটিই self join। ManagerId null বা invalid হলে inner join-এ employee আসে না। Manager না থাকা employee-ও দেখাতে চাইলে `LEFT JOIN`।

---

## প্রশ্ন ১৬: Manager এবং তার direct report count বের করুন

```sql
SELECT
    m.EmployeeId AS ManagerId,
    m.EmployeeName AS ManagerName,
    COUNT(e.EmployeeId) AS DirectReportCount
FROM Employees m
INNER JOIN Employees e
    ON e.ManagerId = m.EmployeeId
GROUP BY
    m.EmployeeId,
    m.EmployeeName
ORDER BY DirectReportCount DESC;
```

শুধু অন্তত একটি report থাকা manager আসে। সব employee এবং zero count চাইলে Employees `m` থেকে `LEFT JOIN` করুন।

---

## প্রশ্ন ১৭: কোনো direct report নেই এমন employee বের করুন

```sql
SELECT
    e.EmployeeId,
    e.EmployeeName
FROM Employees e
WHERE NOT EXISTS
(
    SELECT 1
    FROM Employees report
    WHERE report.ManagerId = e.EmployeeId
);
```

Correlated subquery প্রতিটি candidate employee-এর জন্য matching report existence পরীক্ষা করে। `SELECT 1` convention—EXISTS actual selected column ব্যবহার করে না।

---

## প্রশ্ন ১৮: Recursive CTE দিয়ে একটি Manager-এর পুরো hierarchy বের করুন

```sql
DECLARE @TopManagerId int = 1;

WITH EmployeeHierarchy AS
(
    SELECT
        EmployeeId,
        EmployeeName,
        ManagerId,
        0 AS HierarchyLevel,
        CAST(EmployeeName AS varchar(max)) AS ReportingPath
    FROM Employees
    WHERE EmployeeId = @TopManagerId

    UNION ALL

    SELECT
        e.EmployeeId,
        e.EmployeeName,
        e.ManagerId,
        h.HierarchyLevel + 1,
        CAST(h.ReportingPath + ' -> ' + e.EmployeeName AS varchar(max))
    FROM Employees e
    INNER JOIN EmployeeHierarchy h
        ON e.ManagerId = h.EmployeeId
)
SELECT *
FROM EmployeeHierarchy
ORDER BY HierarchyLevel, EmployeeId
OPTION (MAXRECURSION 100);
```

Anchor query top manager নেয়। Recursive member আগের level-এর direct reports নেয়। Data-তে circular ManagerId থাকলে recursion problem; database/application validation এবং `MAXRECURSION` safety দরকার।

---

# Part 4: Duplicate ও Unique Data

## প্রশ্ন ১৯: Duplicate Email বের করুন

```sql
SELECT
    Email,
    COUNT(*) AS TotalOccurrences
FROM Employees
WHERE Email IS NOT NULL
GROUP BY Email
HAVING COUNT(*) > 1;
```

`WHERE Email IS NOT NULL` না দিলে একাধিক null একটি duplicate group হিসেবে আসতে পারে, যদিও business অর্থে missing email duplicate নাও হতে পারে। Case-insensitive collation-এ `A@x.com` এবং `a@x.com` একই group হতে পারে। Whitespace/normalization policyও গুরুত্বপূর্ণ।

---

## প্রশ্ন ২০: Duplicate record delete করে সবচেয়ে ছোট ID রাখুন

প্রথমে duplicate preview:

```sql
WITH DuplicateRows AS
(
    SELECT
        EmployeeId,
        EmployeeName,
        Salary,
        ROW_NUMBER() OVER
        (
            PARTITION BY EmployeeName, Salary
            ORDER BY EmployeeId
        ) AS RowNo
    FROM Employees
)
SELECT *
FROM DuplicateRows
WHERE RowNo > 1;
```

যাচাইয়ের পরে transaction-এর মধ্যে delete:

```sql
BEGIN TRANSACTION;

WITH DuplicateRows AS
(
    SELECT
        EmployeeId,
        ROW_NUMBER() OVER
        (
            PARTITION BY EmployeeName, Salary
            ORDER BY EmployeeId
        ) AS RowNo
    FROM Employees
)
DELETE FROM DuplicateRows
WHERE RowNo > 1;

-- ফল যাচাই করে COMMIT; ভুল হলে ROLLBACK;
ROLLBACK;
```

`RowNo = 1` smallest EmployeeId row রাখে। Real duplicate key `EmployeeName, Salary` কি না business-এর সঙ্গে নিশ্চিত করুন। Delete করার পর unique constraint/index যোগ না করলে duplicate আবার আসবে।

---

## প্রশ্ন ২১: Self Join দিয়ে duplicate delete করুন

```sql
DELETE older
FROM Person older
INNER JOIN Person keeper
    ON keeper.Email = older.Email
   AND keeper.Id < older.Id;
```

একই Email-এর জন্য যার চেয়ে ছোট ID আছে, সেই বড় ID row delete হয়। Group-এ smallest ID থাকে। তবে তিনটি duplicate থাকলে join output-এ একটি target row একাধিক matching keeper পেতে পারে; SQL Server target row একবার delete করে। `ROW_NUMBER` solution সাধারণত intent বেশি পরিষ্কার। Null email-এ `NULL = NULL` true নয়, তাই null duplicate delete হবে না।

---

## প্রশ্ন ২২: শুধু একবার থাকা Unique Email বের করুন

```sql
SELECT Email
FROM Person
WHERE Email IS NOT NULL
GROUP BY Email
HAVING COUNT(*) = 1;
```

এখানে “unique email” মানে table-এ ঠিক একবার এসেছে। Database constraint অর্থে unique করতে চাইলে:

```sql
CREATE UNIQUE INDEX UX_Person_Email
ON Person(Email)
WHERE Email IS NOT NULL;
```

Filtered unique index non-null email duplicate আটকায় এবং multiple null allow করে।

### Window alternative

```sql
WITH EmailCounts AS
(
    SELECT
        Id,
        Email,
        COUNT(*) OVER (PARTITION BY Email) AS Total
    FROM Person
    WHERE Email IS NOT NULL
)
SELECT Email
FROM EmailCounts
WHERE Total = 1;
```

Count 1 মানেই একটিই row, তাই এখানে `DISTINCT` প্রয়োজন নেই।

---

# Part 5: Missing Records, Anti Join ও EXISTS

## প্রশ্ন ২৩: Bonus না পাওয়া Worker-এর ID বের করুন

```sql
SELECT w.WorkerId
FROM Worker w
LEFT JOIN Bonus b
    ON b.WorkerRefId = w.WorkerId
WHERE b.WorkerRefId IS NULL;
```

LEFT JOIN সব worker রাখে। Bonus match না হলে `b` side-এর column null, তাই missing worker filter করা যায়।

### `NOT EXISTS` alternative

```sql
SELECT w.WorkerId
FROM Worker w
WHERE NOT EXISTS
(
    SELECT 1
    FROM Bonus b
    WHERE b.WorkerRefId = w.WorkerId
);
```

এক Worker-এর multiple bonus row থাকলেও `NOT EXISTS` duplicate তৈরি করে না এবং intent পরিষ্কার। Missing relationship query-তে এটি excellent default।

---

## প্রশ্ন ২৪: কখনো Order না করা Customer বের করুন

```sql
SELECT c.CustomerName AS Customer
FROM Customers c
WHERE NOT EXISTS
(
    SELECT 1
    FROM Orders o
    WHERE o.CustomerId = c.CustomerId
);
```

### LEFT JOIN solution

```sql
SELECT c.CustomerName AS Customer
FROM Customers c
LEFT JOIN Orders o
    ON o.CustomerId = c.CustomerId
WHERE o.OrderId IS NULL;
```

Right table-এর non-null key `OrderId` check করা সবচেয়ে পরিষ্কার। `NOT IN` subquery-তে null থাকলে SQL three-valued logic-এর কারণে unexpected empty result হতে পারে; `NOT EXISTS` safer।

---

## প্রশ্ন ২৫: কোনো Employee নেই এমন Department বের করুন

```sql
SELECT
    d.DepartmentId,
    d.DepartmentName
FROM Departments d
WHERE NOT EXISTS
(
    SELECT 1
    FROM Employees e
    WHERE e.DepartmentId = d.DepartmentId
);
```

Sample data-তে Legal department আসবে। Department master-এর unused value report/cleanup-এ এটি common query।

---

## প্রশ্ন ২৬: Order আছে কিন্তু valid Customer নেই—Orphan record বের করুন

```sql
SELECT o.*
FROM Orders o
LEFT JOIN Customers c
    ON c.CustomerId = o.CustomerId
WHERE c.CustomerId IS NULL;
```

Foreign key থাকলে সাধারণত এমন row insert হবে না। `o.CustomerId IS NULL` row-ও orphan হিসেবে আসবে। শুধু non-null invalid reference চাইলে `AND o.CustomerId IS NOT NULL` যোগ করুন। Root fix হলো foreign key এবং clean import process।

---

# Part 6: GROUP BY, HAVING ও Aggregation

## প্রশ্ন ২৭: ৪ জনের কম Worker থাকা Department বের করুন

```sql
SELECT
    Department,
    COUNT(*) AS WorkerCount
FROM Worker
GROUP BY Department
HAVING COUNT(*) < 4;
```

`WHERE` grouping-এর আগে individual row filter করে; `HAVING` grouping-এর পরে aggregate group filter করে। SQL Server-এ একই level-এর `WorkerCount` alias `HAVING`-এ ব্যবহার না করে `COUNT(*)` repeat করুন।

### শূন্য Worker থাকা Department-ও চাইলে

```sql
SELECT
    d.DepartmentId,
    d.DepartmentName,
    COUNT(w.WorkerId) AS WorkerCount
FROM Departments d
LEFT JOIN Worker w
    ON w.DepartmentId = d.DepartmentId
GROUP BY d.DepartmentId, d.DepartmentName
HAVING COUNT(w.WorkerId) < 4;
```

`COUNT(w.WorkerId)` zero দেয়; `COUNT(*)` outer row-এর কারণে zero department-এ 1 দেখাতে পারত।

---

## প্রশ্ন ২৮: অন্তত ৫ distinct Student থাকা Class বের করুন

```sql
SELECT ClassName
FROM Courses
GROUP BY ClassName
HAVING COUNT(DISTINCT StudentId) >= 5;
```

এক student একই class-এ duplicate enrollment row থাকলে `DISTINCT` তাকে একবার গণনা করে। Schema-তে `(ClassName, StudentId)` unique constraint থাকলে plain `COUNT(*)` যথেষ্ট।

---

## প্রশ্ন ২৯: সবচেয়ে বেশি Order করা Customer বের করুন

```sql
WITH CustomerOrders AS
(
    SELECT CustomerId, COUNT(*) AS TotalOrders
    FROM Orders
    GROUP BY CustomerId
),
RankedCustomers AS
(
    SELECT
        CustomerId,
        TotalOrders,
        DENSE_RANK() OVER (ORDER BY TotalOrders DESC) AS RankNo
    FROM CustomerOrders
)
SELECT CustomerId, TotalOrders
FROM RankedCustomers
WHERE RankNo = 1;
```

Tie হলে সব maximum customer আসে। `ROW_NUMBER` একজন arbitrary winner দিতে পারে। Alternative:

```sql
SELECT TOP (1) WITH TIES
    CustomerId,
    COUNT(*) AS TotalOrders
FROM Orders
GROUP BY CustomerId
ORDER BY COUNT(*) DESC;
```

---

## প্রশ্ন ৩০: প্রতিমাসে মোট Sales এবং আগের মাসের তুলনায় Growth বের করুন

```sql
WITH MonthlySales AS
(
    SELECT
        DATEFROMPARTS(YEAR(OrderDate), MONTH(OrderDate), 1) AS SalesMonth,
        SUM(TotalAmount) AS TotalSales
    FROM Orders
    GROUP BY DATEFROMPARTS(YEAR(OrderDate), MONTH(OrderDate), 1)
),
SalesWithPrevious AS
(
    SELECT
        SalesMonth,
        TotalSales,
        LAG(TotalSales) OVER (ORDER BY SalesMonth) AS PreviousMonthSales
    FROM MonthlySales
)
SELECT
    SalesMonth,
    TotalSales,
    PreviousMonthSales,
    TotalSales - PreviousMonthSales AS GrowthAmount,
    CAST
    (
        100.0 * (TotalSales - PreviousMonthSales)
        / NULLIF(PreviousMonthSales, 0)
        AS decimal(10,2)
    ) AS GrowthPercent
FROM SalesWithPrevious
ORDER BY SalesMonth;
```

`NULLIF` divide-by-zero আটকায়। Missing month থাকলে `LAG` previous available month নেয়; exact calendar comparison-এর জন্য calendar table দিয়ে zero-sales month fill করতে হবে।

---

## প্রশ্ন ৩১: Conditional Aggregation দিয়ে Order Status count করুন

```sql
SELECT
    CustomerId,
    COUNT(*) AS TotalOrders,
    SUM(CASE WHEN Status = 'Completed' THEN 1 ELSE 0 END) AS CompletedOrders,
    SUM(CASE WHEN Status = 'Cancelled' THEN 1 ELSE 0 END) AS CancelledOrders,
    SUM(CASE WHEN Status = 'Pending'   THEN 1 ELSE 0 END) AS PendingOrders
FROM Orders
GROUP BY CustomerId;
```

এক scan-এ multiple category count হয়। Status null/unknown হলে total-এ থাকবে, listed category count-এ নয়।

---

## প্রশ্ন ৩২: RED company-তে কোনো sale করেনি এমন Sales Person বের করুন

```sql
SELECT s.SalesId, s.SalesName
FROM SalesPersons s
WHERE NOT EXISTS
(
    SELECT 1
    FROM Orders o
    INNER JOIN Companies c
        ON c.CompanyId = o.CompanyId
    WHERE o.SalesId = s.SalesId
      AND c.CompanyName = 'RED'
);
```

এতে কোনো order না করা salesperson-ও আসে, কারণ তারও RED order নেই। অন্তত একটি sale থাকতে হবে হলে আরেকটি `EXISTS` যোগ করুন।

### Conditional aggregate alternative

```sql
SELECT s.SalesId, s.SalesName
FROM SalesPersons s
LEFT JOIN Orders o ON o.SalesId = s.SalesId
LEFT JOIN Companies c ON c.CompanyId = o.CompanyId
GROUP BY s.SalesId, s.SalesName
HAVING MAX(CASE WHEN c.CompanyName = 'RED' THEN 1 ELSE 0 END) = 0;
```

---

# Part 7: Date ও Consecutive Data

## প্রশ্ন ৩৩: আগের দিনের চেয়ে Temperature বেশি এমন দিন বের করুন

```sql
SELECT currentDay.Id
FROM Weather currentDay
INNER JOIN Weather previousDay
    ON previousDay.RecordDate = DATEADD(day, -1, currentDay.RecordDate)
WHERE currentDay.Temperature > previousDay.Temperature;
```

এটি exact previous calendar day match করে। SQL Server `DATEDIFF` alternative:

```sql
SELECT w1.Id
FROM Weather w1
INNER JOIN Weather w2
    ON DATEDIFF(day, w2.RecordDate, w1.RecordDate) = 1
WHERE w1.Temperature > w2.Temperature;
```

প্রথম form date column-এ function না দেওয়ায় index usage-এর জন্য সাধারণত বেশি friendly। এক date-এ multiple row থাকলে unique constraint বা daily aggregation দরকার।

---

## প্রশ্ন ৩৪: প্রত্যেক Player-এর প্রথম Login Date বের করুন

```sql
SELECT
    PlayerId,
    MIN(EventDate) AS FirstLogin
FROM Activity
GROUP BY PlayerId;
```

শুধু earliest date চাইলে aggregate সবচেয়ে সহজ। প্রথম activity-এর DeviceId-সহ full row চাইলে:

```sql
WITH FirstActivity AS
(
    SELECT
        PlayerId,
        DeviceId,
        EventDate,
        ROW_NUMBER() OVER
        (
            PARTITION BY PlayerId
            ORDER BY EventDate, ActivityId
        ) AS RowNo
    FROM Activity
)
SELECT PlayerId, DeviceId, EventDate AS FirstLogin
FROM FirstActivity
WHERE RowNo = 1;
```

`MIN(...) OVER` + `DISTINCT` কাজ করলেও simple aggregation অপ্রয়োজনীয় duplicate work কমায়।

---

## প্রশ্ন ৩৫: টানা ৩ দিন Login করা User বের করুন

```sql
WITH DistinctLogins AS
(
    SELECT DISTINCT UserId, LoginDate
    FROM UserLogins
),
GroupedDates AS
(
    SELECT
        UserId,
        LoginDate,
        DATEADD
        (
            day,
            -ROW_NUMBER() OVER
             (PARTITION BY UserId ORDER BY LoginDate),
            LoginDate
        ) AS DateGroup
    FROM DistinctLogins
)
SELECT UserId
FROM GroupedDates
GROUP BY UserId, DateGroup
HAVING COUNT(*) >= 3;
```

Consecutive date-এর `LoginDate - row_number` একই anchor দেয়। একই anchor-এর row group করে streak length পাওয়া যায়। একদিনে multiple login `DISTINCT` দিয়ে একদিন গণনা হয়েছে। এটি gaps-and-islands technique।

---

## প্রশ্ন ৩৬: গত ৩০ দিনে Order করেনি এমন active Customer বের করুন

```sql
DECLARE @AsOfDate date = CAST(GETDATE() AS date);

SELECT c.CustomerId, c.CustomerName
FROM Customers c
WHERE c.IsActive = 1
  AND NOT EXISTS
  (
      SELECT 1
      FROM Orders o
      WHERE o.CustomerId = c.CustomerId
        AND o.OrderDate >= DATEADD(day, -30, @AsOfDate)
        AND o.OrderDate <  DATEADD(day, 1, @AsOfDate)
  );
```

Half-open range timestamp থাকলেও current date-এর সম্পূর্ণ সময় অন্তর্ভুক্ত করে। Never-ordered customer-ও আসে; আগে অন্তত একবার order করা customer চাইলে আরেকটি `EXISTS` দিন।

---

## প্রশ্ন ৩৭: প্রত্যেক Account-এর মাসের latest available Balance বের করুন

```sql
WITH MonthlyBalance AS
(
    SELECT
        AccountId,
        BalanceDate,
        Balance,
        ROW_NUMBER() OVER
        (
            PARTITION BY
                AccountId,
                YEAR(BalanceDate),
                MONTH(BalanceDate)
            ORDER BY BalanceDate DESC, BalanceId DESC
        ) AS RowNo
    FROM AccountBalances
)
SELECT AccountId, BalanceDate, Balance
FROM MonthlyBalance
WHERE RowNo = 1;
```

এটি মাসের last available snapshot; exact calendar month-end নয়। Exact last-day row চাইলে `BalanceDate = EOMONTH(BalanceDate)` condition দরকার।

---

# Part 8: LeetCode-style Problems

## প্রশ্ন ৩৮: Bonus 1000-এর কম অথবা Bonus নেই এমন Employee

```sql
SELECT
    e.EmployeeName,
    b.BonusAmount
FROM Employees e
LEFT JOIN Bonuses b
    ON b.EmployeeId = e.EmployeeId
WHERE b.BonusAmount < 1000
   OR b.BonusAmount IS NULL;
```

`LEFT JOIN` না হলে bonus না থাকা employee বাদ যায়। Employee প্রতি multiple bonus row থাকলে total bonus আগে group করুন, নইলে একটি ছোট bonus row থাকার কারণে employee আসতে পারে যদিও তার total 1000-এর বেশি।

---

## প্রশ্ন ৩৯: Triangle তৈরি করা যায় কি না

```sql
SELECT
    X,
    Y,
    Z,
    CASE
        WHEN X > 0 AND Y > 0 AND Z > 0
         AND X + Y > Z
         AND X + Z > Y
         AND Y + Z > X
        THEN 'Yes'
        ELSE 'No'
    END AS IsTriangle
FROM Triangle;
```

তিন side positive এবং যেকোনো দুই side-এর sum তৃতীয়টির চেয়ে strictly বেশি হতে হবে। Very large integer হলে addition overflow এড়াতে appropriate numeric type নিন।

---

## প্রশ্ন ৪০: সবচেয়ে বড় Single Number বের করুন

Single number মানে table-এ ঠিক একবার আছে।

```sql
SELECT MAX(NumberValue) AS LargestSingleNumber
FROM
(
    SELECT NumberValue
    FROM MyNumbers
    GROUP BY NumberValue
    HAVING COUNT(*) = 1
) singleNumbers;
```

কোনো single number না থাকলে aggregate `MAX` null দেয়। Filtered set-এর maximum-ই যথেষ্ট; অতিরিক্ত `ROW_NUMBER` CTE প্রয়োজন নেই।

---

## প্রশ্ন ৪১: Employee-এর Gender/Sex value swap করুন

```sql
UPDATE Employees
SET Gender = CASE
    WHEN Gender = 'M' THEN 'F'
    WHEN Gender = 'F' THEN 'M'
    ELSE Gender
END;
```

`ELSE Gender` unknown/null value অপরিবর্তিত রাখে। `ELSE` না দিলে unmatched value null হয়ে যেত। Production update-এর আগে:

```sql
SELECT EmployeeId, Gender,
       CASE WHEN Gender = 'M' THEN 'F'
            WHEN Gender = 'F' THEN 'M'
            ELSE Gender END AS NewGender
FROM Employees;
```

Preview করে transaction/backup policy মেনে update করুন।

---

## প্রশ্ন ৪২: Project-wise Average Experience বের করুন

```sql
SELECT
    p.ProjectId,
    CAST(ROUND(AVG(CAST(e.ExperienceYears AS decimal(10,2))), 2)
         AS decimal(10,2)) AS AverageYears
FROM Projects p
INNER JOIN Employees e
    ON e.EmployeeId = p.EmployeeId
GROUP BY p.ProjectId;
```

Integer column-এর `AVG` result type/truncation concern এড়াতে decimal cast করা হয়েছে। Project assignment-এর matching employee থাকা বাধ্যতামূলক হলে `INNER JOIN`। Left join-এ orphan project row group হতে পারে; valid FK থাকলে orphan হবে না।

---

## প্রশ্ন ৪৩: প্রতিটি Product-এর প্রথম বিক্রির Year, Quantity ও Price বের করুন

```sql
WITH FirstSale AS
(
    SELECT
        ProductId,
        SaleYear,
        Quantity,
        Price,
        ROW_NUMBER() OVER
        (
            PARTITION BY ProductId
            ORDER BY SaleYear, SaleId
        ) AS RowNo
    FROM Sales
)
SELECT ProductId, SaleYear AS FirstYear, Quantity, Price
FROM FirstSale
WHERE RowNo = 1;
```

একই first year-এ multiple sale থাকলে প্রশ্নটি কি সব row চায় নাকি একটি row—clarify করুন। সব first-year row চাইলে `MIN(SaleYear) OVER` দিয়ে filter করুন।

---

## প্রশ্ন ৪৪: সব Product কিনেছে এমন Customer বের করুন

```sql
SELECT s.CustomerId
FROM Sales s
GROUP BY s.CustomerId
HAVING COUNT(DISTINCT s.ProductId) =
       (SELECT COUNT(*) FROM Products);
```

Sales-এ invalid ProductId foreign key দিয়ে আটকানো ধরে নেওয়া হয়েছে। Products table empty হলে mathematically সব customer qualify কি না business question; Sales থেকে শুরু করায় কোনো row আসবে না। Relational division-এর classic interview problem।

### Double NOT EXISTS alternative

```sql
SELECT c.CustomerId
FROM Customers c
WHERE NOT EXISTS
(
    SELECT 1
    FROM Products p
    WHERE NOT EXISTS
    (
        SELECT 1
        FROM Sales s
        WHERE s.CustomerId = c.CustomerId
          AND s.ProductId = p.ProductId
    )
);
```

অর্থ: এমন কোনো product নেই যা customer কেনেনি।

---

## প্রশ্ন ৪৫: Consecutive তিনবার একই Number এসেছে—সেই Number বের করুন

```sql
WITH NumberSequence AS
(
    SELECT
        Id,
        NumberValue,
        LAG(NumberValue, 1) OVER (ORDER BY Id) AS Previous1,
        LAG(NumberValue, 2) OVER (ORDER BY Id) AS Previous2
    FROM Logs
)
SELECT DISTINCT NumberValue AS ConsecutiveNumber
FROM NumberSequence
WHERE NumberValue = Previous1
  AND NumberValue = Previous2;
```

Id sequence order নির্ধারণ করছে। ID gap থাকলেও consecutive row বোঝানো হয়েছে; consecutive numeric ID চাইলে `LAG(Id)`-ও check করুন।

---

## প্রশ্ন ৪৬: প্রতিটি Department-এর Top 3 distinct Salary পাওয়া employee

```sql
WITH Ranked AS
(
    SELECT
        EmployeeId,
        EmployeeName,
        DepartmentId,
        Salary,
        DENSE_RANK() OVER
        (
            PARTITION BY DepartmentId
            ORDER BY Salary DESC
        ) AS SalaryRank
    FROM Employees
)
SELECT EmployeeId, EmployeeName, DepartmentId, Salary
FROM Ranked
WHERE SalaryRank <= 3
ORDER BY DepartmentId, Salary DESC, EmployeeId;
```

Tie-সহ top 3 salary levels। ঠিক তিন employee per department চাইলে `ROW_NUMBER`, কিন্তু tie arbitrary break করতে deterministic column যোগ করুন।

---

## প্রশ্ন ৪৭: প্রথম order-এর পরের দিন আবার order করা Customer-এর percentage

```sql
WITH FirstOrders AS
(
    SELECT CustomerId, MIN(OrderDate) AS FirstOrderDate
    FROM Orders
    GROUP BY CustomerId
),
CustomerFlags AS
(
    SELECT
        f.CustomerId,
        CASE WHEN EXISTS
        (
            SELECT 1
            FROM Orders o
            WHERE o.CustomerId = f.CustomerId
              AND CAST(o.OrderDate AS date) = DATEADD(day, 1, f.FirstOrderDate)
        ) THEN 1.0 ELSE 0.0 END AS ReturnedNextDay
    FROM FirstOrders f
)
SELECT CAST(100.0 * AVG(ReturnedNextDay) AS decimal(10,2)) AS Percentage
FROM CustomerFlags;
```

OrderDate datetime হলে FirstOrderDate cast/normalization consistent করতে হবে। Empty customer set-এ AVG null। এটি retention-style question।

---

## প্রশ্ন ৪৮: সবচেয়ে বেশিবার Order হওয়া Product বের করুন

```sql
WITH ProductCounts AS
(
    SELECT
        ProductId,
        COUNT(*) AS OrderCount
    FROM OrderItems
    GROUP BY ProductId
),
Ranked AS
(
    SELECT
        ProductId,
        OrderCount,
        DENSE_RANK() OVER (ORDER BY OrderCount DESC) AS RankNo
    FROM ProductCounts
)
SELECT ProductId, OrderCount
FROM Ranked
WHERE RankNo = 1;
```

“সবচেয়ে বেশিবার” line count নাকি total quantity—clarify করুন। Quantity হলে `SUM(Quantity)`।

---

## প্রশ্ন ৪৯: যেসব Employee একই Salary পায় তাদের pair দেখান

```sql
SELECT
    e1.EmployeeName AS Employee1,
    e2.EmployeeName AS Employee2,
    e1.Salary
FROM Employees e1
INNER JOIN Employees e2
    ON e1.Salary = e2.Salary
   AND e1.EmployeeId < e2.EmployeeId;
```

`e1.EmployeeId < e2.EmployeeId` self-pair এবং reverse duplicate pair দুটোই আটকায়। যদি তিনজন একই salary পায়, তিনটি unique pair আসে। শুধু salary group চাইলে `GROUP BY Salary HAVING COUNT(*) > 1` সহজ।

---

## প্রশ্ন ৫০: প্রতিটি Customer-এর latest Order বের করুন

```sql
WITH LatestOrders AS
(
    SELECT
        OrderId,
        CustomerId,
        OrderDate,
        TotalAmount,
        ROW_NUMBER() OVER
        (
            PARTITION BY CustomerId
            ORDER BY OrderDate DESC, OrderId DESC
        ) AS RowNo
    FROM Orders
)
SELECT OrderId, CustomerId, OrderDate, TotalAmount
FROM LatestOrders
WHERE RowNo = 1;
```

Same timestamp-এ বড় OrderId winner। সব same-latest-time order চাইলে `RANK` এবং OrderId tie-breaker বাদ দিন। Index `(CustomerId, OrderDate DESC)` include columns query সাহায্য করতে পারে।

---

# Part 9: আরও গুরুত্বপূর্ণ Advanced Queries

## প্রশ্ন ৫১: Pagination query লিখুন

```sql
DECLARE @PageNumber int = 2;
DECLARE @PageSize int = 10;

SELECT EmployeeId, EmployeeName, Salary
FROM Employees
ORDER BY EmployeeId
OFFSET (@PageNumber - 1) * @PageSize ROWS
FETCH NEXT @PageSize ROWS ONLY;
```

`ORDER BY` বাধ্যতামূলক। Unique stable ordering না থাকলে duplicate/skip হতে পারে। Deep page-এ OFFSET অনেক row scan করতে পারে; keyset pagination:

```sql
DECLARE @LastEmployeeId int = 10;

SELECT TOP (10) EmployeeId, EmployeeName, Salary
FROM Employees
WHERE EmployeeId > @LastEmployeeId
ORDER BY EmployeeId;
```

---

## প্রশ্ন ৫২: Missing sequential ID বের করুন

```sql
WITH IdSequence AS
(
    SELECT
        EmployeeId,
        LEAD(EmployeeId) OVER (ORDER BY EmployeeId) AS NextId
    FROM Employees
)
SELECT EmployeeId + 1 AS FirstMissingId
FROM IdSequence
WHERE NextId > EmployeeId + 1;
```

প্রতিটি gap-এর প্রথম missing ID দেয়, gap-এর সব ID নয়। Identity sequence gap হওয়া স্বাভাবিক—rollback/delete-এর কারণে; ID continuous করার চেষ্টা সাধারণত উচিত নয়।

---

## প্রশ্ন ৫৩: Duplicate group-এর সব detail row বের করুন

```sql
WITH DuplicateKeys AS
(
    SELECT Email
    FROM Employees
    WHERE Email IS NOT NULL
    GROUP BY Email
    HAVING COUNT(*) > 1
)
SELECT e.*
FROM Employees e
INNER JOIN DuplicateKeys d
    ON d.Email = e.Email
ORDER BY e.Email, e.EmployeeId;
```

`GROUP BY` শুধু duplicate key দেয়; join করে পূর্ণ row পাওয়া যায়। Window count দিয়েও একই কাজ করা যায়।

---

## প্রশ্ন ৫৪: একই Department-এ Manager ছাড়া employee count করুন

```sql
SELECT
    DepartmentId,
    COUNT(*) AS EmployeesWithoutManager
FROM Employees
WHERE ManagerId IS NULL
GROUP BY DepartmentId;
```

`DepartmentId NULL` আলাদা group হবে। শুধু assigned department চাইলে `AND DepartmentId IS NOT NULL`।

---

## প্রশ্ন ৫৫: Department maximum ও minimum Salary-এর difference

```sql
SELECT
    DepartmentId,
    MAX(Salary) AS MaximumSalary,
    MIN(Salary) AS MinimumSalary,
    MAX(Salary) - MIN(Salary) AS SalaryRange
FROM Employees
GROUP BY DepartmentId;
```

এক employee department-এ range zero। Null salary থাকলে aggregate ignore করত; schema-তে salary non-null রাখা ভালো।

---

## প্রশ্ন ৫৬: Order total এবং item-calculated total mismatch বের করুন

```sql
WITH ItemTotals AS
(
    SELECT
        OrderId,
        SUM(Quantity * UnitPrice) AS CalculatedTotal
    FROM OrderItems
    GROUP BY OrderId
)
SELECT
    o.OrderId,
    o.TotalAmount,
    COALESCE(i.CalculatedTotal, 0) AS CalculatedTotal
FROM Orders o
LEFT JOIN ItemTotals i ON i.OrderId = o.OrderId
WHERE o.TotalAmount <> COALESCE(i.CalculatedTotal, 0);
```

Discount, tax, shipping থাকলে formula adjust করতে হবে। Decimal rounding policyও mismatch তৈরি করতে পারে। এটি data reconciliation query।

---

## প্রশ্ন ৫৭: Product কখনো বিক্রি হয়নি

```sql
SELECT p.ProductId, p.ProductName
FROM Products p
WHERE NOT EXISTS
(
    SELECT 1
    FROM OrderItems oi
    WHERE oi.ProductId = p.ProductId
);
```

Date range-এর মধ্যে unsold চাইলে subquery-তে Orders join ও date predicate যোগ করুন।

---

## প্রশ্ন ৫৮: প্রতিটি Customer-এর Order count, Customer না হারিয়ে

```sql
SELECT
    c.CustomerId,
    c.CustomerName,
    COUNT(o.OrderId) AS OrderCount
FROM Customers c
LEFT JOIN Orders o ON o.CustomerId = c.CustomerId
GROUP BY c.CustomerId, c.CustomerName;
```

`COUNT(o.OrderId)` no-match-এ zero। `COUNT(*)` দিলে outer placeholder row গণনা করে 1 হতো—common interview trap।

---

## প্রশ্ন ৫৯: Average-এর চেয়ে বেশি Order amount

```sql
SELECT OrderId, CustomerId, TotalAmount
FROM Orders
WHERE TotalAmount > (SELECT AVG(TotalAmount) FROM Orders);
```

নিজ customer-এর average-এর চেয়ে বেশি চাইলে window:

```sql
WITH OrderAverage AS
(
    SELECT *,
           AVG(TotalAmount) OVER (PARTITION BY CustomerId) AS CustomerAverage
    FROM Orders
)
SELECT OrderId, CustomerId, TotalAmount, CustomerAverage
FROM OrderAverage
WHERE TotalAmount > CustomerAverage;
```

---

## প্রশ্ন ৬০: Department অনুযায়ী employee নাম comma-separated করুন

```sql
SELECT
    DepartmentId,
    STRING_AGG(EmployeeName, ', ')
        WITHIN GROUP (ORDER BY EmployeeName) AS EmployeeNames
FROM Employees
GROUP BY DepartmentId;
```

SQL Server version compatibility যাচাই করুন। Very large result target type length-এর ওপর নির্ভর করতে পারে; প্রয়োজন হলে input `varchar(max)` cast করুন।

---

## প্রশ্ন ৬১: Pivot ছাড়া Month-wise conditional sales report

```sql
SELECT
    YEAR(OrderDate) AS SalesYear,
    SUM(CASE WHEN MONTH(OrderDate) = 1 THEN TotalAmount ELSE 0 END) AS January,
    SUM(CASE WHEN MONTH(OrderDate) = 2 THEN TotalAmount ELSE 0 END) AS February,
    SUM(CASE WHEN MONTH(OrderDate) = 3 THEN TotalAmount ELSE 0 END) AS March
FROM Orders
GROUP BY YEAR(OrderDate);
```

Fixed ছোট category-তে conditional aggregation PIVOT-এর চেয়ে সহজ। সব ১২ মাস যোগ করা যায়; dynamic unknown column হলে dynamic SQL লাগে এবং identifier whitelist করতে হবে।

---

## প্রশ্ন ৬২: একাধিক Department-এ কাজ করেছে এমন Employee

```sql
SELECT EmployeeId
FROM EmployeeDepartmentHistory
GROUP BY EmployeeId
HAVING COUNT(DISTINCT DepartmentId) > 1;
```

এক department-এ multiple history period থাকলেও DISTINCT একবার গণনা করে। Current assignment table দিয়ে historical প্রশ্নের উত্তর সম্ভব নয়—data model বুঝুন।

---

## প্রশ্ন ৬৩: Overlapping Leave date range খুঁজুন

```sql
SELECT
    a.LeaveId AS Leave1,
    b.LeaveId AS Leave2,
    a.EmployeeId
FROM EmployeeLeaves a
INNER JOIN EmployeeLeaves b
    ON b.EmployeeId = a.EmployeeId
   AND a.LeaveId < b.LeaveId
   AND a.StartDate <= b.EndDate
   AND b.StartDate <= a.EndDate;
```

দুই inclusive range overlap-এর standard condition। `<` duplicate reverse pair/self-pair আটকায়। EndDate exclusive হলে comparison বদলাবে।

---

## প্রশ্ন ৬৪: Stock negative হওয়ার আগে atomicভাবে কমান

```sql
DECLARE @ProductId int = 10;
DECLARE @Quantity int = 3;

UPDATE Products
SET StockQuantity = StockQuantity - @Quantity
WHERE ProductId = @ProductId
  AND StockQuantity >= @Quantity;

IF @@ROWCOUNT = 0
    THROW 50001, 'Product not found or insufficient stock.', 1;
```

Application-এর `SELECT stock` তারপর `UPDATE` race-safe নয়। এক statement condition concurrency-তে lost oversell আটকায়। Order insert-এর সঙ্গে transaction দরকার।

---

## প্রশ্ন ৬৫: Running stock balance বের করুন

```sql
SELECT
    ProductId,
    TransactionDate,
    TransactionId,
    QuantityChange,
    SUM(QuantityChange) OVER
    (
        PARTITION BY ProductId
        ORDER BY TransactionDate, TransactionId
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS RunningStock
FROM StockTransactions;
```

Purchase positive, sale/issue negative QuantityChange রাখলে running sum current balance history দেয়। Stable ordering-এর জন্য TransactionId যোগ করা হয়েছে।

---

## প্রশ্ন ৬৬: Latest row per group—`CROSS APPLY` solution

```sql
SELECT
    c.CustomerId,
    latest.OrderId,
    latest.OrderDate,
    latest.TotalAmount
FROM Customers c
CROSS APPLY
(
    SELECT TOP (1)
        o.OrderId,
        o.OrderDate,
        o.TotalAmount
    FROM Orders o
    WHERE o.CustomerId = c.CustomerId
    ORDER BY o.OrderDate DESC, o.OrderId DESC
) latest;
```

Order না থাকা customer বাদ যায়। রাখতে `OUTER APPLY`। `(CustomerId, OrderDate DESC)` index থাকলে per-customer seek efficient হতে পারে; window solution-এর সঙ্গে execution plan compare করুন।

---

## প্রশ্ন ৬৭: Duplicate Order request শনাক্ত করুন

```sql
SELECT
    CustomerId,
    IdempotencyKey,
    COUNT(*) AS DuplicateCount
FROM Orders
WHERE IdempotencyKey IS NOT NULL
GROUP BY CustomerId, IdempotencyKey
HAVING COUNT(*) > 1;
```

Detection যথেষ্ট নয়। Race-safe prevention:

```sql
CREATE UNIQUE INDEX UX_Orders_Customer_IdempotencyKey
ON Orders(CustomerId, IdempotencyKey)
WHERE IdempotencyKey IS NOT NULL;
```

---

## প্রশ্ন ৬৮: Soft-deleted row বাদ দিয়ে unique Email enforce করুন

```sql
CREATE UNIQUE INDEX UX_Users_ActiveEmail
ON Users(NormalizedEmail)
WHERE IsDeleted = 0;
```

Active user email unique; deleted row একই email block করে না। `NormalizedEmail` application/database consistentভাবে upper/lower/trim করা দরকার। Restore করলে conflict handle করতে হবে।

---

## প্রশ্ন ৬৯: Employee table-এর Median Salary বের করুন

```sql
SELECT DISTINCT
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY Salary)
        OVER () AS MedianSalary
FROM Employees;
```

`PERCENTILE_CONT` even row count-এ interpolated value দিতে পারে। Actual existing discrete salary চাইলে `PERCENTILE_DISC`। SQL Server version/compatibility ও returned numeric type দেখুন।

---

## প্রশ্ন ৭০: Department-wise Salary contribution percentage

```sql
WITH DepartmentSalary AS
(
    SELECT DepartmentId, SUM(Salary) AS TotalSalary
    FROM Employees
    GROUP BY DepartmentId
)
SELECT
    DepartmentId,
    TotalSalary,
    CAST
    (
        100.0 * TotalSalary / NULLIF(SUM(TotalSalary) OVER (), 0)
        AS decimal(10,2)
    ) AS CompanySalaryPercent
FROM DepartmentSalary;
```

প্রথমে department total, পরে window sum দিয়ে company total। `NULLIF` zero division আটকায়। Unassigned DepartmentId null group রাখা/বাদ দেওয়া business decision।

---

# Part 10: Interview Cheat Sheet

## কোন সমস্যায় কোন technique?

| Problem | Preferred technique |
|---|---|
| Nth distinct salary | `DENSE_RANK` |
| ঠিক Nটি row | `ROW_NUMBER` বা `TOP` |
| Tie-এর পর rank gap | `RANK` |
| Duplicate delete/এক row রাখা | `ROW_NUMBER` |
| Missing child row | `NOT EXISTS` / LEFT anti join |
| Group filter | `HAVING` |
| Group-এর full latest row | `ROW_NUMBER` / `APPLY` |
| Previous/next row | `LAG` / `LEAD` |
| Running total | `SUM() OVER` |
| Hierarchy | Recursive CTE |
| Consecutive dates | Gaps and islands |
| Multiple conditional count | `SUM(CASE...)` |
| “সব item করেছে” | Relational division/double `NOT EXISTS` |

## Query লেখার আগে ১০টি clarification

1. Salary ranking distinct value নাকি employee row?
2. Tie হলে সবাই আসবে, নাকি একজন?
3. Null data কীভাবে handle হবে?
4. Date column `date` নাকি `datetime`?
5. “Previous day” calendar day নাকি previous available row?
6. Duplicate-এর business key কোন columns?
7. Delete-এ কোন row রাখতে হবে?
8. Empty parent/group result দেখাতে হবে?
9. Count row নাকি distinct entity?
10. SQL Server version এবং expected result type কী?

## Production safety checklist

- `DELETE`/`UPDATE`-এর একই predicate আগে `SELECT` দিয়ে যাচাই।
- Explicit transaction এবং rollback plan।
- Parameterized query; string concatenation নয়।
- Unique/FK/Check constraint দিয়ে integrity।
- Stable unique ordering ছাড়া pagination/ranking নয়।
- Actual execution plan ও real row count দিয়ে performance যাচাই।
- Column-এ function দিয়ে filter করার আগে SARGability দেখুন।
- `SELECT *` production contract-এ এড়িয়ে প্রয়োজনীয় column নিন।
- Index read দ্রুত করলেও write/storage cost বাড়ায়।
- Backup ছাড়া destructive cleanup নয়।

## Interview-এ উত্তর বলার format

> “এখানে Nth distinct salary চাওয়া হয়েছে, তাই `DENSE_RANK` ব্যবহার করেছি। Salary descending order-এ rank দিয়েছি এবং CTE-এর বাইরে required rank filter করেছি। একই salary একাধিক employee পেলে সবাই আসবে। যদি ঠিক Nth employee row চাইত, তাহলে deterministic tie-breaker-সহ `ROW_NUMBER` ব্যবহার করতাম।”

এই format-এ technique, reason, tie behavior এবং alternative—চারটি বিষয় একসঙ্গে বলা যায়।
