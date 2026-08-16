# EF Core ও MS SQL শেখার বাংলা Practical Handbook

এই handbook-টি ASP.NET Core Web API, Entity Framework Core এবং Microsoft SQL Server একসঙ্গে শেখার জন্য তৈরি। উদাহরণগুলো একটি **Student Management System** ধরে লেখা হয়েছে। প্রতিটি অংশ নিজে code করে, breakpoint দিয়ে দেখে এবং generated SQL পরীক্ষা করে অনুশীলন করুন।

> উদাহরণে EF Core 7+ ধরা হয়েছে। `ExecuteUpdateAsync`, `ExecuteDeleteAsync` ও `FromSql` ব্যবহারের জন্য version মিলিয়ে নিন।

---

# ১. কী কী শিখবেন

- Entity, DTO, `DbContext` ও relationship
- LINQ থেকে SQL তৈরি হওয়ার ধারণা
- Async query ও cancellation token
- CRUD operation
- `Include`, projection ও explicit loading
- Tracking বনাম `AsNoTracking`
- Soft delete ও global query filter
- Search, sorting ও pagination
- Aggregate, grouping, join ও subquery
- Transaction ও optimistic concurrency
- Bulk update/delete
- Raw SQL ও stored procedure
- Validation, uniqueness ও database constraint
- Common mistake, performance ও interview প্রশ্ন

---

# ২. প্রয়োজনীয় NuGet package

```powershell
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.EntityFrameworkCore.Tools
```

Migration command:

```powershell
dotnet ef migrations add InitialCreate
dotnet ef database update
```

---

# ৩. Entity Model

## Department entity

```csharp
public class Department
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;

    public bool IsDeleted { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }

    public ICollection<Student> Students { get; set; }
        = new List<Student>();
}
```

## Student entity

```csharp
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public int Age { get; set; }
    public decimal CGPA { get; set; }

    public int DepartmentId { get; set; }
    public Department Department { get; set; } = null!;

    public bool IsDeleted { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }

    // Optimistic concurrency-এর জন্য SQL Server rowversion
    public byte[] RowVersion { get; set; } = Array.Empty<byte>();

    public ICollection<StudentCourse> StudentCourses { get; set; }
        = new List<StudentCourse>();
}
```

## Course entity

```csharp
public class Course
{
    public int Id { get; set; }
    public string Code { get; set; } = string.Empty;
    public string Title { get; set; } = string.Empty;
    public int Credit { get; set; }

    public ICollection<StudentCourse> StudentCourses { get; set; }
        = new List<StudentCourse>();
}
```

## Many-to-many join entity

```csharp
public class StudentCourse
{
    public int StudentId { get; set; }
    public Student Student { get; set; } = null!;

    public int CourseId { get; set; }
    public Course Course { get; set; } = null!;

    public DateTime EnrolledAt { get; set; }
    public string? Grade { get; set; }
}
```

---

# ৪. DTO ও Validation

Entity সরাসরি API request/response হিসেবে ব্যবহার না করে DTO ব্যবহার করা নিরাপদ ও maintainable।

```csharp
using System.ComponentModel.DataAnnotations;

public class CreateStudentRequest
{
    [Required, StringLength(100, MinimumLength = 2)]
    public string Name { get; set; } = string.Empty;

    [Required, EmailAddress, StringLength(150)]
    public string Email { get; set; } = string.Empty;

    [Range(15, 100)]
    public int Age { get; set; }

    [Range(typeof(decimal), "0", "4")]
    public decimal CGPA { get; set; }

    [Range(1, int.MaxValue)]
    public int DepartmentId { get; set; }
}

public class UpdateStudentRequest
{
    [Required, StringLength(100, MinimumLength = 2)]
    public string Name { get; set; } = string.Empty;

    [Required, EmailAddress, StringLength(150)]
    public string Email { get; set; } = string.Empty;

    [Range(15, 100)]
    public int Age { get; set; }

    [Range(typeof(decimal), "0", "4")]
    public decimal CGPA { get; set; }

    [Range(1, int.MaxValue)]
    public int DepartmentId { get; set; }

    public string RowVersion { get; set; } = string.Empty;
}

public class StudentResponseDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public int Age { get; set; }
    public decimal CGPA { get; set; }
    public int DepartmentId { get; set; }
    public string DepartmentName { get; set; } = string.Empty;
    public string RowVersion { get; set; } = string.Empty;
}
```

---

# ৫. DbContext Configuration

```csharp
using Microsoft.EntityFrameworkCore;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options)
    {
    }

    public DbSet<Department> Departments => Set<Department>();
    public DbSet<Student> Students => Set<Student>();
    public DbSet<Course> Courses => Set<Course>();
    public DbSet<StudentCourse> StudentCourses => Set<StudentCourse>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        modelBuilder.Entity<Department>(entity =>
        {
            entity.Property(x => x.Name)
                .HasMaxLength(100)
                .IsRequired();

            entity.HasIndex(x => x.Name)
                .IsUnique();

            entity.HasQueryFilter(x => !x.IsDeleted);
        });

        modelBuilder.Entity<Student>(entity =>
        {
            entity.Property(x => x.Name)
                .HasMaxLength(100)
                .IsRequired();

            entity.Property(x => x.Email)
                .HasMaxLength(150)
                .IsRequired();

            entity.Property(x => x.CGPA)
                .HasPrecision(3, 2);

            entity.Property(x => x.RowVersion)
                .IsRowVersion();

            entity.HasIndex(x => x.Email)
                .IsUnique();

            entity.HasIndex(x => new { x.DepartmentId, x.IsDeleted });

            entity.HasOne(x => x.Department)
                .WithMany(x => x.Students)
                .HasForeignKey(x => x.DepartmentId)
                .OnDelete(DeleteBehavior.Restrict);

            entity.HasQueryFilter(x => !x.IsDeleted);
        });

        modelBuilder.Entity<Course>(entity =>
        {
            entity.Property(x => x.Code)
                .HasMaxLength(20)
                .IsRequired();

            entity.Property(x => x.Title)
                .HasMaxLength(150)
                .IsRequired();

            entity.HasIndex(x => x.Code)
                .IsUnique();
        });

        modelBuilder.Entity<StudentCourse>(entity =>
        {
            entity.HasKey(x => new { x.StudentId, x.CourseId });

            entity.HasOne(x => x.Student)
                .WithMany(x => x.StudentCourses)
                .HasForeignKey(x => x.StudentId);

            entity.HasOne(x => x.Course)
                .WithMany(x => x.StudentCourses)
                .HasForeignKey(x => x.CourseId);
        });
    }
}
```

## Program.cs-এ DbContext register

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")));
```

## appsettings.json

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=StudentDb;Trusted_Connection=True;TrustServerCertificate=True"
  }
}
```

> Production secret source control-এ রাখবেন না। Environment variable, secret manager বা secure configuration ব্যবহার করুন।

