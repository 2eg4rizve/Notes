# ASP.NET Core Web API, EF Core ও SQL Server
## Stored Procedure, CRUD, Filter, Function, View, Transaction এবং DTO — বিস্তারিত বাংলা গাইড

> এই গাইডে একটি **Product Inventory API** শুরু থেকে শেষ পর্যন্ত তৈরি করা হয়েছে। SQL Server-এর Stored Procedure, Function, View ও Transaction কীভাবে লিখতে হয় এবং ASP.NET Core Web API + Entity Framework Core থেকে কীভাবে নিরাপদে call করতে হয়—সব code C#/.NET ও T-SQL-এ দেখানো হয়েছে।

---

## সূচিপত্র

1. Architecture ও request flow
2. Database ও table তৈরি
3. Model, RequestDTO ও ResponseDTO
4. EF Core configuration
5. Stored Procedure দিয়ে Create
6. Stored Procedure দিয়ে Read
7. Filter, Search, Sorting ও Pagination
8. Update ও Delete
9. SQL Function ও View
10. Transaction
11. Backend Service ও Controller
12. Output parameter, multiple result set ও raw ADO.NET
13. Validation, security, performance ও error handling
14. Common interview প্রশ্নোত্তর
15. সম্পূর্ণ practice checklist

---

# 1. Architecture ও Request Flow

একটি সাধারণ request-এর flow:

```text
Client
  → API Controller
  → RequestDTO validation
  → Service
  → EF Core / Stored Procedure
  → SQL Server
  → ResponseDTO
  → HTTP Response
```

### প্রতিটি layer-এর দায়িত্ব

| Layer | দায়িত্ব |
|---|---|
| Controller | HTTP request গ্রহণ, status code ও response দেওয়া |
| RequestDTO | Client থেকে অনুমোদিত input গ্রহণ ও basic validation |
| Service | Business rule, transaction ও workflow পরিচালনা |
| DbContext/Repository | Database access |
| Stored Procedure | Database-কেন্দ্রিক query/command ও atomic operation |
| Model/Entity | Database table ও domain state represent করা |
| ResponseDTO | Client-কে প্রয়োজনীয় ও নিরাপদ output দেওয়া |

## Model, RequestDTO ও ResponseDTO আলাদা কেন?

Database entity সরাসরি API request/response হিসেবে ব্যবহার করলে:

- client অননুমোদিত field পাঠাতে পারে—over-posting;
- internal column বাইরে leak হতে পারে;
- database change API contract ভেঙে দিতে পারে;
- input ও output-এর validation/shape আলাদা রাখা যায় না;
- navigation property থেকে circular JSON তৈরি হতে পারে।

তাই flow হবে:

```text
CreateProductRequestDto → Service/Stored Procedure → Product/Query Result → ProductResponseDto
```

---

# 2. SQL Server Database ও Table

## 2.1 Database তৈরি

```sql
CREATE DATABASE InventoryDb;
GO

USE InventoryDb;
GO
```

## 2.2 Category table

```sql
CREATE TABLE dbo.Categories
(
    CategoryId   INT IDENTITY(1,1) NOT NULL,
    CategoryName NVARCHAR(100) NOT NULL,
    IsActive     BIT NOT NULL CONSTRAINT DF_Categories_IsActive DEFAULT (1),
    CreatedAtUtc DATETIME2(0) NOT NULL CONSTRAINT DF_Categories_CreatedAt DEFAULT (SYSUTCDATETIME()),

    CONSTRAINT PK_Categories PRIMARY KEY (CategoryId),
    CONSTRAINT UQ_Categories_CategoryName UNIQUE (CategoryName)
);
GO
```

## 2.3 Product table

```sql
CREATE TABLE dbo.Products
(
    ProductId    INT IDENTITY(1,1) NOT NULL,
    ProductCode  NVARCHAR(30) NOT NULL,
    ProductName  NVARCHAR(150) NOT NULL,
    CategoryId   INT NOT NULL,
    UnitPrice    DECIMAL(18,2) NOT NULL,
    StockQuantity INT NOT NULL,
    IsActive     BIT NOT NULL CONSTRAINT DF_Products_IsActive DEFAULT (1),
    CreatedAtUtc DATETIME2(0) NOT NULL CONSTRAINT DF_Products_CreatedAt DEFAULT (SYSUTCDATETIME()),
    UpdatedAtUtc DATETIME2(0) NULL,
    RowVersion   ROWVERSION NOT NULL,

    CONSTRAINT PK_Products PRIMARY KEY (ProductId),
    CONSTRAINT UQ_Products_ProductCode UNIQUE (ProductCode),
    CONSTRAINT FK_Products_Categories FOREIGN KEY (CategoryId)
        REFERENCES dbo.Categories(CategoryId),
    CONSTRAINT CK_Products_UnitPrice CHECK (UnitPrice >= 0),
    CONSTRAINT CK_Products_StockQuantity CHECK (StockQuantity >= 0)
);
GO

CREATE INDEX IX_Products_CategoryId_IsActive
    ON dbo.Products(CategoryId, IsActive)
    INCLUDE(ProductCode, ProductName, UnitPrice, StockQuantity);
GO
```

## 2.4 Stock transaction table

```sql
CREATE TABLE dbo.StockTransactions
(
    StockTransactionId BIGINT IDENTITY(1,1) NOT NULL,
    ProductId           INT NOT NULL,
    TransactionType     VARCHAR(20) NOT NULL,
    Quantity            INT NOT NULL,
    ReferenceNo         NVARCHAR(50) NULL,
    Remarks             NVARCHAR(300) NULL,
    CreatedBy            INT NOT NULL,
    CreatedAtUtc         DATETIME2(0) NOT NULL
        CONSTRAINT DF_StockTransactions_CreatedAt DEFAULT (SYSUTCDATETIME()),

    CONSTRAINT PK_StockTransactions PRIMARY KEY (StockTransactionId),
    CONSTRAINT FK_StockTransactions_Products FOREIGN KEY (ProductId)
        REFERENCES dbo.Products(ProductId),
    CONSTRAINT CK_StockTransactions_Type CHECK
        (TransactionType IN ('RECEIVE', 'ISSUE', 'ADJUSTMENT_IN', 'ADJUSTMENT_OUT')),
    CONSTRAINT CK_StockTransactions_Quantity CHECK (Quantity > 0)
);
GO

CREATE INDEX IX_StockTransactions_ProductId_CreatedAtUtc
    ON dbo.StockTransactions(ProductId, CreatedAtUtc DESC);
GO
```

## কেন constraint গুরুত্বপূর্ণ?

API validation bypass করে অন্য script/application database-এ data পাঠাতে পারে। তাই `NOT NULL`, `UNIQUE`, `FOREIGN KEY` ও `CHECK` constraint database-এর শেষ integrity guard। Application validation এবং database constraint—দুটিই রাখা উচিত।

---

# 3. Model, RequestDTO ও ResponseDTO

একটি সম্ভাব্য folder structure:

```text
InventoryApi/
├── Controllers/
│   └── ProductsController.cs
├── Data/
│   └── AppDbContext.cs
├── Models/
│   ├── Category.cs
│   └── Product.cs
├── DTOs/
│   ├── CreateProductRequestDto.cs
│   ├── UpdateProductRequestDto.cs
│   ├── ProductFilterRequestDto.cs
│   ├── ProductResponseDto.cs
│   └── PagedResponseDto.cs
├── Services/
│   ├── IProductService.cs
│   └── ProductService.cs
└── Program.cs
```

## 3.1 Product Model/Entity

```csharp
namespace InventoryApi.Models;

public sealed class Product
{
    public int ProductId { get; set; }
    public string ProductCode { get; set; } = string.Empty;
    public string ProductName { get; set; } = string.Empty;
    public int CategoryId { get; set; }
    public decimal UnitPrice { get; set; }
    public int StockQuantity { get; set; }
    public bool IsActive { get; set; }
    public DateTime CreatedAtUtc { get; set; }
    public DateTime? UpdatedAtUtc { get; set; }
    public byte[] RowVersion { get; set; } = Array.Empty<byte>();

    public Category Category { get; set; } = null!;
}
```

## 3.2 Category Model

```csharp
namespace InventoryApi.Models;

public sealed class Category
{
    public int CategoryId { get; set; }
    public string CategoryName { get; set; } = string.Empty;
    public bool IsActive { get; set; }
    public DateTime CreatedAtUtc { get; set; }

    public ICollection<Product> Products { get; set; } = new List<Product>();
}
```

## 3.3 Create RequestDTO

```csharp
using System.ComponentModel.DataAnnotations;

namespace InventoryApi.DTOs;

public sealed class CreateProductRequestDto
{
    [Required, StringLength(30)]
    public string ProductCode { get; init; } = string.Empty;

    [Required, StringLength(150)]
    public string ProductName { get; init; } = string.Empty;

    [Range(1, int.MaxValue)]
    public int CategoryId { get; init; }

    [Range(typeof(decimal), "0", "9999999999999999.99")]
    public decimal UnitPrice { get; init; }

    [Range(0, int.MaxValue)]
    public int OpeningStock { get; init; }
}
```

## 3.4 Update RequestDTO

```csharp
using System.ComponentModel.DataAnnotations;

namespace InventoryApi.DTOs;

public sealed class UpdateProductRequestDto
{
    [Required, StringLength(150)]
    public string ProductName { get; init; } = string.Empty;

    [Range(1, int.MaxValue)]
    public int CategoryId { get; init; }

    [Range(typeof(decimal), "0", "9999999999999999.99")]
    public decimal UnitPrice { get; init; }

    public bool IsActive { get; init; }

    [Required]
    public string RowVersion { get; init; } = string.Empty;
}
```

`RowVersion` response-এ Base64 string হিসেবে পাঠানো হবে। Update-এর সময় client আগের value ফেরত দিলে optimistic concurrency যাচাই করা যায়।

## 3.5 Filter RequestDTO

```csharp
using System.ComponentModel.DataAnnotations;

namespace InventoryApi.DTOs;

public sealed class ProductFilterRequestDto
{
    [StringLength(100)]
    public string? Search { get; init; }

    public int? CategoryId { get; init; }
    public bool? IsActive { get; init; }
    public decimal? MinimumPrice { get; init; }
    public decimal? MaximumPrice { get; init; }

    [RegularExpression("^(name|price|createdAt)$")]
    public string SortBy { get; init; } = "name";

    [RegularExpression("^(asc|desc)$")]
    public string SortDirection { get; init; } = "asc";

    [Range(1, 1000000)]
    public int PageNumber { get; init; } = 1;

    [Range(1, 100)]
    public int PageSize { get; init; } = 20;
}
```

## 3.6 ResponseDTO

```csharp
namespace InventoryApi.DTOs;

public sealed class ProductResponseDto
{
    public int ProductId { get; init; }
    public string ProductCode { get; init; } = string.Empty;
    public string ProductName { get; init; } = string.Empty;
    public int CategoryId { get; init; }
    public string CategoryName { get; init; } = string.Empty;
    public decimal UnitPrice { get; init; }
    public int StockQuantity { get; init; }
    public bool IsActive { get; init; }
    public DateTime CreatedAtUtc { get; init; }
    public DateTime? UpdatedAtUtc { get; init; }
    public string RowVersion { get; init; } = string.Empty;
}
```

## 3.7 Generic paged response

```csharp
namespace InventoryApi.DTOs;

public sealed class PagedResponseDto<T>
{
    public IReadOnlyList<T> Items { get; init; } = Array.Empty<T>();
    public int PageNumber { get; init; }
    public int PageSize { get; init; }
    public int TotalCount { get; init; }
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
}
```

---

# 4. EF Core Configuration

## 4.1 প্রয়োজনীয় package

```powershell
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Design
```

Project-এর target framework-এর সঙ্গে compatible package version ব্যবহার করবেন।

## 4.2 Connection string

`appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=InventoryDb;Trusted_Connection=True;TrustServerCertificate=True"
  }
}
```

> Production password source control-এ রাখবেন না। Environment variable, secret store বা managed identity ব্যবহার করুন। `TrustServerCertificate=True` development-এ দেখা গেলেও production-এ সঠিক trusted certificate ব্যবহার করা উচিত।

## 4.3 DbContext

```csharp
using InventoryApi.Models;
using Microsoft.EntityFrameworkCore;

namespace InventoryApi.Data;

public sealed class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Product> Products => Set<Product>();
    public DbSet<Category> Categories => Set<Category>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Product>(entity =>
        {
            entity.ToTable("Products", "dbo");
            entity.HasKey(x => x.ProductId);
            entity.HasIndex(x => x.ProductCode).IsUnique();
            entity.Property(x => x.ProductCode).HasMaxLength(30).IsRequired();
            entity.Property(x => x.ProductName).HasMaxLength(150).IsRequired();
            entity.Property(x => x.UnitPrice).HasPrecision(18, 2);
            entity.Property(x => x.RowVersion).IsRowVersion();

            entity.HasOne(x => x.Category)
                .WithMany(x => x.Products)
                .HasForeignKey(x => x.CategoryId)
                .OnDelete(DeleteBehavior.Restrict);
        });

        modelBuilder.Entity<Category>(entity =>
        {
            entity.ToTable("Categories", "dbo");
            entity.HasKey(x => x.CategoryId);
            entity.Property(x => x.CategoryName).HasMaxLength(100).IsRequired();
        });
    }
}
```

## 4.4 Program.cs registration

```csharp
using InventoryApi.Data;
using InventoryApi.Services;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddProblemDetails();

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")));

builder.Services.AddScoped<IProductService, ProductService>();

var app = builder.Build();
app.UseExceptionHandler();
app.MapControllers();
app.Run();
```

---

# 5. Stored Procedure দিয়ে Create

## 5.1 Category seed data

```sql
INSERT INTO dbo.Categories(CategoryName)
VALUES (N'Stationery'), (N'Electronics'), (N'Accessories');
GO
```

## 5.2 Create Product Stored Procedure

```sql
CREATE OR ALTER PROCEDURE dbo.usp_Product_Create
    @ProductCode  NVARCHAR(30),
    @ProductName  NVARCHAR(150),
    @CategoryId   INT,
    @UnitPrice    DECIMAL(18,2),
    @OpeningStock INT = 0
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    SET @ProductCode = UPPER(LTRIM(RTRIM(@ProductCode)));
    SET @ProductName = LTRIM(RTRIM(@ProductName));

    IF @ProductCode = N''
        THROW 50001, 'Product code is required.', 1;

    IF @ProductName = N''
        THROW 50002, 'Product name is required.', 1;

    IF @UnitPrice < 0 OR @OpeningStock < 0
        THROW 50003, 'Price and opening stock cannot be negative.', 1;

    IF NOT EXISTS
    (
        SELECT 1
        FROM dbo.Categories
        WHERE CategoryId = @CategoryId AND IsActive = 1
    )
        THROW 50004, 'Active category was not found.', 1;

    IF EXISTS
    (
        SELECT 1
        FROM dbo.Products
        WHERE ProductCode = @ProductCode
    )
        THROW 50005, 'Product code already exists.', 1;

    INSERT INTO dbo.Products
    (
        ProductCode,
        ProductName,
        CategoryId,
        UnitPrice,
        StockQuantity
    )
    VALUES
    (
        @ProductCode,
        @ProductName,
        @CategoryId,
        @UnitPrice,
        @OpeningStock
    );

    DECLARE @ProductId INT = CONVERT(INT, SCOPE_IDENTITY());

    SELECT
        p.ProductId,
        p.ProductCode,
        p.ProductName,
        p.CategoryId,
        c.CategoryName,
        p.UnitPrice,
        p.StockQuantity,
        p.IsActive,
        p.CreatedAtUtc,
        p.UpdatedAtUtc,
        p.RowVersion
    FROM dbo.Products AS p
    INNER JOIN dbo.Categories AS c ON c.CategoryId = p.CategoryId
    WHERE p.ProductId = @ProductId;
END;
GO
```

### কেন `SCOPE_IDENTITY()`?

বর্তমান scope-এ তৈরি হওয়া identity value ফেরত দেয়। `@@IDENTITY` trigger-এর ভেতরের অন্য table-এর identity ফেরত দিতে পারে, তাই ঝুঁকিপূর্ণ। `SCOPE_IDENTITY()`-কে `INT`-এ convert করা হয়েছে। `INSERT ... OUTPUT INSERTED.ProductId`-ও ভালো বিকল্প।

### শুধু procedure validation যথেষ্ট নয় কেন?

- API validation user-কে দ্রুত ও সুন্দর message দেয়।
- Procedure validation database operation নিরাপদ রাখে।
- Constraint concurrent request বা অন্য caller-এর বিরুদ্ধেও integrity রক্ষা করে।

তিন স্তরের validation একই business rule-এর প্রয়োজন অনুযায়ী রাখা যায়। Duplicate check-এর পরেও race হতে পারে; `UNIQUE` constraint-ই শেষ নিশ্চয়তা।

---

# 6. Stored Procedure দিয়ে Read

## 6.1 Get Product By ID

```sql
CREATE OR ALTER PROCEDURE dbo.usp_Product_GetById
    @ProductId INT
AS
BEGIN
    SET NOCOUNT ON;

    SELECT
        p.ProductId,
        p.ProductCode,
        p.ProductName,
        p.CategoryId,
        c.CategoryName,
        p.UnitPrice,
        p.StockQuantity,
        p.IsActive,
        p.CreatedAtUtc,
        p.UpdatedAtUtc,
        p.RowVersion
    FROM dbo.Products AS p
    INNER JOIN dbo.Categories AS c ON c.CategoryId = p.CategoryId
    WHERE p.ProductId = @ProductId;
END;
GO
```

## 6.2 Get all active products

```sql
CREATE OR ALTER PROCEDURE dbo.usp_Product_GetActive
AS
BEGIN
    SET NOCOUNT ON;

    SELECT
        p.ProductId,
        p.ProductCode,
        p.ProductName,
        p.CategoryId,
        c.CategoryName,
        p.UnitPrice,
        p.StockQuantity,
        p.IsActive,
        p.CreatedAtUtc,
        p.UpdatedAtUtc,
        p.RowVersion
    FROM dbo.Products AS p
    INNER JOIN dbo.Categories AS c ON c.CategoryId = p.CategoryId
    WHERE p.IsActive = 1
    ORDER BY p.ProductName, p.ProductId;
END;
GO
```

## `SET NOCOUNT ON` কেন?

SQL Server-এর “N rows affected” message client-এ পাঠানো বন্ধ করে। Result-set processing পরিষ্কার হয় এবং অপ্রয়োজনীয় network message কমে। Actual affected row দরকার হলে `@@ROWCOUNT` capture বা output/result ব্যবহার করব।

---

# 7. Filter, Search, Sorting ও Pagination

## 7.1 Filter Stored Procedure

```sql
CREATE OR ALTER PROCEDURE dbo.usp_Product_Filter
    @Search        NVARCHAR(100) = NULL,
    @CategoryId    INT = NULL,
    @IsActive      BIT = NULL,
    @MinimumPrice  DECIMAL(18,2) = NULL,
    @MaximumPrice  DECIMAL(18,2) = NULL,
    @SortBy        VARCHAR(20) = 'name',
    @SortDirection VARCHAR(4) = 'asc',
    @PageNumber    INT = 1,
    @PageSize      INT = 20
AS
BEGIN
    SET NOCOUNT ON;

    IF @PageNumber < 1 SET @PageNumber = 1;
    IF @PageSize < 1 SET @PageSize = 20;
    IF @PageSize > 100 SET @PageSize = 100;

    SET @Search = NULLIF(LTRIM(RTRIM(@Search)), N'');
    SET @SortBy = LOWER(@SortBy);
    SET @SortDirection = LOWER(@SortDirection);

    IF @SortBy NOT IN ('name', 'price', 'createdat')
        SET @SortBy = 'name';

    IF @SortDirection NOT IN ('asc', 'desc')
        SET @SortDirection = 'asc';

    IF @MinimumPrice IS NOT NULL
       AND @MaximumPrice IS NOT NULL
       AND @MinimumPrice > @MaximumPrice
        THROW 50010, 'Minimum price cannot be greater than maximum price.', 1;

    ;WITH FilteredProducts AS
    (
        SELECT
            p.ProductId,
            p.ProductCode,
            p.ProductName,
            p.CategoryId,
            c.CategoryName,
            p.UnitPrice,
            p.StockQuantity,
            p.IsActive,
            p.CreatedAtUtc,
            p.UpdatedAtUtc,
            p.RowVersion,
            COUNT(*) OVER() AS TotalCount
        FROM dbo.Products AS p
        INNER JOIN dbo.Categories AS c ON c.CategoryId = p.CategoryId
        WHERE (@Search IS NULL
               OR p.ProductCode LIKE N'%' + @Search + N'%'
               OR p.ProductName LIKE N'%' + @Search + N'%')
          AND (@CategoryId IS NULL OR p.CategoryId = @CategoryId)
          AND (@IsActive IS NULL OR p.IsActive = @IsActive)
          AND (@MinimumPrice IS NULL OR p.UnitPrice >= @MinimumPrice)
          AND (@MaximumPrice IS NULL OR p.UnitPrice <= @MaximumPrice)
    )
    SELECT
        ProductId,
        ProductCode,
        ProductName,
        CategoryId,
        CategoryName,
        UnitPrice,
        StockQuantity,
        IsActive,
        CreatedAtUtc,
        UpdatedAtUtc,
        RowVersion,
        TotalCount
    FROM FilteredProducts
    ORDER BY
        CASE WHEN @SortBy = 'name' AND @SortDirection = 'asc'
             THEN ProductName END ASC,
        CASE WHEN @SortBy = 'name' AND @SortDirection = 'desc'
             THEN ProductName END DESC,
        CASE WHEN @SortBy = 'price' AND @SortDirection = 'asc'
             THEN UnitPrice END ASC,
        CASE WHEN @SortBy = 'price' AND @SortDirection = 'desc'
             THEN UnitPrice END DESC,
        CASE WHEN @SortBy = 'createdat' AND @SortDirection = 'asc'
             THEN CreatedAtUtc END ASC,
        CASE WHEN @SortBy = 'createdat' AND @SortDirection = 'desc'
             THEN CreatedAtUtc END DESC,
        ProductId ASC
    OFFSET (@PageNumber - 1) * @PageSize ROWS
    FETCH NEXT @PageSize ROWS ONLY;
END;
GO
```

## গুরুত্বপূর্ণ ব্যাখ্যা

### Optional filter pattern

```sql
(@CategoryId IS NULL OR p.CategoryId = @CategoryId)
```

Parameter null হলে filter প্রযোজ্য নয়; value থাকলে match করে। অনেক optional filter ও skewed data-তে এক plan সব input-এর জন্য ভালো নাও হতে পারে। তখন actual execution plan দেখে dynamic parameterized SQL, `OPTION (RECOMPILE)` বা procedure split বিবেচনা করা যায়। Blind optimization নয়।

### Search-এর performance

`LIKE '%text%'` সাধারণ B-tree index seek করতে পারে না। ছোট/মাঝারি table-এ গ্রহণযোগ্য হতে পারে। বড় data-তে prefix search (`text%`), full-text search বা dedicated search solution বিবেচনা করুন।

### Safe sorting

Column name parameter হিসেবে সরাসরি `ORDER BY @SortBy` কাজ করে না। User input concatenate করে dynamic SQL লিখলে injection risk থাকে। এখানে allow-listed `CASE` ব্যবহার করা হয়েছে। Dynamic SQL প্রয়োজন হলে column/direction allow-list করে `sp_executesql` দিয়ে value parameterize করবেন।

