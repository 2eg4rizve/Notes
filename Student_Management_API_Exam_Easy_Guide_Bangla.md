# Student Management API — Practical Exam Easy Guide

এই guide দেখে Visual Studio-তে শূন্য থেকে একটি সহজ **Student Management API** তৈরি করা যাবে। Exam-এর আগে অন্তত একবার পুরো project নিজে হাতে লিখে practice করুন।

## Project-এ যা থাকবে

- ASP.NET Core Web API
- Entity Framework Core
- Microsoft SQL Server
- Code First Migration
- Swagger
- `Department` ও `Student` table
- One-to-many relationship
- DTO
- Create, Get All, Update ও Soft Delete

> Clean Architecture লাগবে না। Exam-এর জন্য project সহজ রাখা হবে।

---

# ধাপ ১: Project তৈরি

Visual Studio খুলে:

1. **Create a new project** চাপুন।
2. **ASP.NET Core Web API** নির্বাচন করুন।
3. Project name দিন: `StudentManagementApi`
4. Exam-এ দেওয়া .NET version নির্বাচন করুন।
5. Authentication: **None**
6. HTTPS: **Enable**
7. OpenAPI/Swagger: **Enable**
8. **Create** চাপুন।

Project তৈরি হলে নিচের sample file মুছে দিন:

- `WeatherForecast.cs`
- `WeatherForecastController.cs`

---

# ধাপ ২: Folder তৈরি

Project-এর ওপর Right Click → **Add → New Folder** দিয়ে তৈরি করুন:

```text
StudentManagementApi
│
├── Controllers
├── Data
├── DTOs
│   ├── Request
│   ├── Update
│   └── Response
├── Models
├── Program.cs
└── appsettings.json
```

---

# ধাপ ৩: NuGet Package install

Project-এর ওপর Right Click → **Manage NuGet Packages** → Browse থেকে install করুন:

```text
Microsoft.EntityFrameworkCore.SqlServer
Microsoft.EntityFrameworkCore.Tools
```

Project-এর .NET version অনুযায়ী EF Core version নিন। যেমন .NET 9 হলে EF Core 9.x।

যদি `AddSwaggerGen()` পাওয়া না যায়, এটিও install করুন:

```text
Swashbuckle.AspNetCore
```

---

# ধাপ ৪: BaseEntity তৈরি

File: `Models/BaseEntity.cs`

```csharp
namespace StudentManagementApi.Models;

public class BaseEntity
{
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
    public bool IsDeleted { get; set; }
}
```

`Department` ও `Student` এই class inherit করবে। তাই তারা স্বয়ংক্রিয়ভাবে `CreatedAt`, `UpdatedAt` ও `IsDeleted` পাবে।

---

# ধাপ ৫: Department model

File: `Models/Department.cs`

```csharp
namespace StudentManagementApi.Models;

public class Department : BaseEntity
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;

    public ICollection<Student> Students { get; set; }
        = new List<Student>();
}
```

---

# ধাপ ৬: Student model

File: `Models/Student.cs`

```csharp
namespace StudentManagementApi.Models;

public class Student : BaseEntity
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public int Age { get; set; }
    public double CGPA { get; set; }

    // Foreign Key
    public int DepartmentId { get; set; }

    // Navigation Property
    public Department Department { get; set; } = null!;
}
```

Relationship:

```text
একটি Department → অনেক Student
একটি Student    → একটি Department
```

---

# ধাপ ৭: ApplicationDbContext

File: `Data/ApplicationDbContext.cs`

```csharp
using Microsoft.EntityFrameworkCore;
using StudentManagementApi.Models;

namespace StudentManagementApi.Data;

public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(
        DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }

    public DbSet<Student> Students { get; set; }
    public DbSet<Department> Departments { get; set; }
}
```

সহজ ভাষায়:

- `DbContext` database-এর সঙ্গে যোগাযোগ করে।
- `DbSet<Student>` থেকে `Students` table তৈরি হবে।
- `DbSet<Department>` থেকে `Departments` table তৈরি হবে।

---

# ধাপ ৮: Connection String

File: `appsettings.json`

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=StudentManagementDb;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

SQL Server Express হলে server পরিবর্তন করুন:

```text
Server=.\SQLEXPRESS;
```

LocalDB হলে:

```text
Server=(localdb)\MSSQLLocalDB;
```

---

# ধাপ ৯: Program.cs

File: `Program.cs`