---

# ৬. Standard API Response Helper

বারবার anonymous object না লিখে typed response ব্যবহার করা যায়।

```csharp
public record ApiResponse<T>(
    int StatusCode,
    string Message,
    T? Data);
```

Controller base:

```csharp
[ApiController]
[Route("api/[controller]")]
public class StudentsController : ControllerBase
{
    private readonly AppDbContext _context;

    public StudentsController(AppDbContext context)
    {
        _context = context;
    }
}
```

---

# ৭. Basic Read Query

## উদাহরণ ১: সব student entity হিসেবে আনুন

```csharp
var students = await _context.Students
    .AsNoTracking()
    .ToListAsync(cancellationToken);
```

**শিক্ষা:** Read-only query-তে `AsNoTracking()` change tracker-এর overhead কমায়।

## উদাহরণ ২: DTO projection-সহ student list

```csharp
var data = await _context.Students
    .AsNoTracking()
    .OrderBy(s => s.Name)
    .Select(s => new StudentResponseDto
    {
        Id = s.Id,
        Name = s.Name,
        Email = s.Email,
        Age = s.Age,
        CGPA = s.CGPA,
        DepartmentId = s.DepartmentId,
        DepartmentName = s.Department.Name,
        RowVersion = Convert.ToBase64String(s.RowVersion)
    })
    .ToListAsync(cancellationToken);
```

**গুরুত্বপূর্ণ:** DTO projection-এ শুধু প্রয়োজনীয় column select হয়। শুধু department-এর নাম দরকার হলে আলাদা `Include` সাধারণত প্রয়োজন নেই; navigation projection থেকেই EF প্রয়োজনীয় join তৈরি করে।

## উদাহরণ ৩: ID দিয়ে student খুঁজুন

```csharp
var student = await _context.Students
    .AsNoTracking()
    .Where(s => s.Id == id)
    .Select(s => new StudentResponseDto
    {
        Id = s.Id,
        Name = s.Name,
        Email = s.Email,
        Age = s.Age,
        CGPA = s.CGPA,
        DepartmentId = s.DepartmentId,
        DepartmentName = s.Department.Name,
        RowVersion = Convert.ToBase64String(s.RowVersion)
    })
    .FirstOrDefaultAsync(cancellationToken);

if (student is null)
{
    return NotFound(new ApiResponse<object>(
        404, "Student পাওয়া যায়নি।", null));
}

return Ok(new ApiResponse<StudentResponseDto>(
    200, "Student পাওয়া গেছে।", student));
```

## উদাহরণ ৪: Primary key দিয়ে `FindAsync`

```csharp
var student = await _context.Students.FindAsync(
    new object[] { id }, cancellationToken);
```

**শিক্ষা:** `FindAsync` প্রথমে change tracker-এ খোঁজে, পরে database-এ যায়। এটি শুধু primary key lookup-এর জন্য এবং `DbSet`-এর ওপর ব্যবহৃত হয়। এতে `Include`, `Where` বা projection যোগ করা যায় না। Global query filter-এর বিশেষ আচরণ প্রয়োজন হলে normal LINQ query ব্যবহার করা নিরাপদ।

## উদাহরণ ৫: Student আছে কি না

```csharp
bool exists = await _context.Students
    .AnyAsync(s => s.Id == id, cancellationToken);
```

## উদাহরণ ৬: Email duplicate কি না

```csharp
string normalizedEmail = request.Email.Trim().ToLower();

bool emailExists = await _context.Students
    .AnyAsync(s => s.Email.ToLower() == normalizedEmail,
              cancellationToken);
```

**Production note:** Case-insensitive SQL Server collation থাকলে `ToLower()` দরকার নাও হতে পারে। Email normalize করে আলাদা normalized column এবং unique index ব্যবহার করলে ভালো scalability পাওয়া যায়। Application check-এর পাশাপাশি unique index অবশ্যই রাখুন, কারণ concurrent request application check পেরিয়ে যেতে পারে।

---

# ৮. Create Operation

## উদাহরণ ৭: Department যাচাই করে student create

```csharp
[HttpPost]
public async Task<IActionResult> Create(
    CreateStudentRequest request,
    CancellationToken cancellationToken)
{
    bool departmentExists = await _context.Departments
        .AnyAsync(d => d.Id == request.DepartmentId,
                  cancellationToken);

    if (!departmentExists)
    {
        return BadRequest(new ApiResponse<object>(
            400, "Department পাওয়া যায়নি।", null));
    }

    string email = request.Email.Trim().ToLowerInvariant();

    bool emailExists = await _context.Students
        .AnyAsync(s => s.Email == email, cancellationToken);

    if (emailExists)
    {
        return Conflict(new ApiResponse<object>(
            409, "এই email দিয়ে student আগে থেকেই আছে।", null));
    }

    var student = new Student
    {
        Name = request.Name.Trim(),
        Email = email,
        Age = request.Age,
        CGPA = request.CGPA,
        DepartmentId = request.DepartmentId,
        CreatedAt = DateTime.UtcNow,
        IsDeleted = false
    };

    _context.Students.Add(student);
    await _context.SaveChangesAsync(cancellationToken);

    var response = new StudentResponseDto
    {
        Id = student.Id,
        Name = student.Name,
        Email = student.Email,
        Age = student.Age,
        CGPA = student.CGPA,
        DepartmentId = student.DepartmentId,
        DepartmentName = string.Empty,
        RowVersion = Convert.ToBase64String(student.RowVersion)
    };

    return CreatedAtAction(
        nameof(GetById),
        new { id = student.Id },
        new ApiResponse<StudentResponseDto>(
            201, "Student সফলভাবে তৈরি হয়েছে।", response));
}
```

**শিক্ষা:**

- `DateTime.UtcNow` server timezone-এর ওপর কম নির্ভরশীল।
- Response-এ entity ফেরত না দিয়ে DTO ফেরত দেওয়া ভালো।
- `CreatedAtAction` status 201 এবং নতুন resource-এর location তৈরি করে।
- `Add()` সাধারণ create-এর জন্য যথেষ্ট; `AddAsync()` database insert async করে না। এটি special asynchronous value generator-এর ক্ষেত্রে প্রয়োজন হতে পারে।

## উদাহরণ ৮: একসঙ্গে একাধিক student add

```csharp
var students = requests.Select(request => new Student
{
    Name = request.Name.Trim(),
    Email = request.Email.Trim().ToLowerInvariant(),
    Age = request.Age,
    CGPA = request.CGPA,
    DepartmentId = request.DepartmentId,
    CreatedAt = DateTime.UtcNow
}).ToList();

_context.Students.AddRange(students);
await _context.SaveChangesAsync(cancellationToken);
```

**সতর্কতা:** আগে সব department ও email validation set-based query দিয়ে করুন। প্রতিটি item-এর জন্য আলাদা `AnyAsync` চালালে N+1 query হয়।