### Stable pagination

একই name/price হলে result order অনির্দিষ্ট না রাখতে শেষে unique `ProductId` tie-breaker যোগ করা হয়েছে। খুব গভীর page-এ `OFFSET` slow হতে পারে; তখন keyset/cursor pagination ব্যবহার করা যায়।

---

# 8. Update ও Delete Stored Procedure

## 8.1 RowVersion-সহ Update

```sql
CREATE OR ALTER PROCEDURE dbo.usp_Product_Update
    @ProductId   INT,
    @ProductName NVARCHAR(150),
    @CategoryId  INT,
    @UnitPrice   DECIMAL(18,2),
    @IsActive    BIT,
    @RowVersion  BINARY(8)
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    SET @ProductName = LTRIM(RTRIM(@ProductName));

    IF @ProductName = N''
        THROW 50020, 'Product name is required.', 1;

    IF @UnitPrice < 0
        THROW 50021, 'Unit price cannot be negative.', 1;

    IF NOT EXISTS
    (
        SELECT 1 FROM dbo.Categories
        WHERE CategoryId = @CategoryId AND IsActive = 1
    )
        THROW 50022, 'Active category was not found.', 1;

    UPDATE dbo.Products
    SET ProductName = @ProductName,
        CategoryId = @CategoryId,
        UnitPrice = @UnitPrice,
        IsActive = @IsActive,
        UpdatedAtUtc = SYSUTCDATETIME()
    WHERE ProductId = @ProductId
      AND RowVersion = @RowVersion;

    IF @@ROWCOUNT = 0
    BEGIN
        IF NOT EXISTS (SELECT 1 FROM dbo.Products WHERE ProductId = @ProductId)
            THROW 50023, 'Product was not found.', 1;

        THROW 50024, 'Product was changed by another user. Reload and try again.', 1;
    END;

    SELECT
        p.ProductId,
        p.ProductCode,
        p.ProductName,
        p.CategoryId,
        c.CategoryName,
        p.UnitPrice,
        p.StockQuantity,
        p.IsActive,
        p.CreatedAtUtc,
        p.UpdatedAtUtc,
        p.RowVersion
    FROM dbo.Products AS p
    INNER JOIN dbo.Categories AS c ON c.CategoryId = p.CategoryId
    WHERE p.ProductId = @ProductId;
END;
GO
```

### RowVersion কী সমাধান করে?

User A ও User B একই product পড়ল। B আগে update করল; rowversion বদলাল। A পুরোনো rowversion দিয়ে update করলে `WHERE` match হবে না। ফলে B-এর পরিবর্তন নীরবে overwrite না হয়ে `409 Conflict` দেওয়া যায়। এটি optimistic concurrency।

## 8.2 Soft Delete

```sql
CREATE OR ALTER PROCEDURE dbo.usp_Product_Delete
    @ProductId INT
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    UPDATE dbo.Products
    SET IsActive = 0,
        UpdatedAtUtc = SYSUTCDATETIME()
    WHERE ProductId = @ProductId
      AND IsActive = 1;

    IF @@ROWCOUNT = 0
    BEGIN
        IF NOT EXISTS (SELECT 1 FROM dbo.Products WHERE ProductId = @ProductId)
            THROW 50030, 'Product was not found.', 1;

        THROW 50031, 'Product is already inactive.', 1;
    END;
END;
GO
```

## Soft delete বনাম hard delete

**Soft delete:** `IsActive/IsDeleted` বদলায়; history/reference থাকে। Query-তে inactive row বাদ দিতে হবে এবং unique key reuse policy ঠিক করতে হবে।

**Hard delete:** row স্থায়ীভাবে মুছে যায়; privacy/retention বা ভুল data cleanup-এ দরকার হতে পারে। Foreign key, audit, authorization ও backup বিবেচনা করতে হবে। Product-এর transaction history থাকলে সাধারণত hard delete না করে inactive করা নিরাপদ।

---

# 9. SQL Function ও View

## 9.1 Scalar Function

```sql
CREATE OR ALTER FUNCTION dbo.ufn_ProductInventoryValue
(
    @ProductId INT
)
RETURNS DECIMAL(18,2)
AS
BEGIN
    DECLARE @Value DECIMAL(18,2);

    SELECT @Value = UnitPrice * StockQuantity
    FROM dbo.Products
    WHERE ProductId = @ProductId;

    RETURN COALESCE(@Value, 0);
END;
GO

SELECT dbo.ufn_ProductInventoryValue(1) AS InventoryValue;
```

### Scalar function বিষয়ে সতর্কতা

Row-by-row scalar function বড় query-তে performance কমাতে পারে, বিশেষ করে পুরোনো SQL Server/complex function-এ। Simple expression query-তেই লেখা বা inline table-valued function ব্যবহার অনেক সময় ভালো। Execution plan ও metrics দেখে সিদ্ধান্ত নিন।

## 9.2 Inline Table-Valued Function

```sql
CREATE OR ALTER FUNCTION dbo.ufn_ProductsByCategory
(
    @CategoryId INT
)
RETURNS TABLE
AS
RETURN
(
    SELECT
        p.ProductId,
        p.ProductCode,
        p.ProductName,
        p.UnitPrice,
        p.StockQuantity,
        p.UnitPrice * p.StockQuantity AS InventoryValue
    FROM dbo.Products AS p
    WHERE p.CategoryId = @CategoryId
      AND p.IsActive = 1
);
GO

SELECT *
FROM dbo.ufn_ProductsByCategory(1)
ORDER BY ProductName;
```

Inline TVF query-এর সঙ্গে compose করা সহজ এবং optimizer সাধারণত view-এর মতো expand করতে পারে। Multi-statement TVF-এর estimation/performance আলাদা হতে পারে।

## 9.3 View

```sql
CREATE OR ALTER VIEW dbo.vw_ProductSummary
AS
    SELECT
        p.ProductId,
        p.ProductCode,
        p.ProductName,
        p.CategoryId,
        c.CategoryName,
        p.UnitPrice,
        p.StockQuantity,
        p.UnitPrice * p.StockQuantity AS InventoryValue,
        p.IsActive,
        p.CreatedAtUtc,
        p.UpdatedAtUtc
    FROM dbo.Products AS p
    INNER JOIN dbo.Categories AS c ON c.CategoryId = p.CategoryId;
GO

SELECT *
FROM dbo.vw_ProductSummary
WHERE IsActive = 1;
```

## View-এর সুবিধা ও সীমাবদ্ধতা

সুবিধা:

- reusable query abstraction;
- complex join সহজ করে;
- permission সীমিত করে base table আড়াল করা যায়;
- reporting contract দেওয়া যায়।

সীমাবদ্ধতা:

- সাধারণ view data store করে না;
- view-এর ভেতরের `ORDER BY` final order নিশ্চিত করে না;
- nested complex view performance বোঝা কঠিন করতে পারে;
- schema change dependency তৈরি করে।

---

# 10. Transaction

## 10.1 Stock Issue Stored Procedure

একই operation-এ stock কমবে এবং audit transaction তৈরি হবে। একটি ব্যর্থ হলে দুটোই rollback করতে হবে।

```sql
CREATE OR ALTER PROCEDURE dbo.usp_Stock_Issue
    @ProductId   INT,
    @Quantity    INT,
    @ReferenceNo NVARCHAR(50) = NULL,
    @Remarks     NVARCHAR(300) = NULL,
    @CreatedBy   INT
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    IF @Quantity <= 0
        THROW 50040, 'Issue quantity must be positive.', 1;

    BEGIN TRY
        BEGIN TRANSACTION;

        UPDATE dbo.Products
        SET StockQuantity = StockQuantity - @Quantity,
            UpdatedAtUtc = SYSUTCDATETIME()
        WHERE ProductId = @ProductId
          AND IsActive = 1
          AND StockQuantity >= @Quantity;

        IF @@ROWCOUNT = 0
        BEGIN
            IF NOT EXISTS
            (
                SELECT 1 FROM dbo.Products
                WHERE ProductId = @ProductId AND IsActive = 1
            )
                THROW 50041, 'Active product was not found.', 1;

            THROW 50042, 'Insufficient stock.', 1;
        END;

        INSERT INTO dbo.StockTransactions
        (
            ProductId,
            TransactionType,
            Quantity,
            ReferenceNo,
            Remarks,
            CreatedBy
        )
        VALUES
        (
            @ProductId,
            'ISSUE',
            @Quantity,
            @ReferenceNo,
            @Remarks,
            @CreatedBy
        );

        DECLARE @TransactionId BIGINT = CONVERT(BIGINT, SCOPE_IDENTITY());

        COMMIT TRANSACTION;

        SELECT
            @TransactionId AS StockTransactionId,
            @ProductId AS ProductId,
            @Quantity AS IssuedQuantity,
            StockQuantity AS CurrentStock
        FROM dbo.Products
        WHERE ProductId = @ProductId;
    END TRY
    BEGIN CATCH
        IF XACT_STATE() <> 0
            ROLLBACK TRANSACTION;

        THROW;
    END CATCH;
END;
GO
```

## Transaction-এর গুরুত্বপূর্ণ বিষয়

- `SET XACT_ABORT ON` runtime error হলে transaction rollback-যোগ্য/automatic rollback behavior নিরাপদ করে।
- `TRY/CATCH`-এ `THROW;` original error পুনরায় পাঠায়।
- Transaction যত ছোট সম্ভব রাখুন; user input/network call transaction-এর ভেতরে নয়।
- Stock check আগে `SELECT` এবং পরে `UPDATE` করলে race condition হতে পারে। এখানে condition-সহ atomic `UPDATE` করা হয়েছে।
- একই resource consistent order-এ access ও সঠিক index deadlock কমায়। Deadlock victim operation idempotent হলে সীমিত retry করা যায়।

---

# 11. Backend থেকে Stored Procedure Call

Stored procedure result database entity-এর tracked row হিসেবে ব্যবহার না করে আলাদা keyless result model ব্যবহার করব। তারপর সেটিকে ResponseDTO-তে map করব।

## 11.1 Product query result model

```csharp
namespace InventoryApi.Data.QueryModels;

public class ProductQueryRow
{
    public int ProductId { get; set; }
    public string ProductCode { get; set; } = string.Empty;
    public string ProductName { get; set; } = string.Empty;
    public int CategoryId { get; set; }
    public string CategoryName { get; set; } = string.Empty;
    public decimal UnitPrice { get; set; }
    public int StockQuantity { get; set; }
    public bool IsActive { get; set; }
    public DateTime CreatedAtUtc { get; set; }
    public DateTime? UpdatedAtUtc { get; set; }
    public byte[] RowVersion { get; set; } = Array.Empty<byte>();
}

public sealed class ProductFilterRow
{
    public int ProductId { get; set; }
    public string ProductCode { get; set; } = string.Empty;
    public string ProductName { get; set; } = string.Empty;
    public int CategoryId { get; set; }
    public string CategoryName { get; set; } = string.Empty;
    public decimal UnitPrice { get; set; }
    public int StockQuantity { get; set; }
    public bool IsActive { get; set; }
    public DateTime CreatedAtUtc { get; set; }
    public DateTime? UpdatedAtUtc { get; set; }
    public byte[] RowVersion { get; set; } = Array.Empty<byte>();
    public int TotalCount { get; set; }
}

public sealed class StockIssueResult
{
    public long StockTransactionId { get; set; }
    public int ProductId { get; set; }
    public int IssuedQuantity { get; set; }
    public int CurrentStock { get; set; }
}
```

## 11.2 DbContext-এ keyless mapping যোগ করুন

```csharp
using InventoryApi.Data.QueryModels;

public DbSet<ProductQueryRow> ProductQueryRows => Set<ProductQueryRow>();
public DbSet<ProductFilterRow> ProductFilterRows => Set<ProductFilterRow>();
public DbSet<StockIssueResult> StockIssueResults => Set<StockIssueResult>();
```