```csharp
using Microsoft.EntityFrameworkCore;
using StudentManagementApi.Data;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")));

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

> নতুন template-এ Swagger configuration আলাদা থাকলে template-এর OpenAPI code রেখে কাজ করুন। Exam project-এ `AddSwaggerGen()` ব্যবহার করলে `Swashbuckle.AspNetCore` package প্রয়োজন।

---

# ধাপ ১০: Migration ও Database

Visual Studio থেকে খুলুন:

```text
Tools → NuGet Package Manager → Package Manager Console
```

প্রথম command:

```powershell
Add-Migration InitialCreate
```

দ্বিতীয় command:

```powershell
Update-Database
```

Successful হলে তৈরি হবে:

```text
Database: StudentManagementDb
Tables:
  Departments
  Students
```

### Migration error হলে দেখুন

- Startup Project সঠিক কি না।
- Package Manager Console-এর Default Project সঠিক কি না।
- Connection string ঠিক আছে কি না।
- SQL Server চালু আছে কি না।
- EF Core package version project-এর সঙ্গে মিলছে কি না।

---

# ধাপ ১১: Department DTO

## Request DTO

File: `DTOs/Request/DepartmentRequestDto.cs`

```csharp
namespace StudentManagementApi.DTOs.Request;

public class DepartmentRequestDto
{
    public string Name { get; set; } = string.Empty;
}
```

## Update DTO

File: `DTOs/Update/DepartmentUpdateDto.cs`

```csharp
namespace StudentManagementApi.DTOs.Update;

public class DepartmentUpdateDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
}
```

## Response DTO

File: `DTOs/Response/DepartmentResponseDto.cs`

```csharp
namespace StudentManagementApi.DTOs.Response;

public class DepartmentResponseDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
}
```

---

# ধাপ ১২: Student DTO

## Request DTO

File: `DTOs/Request/StudentRequestDto.cs`

```csharp
namespace StudentManagementApi.DTOs.Request;

public class StudentRequestDto
{
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public int Age { get; set; }
    public double CGPA { get; set; }
    public int DepartmentId { get; set; }
}
```

## Update DTO

File: `DTOs/Update/StudentUpdateDto.cs`

```csharp
namespace StudentManagementApi.DTOs.Update;

public class StudentUpdateDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public int Age { get; set; }
    public double CGPA { get; set; }
    public int DepartmentId { get; set; }
}
```

## Response DTO

File: `DTOs/Response/StudentResponseDto.cs`

```csharp
namespace StudentManagementApi.DTOs.Response;

public class StudentResponseDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public int Age { get; set; }
    public double CGPA { get; set; }
    public int DepartmentId { get; set; }
    public string DepartmentName { get; set; } = string.Empty;
}
```

## ID Request DTO

File: `DTOs/Request/IdRequestDto.cs`

```csharp
namespace StudentManagementApi.DTOs.Request;

public class IdRequestDto
{
    public int Id { get; set; }
}
```

---

# ধাপ ১৩: DepartmentsController

File: `Controllers/DepartmentsController.cs`

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using StudentManagementApi.Data;
using StudentManagementApi.DTOs.Request;
using StudentManagementApi.DTOs.Response;
using StudentManagementApi.DTOs.Update;
using StudentManagementApi.Models;

namespace StudentManagementApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class DepartmentsController : ControllerBase
{
    private readonly ApplicationDbContext _context;

    public DepartmentsController(ApplicationDbContext context)
    {
        _context = context;
    }

    // CREATE
    [HttpPost("create")]
    public async Task<IActionResult> Create(
        DepartmentRequestDto request)
    {
        var department = new Department
        {
            Name = request.Name,
            CreatedAt = DateTime.Now,
            IsDeleted = false
        };

        _context.Departments.Add(department);
        await _context.SaveChangesAsync();

        return StatusCode(201, new
        {
            statusCode = 201,
            message = "Department created successfully",
            data = department
        });
    }

    // GET ALL
    [HttpPost("getall")]
    public async Task<IActionResult> GetAll()
    {
        var data = await _context.Departments
            .Where(d => !d.IsDeleted)
            .Select(d => new DepartmentResponseDto
            {
                Id = d.Id,
                Name = d.Name
            })
            .ToListAsync();

        return Ok(new
        {
            statusCode = 200,
            message = "Departments fetched successfully",
            data
        });
    }

    // UPDATE
    [HttpPost("update")]
    public async Task<IActionResult> Update(
        DepartmentUpdateDto request)
    {
        var department = await _context.Departments
            .FirstOrDefaultAsync(d =>
                d.Id == request.Id && !d.IsDeleted);

        if (department is null)
        {
            return NotFound(new
            {
                statusCode = 404,
                message = "Department not found",
                data = (object?)null
            });
        }

        department.Name = request.Name;
        department.UpdatedAt = DateTime.Now;

        await _context.SaveChangesAsync();

        return Ok(new
        {
            statusCode = 200,
            message = "Department updated successfully",
            data = department
        });
    }

    // SOFT DELETE
    [HttpPost("delete")]
    public async Task<IActionResult> Delete(IdRequestDto request)
    {
        var department = await _context.Departments
            .FirstOrDefaultAsync(d =>
                d.Id == request.Id && !d.IsDeleted);

        if (department is null)
        {
            return NotFound(new
            {
                statusCode = 404,
                message = "Department not found",
                data = (object?)null
            });
        }

        department.IsDeleted = true;
        department.UpdatedAt = DateTime.Now;

        await _context.SaveChangesAsync();

        return Ok(new
        {
            statusCode = 200,
            message = "Department deleted successfully",
            data = (object?)null
        });
    }
}
```