---

# ৯. Update Operation

## উদাহরণ ৯: Tracked entity update

```csharp
[HttpPut("{id:int}")]
public async Task<IActionResult> Update(
    int id,
    UpdateStudentRequest request,
    CancellationToken cancellationToken)
{
    var student = await _context.Students
        .FirstOrDefaultAsync(s => s.Id == id, cancellationToken);

    if (student is null)
    {
        return NotFound(new ApiResponse<object>(
            404, "Student পাওয়া যায়নি।", null));
    }

    bool departmentExists = await _context.Departments
        .AnyAsync(d => d.Id == request.DepartmentId,
                  cancellationToken);

    if (!departmentExists)
    {
        return BadRequest(new ApiResponse<object>(
            400, "Department পাওয়া যায়নি।", null));
    }

    string email = request.Email.Trim().ToLowerInvariant();

    bool duplicateEmail = await _context.Students
        .AnyAsync(s => s.Email == email && s.Id != id,
                  cancellationToken);

    if (duplicateEmail)
    {
        return Conflict(new ApiResponse<object>(
            409, "Email অন্য student ব্যবহার করছে।", null));
    }

    student.Name = request.Name.Trim();
    student.Email = email;
    student.Age = request.Age;
    student.CGPA = request.CGPA;
    student.DepartmentId = request.DepartmentId;
    student.UpdatedAt = DateTime.UtcNow;

    await _context.SaveChangesAsync(cancellationToken);

    return Ok(new ApiResponse<object>(
        200, "Student সফলভাবে update হয়েছে।", new { student.Id }));
}
```

**শিক্ষা:** Query দিয়ে আনা entity default-ভাবে tracked থাকে। Property পরিবর্তনের পর `SaveChangesAsync` changed column update করে। এই ক্ষেত্রে `_context.Students.Update(student)` দরকার নেই।

## উদাহরণ ১০: Partial update-এর মতো নির্দিষ্ট property পরিবর্তন

```csharp
var student = await _context.Students
    .FirstOrDefaultAsync(s => s.Id == id, cancellationToken);

if (student is null)
    return NotFound();

student.CGPA = newCgpa;
student.UpdatedAt = DateTime.UtcNow;

await _context.SaveChangesAsync(cancellationToken);
```

## উদাহরণ ১১: Disconnected entity দিয়ে শুধু একটি column update

```csharp
var student = new Student { Id = id, CGPA = newCgpa };

_context.Students.Attach(student);
_context.Entry(student).Property(s => s.CGPA).IsModified = true;

await _context.SaveChangesAsync(cancellationToken);
```

**সতর্কতা:** Existence, authorization, validation ও concurrency না দেখে blind update করবেন না। Entity-তে default value থাকা অন্য field modified mark করলে data overwrite হতে পারে।

---

# ১০. Delete ও Soft Delete

## উদাহরণ ১২: Soft delete

```csharp
[HttpDelete("{id:int}")]
public async Task<IActionResult> SoftDelete(
    int id,
    CancellationToken cancellationToken)
{
    var student = await _context.Students
        .FirstOrDefaultAsync(s => s.Id == id, cancellationToken);

    if (student is null)
        return NotFound();

    student.IsDeleted = true;
    student.UpdatedAt = DateTime.UtcNow;

    await _context.SaveChangesAsync(cancellationToken);
    return NoContent();
}
```

## উদাহরণ ১৩: Deleted student-সহ সব data দেখুন

```csharp
var allStudents = await _context.Students
    .IgnoreQueryFilters()
    .AsNoTracking()
    .ToListAsync(cancellationToken);
```

## উদাহরণ ১৪: Deleted student restore করুন

```csharp
var student = await _context.Students
    .IgnoreQueryFilters()
    .FirstOrDefaultAsync(s => s.Id == id, cancellationToken);

if (student is null)
    return NotFound();

student.IsDeleted = false;
student.UpdatedAt = DateTime.UtcNow;

await _context.SaveChangesAsync(cancellationToken);
```

## উদাহরণ ১৫: Hard delete

```csharp
var student = await _context.Students
    .IgnoreQueryFilters()
    .FirstOrDefaultAsync(s => s.Id == id, cancellationToken);

if (student is null)
    return NotFound();

_context.Students.Remove(student);
await _context.SaveChangesAsync(cancellationToken);
```

**সতর্কতা:** Hard delete পুনরুদ্ধার কঠিন। Related data, foreign key, audit ও authorization যাচাই করুন।

---

# ১১. Single-record Async Method

## `FirstAsync`

```csharp
var student = await _context.Students
    .OrderBy(s => s.Id)
    .FirstAsync(cancellationToken);
```

Result না থাকলে exception দেয়।

## `FirstOrDefaultAsync`

```csharp
var student = await _context.Students
    .FirstOrDefaultAsync(s => s.Id == id, cancellationToken);
```

Result না থাকলে reference type-এর জন্য `null` দেয়। সাধারণ API lookup-এ এটি বহুল ব্যবহৃত।

## `SingleAsync`

```csharp
var student = await _context.Students
    .SingleAsync(s => s.Email == email, cancellationToken);
```

শূন্য বা একাধিক result হলে exception। Database unique constraint দিয়ে email uniqueness নিশ্চিত থাকলে ব্যবহার যৌক্তিক।

## `SingleOrDefaultAsync`

```csharp
var student = await _context.Students
    .SingleOrDefaultAsync(s => s.Email == email, cancellationToken);
```

শূন্য হলে `null`, একাধিক হলে exception।

## `LastOrDefaultAsync`

```csharp
var lastStudent = await _context.Students
    .OrderBy(s => s.Id)
    .LastOrDefaultAsync(cancellationToken);
```

**ভালো বিকল্প:**

```csharp
var lastStudent = await _context.Students
    .OrderByDescending(s => s.Id)
    .FirstOrDefaultAsync(cancellationToken);
```

শেষ record-এর অর্থ নির্ধারণে explicit ordering আবশ্যক।

---

# ১২. Collection ও Aggregate Method

## উদাহরণ ১৬: List

```csharp
List<Student> students = await _context.Students
    .AsNoTracking()
    .ToListAsync(cancellationToken);
```

## উদাহরণ ১৭: Array

```csharp
Student[] students = await _context.Students
    .AsNoTracking()
    .ToArrayAsync(cancellationToken);
```

## উদাহরণ ১৮: Dictionary

```csharp
Dictionary<int, string> studentNames = await _context.Students
    .AsNoTracking()
    .ToDictionaryAsync(s => s.Id, s => s.Name, cancellationToken);
```

Duplicate key হলে exception হবে।

## উদাহরণ ১৯: HashSet

```csharp
HashSet<string> cities = await _context.Students
    .Where(s => s.Department.Name != null)
    .Select(s => s.Department.Name)
    .ToHashSetAsync(cancellationToken);
```