`OnModelCreating`-এ:

```csharp
modelBuilder.Entity<ProductQueryRow>().HasNoKey();
modelBuilder.Entity<ProductFilterRow>().HasNoKey();
modelBuilder.Entity<StockIssueResult>().HasNoKey();
```

### Keyless কেন?

এগুলো table entity নয়; stored procedure-এর result shape। EF change tracking/update করবে না। Result column name ও C# property name/type compatible হতে হবে। Production project-এ প্রতিটি query result-এর explicit mapping/test রাখা ভালো।

## 11.3 Stock issue RequestDTO ও ResponseDTO

```csharp
using System.ComponentModel.DataAnnotations;

public sealed class IssueStockRequestDto
{
    [Range(1, int.MaxValue)]
    public int Quantity { get; init; }

    [StringLength(50)]
    public string? ReferenceNo { get; init; }

    [StringLength(300)]
    public string? Remarks { get; init; }
}

public sealed class StockIssueResponseDto
{
    public long StockTransactionId { get; init; }
    public int ProductId { get; init; }
    public int IssuedQuantity { get; init; }
    public int CurrentStock { get; init; }
}
```

## 11.4 Service interface

```csharp
using InventoryApi.DTOs;

namespace InventoryApi.Services;

public interface IProductService
{
    Task<ProductResponseDto> CreateAsync(
        CreateProductRequestDto request,
        CancellationToken token);

    Task<ProductResponseDto?> GetByIdAsync(
        int productId,
        CancellationToken token);

    Task<PagedResponseDto<ProductResponseDto>> FilterAsync(
        ProductFilterRequestDto request,
        CancellationToken token);

    Task<ProductResponseDto> UpdateAsync(
        int productId,
        UpdateProductRequestDto request,
        CancellationToken token);

    Task DeleteAsync(int productId, CancellationToken token);

    Task<StockIssueResponseDto> IssueStockAsync(
        int productId,
        IssueStockRequestDto request,
        int currentUserId,
        CancellationToken token);
}
```

## 11.5 Service implementation

```csharp
using InventoryApi.Data;
using InventoryApi.Data.QueryModels;
using InventoryApi.DTOs;
using Microsoft.EntityFrameworkCore;

namespace InventoryApi.Services;

public sealed class ProductService : IProductService
{
    private readonly AppDbContext _db;

    public ProductService(AppDbContext db) => _db = db;

    public async Task<ProductResponseDto> CreateAsync(
        CreateProductRequestDto request,
        CancellationToken token)
    {
        string code = request.ProductCode.Trim().ToUpperInvariant();
        string name = request.ProductName.Trim();

        var rows = await _db.ProductQueryRows
            .FromSqlInterpolated($@"
                EXEC dbo.usp_Product_Create
                    @ProductCode={code},
                    @ProductName={name},
                    @CategoryId={request.CategoryId},
                    @UnitPrice={request.UnitPrice},
                    @OpeningStock={request.OpeningStock}")
            .AsNoTracking()
            .ToListAsync(token);

        var row = rows.Single();
        return MapProduct(row);
    }

    public async Task<ProductResponseDto?> GetByIdAsync(
        int productId,
        CancellationToken token)
    {
        var rows = await _db.ProductQueryRows
            .FromSqlInterpolated($@"
                EXEC dbo.usp_Product_GetById @ProductId={productId}")
            .AsNoTracking()
            .ToListAsync(token);

        var row = rows.SingleOrDefault();
        return row is null ? null : MapProduct(row);
    }

    public async Task<PagedResponseDto<ProductResponseDto>> FilterAsync(
        ProductFilterRequestDto request,
        CancellationToken token)
    {
        var rows = await _db.ProductFilterRows
            .FromSqlInterpolated($@"
                EXEC dbo.usp_Product_Filter
                    @Search={request.Search},
                    @CategoryId={request.CategoryId},
                    @IsActive={request.IsActive},
                    @MinimumPrice={request.MinimumPrice},
                    @MaximumPrice={request.MaximumPrice},
                    @SortBy={request.SortBy},
                    @SortDirection={request.SortDirection},
                    @PageNumber={request.PageNumber},
                    @PageSize={request.PageSize}")
            .AsNoTracking()
            .ToListAsync(token);

        return new PagedResponseDto<ProductResponseDto>
        {
            Items = rows.Select(MapProduct).ToList(),
            PageNumber = request.PageNumber,
            PageSize = request.PageSize,
            TotalCount = rows.FirstOrDefault()?.TotalCount ?? 0
        };
    }

    public async Task<ProductResponseDto> UpdateAsync(
        int productId,
        UpdateProductRequestDto request,
        CancellationToken token)
    {
        byte[] rowVersion;
        try
        {
            rowVersion = Convert.FromBase64String(request.RowVersion);
        }
        catch (FormatException)
        {
            throw new ArgumentException("RowVersion is not valid Base64.", nameof(request));
        }

        if (rowVersion.Length != 8)
            throw new ArgumentException("RowVersion must contain 8 bytes.", nameof(request));

        var rows = await _db.ProductQueryRows
            .FromSqlInterpolated($@"
                EXEC dbo.usp_Product_Update
                    @ProductId={productId},
                    @ProductName={request.ProductName.Trim()},
                    @CategoryId={request.CategoryId},
                    @UnitPrice={request.UnitPrice},
                    @IsActive={request.IsActive},
                    @RowVersion={rowVersion}")
            .AsNoTracking()
            .ToListAsync(token);

        return MapProduct(rows.Single());
    }

    public async Task DeleteAsync(int productId, CancellationToken token)
    {
        await _db.Database.ExecuteSqlInterpolatedAsync(
            $"EXEC dbo.usp_Product_Delete @ProductId={productId}", token);
    }

    public async Task<StockIssueResponseDto> IssueStockAsync(
        int productId,
        IssueStockRequestDto request,
        int currentUserId,
        CancellationToken token)
    {
        var rows = await _db.StockIssueResults
            .FromSqlInterpolated($@"
                EXEC dbo.usp_Stock_Issue
                    @ProductId={productId},
                    @Quantity={request.Quantity},
                    @ReferenceNo={request.ReferenceNo},
                    @Remarks={request.Remarks},
                    @CreatedBy={currentUserId}")
            .AsNoTracking()
            .ToListAsync(token);

        var row = rows.Single();

        return new StockIssueResponseDto
        {
            StockTransactionId = row.StockTransactionId,
            ProductId = row.ProductId,
            IssuedQuantity = row.IssuedQuantity,
            CurrentStock = row.CurrentStock
        };
    }

    private static ProductResponseDto MapProduct(ProductQueryRow row) => new()
    {
        ProductId = row.ProductId,
        ProductCode = row.ProductCode,
        ProductName = row.ProductName,
        CategoryId = row.CategoryId,
        CategoryName = row.CategoryName,
        UnitPrice = row.UnitPrice,
        StockQuantity = row.StockQuantity,
        IsActive = row.IsActive,
        CreatedAtUtc = row.CreatedAtUtc,
        UpdatedAtUtc = row.UpdatedAtUtc,
        RowVersion = Convert.ToBase64String(row.RowVersion)
    };

    private static ProductResponseDto MapProduct(ProductFilterRow row) => new()
    {
        ProductId = row.ProductId,
        ProductCode = row.ProductCode,
        ProductName = row.ProductName,
        CategoryId = row.CategoryId,
        CategoryName = row.CategoryName,
        UnitPrice = row.UnitPrice,
        StockQuantity = row.StockQuantity,
        IsActive = row.IsActive,
        CreatedAtUtc = row.CreatedAtUtc,
        UpdatedAtUtc = row.UpdatedAtUtc,
        RowVersion = Convert.ToBase64String(row.RowVersion)
    };
}
```

## খুব গুরুত্বপূর্ণ: `FromSqlInterpolated` কেন?

Interpolation দেখতে string interpolation-এর মতো হলেও EF value-গুলো SQL parameter বানায়। ফলে value-based SQL injection প্রতিরোধ হয় এবং correct database type পাঠানো যায়।

```csharp
// নিরাপদ: value parameterized হবে
FromSqlInterpolated($"EXEC dbo.usp_Product_GetById @ProductId={productId}")
```

নিচের মতো user input concatenate করা বিপজ্জনক:

```csharp
// করবেন না
string sql = "EXEC dbo.usp_Search @Search='" + request.Search + "'";
```

Table/column name SQL parameter হতে পারে না। Dynamic identifier দরকার হলে server-side allow-list ব্যবহার করবেন।

## Stored Procedure result-এ `ToListAsync()` আগে কেন?

SQL Server stored procedure call-এর ওপর EF অতিরিক্ত SQL compose করতে পারে না। তাই `FromSql...().FirstOrDefaultAsync()` কিছু version/provider-এ composed query তৈরি করে failure দিতে পারে। আগে `ToListAsync()` দিয়ে procedure execute/materialize, তারপর memory-তে `SingleOrDefault()` করা নিরাপদ।

---

# 12. Web API Controller

```csharp
using InventoryApi.DTOs;
using InventoryApi.Services;
using Microsoft.AspNetCore.Mvc;

namespace InventoryApi.Controllers;

[ApiController]
[Route("api/products")]
public sealed class ProductsController : ControllerBase
{
    private readonly IProductService _service;

    public ProductsController(IProductService service) => _service = service;

    [HttpPost]
    public async Task<ActionResult<ProductResponseDto>> Create(
        CreateProductRequestDto request,
        CancellationToken token)
    {
        var product = await _service.CreateAsync(request, token);

        return CreatedAtAction(
            nameof(GetById),
            new { id = product.ProductId },
            product);
    }

    [HttpGet("{id:int}")]
    public async Task<ActionResult<ProductResponseDto>> GetById(
        int id,
        CancellationToken token)
    {
        var product = await _service.GetByIdAsync(id, token);
        return product is null ? NotFound() : Ok(product);
    }

    [HttpGet]
    public async Task<ActionResult<PagedResponseDto<ProductResponseDto>>> Filter(
        [FromQuery] ProductFilterRequestDto request,
        CancellationToken token)
    {
        var result = await _service.FilterAsync(request, token);
        return Ok(result);
    }

    [HttpPut("{id:int}")]
    public async Task<ActionResult<ProductResponseDto>> Update(
        int id,
        UpdateProductRequestDto request,
        CancellationToken token)
    {
        var product = await _service.UpdateAsync(id, request, token);
        return Ok(product);
    }

    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(
        int id,
        CancellationToken token)
    {
        await _service.DeleteAsync(id, token);
        return NoContent();
    }

    [HttpPost("{id:int}/stock-issues")]
    public async Task<ActionResult<StockIssueResponseDto>> IssueStock(
        int id,
        IssueStockRequestDto request,
        CancellationToken token)
    {
        // বাস্তবে authenticated claim থেকে নেবেন; request body থেকে নয়।
        int currentUserId = 1001;

        var result = await _service.IssueStockAsync(
            id, request, currentUserId, token);

        return Ok(result);
    }
}
```

## Endpoint উদাহরণ

### Create

```http
POST /api/products
Content-Type: application/json

{
  "productCode": "P-1001",
  "productName": "Blue Pen",
  "categoryId": 1,
  "unitPrice": 15.50,
  "openingStock": 100
}
```

### Filter

```http
GET /api/products?search=pen&categoryId=1&minimumPrice=10&maximumPrice=100&sortBy=price&sortDirection=desc&pageNumber=1&pageSize=20
```

### Update

```http
PUT /api/products/1
Content-Type: application/json

{
  "productName": "Premium Blue Pen",
  "categoryId": 1,
  "unitPrice": 20.00,
  "isActive": true,
  "rowVersion": "AAAAAAAAB9E="
}
```

### Issue stock

```http
POST /api/products/1/stock-issues
Content-Type: application/json

{
  "quantity": 5,
  "referenceNo": "ISS-2026-0001",
  "remarks": "Issued to production"
}
```