---

# ধাপ ১৪: StudentsController

File: `Controllers/StudentsController.cs`

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using StudentManagementApi.Data;
using StudentManagementApi.DTOs.Request;
using StudentManagementApi.DTOs.Response;
using StudentManagementApi.DTOs.Update;
using StudentManagementApi.Models;

namespace StudentManagementApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class StudentsController : ControllerBase
{
    private readonly ApplicationDbContext _context;

    public StudentsController(ApplicationDbContext context)
    {
        _context = context;
    }

    // CREATE
    [HttpPost("create")]
    public async Task<IActionResult> Create(StudentRequestDto request)
    {
        bool departmentExists = await _context.Departments
            .AnyAsync(d =>
                d.Id == request.DepartmentId && !d.IsDeleted);

        if (!departmentExists)
        {
            return BadRequest(new
            {
                statusCode = 400,
                message = "Department does not exist",
                data = (object?)null
            });
        }

        var student = new Student
        {
            Name = request.Name,
            Email = request.Email,
            Age = request.Age,
            CGPA = request.CGPA,
            DepartmentId = request.DepartmentId,
            CreatedAt = DateTime.Now,
            IsDeleted = false
        };

        _context.Students.Add(student);
        await _context.SaveChangesAsync();

        return StatusCode(201, new
        {
            statusCode = 201,
            message = "Student created successfully",
            data = student
        });
    }

    // GET ALL
    [HttpPost("getall")]
    public async Task<IActionResult> GetAll()
    {
        var data = await _context.Students
            .Where(s =>
                !s.IsDeleted && !s.Department.IsDeleted)
            .Select(s => new StudentResponseDto
            {
                Id = s.Id,
                Name = s.Name,
                Email = s.Email,
                Age = s.Age,
                CGPA = s.CGPA,
                DepartmentId = s.DepartmentId,
                DepartmentName = s.Department.Name
            })
            .ToListAsync();

        return Ok(new
        {
            statusCode = 200,
            message = "Students fetched successfully",
            data
        });
    }

    // UPDATE
    [HttpPost("update")]
    public async Task<IActionResult> Update(
        StudentUpdateDto request)
    {
        var student = await _context.Students
            .FirstOrDefaultAsync(s =>
                s.Id == request.Id && !s.IsDeleted);

        if (student is null)
        {
            return NotFound(new
            {
                statusCode = 404,
                message = "Student not found",
                data = (object?)null
            });
        }

        bool departmentExists = await _context.Departments
            .AnyAsync(d =>
                d.Id == request.DepartmentId && !d.IsDeleted);

        if (!departmentExists)
        {
            return BadRequest(new
            {
                statusCode = 400,
                message = "Department does not exist",
                data = (object?)null
            });
        }

        student.Name = request.Name;
        student.Email = request.Email;
        student.Age = request.Age;
        student.CGPA = request.CGPA;
        student.DepartmentId = request.DepartmentId;
        student.UpdatedAt = DateTime.Now;

        await _context.SaveChangesAsync();

        return Ok(new
        {
            statusCode = 200,
            message = "Student updated successfully",
            data = student
        });
    }

    // SOFT DELETE
    [HttpPost("delete")]
    public async Task<IActionResult> Delete(IdRequestDto request)
    {
        var student = await _context.Students
            .FirstOrDefaultAsync(s =>
                s.Id == request.Id && !s.IsDeleted);

        if (student is null)
        {
            return NotFound(new
            {
                statusCode = 404,
                message = "Student not found",
                data = (object?)null
            });
        }

        student.IsDeleted = true;
        student.UpdatedAt = DateTime.Now;

        await _context.SaveChangesAsync();

        return Ok(new
        {
            statusCode = 200,
            message = "Student deleted successfully",
            data = (object?)null
        });
    }
}
```

### `Include()` কেন ব্যবহার করা হয়নি?

`GetAll()`-এ DTO projection-এর মধ্যে `s.Department.Name` ব্যবহার করা হয়েছে। EF Core প্রয়োজনীয় SQL join তৈরি করতে পারে, তাই এখানে আলাদা `Include(s => s.Department)` বাধ্যতামূলক নয়। Exam-এ `Include()` দেখাতে চাইলে লিখতে পারেন:

```csharp
var data = await _context.Students
    .Include(s => s.Department)
    .Where(s => !s.IsDeleted && !s.Department.IsDeleted)
    .Select(s => new StudentResponseDto
    {
        Id = s.Id,
        Name = s.Name,
        Email = s.Email,
        Age = s.Age,
        CGPA = s.CGPA,
        DepartmentId = s.DepartmentId,
        DepartmentName = s.Department.Name
    })
    .ToListAsync();