## উদাহরণ ২০: Count

```csharp
int activeStudentCount = await _context.Students
    .CountAsync(cancellationToken);
```

## উদাহরণ ২১: LongCount

```csharp
long total = await _context.Students
    .LongCountAsync(cancellationToken);
```

খুব বড় count `int` ছাড়াতে পারে এমন ক্ষেত্রে `LongCountAsync`।

## উদাহরণ ২২: Average CGPA

```csharp
decimal? averageCgpa = await _context.Students
    .Select(s => (decimal?)s.CGPA)
    .AverageAsync(cancellationToken);
```

Nullable projection empty set-এর ক্ষেত্রে exception এড়িয়ে `null` পেতে সাহায্য করে।

## উদাহরণ ২৩: Min, Max ও Sum

```csharp
decimal? minimumCgpa = await _context.Students
    .Select(s => (decimal?)s.CGPA)
    .MinAsync(cancellationToken);

decimal? maximumCgpa = await _context.Students
    .Select(s => (decimal?)s.CGPA)
    .MaxAsync(cancellationToken);

decimal totalCgpa = await _context.Students
    .SumAsync(s => s.CGPA, cancellationToken);
```

## উদাহরণ ২৪: `AllAsync`

```csharp
bool allAdults = await _context.Students
    .AllAsync(s => s.Age >= 18, cancellationToken);
```

**সতর্কতা:** Empty set-এর জন্য `AllAsync` true দেয়—কারণ condition ভাঙার মতো কোনো row নেই।

---

# ১৩. Related Data Loading

## উদাহরণ ২৫: Eager loading

```csharp
var students = await _context.Students
    .Include(s => s.Department)
    .Include(s => s.StudentCourses)
        .ThenInclude(sc => sc.Course)
    .AsNoTracking()
    .ToListAsync(cancellationToken);
```

## উদাহরণ ২৬: Filtered Include

```csharp
var departments = await _context.Departments
    .Include(d => d.Students
        .Where(s => s.CGPA >= 3.50m)
        .OrderByDescending(s => s.CGPA)
        .Take(5))
    .AsNoTracking()
    .ToListAsync(cancellationToken);
```

## উদাহরণ ২৭: Projection দিয়ে nested result

```csharp
var departments = await _context.Departments
    .AsNoTracking()
    .Select(d => new
    {
        d.Id,
        d.Name,
        StudentCount = d.Students.Count(),
        TopStudents = d.Students
            .OrderByDescending(s => s.CGPA)
            .Take(3)
            .Select(s => new { s.Id, s.Name, s.CGPA })
            .ToList()
    })
    .ToListAsync(cancellationToken);
```

## উদাহরণ ২৮: Explicit loading

```csharp
var department = await _context.Departments
    .FirstOrDefaultAsync(d => d.Id == id, cancellationToken);

if (department is not null)
{
    await _context.Entry(department)
        .Collection(d => d.Students)
        .Query()
        .Where(s => s.CGPA >= 3.00m)
        .LoadAsync(cancellationToken);
}
```

## উদাহরণ ২৯: Reference explicit loading

```csharp
var student = await _context.Students
    .FirstOrDefaultAsync(s => s.Id == id, cancellationToken);

if (student is not null)
{
    await _context.Entry(student)
        .Reference(s => s.Department)
        .LoadAsync(cancellationToken);
}
```

---

# ১৪. Search, Dynamic Filter ও Sorting

## উদাহরণ ৩০: Conditional query composition

```csharp
IQueryable<Student> query = _context.Students
    .AsNoTracking();

if (!string.IsNullOrWhiteSpace(search))
{
    string term = search.Trim();
    query = query.Where(s =>
        s.Name.Contains(term) || s.Email.Contains(term));
}

if (departmentId.HasValue)
{
    query = query.Where(s => s.DepartmentId == departmentId.Value);
}

if (minimumCgpa.HasValue)
{
    query = query.Where(s => s.CGPA >= minimumCgpa.Value);
}

var students = await query
    .OrderBy(s => s.Name)
    .Select(s => new
    {
        s.Id,
        s.Name,
        s.Email,
        s.CGPA,
        Department = s.Department.Name
    })
    .ToListAsync(cancellationToken);
```

**শিক্ষা:** `IQueryable` build করার সময় query execute হয় না। `ToListAsync`, `FirstOrDefaultAsync`, `CountAsync` ইত্যাদি terminal operation-এ SQL execute হয়।

## উদাহরণ ৩১: Safe dynamic sorting

```csharp
query = sortBy?.ToLowerInvariant() switch
{
    "name" => descending
        ? query.OrderByDescending(s => s.Name)
        : query.OrderBy(s => s.Name),

    "cgpa" => descending
        ? query.OrderByDescending(s => s.CGPA)
        : query.OrderBy(s => s.CGPA),

    "joindate" => descending
        ? query.OrderByDescending(s => s.CreatedAt)
        : query.OrderBy(s => s.CreatedAt),

    _ => query.OrderBy(s => s.Id)
};
```

User input সরাসরি SQL `ORDER BY`-এ concatenate করবেন না। Allow-list/switch নিরাপদ।

---

# ১৫. Pagination

## Pagination response model

```csharp
public record PagedResult<T>(
    IReadOnlyList<T> Items,
    int PageNumber,
    int PageSize,
    int TotalCount,
    int TotalPages);
```

## উদাহরণ ৩২: Offset pagination

```csharp
int safePage = Math.Max(pageNumber, 1);
int safeSize = Math.Clamp(pageSize, 1, 100);

var query = _context.Students
    .AsNoTracking()
    .OrderBy(s => s.Id);

int totalCount = await query.CountAsync(cancellationToken);

var items = await query
    .Skip((safePage - 1) * safeSize)
    .Take(safeSize)
    .Select(s => new StudentResponseDto
    {
        Id = s.Id,
        Name = s.Name,
        Email = s.Email,
        Age = s.Age,
        CGPA = s.CGPA,
        DepartmentId = s.DepartmentId,
        DepartmentName = s.Department.Name,
        RowVersion = Convert.ToBase64String(s.RowVersion)
    })
    .ToListAsync(cancellationToken);

int totalPages = (int)Math.Ceiling(totalCount / (double)safeSize);

var result = new PagedResult<StudentResponseDto>(
    items, safePage, safeSize, totalCount, totalPages);
```

## উদাহরণ ৩৩: Keyset pagination

```csharp
var items = await _context.Students
    .AsNoTracking()
    .Where(s => s.Id > lastSeenId)
    .OrderBy(s => s.Id)
    .Take(pageSize)
    .Select(s => new { s.Id, s.Name, s.Email })
    .ToListAsync(cancellationToken);
```