## Expected HTTP status code

| ঘটনা | Status |
|---|---:|
| Create সফল | `201 Created` |
| Get/Update সফল | `200 OK` |
| Delete সফল | `204 No Content` |
| DTO validation ভুল | `400 Bad Request` |
| Record নেই | `404 Not Found` |
| Duplicate/concurrency conflict | `409 Conflict` |
| Authenticated নয় | `401 Unauthorized` |
| Permission নেই | `403 Forbidden` |
| Unexpected server error | `500 Internal Server Error` |

---

# 13. Function ও View Backend থেকে ব্যবহার

## 13.1 View-এর result model

```csharp
public sealed class ProductSummaryRow
{
    public int ProductId { get; set; }
    public string ProductCode { get; set; } = string.Empty;
    public string ProductName { get; set; } = string.Empty;
    public int CategoryId { get; set; }
    public string CategoryName { get; set; } = string.Empty;
    public decimal UnitPrice { get; set; }
    public int StockQuantity { get; set; }
    public decimal InventoryValue { get; set; }
    public bool IsActive { get; set; }
    public DateTime CreatedAtUtc { get; set; }
    public DateTime? UpdatedAtUtc { get; set; }
}
```

DbContext-এ:

```csharp
public DbSet<ProductSummaryRow> ProductSummaries => Set<ProductSummaryRow>();

protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // অন্য configuration...
    modelBuilder.Entity<ProductSummaryRow>(entity =>
    {
        entity.HasNoKey();
        entity.ToView("vw_ProductSummary", "dbo");
    });
}
```

View query:

```csharp
var summaries = await _db.ProductSummaries
    .AsNoTracking()
    .Where(x => x.IsActive && x.InventoryValue > 10_000m)
    .OrderByDescending(x => x.InventoryValue)
    .ToListAsync(token);
```

এখানে view composable হওয়ায় EF `WHERE` ও `ORDER BY` SQL-এ পাঠাতে পারে। Generated SQL দেখে নিশ্চিত হবেন filtering client-side হচ্ছে না।

## 13.2 Inline table-valued function call

একটি result model:

```csharp
public sealed class ProductByCategoryRow
{
    public int ProductId { get; set; }
    public string ProductCode { get; set; } = string.Empty;
    public string ProductName { get; set; } = string.Empty;
    public decimal UnitPrice { get; set; }
    public int StockQuantity { get; set; }
    public decimal InventoryValue { get; set; }
}
```

DbContext-এ keyless mapping:

```csharp
public DbSet<ProductByCategoryRow> ProductsByCategory => Set<ProductByCategoryRow>();

modelBuilder.Entity<ProductByCategoryRow>().HasNoKey();
```

Call:

```csharp
var products = await _db.ProductsByCategory
    .FromSqlInterpolated($@"
        SELECT * FROM dbo.ufn_ProductsByCategory({categoryId})")
    .AsNoTracking()
    .OrderBy(x => x.ProductName)
    .ToListAsync(token);
```

TVF `SELECT` composable; তাই পরের `OrderBy` server-side SQL-এ যুক্ত হতে পারে। Stored procedure `EXEC` সাধারণত composable নয়।

## 13.3 Scalar function ADO.NET দিয়ে call

```csharp
using System.Data;
using Microsoft.EntityFrameworkCore;

public async Task<decimal> GetInventoryValueAsync(
    int productId,
    CancellationToken token)
{
    var connection = _db.Database.GetDbConnection();
    bool shouldClose = connection.State != ConnectionState.Open;

    if (shouldClose)
        await connection.OpenAsync(token);

    try
    {
        await using var command = connection.CreateCommand();
        command.CommandText =
            "SELECT dbo.ufn_ProductInventoryValue(@ProductId);";

        var parameter = command.CreateParameter();
        parameter.ParameterName = "@ProductId";
        parameter.DbType = DbType.Int32;
        parameter.Value = productId;
        command.Parameters.Add(parameter);

        object? result = await command.ExecuteScalarAsync(token);
        return result is null or DBNull ? 0m : Convert.ToDecimal(result);
    }
    finally
    {
        if (shouldClose)
            await connection.CloseAsync();
    }
}
```

EF Core version অনুযায়ী unmapped scalar query API ব্যবহার করা যায়; উপরের `DbCommand` approach provider API-এর ওপর কম নির্ভরশীল এবং output/multiple result-এর ক্ষেত্রেও কাজে লাগে।

---

# 14. Output Parameter

Result set-এর বদলে output parameter দিয়ে নতুন ID ফেরত দেওয়ার procedure:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_Category_Create
    @CategoryName NVARCHAR(100),
    @CategoryId   INT OUTPUT
AS
BEGIN
    SET NOCOUNT ON;

    INSERT INTO dbo.Categories(CategoryName)
    VALUES (LTRIM(RTRIM(@CategoryName)));

    SET @CategoryId = CONVERT(INT, SCOPE_IDENTITY());
END;
GO
```

C# থেকে call:

```csharp
using System.Data;
using Microsoft.Data.SqlClient;
using Microsoft.EntityFrameworkCore;

public async Task<int> CreateCategoryAsync(
    string categoryName,
    CancellationToken token)
{
    var nameParameter = new SqlParameter("@CategoryName", SqlDbType.NVarChar, 100)
    {
        Value = categoryName.Trim()
    };

    var idParameter = new SqlParameter("@CategoryId", SqlDbType.Int)
    {
        Direction = ParameterDirection.Output
    };

    await _db.Database.ExecuteSqlRawAsync(
        "EXEC dbo.usp_Category_Create @CategoryName, @CategoryId OUTPUT",
        new object[] { nameParameter, idParameter },
        token);

    return (int)idParameter.Value;
}
```

## Return value, output parameter ও result set

- **Result set:** record/list/DTO data ফেরাতে সবচেয়ে স্বাভাবিক।
- **Output parameter:** ID, count বা ছোট একাধিক scalar value-এর জন্য।
- **Procedure return value:** সাধারণত execution/status code; business data-এর জন্য সীমিত রাখা ভালো।
- **Rows affected:** command কয়টি row বদলেছে; business result-এর সমতুল্য সব সময় নয়।

---

# 15. Multiple Result Set

এক call-এ product ও তার stock history ফেরত দেওয়া:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_Product_GetDetails
    @ProductId INT
AS
BEGIN
    SET NOCOUNT ON;

    SELECT
        ProductId,
        ProductCode,
        ProductName,
        UnitPrice,
        StockQuantity
    FROM dbo.Products
    WHERE ProductId = @ProductId;

    SELECT TOP (50)
        StockTransactionId,
        TransactionType,
        Quantity,
        ReferenceNo,
        Remarks,
        CreatedBy,
        CreatedAtUtc
    FROM dbo.StockTransactions
    WHERE ProductId = @ProductId
    ORDER BY CreatedAtUtc DESC, StockTransactionId DESC;
END;
GO
```

Response models:

```csharp
public sealed class ProductDetailsResponseDto
{
    public int ProductId { get; init; }
    public string ProductCode { get; init; } = string.Empty;
    public string ProductName { get; init; } = string.Empty;
    public decimal UnitPrice { get; init; }
    public int StockQuantity { get; init; }
    public IReadOnlyList<StockTransactionResponseDto> Transactions { get; init; }
        = Array.Empty<StockTransactionResponseDto>();
}

public sealed class StockTransactionResponseDto
{
    public long StockTransactionId { get; init; }
    public string TransactionType { get; init; } = string.Empty;
    public int Quantity { get; init; }
    public string? ReferenceNo { get; init; }
    public string? Remarks { get; init; }
    public int CreatedBy { get; init; }
    public DateTime CreatedAtUtc { get; init; }
}
```

ADO.NET reader দিয়ে দুই result পড়া:

```csharp
using System.Data;
using Microsoft.EntityFrameworkCore;

public async Task<ProductDetailsResponseDto?> GetDetailsAsync(
    int productId,
    CancellationToken token)
{
    var connection = _db.Database.GetDbConnection();
    bool shouldClose = connection.State != ConnectionState.Open;

    if (shouldClose)
        await connection.OpenAsync(token);

    try
    {
        await using var command = connection.CreateCommand();
        command.CommandText = "dbo.usp_Product_GetDetails";
        command.CommandType = CommandType.StoredProcedure;

        var idParameter = command.CreateParameter();
        idParameter.ParameterName = "@ProductId";
        idParameter.DbType = DbType.Int32;
        idParameter.Value = productId;
        command.Parameters.Add(idParameter);

        await using var reader = await command.ExecuteReaderAsync(token);

        if (!await reader.ReadAsync(token))
            return null;

        var transactions = new List<StockTransactionResponseDto>();

        var result = new ProductDetailsResponseDto
        {
            ProductId = reader.GetInt32(reader.GetOrdinal("ProductId")),
            ProductCode = reader.GetString(reader.GetOrdinal("ProductCode")),
            ProductName = reader.GetString(reader.GetOrdinal("ProductName")),
            UnitPrice = reader.GetDecimal(reader.GetOrdinal("UnitPrice")),
            StockQuantity = reader.GetInt32(reader.GetOrdinal("StockQuantity")),
            Transactions = transactions
        };

        if (await reader.NextResultAsync(token))
        {
            while (await reader.ReadAsync(token))
            {
                transactions.Add(new StockTransactionResponseDto
                {
                    StockTransactionId = reader.GetInt64(
                        reader.GetOrdinal("StockTransactionId")),
                    TransactionType = reader.GetString(
                        reader.GetOrdinal("TransactionType")),
                    Quantity = reader.GetInt32(reader.GetOrdinal("Quantity")),
                    ReferenceNo = reader.IsDBNull(reader.GetOrdinal("ReferenceNo"))
                        ? null
                        : reader.GetString(reader.GetOrdinal("ReferenceNo")),
                    Remarks = reader.IsDBNull(reader.GetOrdinal("Remarks"))
                        ? null
                        : reader.GetString(reader.GetOrdinal("Remarks")),
                    CreatedBy = reader.GetInt32(reader.GetOrdinal("CreatedBy")),
                    CreatedAtUtc = reader.GetDateTime(reader.GetOrdinal("CreatedAtUtc"))
                });
            }
        }

        return result;
    }
    finally
    {
        if (shouldClose)
            await connection.CloseAsync();
    }
}
```

### Raw reader-এর trade-off

সুবিধা হলো output parameter, multiple result set ও precise control। অসুবিধা হলো manual mapping, ordinal/type/null handling এবং বেশি test প্রয়োজন। Repeated mapping হলে Dapper বা tested mapper বিবেচনা করা যায়, কিন্তু একটি নতুন data-access technology শুধু convenience-এর জন্য যোগ করার আগে team standard দেখুন।

---

# 16. Backend-Managed EF Transaction

যখন একাধিক EF operation বা একাধিক procedure একই atomic unit-এ দরকার, backend transaction ব্যবহার করা যায়।

```csharp
public async Task TransferStockAsync(
    int sourceProductId,
    int targetProductId,
    int quantity,
    CancellationToken token)
{
    if (sourceProductId == targetProductId)
        throw new ArgumentException("Source and target must be different.");
    if (quantity <= 0)
        throw new ArgumentOutOfRangeException(nameof(quantity));

    await using var transaction = await _db.Database.BeginTransactionAsync(token);

    try
    {
        int removed = await _db.Database.ExecuteSqlInterpolatedAsync($@"
            UPDATE dbo.Products
               SET StockQuantity = StockQuantity - {quantity},
                   UpdatedAtUtc = SYSUTCDATETIME()
             WHERE ProductId = {sourceProductId}
               AND IsActive = 1
               AND StockQuantity >= {quantity}", token);

        if (removed == 0)
            throw new InvalidOperationException("Source stock is insufficient.");

        int added = await _db.Database.ExecuteSqlInterpolatedAsync($@"
            UPDATE dbo.Products
               SET StockQuantity = StockQuantity + {quantity},
                   UpdatedAtUtc = SYSUTCDATETIME()
             WHERE ProductId = {targetProductId}
               AND IsActive = 1", token);

        if (added == 0)
            throw new InvalidOperationException("Target product was not found.");

        await transaction.CommitAsync(token);
    }
    catch
    {
        await transaction.RollbackAsync(token);
        throw;
    }
}
```