```

---

# ধাপ ১৫: Project Run

Visual Studio-তে:

```text
Ctrl + F5
```

অথবা উপরের Run/Play button চাপুন। Swagger খুললে endpoints দেখবেন:

```text
Departments
  POST /api/Departments/create
  POST /api/Departments/getall
  POST /api/Departments/update
  POST /api/Departments/delete

Students
  POST /api/Students/create
  POST /api/Students/getall
  POST /api/Students/update
  POST /api/Students/delete
```

---

# ধাপ ১৬: Swagger Testing Order

## ১. Department create

```json
{
  "name": "CSE"
}
```

Department ID `1` হবে।

## ২. আরেকটি department

```json
{
  "name": "EEE"
}
```

## ৩. Student create

```json
{
  "name": "Iftekhar",
  "email": "iftekhar@gmail.com",
  "age": 24,
  "cgpa": 3.75,
  "departmentId": 1
}
```

## ৪. Student GetAll

Expected data:

```text
Name: Iftekhar
Department: CSE
CGPA: 3.75
```

## ৫. Student update

```json
{
  "id": 1,
  "name": "Iftekhar Ahmed",
  "email": "iftekhar@gmail.com",
  "age": 25,
  "cgpa": 3.80,
  "departmentId": 1
}
```

## ৬. Student soft delete

```json
{
  "id": 1
}
```

Delete-এর পর GetAll করলে student দেখা যাবে না। কিন্তু database-এ row থাকবে এবং:

```text
IsDeleted = true
```

এটাই soft delete।

---

# Exam-এর মূল Flow

```text
Create Project
      ↓
Install EF Core Packages
      ↓
Create Folders
      ↓
Create BaseEntity
      ↓
Create Models
      ↓
Create DbContext
      ↓
Add Connection String
      ↓
Configure Program.cs
      ↓
Add Migration
      ↓
Update Database
      ↓
Create DTOs
      ↓
Create Controllers
      ↓
Write CRUD
      ↓
Run and Test in Swagger
```

---

# CRUD মনে রাখার সহজ নিয়ম

## Create

```text
Request DTO
   ↓
নতুন Model object
   ↓
Add()
   ↓
SaveChangesAsync()
```

## Get All

```text
Where()
   ↓
Select DTO
   ↓
ToListAsync()
```

## Update

```text
FirstOrDefaultAsync()
   ↓
Not found check
   ↓
Property change
   ↓
SaveChangesAsync()
```

## Soft Delete

```text
FirstOrDefaultAsync()
   ↓
Not found check
   ↓
IsDeleted = true
   ↓
SaveChangesAsync()
```

---

# পাঁচটি Method অবশ্যই মনে রাখুন

```csharp
ToListAsync();
FirstOrDefaultAsync();
AnyAsync();
Include();
SaveChangesAsync();
```

- `ToListAsync()` — অনেক record আনে।
- `FirstOrDefaultAsync()` — প্রথম matching record আনে; না থাকলে `null`।
- `AnyAsync()` — record আছে কি না `true/false` দেয়।
- `Include()` — related data load করে।
- `SaveChangesAsync()` — change database-এ save করে।

---

# Exam-এর আগে Final Checklist

- [ ] Project compile হচ্ছে।
- [ ] EF Core SQL Server ও Tools package install আছে।
- [ ] Connection string সঠিক।
- [ ] `ApplicationDbContext` Program.cs-এ register করা হয়েছে।
- [ ] Migration সফল হয়েছে।
- [ ] Database ও table তৈরি হয়েছে।
- [ ] আগে Department create করা হয়েছে।
- [ ] Valid `DepartmentId` দিয়ে Student create করা হয়েছে।
- [ ] Student GetAll-এ Department name আসছে।
- [ ] Update কাজ করছে।
- [ ] Delete-এর পর `IsDeleted = true` হচ্ছে।
- [ ] Swagger থেকে সব endpoint test করা হয়েছে।

## আজকের Practice

Copy-paste না করে অন্তত এই অংশগুলো নিজে টাইপ করুন:

1. `BaseEntity`
2. `Department` ও `Student`
3. `ApplicationDbContext`
4. Connection string
5. Migration
6. একটি সম্পূর্ণ controller

একটি entity দিয়ে flow বুঝে গেলে exam-এ Product, Employee, Course বা অন্য entity দিলেও একই CRUD pattern অনুসরণ করতে পারবেন।