**শিক্ষা:** খুব গভীর page-এ `Skip` expensive হতে পারে। Next/previous navigation-এর জন্য indexed unique key-ভিত্তিক keyset pagination বেশি efficient ও concurrent change-এর ক্ষেত্রে stable।

---

# ১৬. GroupBy, Aggregate ও Report Query

## উদাহরণ ৩৪: Department অনুযায়ী student count

```csharp
var report = await _context.Departments
    .AsNoTracking()
    .Select(d => new
    {
        DepartmentId = d.Id,
        DepartmentName = d.Name,
        TotalStudent = d.Students.Count()
    })
    .OrderByDescending(x => x.TotalStudent)
    .ToListAsync(cancellationToken);
```

Student না থাকা department-ও ০ count-সহ আসবে।

## উদাহরণ ৩৫: Department অনুযায়ী average CGPA

```csharp
var report = await _context.Students
    .AsNoTracking()
    .GroupBy(s => new { s.DepartmentId, s.Department.Name })
    .Select(g => new
    {
        g.Key.DepartmentId,
        DepartmentName = g.Key.Name,
        TotalStudent = g.Count(),
        AverageCGPA = g.Average(s => s.CGPA),
        HighestCGPA = g.Max(s => s.CGPA)
    })
    .ToListAsync(cancellationToken);
```

## উদাহরণ ৩৬: Department-এর average-এর বেশি CGPA পাওয়া student

```csharp
var students = await _context.Students
    .AsNoTracking()
    .Where(s => s.CGPA > _context.Students
        .Where(x => x.DepartmentId == s.DepartmentId)
        .Average(x => x.CGPA))
    .Select(s => new
    {
        s.Name,
        s.CGPA,
        Department = s.Department.Name
    })
    .ToListAsync(cancellationToken);
```

## উদাহরণ ৩৭: Highest CGPA পাওয়া student

```csharp
decimal? highestCgpa = await _context.Students
    .Select(s => (decimal?)s.CGPA)
    .MaxAsync(cancellationToken);

var topStudents = highestCgpa is null
    ? new List<StudentResponseDto>()
    : await _context.Students
        .AsNoTracking()
        .Where(s => s.CGPA == highestCgpa.Value)
        .Select(s => new StudentResponseDto
        {
            Id = s.Id,
            Name = s.Name,
            Email = s.Email,
            Age = s.Age,
            CGPA = s.CGPA,
            DepartmentId = s.DepartmentId,
            DepartmentName = s.Department.Name,
            RowVersion = Convert.ToBase64String(s.RowVersion)
        })
        .ToListAsync(cancellationToken);
```

## উদাহরণ ৩৮: প্রতি department-এর top student

Provider/version অনুযায়ী group-এর ভেতরে top row translation পরীক্ষা করুন:

```csharp
var topStudents = await _context.Students
    .AsNoTracking()
    .GroupBy(s => s.DepartmentId)
    .Select(g => g
        .OrderByDescending(s => s.CGPA)
        .ThenBy(s => s.Id)
        .Select(s => new
        {
            s.DepartmentId,
            DepartmentName = s.Department.Name,
            s.Id,
            s.Name,
            s.CGPA
        })
        .First())
    .ToListAsync(cancellationToken);
```

Generated SQL অবশ্যই পরীক্ষা করুন। Complex window-function report-এর জন্য database view, raw SQL বা stored procedure অনেক সময় পরিষ্কার।

---

# ১৭. Join Query

Navigation property থাকলে সাধারণত explicit join দরকার হয় না। শেখার জন্য দুটো style-ই দেখুন।

## উদাহরণ ৩৯: Method syntax join

```csharp
var data = await _context.Students
    .Join(
        _context.Departments,
        student => student.DepartmentId,
        department => department.Id,
        (student, department) => new
        {
            StudentName = student.Name,
            DepartmentName = department.Name
        })
    .ToListAsync(cancellationToken);
```

## উদাহরণ ৪০: Query syntax join

```csharp
var query =
    from student in _context.Students
    join department in _context.Departments
        on student.DepartmentId equals department.Id
    select new
    {
        StudentName = student.Name,
        DepartmentName = department.Name
    };

var data = await query.ToListAsync(cancellationToken);
```

## উদাহরণ ৪১: LEFT JOIN

```csharp
var query =
    from department in _context.Departments
    join student in _context.Students
        on department.Id equals student.DepartmentId into studentGroup
    from student in studentGroup.DefaultIfEmpty()
    select new
    {
        DepartmentName = department.Name,
        StudentName = student == null ? null : student.Name
    };

var data = await query.ToListAsync(cancellationToken);
```

## উদাহরণ ৪২: কোনো student নেই এমন department

```csharp
var emptyDepartments = await _context.Departments
    .AsNoTracking()
    .Where(d => !d.Students.Any())
    .Select(d => new { d.Id, d.Name })
    .ToListAsync(cancellationToken);
```

---

# ১৮. Many-to-many Operation

## উদাহরণ ৪৩: Student-কে course-এ enroll

```csharp
bool studentExists = await _context.Students
    .AnyAsync(s => s.Id == studentId, cancellationToken);

bool courseExists = await _context.Courses
    .AnyAsync(c => c.Id == courseId, cancellationToken);

if (!studentExists || !courseExists)
    return BadRequest();

bool alreadyEnrolled = await _context.StudentCourses
    .AnyAsync(sc => sc.StudentId == studentId &&
                    sc.CourseId == courseId,
              cancellationToken);

if (alreadyEnrolled)
    return Conflict();

_context.StudentCourses.Add(new StudentCourse
{
    StudentId = studentId,
    CourseId = courseId,
    EnrolledAt = DateTime.UtcNow
});

await _context.SaveChangesAsync(cancellationToken);
```

Composite primary key concurrent duplicate enrollment-ও database level-এ আটকাবে।

## উদাহরণ ৪৪: Student-এর সব course

```csharp
var courses = await _context.StudentCourses
    .AsNoTracking()
    .Where(sc => sc.StudentId == studentId)
    .OrderBy(sc => sc.Course.Code)
    .Select(sc => new
    {
        sc.CourseId,
        sc.Course.Code,
        sc.Course.Title,
        sc.Course.Credit,
        sc.EnrolledAt,
        sc.Grade
    })
    .ToListAsync(cancellationToken);
```

## উদাহরণ ৪৫: Enrollment delete

```csharp
int affected = await _context.StudentCourses
    .Where(sc => sc.StudentId == studentId &&
                 sc.CourseId == courseId)
    .ExecuteDeleteAsync(cancellationToken);

if (affected == 0)
    return NotFound();

return NoContent();
```

---

# ১৯. Tracking ও Entity State

## উদাহরণ ৪৬: Entity state দেখুন

```csharp
var student = await _context.Students
    .FirstAsync(s => s.Id == id, cancellationToken);

Console.WriteLine(_context.Entry(student).State); // Unchanged

student.Name = "Updated Name";
Console.WriteLine(_context.Entry(student).State); // DetectChanges-এর পর Modified

await _context.SaveChangesAsync(cancellationToken);
Console.WriteLine(_context.Entry(student).State); // Unchanged
```