## Transaction procedure-এ নাকি backend-এ?

### Procedure-এর মধ্যে ভালো যখন

- সব operation একই SQL Server database-এ;
- logic data-centric ও atomic;
- round trip কমানো জরুরি;
- database-ই operation-এর authoritative boundary।

### Backend transaction ভালো যখন

- একাধিক EF operation/procedure coordinate করতে হয়;
- application-level workflow স্পষ্ট রাখতে হয়;
- conditional application logic আছে।

External API/email/message call database transaction-এর মধ্যে দীর্ঘ সময় ধরে রাখবেন না। Database + message atomicity দরকার হলে Outbox pattern বিবেচনা করুন। Distributed transaction default solution নয়।

---

# 17. SQL Error থেকে HTTP Response

Stored procedure-এর user-defined error number service/controller-এ raw message হিসেবে ছড়িয়ে না দিয়ে central handler-এ map করা ভালো।

```csharp
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Data.SqlClient;

public sealed class GlobalExceptionHandler : IExceptionHandler
{
    private readonly ILogger<GlobalExceptionHandler> _logger;

    public GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger) =>
        _logger = logger;

    public async ValueTask<bool> TryHandleAsync(
        HttpContext context,
        Exception exception,
        CancellationToken token)
    {
        int status = exception switch
        {
            ArgumentException => StatusCodes.Status400BadRequest,
            SqlException { Number: 50023 or 50041 } => StatusCodes.Status404NotFound,
            SqlException { Number: 50005 or 50024 or 50031 or 50042 }
                => StatusCodes.Status409Conflict,
            SqlException { Number: >= 50000 and < 50100 }
                => StatusCodes.Status400BadRequest,
            _ => StatusCodes.Status500InternalServerError
        };

        if (status == StatusCodes.Status500InternalServerError)
            _logger.LogError(exception, "Unhandled request error");
        else
            _logger.LogWarning(exception, "Request failed with status {Status}", status);

        var problem = new ProblemDetails
        {
            Status = status,
            Title = status == 500 ? "Unexpected server error" : "Request could not be completed",
            Detail = status == 500 ? null : exception.Message,
            Instance = context.Request.Path
        };

        context.Response.StatusCode = status;
        await context.Response.WriteAsJsonAsync(problem, token);
        return true;
    }
}
```

Registration:

```csharp
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();

// Build-এর পরে:
app.UseExceptionHandler();
```

### Production error policy

- SQL query, connection string, stack trace বা internal table name client-কে দেবেন না।
- Expected business error-এর stable application code রাখা যায়।
- Unexpected exception full context-সহ server log-এ থাকবে।
- Correlation/trace ID response ও log-এ দিলে diagnosis সহজ হয়।
- SQL error message client-facing বাংলা/ইংরেজি localization-এর authoritative source না করাই ভালো।

---

# 18. Stored Procedure বনাম EF Core LINQ

## Stored Procedure ব্যবহার ভালো যখন

- complex reporting/query database-কেন্দ্রিক;
- একই atomic operation-এ অনেক data change;
- existing enterprise database procedure-heavy;
- DBA-controlled execution plan/security দরকার;
- একাধিক application একই database operation reuse করে;
- round trip কমানো বা bulk/set-based processing দরকার।

## EF Core LINQ ভালো যখন

- সাধারণ CRUD ও composable query;
- strongly typed refactoring প্রয়োজন;
- application team schema ও code একসঙ্গে maintain করে;
- provider portability গুরুত্বপূর্ণ;
- unit/integration workflow সহজ রাখতে চান।

## একই project-এ দুটো ব্যবহার করা যায় কি?

হ্যাঁ। সাধারণ CRUD/query EF LINQ এবং complex report/transaction stored procedure হতে পারে। গুরুত্বপূর্ণ হলো একই business rule অসামঞ্জস্যপূর্ণভাবে দুই জায়গায় duplicate না করা এবং transaction boundary পরিষ্কার রাখা। “সব procedure” বা “কোনো procedure নয়”—দুটিই context ছাড়া দুর্বল সিদ্ধান্ত।

## EF tracking কখন প্রয়োজন?

Entity load করে property change ও `SaveChanges()` করলে tracking দরকার। Stored procedure/read-only view/result DTO-তে tracking সাধারণত দরকার নেই; `AsNoTracking()` ব্যবহার করি। Keyless entity কখনো tracked হয় না।

## `ExecuteSql...` ও `FromSql...`-এর পার্থক্য

- `FromSql...`: rows/result set materialize করতে `DbSet`/query root-এ।
- `ExecuteSql...`: INSERT/UPDATE/DELETE/procedure যেখানে entity result দরকার নেই; affected row count দেয়।
- `FromSqlInterpolated`/`ExecuteSqlInterpolated`: interpolated value parameterize করে।
- `FromSqlRaw`/`ExecuteSqlRaw`: raw SQL; parameter object না দিলে concatenation risk।

---

# 19. Filter Procedure-এর Empty Page সমস্যা

আগের `COUNT(*) OVER()` approach-এ requested page-এ কোনো row না এলে `TotalCount`-ও পাওয়া যায় না। Page 999 চাইলে matching data থাকা সত্ত্বেও backend total 0 দেখাতে পারে। সমাধান:

1. আলাদা count query/result set;
2. `@TotalCount OUTPUT` parameter;
3. requested page total page-এর বাইরে হলে page normalize করে আবার query;
4. product list ও count আলাদা optimized query হিসেবে চালানো।

Output parameter version-এর ধারণা:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_Product_FilterCount
    @Search     NVARCHAR(100) = NULL,
    @CategoryId INT = NULL,
    @TotalCount INT OUTPUT
AS
BEGIN
    SET NOCOUNT ON;

    SET @Search = NULLIF(LTRIM(RTRIM(@Search)), N'');

    SELECT @TotalCount = COUNT(*)
    FROM dbo.Products AS p
    WHERE (@Search IS NULL
           OR p.ProductCode LIKE N'%' + @Search + N'%'
           OR p.ProductName LIKE N'%' + @Search + N'%')
      AND (@CategoryId IS NULL OR p.CategoryId = @CategoryId);

    -- এরপর একই filter দিয়ে paged SELECT
END;
```

বাস্তবে filter predicate এক জায়গায় রাখার জন্য dynamic parameterized query, temp table বা carefully designed common query ব্যবহার করা যায়। Count ও data query একই transaction snapshot দরকার কি না business requirement দিয়ে নির্ধারণ করবেন।

---

# 20. Security Checklist

## 20.1 SQL injection প্রতিরোধ

- সব value parameterize করুন।
- dynamic table/column name allow-list করুন।
- raw string concatenation নয়।
- stored procedure ব্যবহার করলেই injection automaticভাবে বন্ধ হয় না; procedure-এর ভেতর unsafe dynamic SQL থাকলেও injection হবে।

নিরাপদ dynamic SQL:

```sql
DECLARE @Sql NVARCHAR(MAX) = N'
    SELECT ProductId, ProductName
    FROM dbo.Products
    WHERE CategoryId = @CategoryId;';

EXEC sys.sp_executesql
    @Sql,
    N'@CategoryId INT',
    @CategoryId = @CategoryId;
```

## 20.2 Least privilege

Application database user-কে প্রয়োজনীয় procedure execute/view select permission দিন। Production-এ `db_owner` দেবেন না। Schema migration-এর identity এবং runtime identity আলাদা রাখা ভালো।

```sql
CREATE ROLE InventoryApiExecutor;
GRANT EXECUTE ON SCHEMA::dbo TO InventoryApiExecutor;
GRANT SELECT ON dbo.vw_ProductSummary TO InventoryApiExecutor;
```

বাস্তবে পুরো `dbo` schema-তে execute দেওয়ার বদলে dedicated API schema ব্যবহার করলে scope আরও সীমিত করা যায়।

## 20.3 Sensitive data

- Password/token কখনো procedure parameter log-এ লিখবেন না।
- DTO-তে প্রয়োজন ছাড়া internal ID/column পাঠাবেন না।
- Connection string secret store-এ রাখুন।
- HTTPS, authentication, authorization ও audit ব্যবহার করুন।
- `CreatedBy` request body থেকে নয়, authenticated user claim থেকে নিন।

---

# 21. Performance Checklist

## Procedure slow হলে ধাপ

1. একই parameter দিয়ে duration ও logical read মাপুন।
2. Actual execution plan দেখুন।
3. Blocking/wait/deadlock পরীক্ষা করুন।
4. Table scan, key lookup, implicit conversion ও sort spill দেখুন।
5. Statistics ও index usage যাচাই করুন।
6. প্রয়োজনীয় column/row-ই ফেরত দিন।
7. SARGable predicate ব্যবহার করুন।
8. Parameter sniffing/data skew প্রমাণ করুন।
9. পরিবর্তনের আগে ও পরে একই workload-এ measure করুন।

## SARGable date filter

খারাপ:

```sql
WHERE CAST(CreatedAtUtc AS DATE) = @Date;
```

ভালো:

```sql
WHERE CreatedAtUtc >= @Date
  AND CreatedAtUtc < DATEADD(DAY, 1, @Date);
```

Column-এর ওপর function না থাকায় index seek-এর সুযোগ বাড়ে।

## Parameter type মিলিয়ে দিন

Database column `NVARCHAR(30)` হলে parameter-ও `NVARCHAR(30)` দিন। `VARCHAR` বনাম `NVARCHAR`, `INT` বনাম string mismatch implicit conversion ও index usage সমস্যা করতে পারে। `SqlParameter`-এ size/precision স্পষ্ট করা ভালো।

## `SELECT *` এড়িয়ে চলুন

প্রয়োজনীয় column explicit করলে network, memory ও mapping কমে এবং schema change-এ contract surprise কমে। Covering index design-ও সহজ হয়।

## Pagination

ছোট/মাঝারি page-এ `OFFSET/FETCH` সহজ। লক্ষাধিক row skip করলে cost বাড়ে। Stable sort key ধরে keyset pagination:

```sql
SELECT TOP (@PageSize)
    ProductId, ProductName, UnitPrice
FROM dbo.Products
WHERE IsActive = 1
  AND (ProductName > @LastName
       OR (ProductName = @LastName AND ProductId > @LastId))