## Entity state-এর অর্থ

- `Detached`: context entity-কে track করছে না।
- `Unchanged`: database থেকে আনা হয়েছে, কোনো detected change নেই।
- `Added`: insert হবে।
- `Modified`: update হবে।
- `Deleted`: delete হবে।

## উদাহরণ ৪৭: সব tracked entity দেখুন

```csharp
var trackedEntries = _context.ChangeTracker
    .Entries()
    .Select(entry => new
    {
        EntityType = entry.Metadata.ClrType.Name,
        entry.State
    })
    .ToList();
```

## উদাহরণ ৪৮: Tracking query বনাম no-tracking

```csharp
var tracked = await _context.Students
    .FirstAsync(s => s.Id == id, cancellationToken);

tracked.Name = "Changed";
await _context.SaveChangesAsync(cancellationToken); // Save হবে

var notTracked = await _context.Students
    .AsNoTracking()
    .FirstAsync(s => s.Id == id, cancellationToken);

notTracked.Name = "Not Saved";
await _context.SaveChangesAsync(cancellationToken); // এই পরিবর্তন save হবে না
```

---

# ২০. Bulk Update ও Delete — EF Core 7+

## উদাহরণ ৪৯: এক department-এর সব student inactive/soft delete

```csharp
int affected = await _context.Students
    .Where(s => s.DepartmentId == departmentId)
    .ExecuteUpdateAsync(setters => setters
        .SetProperty(s => s.IsDeleted, true)
        .SetProperty(s => s.UpdatedAt, DateTime.UtcNow),
        cancellationToken);
```

## উদাহরণ ৫০: CGPA increment

```csharp
int affected = await _context.Students
    .Where(s => s.DepartmentId == departmentId && s.CGPA < 4.00m)
    .ExecuteUpdateAsync(setters => setters
        .SetProperty(s => s.CGPA,
            s => s.CGPA + 0.05m),
        cancellationToken);
```

**সতর্কতা:** এতে CGPA ৪ ছাড়াতে পারে। Filter বা conditional expression দিয়ে business rule enforce করুন।

## উদাহরণ ৫১: পুরোনো soft-deleted row hard delete

Global filter উপেক্ষা করতে হবে:

```csharp
DateTime cutoff = DateTime.UtcNow.AddYears(-1);

int affected = await _context.Students
    .IgnoreQueryFilters()
    .Where(s => s.IsDeleted && s.UpdatedAt < cutoff)
    .ExecuteDeleteAsync(cancellationToken);
```

## Bulk method-এর গুরুত্বপূর্ণ নিয়ম

- Entity load বা track না করেই সরাসরি SQL `UPDATE`/`DELETE` চালায়।
- `SaveChangesAsync()` দরকার হয় না।
- Tracked entity-এর value স্বয়ংক্রিয়ভাবে refresh হয় না।
- একাধিক bulk command স্বয়ংক্রিয়ভাবে একটি shared transaction-এ থাকে না; দরকার হলে explicit transaction ব্যবহার করুন।
- `SaveChanges`-এর automatic concurrency handling এখানে পাওয়া যায় না; token condition ও affected row count দিয়ে নিজে করতে হয়।

---

# ২১. Transaction

## উদাহরণ ৫২: Student create ও course enrollment একই transaction-এ

```csharp
await using var transaction = await _context.Database
    .BeginTransactionAsync(cancellationToken);

try
{
    var student = new Student
    {
        Name = request.Name.Trim(),
        Email = request.Email.Trim().ToLowerInvariant(),
        Age = request.Age,
        CGPA = request.CGPA,
        DepartmentId = request.DepartmentId,
        CreatedAt = DateTime.UtcNow
    };

    _context.Students.Add(student);
    await _context.SaveChangesAsync(cancellationToken);

    foreach (int courseId in courseIds.Distinct())
    {
        _context.StudentCourses.Add(new StudentCourse
        {
            StudentId = student.Id,
            CourseId = courseId,
            EnrolledAt = DateTime.UtcNow
        });
    }

    await _context.SaveChangesAsync(cancellationToken);
    await transaction.CommitAsync(cancellationToken);
}
catch
{
    await transaction.RollbackAsync(cancellationToken);
    throw;
}
```

**শিক্ষা:** একটি `SaveChanges` call নিজেই সাধারণত transaction ব্যবহার করে। একাধিক `SaveChanges` বা bulk command-কে একই atomic unit করতে explicit transaction দরকার।

---

# ২২. Optimistic Concurrency

দুই user একই student edit করলে শেষ user যেন নীরবে আগের পরিবর্তন overwrite না করে, তাই `rowversion` ব্যবহার করা যায়।

## উদাহরণ ৫৩: RowVersion যাচাই করে update

```csharp
var student = await _context.Students
    .FirstOrDefaultAsync(s => s.Id == id, cancellationToken);

if (student is null)
    return NotFound();

byte[] originalRowVersion;

try
{
    originalRowVersion = Convert.FromBase64String(request.RowVersion);
}
catch (FormatException)
{
    return BadRequest("RowVersion সঠিক নয়।");
}

_context.Entry(student)
    .Property(s => s.RowVersion)
    .OriginalValue = originalRowVersion;

student.Name = request.Name.Trim();
student.CGPA = request.CGPA;
student.UpdatedAt = DateTime.UtcNow;

try
{
    await _context.SaveChangesAsync(cancellationToken);
}
catch (DbUpdateConcurrencyException)
{
    return Conflict(new ApiResponse<object>(
        409,
        "রেকর্ডটি অন্য কেউ পরিবর্তন করেছে। নতুন data নিয়ে আবার চেষ্টা করুন।",
        null));
}
```

---

# ২৩. Raw SQL ও Stored Procedure

## উদাহরণ ৫৪: Parameterized `FromSql`

```csharp
string email = request.Email;

var students = await _context.Students
    .FromSql($"SELECT * FROM Students WHERE Email = {email}")
    .AsNoTracking()
    .ToListAsync(cancellationToken);
```

Interpolated value parameterized হয়। User input দিয়ে `FromSqlRaw` string concatenate করবেন না।

## উদাহরণ ৫৫: Stored procedure থেকে entity data

```csharp
var students = await _context.Students
    .FromSql($"EXEC dbo.GetStudentsByDepartment {departmentId}")
    .AsNoTracking()
    .ToListAsync(cancellationToken);
```

`FromSql` সরাসরি `DbSet` থেকে শুরু করতে হয়। Stored procedure result-এর ওপর সব LINQ composition SQL Server সমর্থন নাও করতে পারে; প্রয়োজন হলে result materialize করে পরে in-memory operation করুন, তবে বড় result এড়িয়ে চলুন।

## উদাহরণ ৫৬: Non-query raw SQL

```csharp
int affected = await _context.Database.ExecuteSqlAsync(
    $"UPDATE Students SET UpdatedAt = {DateTime.UtcNow} WHERE DepartmentId = {departmentId}",
    cancellationToken);
```

## উদাহরণ ৫৭: Generated SQL দেখুন

```csharp
var query = _context.Students
    .Where(s => s.CGPA >= 3.50m)
    .OrderByDescending(s => s.CGPA);

string sql = query.ToQueryString();
Console.WriteLine(sql);
```

---

# ২৪. Global Query Filter ও আপনার Code-এর সরলীকরণ

Global filter থাকলে নিচের condition বারবার লিখতে হয় না:

```csharp
.Where(s => !s.IsDeleted && !s.Department.IsDeleted)
```

Student ও Department দুই entity-তেই global query filter থাকলে সাধারণ query-তে deleted data স্বয়ংক্রিয়ভাবে বাদ যায়। তবে required navigation এবং query filter একসঙ্গে unexpected parent/child result কমিয়ে দিতে পারে। Generated SQL ও business behavior test করা জরুরি। Admin/recycle-bin query-তে `IgnoreQueryFilters()` ব্যবহার করুন।

Global filter না থাকলে আপনার original style সঠিক:

```csharp
var data = await _context.Students
    .AsNoTracking()
    .Where(s => !s.IsDeleted && !s.Department.IsDeleted)
    .Select(s => new StudentResponseDto
    {
        Id = s.Id,
        Name = s.Name,
        Email = s.Email,
        Age = s.Age,
        CGPA = s.CGPA,
        DepartmentId = s.DepartmentId,
        DepartmentName = s.Department.Name,
        RowVersion = Convert.ToBase64String(s.RowVersion)
    })
    .ToListAsync(cancellationToken);
```

---

# ২৫. Database Exception Handling

Application-এর `AnyAsync` validation user-friendly; unique index final guarantee দেয়। Race condition-এর কারণে `SaveChangesAsync`-এ exception আসতে পারে।

```csharp
try
{
    _context.Students.Add(student);
    await _context.SaveChangesAsync(cancellationToken);
}
catch (DbUpdateException ex)
{
    // Log-এ exception রাখুন; client-কে raw database detail দেবেন না।
    return Conflict(new ApiResponse<object>(
        409,
        "একই unique তথ্যসহ record আগে থেকেই থাকতে পারে।",
        null));
}
```

Production-এ SQL Server error number/constraint name নির্দিষ্টভাবে পরীক্ষা করে duplicate, FK violation ইত্যাদি আলাদা response দিন। সব `DbUpdateException`-কে duplicate বলা ঠিক নয়।

---

# ২৬. Efficient Set-based Validation

## উদাহরণ ৫৮: একাধিক Department ID এক query-তে যাচাই

```csharp
var requestedIds = requests
    .Select(r => r.DepartmentId)
    .Distinct()
    .ToList();

var existingIds = await _context.Departments
    .Where(d => requestedIds.Contains(d.Id))
    .Select(d => d.Id)
    .ToListAsync(cancellationToken);

var missingIds = requestedIds.Except(existingIds).ToList();

if (missingIds.Count > 0)
{
    return BadRequest(new
    {
        message = "কিছু Department পাওয়া যায়নি।",
        missingDepartmentIds = missingIds
    });
}
```

## উদাহরণ ৫৯: Duplicate input email শনাক্ত

```csharp
var duplicateInputEmails = requests
    .Select(r => r.Email.Trim().ToLowerInvariant())
    .GroupBy(email => email)
    .Where(group => group.Count() > 1)
    .Select(group => group.Key)
    .ToList();
```

এটি in-memory operation, কারণ `requests` API input list। Database query নয়।

---

# ২৭. Streaming ও Large Result

## উদাহরণ ৬০: `AsAsyncEnumerable`

```csharp
await foreach (var student in _context.Students
    .AsNoTracking()
    .OrderBy(s => s.Id)
    .AsAsyncEnumerable()
    .WithCancellation(cancellationToken))
{
    // প্রতিটি row process করুন
}
```

**সতর্কতা:** পুরো result দীর্ঘ সময় database connection ধরে রাখতে পারে। API response-এর জন্য pagination সাধারণত ভালো। একই `DbContext`-এ query চলাকালে parallel operation চালাবেন না।

---

# ২৮. Split Query ও Cartesian Explosion

একাধিক collection `Include` করলে row multiplication হতে পারে।

```csharp
var departments = await _context.Departments
    .Include(d => d.Students)
        .ThenInclude(s => s.StudentCourses)
    .AsSplitQuery()
    .AsNoTracking()
    .ToListAsync(cancellationToken);
```

`AsSplitQuery` related collection-এর জন্য আলাদা SQL চালাতে পারে। এতে cartesian explosion কমে, কিন্তু roundtrip বাড়ে এবং consistency trade-off থাকতে পারে। Projection, single query ও split query বাস্তব data দিয়ে compare করুন।

---

# ২৯. SQL ধারণা ও EF Core Mapping

| SQL ধারণা | EF Core/LINQ উদাহরণ |
|---|---|
| `SELECT` | `.Select(...)` |
| `WHERE` | `.Where(...)` |
| `ORDER BY` | `.OrderBy(...)` |
| `ORDER BY DESC` | `.OrderByDescending(...)` |
| `INNER JOIN` | `.Join(...)` বা required navigation |
| `LEFT JOIN` | `GroupJoin + DefaultIfEmpty` বা optional navigation |
| `GROUP BY` | `.GroupBy(...)` |
| `COUNT` | `.CountAsync()` |
| `EXISTS` | `.AnyAsync(...)` |
| `NOT EXISTS` | `.Where(x => !x.Children.Any())` |
| `TOP 1` | `.FirstOrDefaultAsync()` |
| `OFFSET/FETCH` | `.Skip(...).Take(...)` |
| `UPDATE` | tracked change + `SaveChangesAsync` |
| set-based `UPDATE` | `.ExecuteUpdateAsync(...)` |
| `DELETE` | `.Remove(...)` + `SaveChangesAsync` |
| set-based `DELETE` | `.ExecuteDeleteAsync()` |

---

# ৩০. Common ভুল ও সংশোধন

## ভুল ১: Read-only list-এ tracking রাখা

```csharp
var students = await _context.Students.ToListAsync();
```

**উন্নত:**

```csharp
var students = await _context.Students
    .AsNoTracking()
    .ToListAsync();
```

## ভুল ২: সব entity load করে memory-তে filter

```csharp
var students = await _context.Students.ToListAsync();
var filtered = students.Where(s => s.CGPA > 3.5m).ToList();
```

**উন্নত:**

```csharp
var filtered = await _context.Students
    .Where(s => s.CGPA > 3.5m)
    .ToListAsync();
```