ORDER BY ProductName, ProductId;
```

এতে next/previous cursor design দরকার; arbitrary page number সরাসরি পাওয়া যায় না।

---

# 22. Testing

## কী test করবেন?

### Create

- valid product create;
- duplicate code;
- inactive/missing category;
- negative price/stock;
- trimming ও normalization।

### Filter

- null filter;
- search by code/name;
- category/price range;
- invalid sort fallback;
- first, last ও empty page;
- stable ordering;
- page size limit।

### Update

- valid rowversion;
- stale rowversion → conflict;
- missing product;
- invalid category/price।

### Transaction

- sufficient stock;
- insufficient stock;
- inactive/missing product;
- audit insert ব্যর্থ হলে stock rollback;
- concurrent issue-তে negative stock না হওয়া।

## Integration test কেন প্রয়োজন?

Stored procedure, constraint, transaction, SQL type ও result mapping বাস্তব SQL Server behavior-এর ওপর নির্ভর করে। শুধু mocked `DbContext` দিয়ে এগুলো প্রমাণ হয় না। Isolated test database/container-এ migration/script চালিয়ে API বা service integration test করা উচিত। Test শেষে known state reset করুন।

## Unit test কোথায় কাজে লাগে?

DTO-independent business calculation, mapper, validator ও service orchestration test করা যায়। Database procedure-এর SQL logic unit mock দিয়ে নয়, integration test-এ যাচাই করুন।

---

# 23. Database Script Versioning ও Deployment

- Procedure, function ও view script source control-এ রাখুন।
- `CREATE OR ALTER` repeatable deployment সহজ করে।
- Table migration-এর আগে backup, lock/downtime ও rollback/roll-forward plan রাখুন।
- Procedure result column rename/type change backend mapping ভাঙতে পারে—contract change হিসেবে review করুন।
- Application ও database backward-compatibleভাবে deploy করুন। আগে additive DB change, তারপর app, শেষে পুরোনো object cleanup নিরাপদ হতে পারে।
- Production procedure manually edit না করে pipeline/reviewed script ব্যবহার করুন।
- Deployment-এর পরে smoke test ও monitoring করুন।

একটি সম্ভাব্য script structure:

```text
Database/
├── Tables/
│   ├── Categories.sql
│   ├── Products.sql
│   └── StockTransactions.sql
├── Views/
│   └── vw_ProductSummary.sql
├── Functions/
│   ├── ufn_ProductInventoryValue.sql
│   └── ufn_ProductsByCategory.sql
├── Procedures/
│   ├── usp_Product_Create.sql
│   ├── usp_Product_GetById.sql
│   ├── usp_Product_Filter.sql
│   ├── usp_Product_Update.sql
│   ├── usp_Product_Delete.sql
│   └── usp_Stock_Issue.sql
└── Seed/
    └── Categories.sql
```

---

# 24. Common ভুল ও সঠিক সমাধান

## ভুল 1: Entity সরাসরি request body হিসেবে নেওয়া

**সমস্যা:** Over-posting, internal field change ও API/database coupling।

**সমাধান:** আলাদা RequestDTO, server-controlled field এবং explicit mapping।

## ভুল 2: SQL string concatenate করা

**সমস্যা:** SQL injection ও query-plan সমস্যা।

**সমাধান:** Interpolated EF API বা typed `SqlParameter`।

## ভুল 3: `AddWithValue` সব জায়গায় ব্যবহার

**সমস্যা:** ভুল inferred size/type implicit conversion ও plan সমস্যা তৈরি করতে পারে।

**সমাধান:** `SqlParameter("@Code", SqlDbType.NVarChar, 30)`-এর মতো type/size দিন।

## ভুল 4: Stored procedure-এর ওপর LINQ compose করা

**সমস্যা:** SQL Server `EXEC` subquery হিসেবে compose করা যায় না।

**সমাধান:** আগে `ToListAsync()`, তারপর memory operation; filtering ideally procedure-তেই।

## ভুল 5: Procedure-এর result column model-এর সঙ্গে না মেলা

**সমস্যা:** Runtime materialization exception বা incorrect mapping।

**সমাধান:** Explicit alias, dedicated keyless type এবং integration test।

## ভুল 6: Read query tracked রাখা

**সমস্যা:** অপ্রয়োজনীয় memory/change tracking।

**সমাধান:** Read-only query-তে `AsNoTracking()`; keyless result ব্যবহার।

## ভুল 7: Transaction-এর মধ্যে external API call

**সমস্যা:** Long lock, timeout ও deadlock risk।

**সমাধান:** Database transaction ছোট রাখুন; message reliability-তে Outbox pattern।

## ভুল 8: Check-then-update দিয়ে stock কমানো

**সমস্যা:** দুই request একই পুরোনো balance দেখে negative stock করতে পারে।

**সমাধান:** `UPDATE ... WHERE StockQuantity >= @Quantity` atomic command ও `@@ROWCOUNT` check।

## ভুল 9: Client-এর `CreatedBy` বিশ্বাস করা

**সমস্যা:** অন্য user সেজে audit record তৈরি করা যায়।

**সমাধান:** Authenticated claim/server context থেকে user ID নিন।

## ভুল 10: সব exception-এ 500 দেওয়া

**সমস্যা:** Client expected validation/not-found/conflict বুঝতে পারে না।

**সমাধান:** Central mapping দিয়ে 400/404/409/500 আলাদা এবং internal error গোপন রাখুন।

---

# 25. Interview প্রশ্নোত্তর

## প্রশ্ন 1: Stored Procedure কী?

**উত্তর:**

Stored Procedure হলো SQL Server-এ নামসহ সংরক্ষিত এক বা একাধিক T-SQL statement-এর executable program। এটি input/output parameter নিতে, query ও data change করতে, transaction চালাতে এবং এক/একাধিক result set দিতে পারে। Procedure application থেকে `EXEC` করে চালানো হয়।

## প্রশ্ন 2: Stored Procedure-এর সুবিধা কী?

**উত্তর:**

Set-based complex operation database-এর কাছে execute হয়, round trip কমতে পারে, permission `EXECUTE`-এ সীমিত করা যায় এবং একই operation reuse করা যায়। Query plan reuse হতে পারে এবং DBA monitoring/tuning সহজ হয়। তবে procedure সব সময় application query-এর চেয়ে দ্রুত—এমন নিশ্চয়তা নেই।

## প্রশ্ন 3: Stored Procedure-এর অসুবিধা কী?

**উত্তর:**

Business logic দুই জায়গায় ছড়িয়ে যেতে পারে, versioning/deployment coordination লাগে, unit testing কঠিন এবং SQL Server coupling বাড়ে। Result shape compile-time-এ C# compiler যাচাই করে না। অতিরিক্ত procedure code discover ও refactor করা কঠিন হতে পারে।

## প্রশ্ন 4: Stored Procedure এবং Function-এর পার্থক্য কী?

**উত্তর:**

Procedure result set/output parameter দিতে ও data modify/transaction চালাতে পারে। Function একটি scalar বা table value ফেরায় এবং `SELECT`, `JOIN`, `APPLY`-এর মধ্যে ব্যবহার করা যায়; side effect/data modification কঠোরভাবে সীমিত। Query composition দরকার হলে function, command/workflow হলে procedure উপযোগী।

## প্রশ্ন 5: Procedure ও View-এর পার্থক্য কী?

**উত্তর:**

View parameter নেয় না এবং table-এর মতো query-তে compose করা যায়। Procedure parameter, control flow, transaction ও multiple result দিতে পারে কিন্তু সাধারণত `SELECT ... FROM EXEC(...)`-এর মতো সরাসরি compose করা যায় না। Reusable read projection-এর জন্য view ভালো।

## প্রশ্ন 6: `SET NOCOUNT ON` কেন ব্যবহার করা হয়?

**উত্তর:**

প্রতিটি statement-এর affected-row informational message client-এ পাঠানো বন্ধ করে। Stored procedure result processing পরিষ্কার ও network chatter কমে। প্রয়োজন হলে `@@ROWCOUNT` variable-এ capture করতে বাধা দেয় না।

## প্রশ্ন 7: `SET XACT_ABORT ON` কী?

**উত্তর:**

Runtime error হলে SQL Server transaction-কে rollback/abort করার behavior কঠোর করে। Explicit transaction-যুক্ত procedure-এ এটি নিরাপত্তা বাড়ায়। তারপরও `TRY/CATCH`, `XACT_STATE()` এবং `THROW` ব্যবহার করে পরিষ্কার error handling করা হয়।

## প্রশ্ন 8: `RAISERROR` ও `THROW`-এর পার্থক্য কী?

**উত্তর:**

নতুন code-এ `THROW` সহজ এবং caught exception rethrow-এ original error বজায় রাখে। `RAISERROR` formatting/severity-এর কিছু legacy flexibility দেয়, কিন্তু `XACT_ABORT` behavior-এর সঙ্গে পার্থক্য আছে। আধুনিক procedure-এ সাধারণত `THROW` পছন্দ করা হয়।

## প্রশ্ন 9: Input, output parameter ও return value কী?

**উত্তর:**

Input procedure-কে data দেয়। Output procedure থেকে ছোট scalar value ফেরায় এবং caller-কে `OUTPUT` লিখতে হয়। Return value সাধারণত integer status। Record/list result set দিয়ে ফেরানো পরিষ্কার।

## প্রশ্ন 10: `SCOPE_IDENTITY()`, `@@IDENTITY` ও `IDENT_CURRENT` কী?

**উত্তর:**

`SCOPE_IDENTITY()` বর্তমান session ও scope-এর শেষ identity দেয়। `@@IDENTITY` current session কিন্তু অন্য scope/trigger-এর identity-ও দিতে পারে। `IDENT_CURRENT('Table')` যেকোনো session-এর table-specific শেষ identity—concurrent system-এ নিজের insert ID হিসেবে নিরাপদ নয়।

## প্রশ্ন 11: EF Core থেকে procedure result কীভাবে পড়বেন?

**উত্তর:**

Entity বা keyless result type-এর `DbSet` থেকে `FromSqlInterpolated`/parameterized `FromSqlRaw` call করে `ToListAsync()` materialize করি। Result column নাম/type model-এর সঙ্গে মিলতে হবে। Stored procedure-এর ওপর অতিরিক্ত LINQ composition না করাই নিরাপদ।

## প্রশ্ন 12: Result না থাকা command কীভাবে call করবেন?

**উত্তর:**

`Database.ExecuteSqlInterpolatedAsync` বা typed parameterসহ `ExecuteSqlRawAsync` ব্যবহার করি। এটি সাধারণত affected row count দেয়। Procedure `SET NOCOUNT ON` ও internal statement অনুযায়ী returned count semantics যাচাই করতে হবে; business success-এর একমাত্র signal হিসেবে অন্ধভাবে ধরব না।

## প্রশ্ন 13: EF Core keyless entity কী?

**উত্তর:**

Primary key নেই এবং change tracking/update-এর জন্য নয়—এমন read model। View, raw SQL ও stored procedure result map করতে ব্যবহৃত হয়। `HasNoKey()` configure করা হয়।

## প্রশ্ন 14: `FromSqlInterpolated` কি নিরাপদ?

**উত্তর:**

Interpolated value parameter হয়, তাই value injection প্রতিরোধ করে। কিন্তু table/column name parameter হয় না; raw identifier interpolate করলে ঝুঁকি। Dynamic identifier server-side allow-list করতে হবে।

## প্রশ্ন 15: DTO কেন দরকার?

**উত্তর:**

RequestDTO allowed input ও validation নির্ধারণ করে; ResponseDTO client-facing output contract। Entity-এর internal/audit/navigation field leak ও over-posting কমে। API ও database আলাদাভাবে evolve করতে পারে।

## প্রশ্ন 16: RequestDTO ও ResponseDTO এক করা উচিত কি?

**উত্তর:**

সাধারণত না। Create-এ ID/rowversion client পাঠাবে না, response-এ validation input নাও লাগতে পারে; update-এর shape-ও আলাদা। একই shape সত্যিই স্থায়ী হলে reuse করা যায়, কিন্তু convenience-এর জন্য security/contract clarity হারানো ঠিক নয়।

## প্রশ্ন 17: Model থেকে DTO map কীভাবে করবেন?

**উত্তর:**

ছোট/critical mapping explicit method বা LINQ projection-এ পরিষ্কার। অনেক mapping হলে mapping library ব্যবহার করা যায়, কিন্তু configuration test করা দরকার। Entity আগে পুরো load না করে query projection করলে প্রয়োজনীয় column-ই আসে।

## প্রশ্ন 18: Transaction কেন ব্যবহার করা হয়?

**উত্তর:**

একাধিক operation এক unit হিসেবে সফল বা ব্যর্থ করতে। Stock কমানো সফল কিন্তু audit insert ব্যর্থ হলে data inconsistent হবে; transaction দুটো rollback করে। ACID property consistency ও concurrency control বুঝতে সাহায্য করে।

## প্রশ্ন 19: EF Core `SaveChanges()` কি transaction ব্যবহার করে?

**উত্তর:**

একটি `SaveChanges()`-এর supported একাধিক change সাধারণত provider transaction-এর মধ্যে যায়। একাধিক `SaveChanges`, raw SQL ও procedure একই atomic unit-এ হলে explicit transaction লাগতে পারে। Provider ও execution strategy behavior বুঝতে হবে।

## প্রশ্ন 20: Nested transaction কি সত্যিকারের স্বাধীন transaction?

**উত্তর:**

SQL Server-এ nested `BEGIN TRAN` counter বাড়ায়; inner `COMMIT` durable independent commit নয়। Inner rollback transaction-wide effect ফেলতে পারে। Reusable procedure ambient transaction-এর মধ্যে চলবে কি না বুঝে transaction ownership/design করতে হয়; savepoint আলাদা tool।

## প্রশ্ন 21: Deadlock কী?

**উত্তর:**

দুই transaction পরস্পরের resource-এর জন্য circularভাবে অপেক্ষা করলে SQL Server একটিকে victim করে। Consistent resource order, ছোট transaction, proper index এবং user/network অপেক্ষা transaction-এর বাইরে রাখা সাহায্য করে। Deadlock graph দেখে root cause ধরতে হয়; safe/idempotent operation সীমিত retry করা যায়।

## প্রশ্ন 22: Optimistic concurrency কী?

**উত্তর:**

Read-এর সময় lock ধরে না রেখে update-এর সময় original version এখনও আছে কি না যাচাই। SQL Server `rowversion` দিয়ে `WHERE Id=@Id AND RowVersion=@Old` করা যায়। Match না হলে অন্য user বদলেছে—API `409 Conflict` দিতে পারে।

## প্রশ্ন 23: Pessimistic concurrency কী?

**উত্তর:**

Operation চলার সময় lock নিয়ে অন্য transaction-এর conflicting access আটকে রাখা। `UPDLOCK`, isolation level বা transaction locking ব্যবহার হতে পারে। Conflict বেশি ও short critical section-এ উপকারী, কিন্তু blocking/deadlock বাড়ায়।

## প্রশ্ন 24: SQL injection stored procedure-এও হতে পারে কি?

**উত্তর:**

হ্যাঁ। Procedure input দিয়ে string concatenate করে dynamic SQL execute করলে injection হয়। Static SQL বা `sp_executesql`-এ value parameter এবং identifier allow-list ব্যবহার করতে হবে।

## প্রশ্ন 25: Filter-এ `(@p IS NULL OR Column=@p)` pattern-এর সমস্যা কী?

**উত্তর:**

সহজ ও readable, কিন্তু বহু optional filter/data skew-এ এক cached plan সব parameter-এর জন্য ভালো নাও হতে পারে এবং seek বাধাগ্রস্ত হতে পারে। Actual execution plan দেখে recompile, dynamic parameterized SQL বা পৃথক query path বিবেচনা করি।

## প্রশ্ন 26: Parameter sniffing কী?

**উত্তর:**

Procedure compile-এর সময় দেখা parameter value অনুযায়ী plan cache হয়; পরে ভিন্ন data distribution-এ plan খারাপ হতে পারে। Symptoms ও plan প্রমাণ করে `OPTION(RECOMPILE)`, query split, `OPTIMIZE FOR` বা dynamic SQL বিবেচনা করা যায়। Local variable দিয়ে অন্ধভাবে ঢেকে দেওয়া সমাধান নাও হতে পারে।

## প্রশ্ন 27: CTE কি temporary table?

**উত্তর:**

না। CTE একটি statement-scoped named query expression; সাধারণত নিজে materialized storage নয়। একই intermediate result বারবার reuse/index বা statistics দরকার হলে temp table উপযোগী হতে পারে।

## প্রশ্ন 28: Temp table ও table variable-এর পার্থক্য কী?

**উত্তর:**

দুটিই `tempdb` ব্যবহার করতে পারে। Temp table-এ index/statistics ও বড় data query planning সাধারণত ভালো। Table variable ছোট data-তে সুবিধাজনক; আধুনিক SQL Server estimation উন্নত হলেও workload মেপে সিদ্ধান্ত নিতে হয়। Scope ও recompilation behavior-ও আলাদা।

## প্রশ্ন 29: Scalar function ও inline TVF-এর performance পার্থক্য কী?

**উত্তর:**

Traditional scalar UDF row-by-row overhead ও optimizer visibility সমস্যা করতে পারে, যদিও নতুন SQL Server কিছু function inline করতে পারে। Inline TVF relational expression হিসেবে optimizer-এ ভালোভাবে integrate হয়। Actual plan/version দিয়ে যাচাই করব।

## প্রশ্ন 30: View কি performance বাড়ায়?

**উত্তর:**

সাধারণ view saved abstraction; নিজে data cache করে না এবং automatic performance boost নয়। Underlying query/index-ই গুরুত্বপূর্ণ। Indexed view নির্দিষ্ট requirement ও maintenance cost-সহ materialized index রাখতে পারে।

## প্রশ্ন 31: Soft delete-এর সমস্যা কী?

**উত্তর:**

প্রতিটি query-তে inactive row বাদ দিতে হয়, unique constraint ও restore semantics জটিল হয় এবং table বড় হতে থাকে। EF global query filter বা view সাহায্য করতে পারে, কিন্তু admin/reporting requirement স্পষ্ট রাখতে হবে। Audit আর soft delete একই জিনিস নয়।

## প্রশ্ন 32: Pagination-এ stable order কেন দরকার?

**উত্তর:**

Unique tie-breaker ছাড়া একই sort value-এর row page-এর মধ্যে স্থান বদলাতে পারে, duplicate/missing result দেখা যায়। তাই `ORDER BY ProductName, ProductId`-এর মতো deterministic order দরকার। Concurrent insert/update থাকলে snapshot/keyset semantics-ও বিবেচনা করতে হয়।

## প্রশ্ন 33: Stored procedure result change করলে কী risk?

**উত্তর:**

Column rename/remove/type/nullability change C# materialization runtime-এ ভাঙতে পারে। এটি API dependency contract হিসেবে version, review ও integration test করতে হবে। Additive change-ও strict mapper-এ প্রভাব ফেলতে পারে।

## প্রশ্ন 34: Repository pattern কি অবশ্যই দরকার?

**উত্তর:**

না। EF `DbContext` repository/unit-of-work behavior দেয়। Domain-specific persistence boundary, multiple store বা architectural isolation-এ focused repository value দিতে পারে। শুধু `DbSet` method wrap করা generic repository query capability ও clarity কমাতে পারে।

## প্রশ্ন 35: Production procedure troubleshoot কীভাবে করবেন?

**উত্তর:**

Exact procedure version ও sanitized parameter pattern, duration, CPU/logical read, wait/blocking এবং actual/query-store plan দেখি। Recent deploy, statistics, index ও data distribution যাচাই করি। Production data বদলে ad-hoc experiment নয়; reproducible test ও approved change/rollback ব্যবহার করি।

## প্রশ্ন 36: `NOLOCK` দিয়ে slow query ঠিক করা উচিত কি?

**উত্তর:**

সাধারণ সমাধান নয়। এটি dirty, missing বা duplicate row দিতে পারে এবং সব blocking দূর করে না। Correctness requirement বুঝে index/query tune, short transaction বা database-level Read Committed Snapshot বিবেচনা করা যায়। Financial/stock report-এ dirty read বিশেষ ঝুঁকিপূর্ণ।

## প্রশ্ন 37: Procedure-এ transaction থাকলে backend-এ আবার transaction দরকার কি?

**উত্তর:**

এক procedure-ই সম্পূর্ণ atomic operation হলে সাধারণত নয়। যদি procedure call-এর সঙ্গে অন্য DB operation একই unit-এ লাগে, outer transaction দরকার হতে পারে। Transaction ownership, rollback ও retry behavior পরিষ্কার রাখতে হবে।

## প্রশ্ন 38: CancellationToken database call-এ কেন পাঠাবেন?

**উত্তর:**

Client disconnect/request timeout হলে চলমান database operation cancel করার signal যেতে পারে, অপ্রয়োজনীয় resource usage কমে। Cancellation সব সময় instant guarantee নয়; provider/server cooperate করতে হয়। Business transaction partially committed কি না আলাদাভাবে নিশ্চিত করতে হয়।

## প্রশ্ন 39: Procedure-এর নাম কীভাবে রাখবেন?

**উত্তর:**

Consistent schema ও business intent: `inventory.usp_Product_Create` বা team convention। `sp_` prefix এড়িয়ে চলা ভালো, কারণ SQL Server system procedure lookup-এর সঙ্গে জড়িত। নাম operation স্পষ্ট করবে; versioning strategy আলাদা রাখুন।

## প্রশ্ন 40: Stored procedure API design-এর সবচেয়ে গুরুত্বপূর্ণ নিয়ম কী?

**উত্তর:**

Parameter contract, result shape, error semantics ও transaction boundary স্পষ্ট ও version-controlled রাখুন। Parameterize করুন, constraint দিয়ে integrity রক্ষা করুন, DTO দিয়ে API boundary আলাদা রাখুন এবং integration test-এ বাস্তব SQL behavior যাচাই করুন।

---

# 26. শুরু থেকে Project বানানোর সঠিক ক্রম

1. Requirement লিখুন: Product-এর field, rule, permission ও response।
2. Table, key, relationship, constraint ও index design করুন।
3. Procedure SQL Server Management Studio-তে sample data দিয়ে test করুন।
4. Entity ও DTO আলাদা তৈরি করুন।
5. DbContext table ও keyless result configure করুন।
6. Service-এ parameterized procedure call লিখুন।
7. Explicit mapping দিয়ে ResponseDTO বানান।
8. Controller-এ সঠিক route ও status code দিন।
9. Central exception handler যোগ করুন।
10. Authentication claim থেকে audit user নিন।
11. Integration test-এ happy path, validation, conflict ও rollback পরীক্ষা করুন।
12. Execution plan ও realistic data দিয়ে performance test করুন।
13. SQL scripts ও application code একই release/version-control process-এ রাখুন।

---

# 27. দ্রুত Revision Checklist

- `CREATE OR ALTER PROCEDURE`, parameter, `OUTPUT`, `THROW` লিখতে পারেন?
- `SET NOCOUNT ON`, `XACT_ABORT ON`, `TRY/CATCH` বোঝেন?
- Create/Get/Filter/Update/Delete procedure নিজে লিখতে পারেন?
- Optional filter, safe sorting ও pagination বুঝেছেন?
- Scalar function, inline TVF ও view-এর পার্থক্য জানেন?
- `BEGIN TRAN`, `COMMIT`, `ROLLBACK` ও atomic update বোঝেন?
- Model, RequestDTO, ResponseDTO আলাদা কেন বলতে পারেন?
- EF keyless result type configure করতে পারেন?
- `FromSqlInterpolated` ও `ExecuteSqlInterpolatedAsync`-এর পার্থক্য জানেন?
- Output parameter ও multiple result set `DbCommand` দিয়ে পড়তে পারেন?
- RowVersion দিয়ে `409 Conflict` করতে পারেন?
- SQL error central handler-এ HTTP status-এ map করতে পারেন?
- SQL injection, least privilege ও secret management বোঝেন?
- Slow procedure execution plan দিয়ে diagnose করার ধাপ জানেন?
- Real SQL Server integration test কেন দরকার বলতে পারেন?

---

## সংক্ষিপ্ত সিদ্ধান্ত

একটি production-ready flow হবে:

```text
Validated RequestDTO
    → Business Service
    → Parameterized Stored Procedure / EF Query
    → Constraint + Transaction + Concurrency Check
    → Keyless Result Model
    → Explicit ResponseDTO Mapping
    → Correct HTTP Status / ProblemDetails
```

Stored Procedure database operation নিরাপদ ও efficient করতে পারে, কিন্তু API validation, authorization, DTO boundary, error handling, testing ও monitoring-এর বিকল্প নয়। প্রতিটি layer তার নিজস্ব দায়িত্ব পালন করলেই system সহজে maintain ও troubleshoot করা যায়।