## ভুল ৩: `AnyAsync`-এর বদলে full list

```csharp
bool exists = (await _context.Students
    .Where(s => s.Email == email)
    .ToListAsync()).Count > 0;
```

**উন্নত:**

```csharp
bool exists = await _context.Students
    .AnyAsync(s => s.Email == email);
```

## ভুল ৪: Update-এর জন্য no-tracking entity নিয়ে `Update` করা

এতে সব property modified হিসেবে mark হয়ে unintended overwrite হতে পারে। সম্ভব হলে tracked entity load করে নির্দিষ্ট property পরিবর্তন করুন।

## ভুল ৫: Loop-এর মধ্যে query

```csharp
foreach (var id in departmentIds)
{
    bool exists = await _context.Departments.AnyAsync(d => d.Id == id);
}
```

একটি `Contains` query দিয়ে সব ID set-based যাচাই করুন।

## ভুল ৬: `Include` করেও DTO-তে অপ্রয়োজনীয় full entity load

শুধু DTO field প্রয়োজন হলে সরাসরি `.Select(...)` ব্যবহার করুন।

## ভুল ৭: Async query parallel চালানো

একই `DbContext` thread-safe নয়। একটি operation শেষ হওয়ার আগে একই context-এ দ্বিতীয় operation শুরু করবেন না।

## ভুল ৮: `DateTime.Now` সর্বত্র ব্যবহার

Distributed application-এ UTC storage (`DateTime.UtcNow`) এবং presentation layer-এ timezone conversion সাধারণত বেশি নির্ভরযোগ্য।

## ভুল ৯: Client-এর কাছে raw exception ফেরত

Raw SQL error sensitive schema/data প্রকাশ করতে পারে। Server-এ structured log, client-এ safe message দিন।

## ভুল ১০: Application validation-ই যথেষ্ট ভাবা

Concurrency-এর জন্য unique index, foreign key ও check constraint database-এ রাখুন।

---

# ৩১. Query Method Quick Reference

## একটি record

- `FirstAsync` — প্রথম result; না থাকলে exception।
- `FirstOrDefaultAsync` — প্রথম result; না থাকলে default/null।
- `SingleAsync` — ঠিক একটি result; ০ বা একাধিক হলে exception।
- `SingleOrDefaultAsync` — ০ হলে default/null; একাধিক হলে exception।
- `FindAsync` — primary key দিয়ে change tracker, তারপর database-এ খোঁজে।

## Collection

- `ToListAsync` — `List<T>`।
- `ToArrayAsync` — `T[]`।
- `ToDictionaryAsync` — key/value dictionary; duplicate key চলবে না।
- `ToHashSetAsync` — unique value-এর set।

## Test ও aggregate

- `AnyAsync` — অন্তত একটি match আছে কি না।
- `AllAsync` — সব row condition মানে কি না।
- `CountAsync`, `LongCountAsync` — row count।
- `SumAsync`, `AverageAsync`, `MinAsync`, `MaxAsync` — aggregate।

## Change ও save

- `Add`, `AddRange` — state `Added` করে।
- `Attach` — সাধারণত state `Unchanged` করে।
- `Update` — graph/property-কে modified mark করতে পারে; সাবধানে ব্যবহার করুন।
- `Remove`, `RemoveRange` — state `Deleted` করে।
- `SaveChangesAsync` — tracked change database-এ পাঠায়।

## Related data

- `Include`, `ThenInclude` — eager loading।
- `Entry(...).Reference(...).LoadAsync()` — reference explicit loading।
- `Entry(...).Collection(...).LoadAsync()` — collection explicit loading।

## Bulk — EF Core 7+

- `ExecuteUpdateAsync` — entity load ছাড়াই set-based update।
- `ExecuteDeleteAsync` — entity load ছাড়াই set-based delete।

---

# ৩২. Practice Tasks

নিচের প্রতিটি task নিজে implement করুন:

1. Department CRUD তৈরি করুন।
2. Deleted department-এ student create বন্ধ করুন।
3. Student email case-insensitive unique করুন।
4. Student list-এ name, department ও CGPA filter যোগ করুন।
5. Name/CGPA অনুযায়ী safe dynamic sorting করুন।
6. Offset pagination ও total count দিন।
7. Keyset pagination তৈরি করুন।
8. প্রতি department-এর student count report তৈরি করুন।
9. প্রতি department-এর top 3 student দেখান।
10. কোনো student নেই এমন department দেখান।
11. Course create ও enrollment endpoint তৈরি করুন।
12. Duplicate enrollment database constraint দিয়ে আটকান।
13. Student details-এ course list দেখান।
14. Soft delete ও restore endpoint তৈরি করুন।
15. এক বছর আগের deleted student bulk hard-delete করুন।
16. RowVersion দিয়ে concurrent update detect করুন।
17. Student create + enrollment একই transaction-এ করুন।
18. Stored procedure দিয়ে department report আনুন।
19. Generated SQL `ToQueryString()` দিয়ে inspect করুন।
20. Query-এর execution plan দেখে index প্রস্তাব করুন।

---

# ৩৩. ১৪ দিনের Learning Plan

- **দিন ১:** SQL table, primary key, foreign key ও constraint।
- **দিন ২:** Entity, `DbContext`, connection string ও migration।
- **দিন ৩:** `Where`, `Select`, ordering ও async terminal method।
- **দিন ৪:** Create ও DTO validation।
- **দিন ৫:** Tracked update, soft delete ও restore।
- **দিন ৬:** Relationship, `Include`, projection ও explicit loading।
- **দিন ৭:** JOIN, `GroupBy`, count, average ও report query।
- **দিন ৮:** Search, dynamic filter ও sorting।
- **দিন ৯:** Offset ও keyset pagination।
- **দিন ১০:** Many-to-many relationship ও enrollment।
- **দিন ১১:** Tracking, entity state ও `AsNoTracking`।
- **দিন ১২:** Transaction, exception ও concurrency।
- **দিন ১৩:** Bulk operation, raw SQL ও stored procedure।
- **দিন ১৪:** Full CRUD API নিজে লিখে Postman/Swagger দিয়ে test।

---

# ৩৪. Official Documentation

- [EF Core tracking বনাম no-tracking](https://learn.microsoft.com/en-us/ef/core/querying/tracking)
- [EF Core change tracking](https://learn.microsoft.com/en-us/ef/core/change-tracking/)
- [ExecuteUpdate এবং ExecuteDelete](https://learn.microsoft.com/en-us/ef/core/saving/execute-insert-update-delete)
- [Raw SQL query](https://learn.microsoft.com/en-us/ef/core/querying/sql-queries)
- [EF Core pagination](https://learn.microsoft.com/en-us/ef/core/querying/pagination)
- [EF Core performance](https://learn.microsoft.com/en-us/ef/core/performance/)

