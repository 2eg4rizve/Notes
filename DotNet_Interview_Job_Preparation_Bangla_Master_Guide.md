# .NET Interview Job Preparation — বাংলা Master Guide

> Junior, Mid-level ও Senior .NET Developer interview-এর জন্য গুরুত্বপূর্ণ প্রশ্ন, বিস্তারিত উত্তর, practical example, follow-up এবং revision checklist।

## কীভাবে এই গাইড ব্যবহার করবেন

1. প্রথমবার উত্তর বুঝে পড়ুন; শুধু মুখস্থ করবেন না।
2. প্রতিটি code example নিজে লিখে run করুন।
3. উত্তর দেওয়ার সময় এই কাঠামো অনুসরণ করুন: **সংজ্ঞা → কেন দরকার → ছোট example → trade-off**।
4. যেসব প্রশ্নে ⭐ আছে, সেগুলো প্রায় সব .NET interview-এ গুরুত্বপূর্ণ।
5. নিজের project থেকে একটি বাস্তব example প্রস্তুত রাখুন।

## সূচিপত্র

1. [.NET ও Runtime](#1-net-ও-runtime)
2. [C# Fundamentals](#2-c-fundamentals)
3. [OOP ও SOLID](#3-oop-ও-solid)
4. [Collections, LINQ ও Generics](#4-collections-linq-ও-generics)
5. [Async, Threading ও Memory](#5-async-threading-ও-memory)
6. [ASP.NET Core ও Web API](#6-aspnet-core-ও-web-api)
7. [Dependency Injection ও Configuration](#7-dependency-injection-ও-configuration)
8. [EF Core ও Database](#8-ef-core-ও-database)
9. [Security](#9-security)
10. [Architecture ও Design Patterns](#10-architecture-ও-design-patterns)
11. [Testing, Logging ও DevOps](#11-testing-logging-ও-devops)
12. [Practical Coding Questions](#12-practical-coding-questions)
13. [Scenario-based Questions](#13-scenario-based-questions)
14. [Rapid-fire Questions](#14-rapid-fire-questions)
15. [Interview প্রস্তুতি Checklist](#15-interview-প্রস্তুতি-checklist)

---

# 1. .NET ও Runtime

## প্রশ্ন 1 ⭐: .NET কী? .NET Framework, .NET Core এবং modern .NET-এর পার্থক্য কী?

**উত্তর:** .NET হলো Microsoft-এর একটি development platform। C#, F# বা Visual Basic দিয়ে web API, web application, desktop, cloud service, worker service এবং mobile application তৈরি করা যায়। এতে runtime, base class libraries, SDK এবং tooling থাকে।

- **.NET Framework** মূলত Windows-only এবং legacy; Web Forms, পুরোনো ASP.NET MVC, WCF ইত্যাদিতে দেখা যায়।
- **.NET Core** ছিল cross-platform ও open-source redesign; version 1.0–3.1 পর্যন্ত এই নাম ব্যবহৃত হয়েছে।
- **.NET 5+** হলো unified modern platform; নাম থেকে “Core” বাদ দেওয়া হয়েছে। ASP.NET Core ও EF Core-এর নামে অবশ্য Core রয়ে গেছে।

**Interview-ready answer:** “নতুন project-এর জন্য supported modern .NET ব্যবহার করব। পুরোনো .NET Framework বেছে নেব কেবল legacy dependency বা Windows-only technology বাধ্যতামূলক হলে।”

## প্রশ্ন 2 ⭐: CLR, CTS এবং CLS কী?

**উত্তর:**

- **CLR (Common Language Runtime):** managed code execute করে; JIT compilation, garbage collection, exception handling, type safety ও thread management দেয়।
- **CTS (Common Type System):** .NET language-গুলোর type কীভাবে define ও behave করবে তার নিয়ম। C#-এর `int` এবং F#-এর `int` runtime-এ একই `System.Int32` হতে পারে।
- **CLS (Common Language Specification):** CTS-এর এমন common subset যা সব CLS-compliant language বুঝতে পারে। Public library বহু .NET language থেকে ব্যবহার করাতে CLS মানা উপকারী।

```csharp
int count = 10;                 // C# alias
System.Int32 sameCount = 10;    // CLR type; দুটো একই type
```

## প্রশ্ন 3: Managed code ও unmanaged code কী?

**উত্তর:** CLR-এর নিয়ন্ত্রণে চলা code হলো managed code। CLR তার memory, type safety ও exception পরিচালনা করে। Native C/C++ DLL-এর code unmanaged হতে পারে; এর resource CLR সরাসরি পরিচালনা করে না।

```csharp
using var stream = File.OpenRead("data.txt");
// File handle unmanaged resource; using শেষে Dispose হয়।
```

Garbage Collector managed object-এর memory ছাড়ে, কিন্তু database connection, file handle বা socket-এর মতো unmanaged resource দ্রুত release করতে `IDisposable`, `using` বা `await using` দরকার।

## প্রশ্ন 4 ⭐: Compilation flow কীভাবে কাজ করে?

**উত্তর:** সাধারণ flow:

`C# source → compiler → IL + metadata assembly → CLR/JIT → native machine code`

C# compiler source-কে Intermediate Language (IL) বানায়। Runtime method execute হওয়ার সময় JIT সেই platform-এর native instruction বানায়। ReadyToRun/AOT কিছু code আগে থেকেই native compile করতে পারে; এতে startup ভালো হতে পারে, তবে build size ও dynamic feature-এর trade-off থাকে।

## প্রশ্ন 5: Assembly, DLL, namespace ও NuGet package-এর পার্থক্য কী?

**উত্তর:**

- **Assembly:** deployment/versioning unit; সাধারণত `.dll` বা `.exe`, যাতে IL, metadata ও manifest থাকে।
- **Namespace:** type organize করে এবং naming collision কমায়; physical file বা assembly নয়।
- **DLL:** assembly রাখার একটি file format হতে পারে।
- **NuGet package:** এক বা একাধিক assembly, dependency ও metadata বিতরণের `.nupkg` package।

একই namespace একাধিক assembly-তে থাকতে পারে, আবার একটি assembly-তে একাধিক namespace থাকতে পারে।

## প্রশ্ন 6 ⭐: Value type ও reference type-এর পার্থক্য কী?

**উত্তর:** Value type variable সাধারণত value নিজে ধারণ করে; copy করলে independent value copy হয়। Reference type variable object-এর reference ধারণ করে; copy করলে দুটি variable একই object নির্দেশ করতে পারে।

```csharp
int a = 10;
int b = a;
b = 20;                 // a এখনও 10

var p1 = new Person { Name = "Rafi" };
var p2 = p1;
p2.Name = "Nila";       // p1.Name-ও "Nila"
```

`struct`, numeric types, `bool`, `enum` value type; `class`, `string`, array, delegate reference type। “Value type সবসময় stack-এ, reference type সবসময় heap-এ”—এটি ভুল oversimplification; storage execution context ও compiler/runtime optimization-এর ওপর নির্ভর করে।

## প্রশ্ন 7: Boxing ও unboxing কী? সমস্যা কোথায়?

**উত্তর:** Value type-কে `object` বা interface reference-এ রূপান্তর করলে boxing; object থেকে আসল value type-এ explicit cast করলে unboxing। Boxing allocation এবং copy তৈরি করতে পারে, তাই hot path-এ বেশি হলে performance ও GC pressure বাড়ে।

```csharp
int number = 42;
object boxed = number;       // boxing
int result = (int)boxed;     // unboxing

var values = new List<int>(); // generic collection boxing এড়ায়
```

## প্রশ্ন 8: `var`, `dynamic` এবং `object`-এর পার্থক্য কী?

**উত্তর:**

- `var`: compile-time type inference; type strongly typed এবং পরে বদলায় না।
- `object`: সব type-এর base; member ব্যবহার করতে cast/pattern matching লাগে।
- `dynamic`: member resolution runtime-এ; compile হলেও runtime binder exception হতে পারে।

```csharp
var x = 10;           // compile-time int
object y = 10;        // object reference; (int)y দরকার
dynamic z = 10;
Console.WriteLine(z.NotExists()); // compile হয়, runtime-এ ব্যর্থ
```

`dynamic` interop বা truly dynamic data ছাড়া business code-এ সীমিত রাখা ভালো।

---

# 2. C# Fundamentals

## প্রশ্ন 9 ⭐: `string` immutable কেন? `StringBuilder` কখন ব্যবহার করবেন?

**উত্তর:** `string` তৈরির পর তার content বদলায় না। Concatenation করলে নতুন string তৈরি হয়। এতে thread-safety, hashing ও string interning সহজ হয়; কিন্তু loop-এ বহু concatenation allocation বাড়ায়।

```csharp
var builder = new StringBuilder();
for (int i = 0; i < 1000; i++)
    builder.Append(i).Append(',');

string csv = builder.ToString();
```

অল্প কয়েকটি concatenation বা interpolation-এ `string` যথেষ্ট; বড় loop বা incremental text construction-এ `StringBuilder` উপকারী।

## প্রশ্ন 10: `==`, `Equals()` এবং `ReferenceEquals()` কীভাবে আলাদা?

**উত্তর:** `==` operator type দ্বারা overload হতে পারে; `Equals()` logical/value equality define করতে পারে; `ReferenceEquals()` একই object instance কি না দেখে। `string`-এ `==` content compare করে। Custom value object-এ equality implement করলে `Equals`, `GetHashCode` এবং operators consistent রাখা জরুরি।

```csharp
string a = new string("abc".ToCharArray());
string b = new string("abc".ToCharArray());

Console.WriteLine(a == b);                    // True: content
Console.WriteLine(a.Equals(b));               // True
Console.WriteLine(ReferenceEquals(a, b));     // False
```

## প্রশ্ন 11 ⭐: `const`, `readonly` ও `static readonly`-এর পার্থক্য কী?

**উত্তর:**

- `const`: compile-time constant; implicitly static; primitive/string/enum-এর compile-time value। অন্য assembly-র const consumer-এ inline হয়, তাই value বদলালে consumer rebuild দরকার।
- `readonly`: instance constructor বা declaration-এ একবার assign করা যায়; প্রতিটি object-এর value আলাদা হতে পারে।
- `static readonly`: type initialization-এ একবার assign; পুরো application-এ type-এর জন্য এক value।

```csharp
public class Pricing
{
    public const decimal VatRate = 0.15m;
    public readonly Guid InstanceId = Guid.NewGuid();
    public static readonly DateTime StartedAt = DateTime.UtcNow;
}
```

## প্রশ্ন 12: Nullable value type ও nullable reference type কী?

**উত্তর:** `int?` আসলে `Nullable<int>`; value অনুপস্থিত থাকতে পারে। Nullable reference types (`string?`) compiler annotation ও warning system—runtime-এ নতুন type নয়। এটি সম্ভাব্য null dereference আগে ধরতে সাহায্য করে।

```csharp
#nullable enable
string? nickname = FindNickname();
int length = nickname?.Length ?? 0;

if (nickname is not null)
    Console.WriteLine(nickname.Length); // compiler জানে non-null
```

`!` null-forgiving operator null check করে না; শুধু compiler warning suppress করে, তাই evidence ছাড়া ব্যবহার বিপজ্জনক।

## প্রশ্ন 13: `ref`, `out` ও `in` parameter-এর পার্থক্য কী?

**উত্তর:** তিনটিই reference দিয়ে argument pass করে। `ref`-এ caller আগে value assign করে এবং method read/write করতে পারে। `out`-এ method-কে অবশ্যই assign করতে হয়। `in` read-only reference; বড় struct copy এড়াতে কাজে লাগে।

```csharp
static bool TryParseAge(string text, out int age) =>
    int.TryParse(text, out age) && age >= 0;

if (TryParseAge("25", out var age))
    Console.WriteLine(age);
```

Modern API-তে একাধিক related result হলে tuple/result object অনেক সময় `out`-এর চেয়ে readable।

## প্রশ্ন 14 ⭐: `class`, `struct` ও `record` কখন ব্যবহার করবেন?

**উত্তর:**

- `class`: reference semantics, identity এবং mutable/complex entity-এর জন্য।
- `struct`: ছোট, immutable, value-like data; যেমন coordinate বা date-like value। বড় mutable struct copy ও unexpected behavior তৈরি করে।
- `record`: data-centric model; default value-based equality ও concise syntax। `record class` reference type, `record struct` value type।

```csharp
public record Money(decimal Amount, string Currency);

var a = new Money(100, "BDT");
var b = new Money(100, "BDT");
Console.WriteLine(a == b); // True

var discounted = a with { Amount = 90 };
```

EF Core entity-তে identity গুরুত্বপূর্ণ বলে সাধারণ class বেশি স্বাভাবিক; DTO/value object-এ record চমৎকার।

## প্রশ্ন 15: Extension method কী? সীমাবদ্ধতা কী?

**উত্তর:** Static method-কে instance method-এর মতো call করার syntax দেয়। এটি type সত্যি modify করে না, private member access করতে পারে না, এবং matching instance method থাকলে instance method অগ্রাধিকার পায়।

```csharp
public static class StringExtensions
{
    public static bool HasValue(this string? value) =>
        !string.IsNullOrWhiteSpace(value);
}

if (name.HasValue()) { /* ... */ }
```

## প্রশ্ন 16: Delegate, `Action`, `Func` ও event কী?

**উত্তর:** Delegate type-safe method reference। `Action<T>` value return করে না; `Func<T, TResult>` result return করে। Event delegate-এর ওপর restricted publish/subscribe abstraction—class-এর বাইরে subscriber শুধু `+=`/`-=` করতে পারে, event raise করতে পারে না।

```csharp
Func<int, int, int> add = (x, y) => x + y;
Action<string> log = message => Console.WriteLine(message);

public class OrderService
{
    public event EventHandler<int>? OrderCreated;
    public void Create(int id) => OrderCreated?.Invoke(this, id);
}
```

Subscriber-এর lifetime publisher-এর চেয়ে ছোট হলে unsubscribe না করায় memory leak হতে পারে।

## প্রশ্ন 17 ⭐: Exception handling-এর best practice কী?

**উত্তর:** কেবল যে exception অর্থপূর্ণভাবে handle বা translate করতে পারবেন সেটিই catch করুন। `throw;` original stack trace রাখে; `throw ex;` stack trace reset করতে পারে। Exception control flow হিসেবে ব্যবহার করবেন না। Cleanup-এর জন্য `using`/`finally` ব্যবহার করুন এবং sensitive detail client-কে পাঠাবেন না।

```csharp
try
{
    await repository.SaveAsync(order, ct);
}
catch (DbUpdateConcurrencyException ex)
{
    logger.LogWarning(ex, "Order {OrderId} was modified", order.Id);
    throw new ConflictException("Order was changed by another user.", ex);
}
```

Global exception middleware/handler দিয়ে consistent `ProblemDetails` response দেওয়া ভালো।

## প্রশ্ন 18: `IDisposable` ও `IAsyncDisposable` কেন দরকার?

**উত্তর:** Deterministic resource cleanup-এর contract। GC কখন চলবে জানা যায় না, তাই scarce resource দ্রুত release করা দরকার। Async flush/close প্রয়োজন হলে `IAsyncDisposable` ও `await using` ব্যবহার হয়।

```csharp
await using var transaction = await db.Database.BeginTransactionAsync(ct);
await db.SaveChangesAsync(ct);
await transaction.CommitAsync(ct);
```

---

# 3. OOP ও SOLID

## প্রশ্ন 19 ⭐: OOP-এর চারটি pillar কী?

**উত্তর:**

- **Encapsulation:** state ও behavior এক জায়গায় রেখে invalid state ঠেকানো।
- **Abstraction:** প্রয়োজনীয় contract প্রকাশ, implementation detail গোপন।
- **Inheritance:** base behavior reuse/specialize; অতিরিক্ত ব্যবহার tight coupling তৈরি করে।
- **Polymorphism:** একই contract-এর ভিন্ন implementation runtime-এ ব্যবহার।

```csharp
public interface IPaymentGateway
{
    Task PayAsync(decimal amount, CancellationToken ct);
}

public sealed class CardGateway : IPaymentGateway { /* implementation */ }
public sealed class BkashGateway : IPaymentGateway { /* implementation */ }
```

`CheckoutService` concrete gateway না জেনে `IPaymentGateway` ব্যবহার করলে abstraction ও polymorphism দুটোই পাওয়া যায়।

## প্রশ্ন 20: Abstraction ও encapsulation-এর পার্থক্য কী?

**উত্তর:** Abstraction বলে “ব্যবহারকারী কী করতে পারবে”; encapsulation বলে “ভেতরের state কীভাবে সুরক্ষিত থাকবে”। ATM-এর `Withdraw()` abstraction; balance সরাসরি set করতে না দিয়ে validation-এর মাধ্যমে বদলানো encapsulation।

```csharp
public class BankAccount
{
    public decimal Balance { get; private set; }

    public void Withdraw(decimal amount)
    {
        if (amount <= 0 || amount > Balance)
            throw new InvalidOperationException("Invalid amount");
        Balance -= amount;
    }
}
```

## প্রশ্ন 21 ⭐: Interface ও abstract class-এর পার্থক্য কী?

**উত্তর:** Interface capability/contract বোঝায় এবং একটি class বহু interface implement করতে পারে। Abstract class shared state, constructor ও common implementation দিতে পারে; একটি class শুধু একটি base class inherit করতে পারে।

Gateway, repository বা notifier-এর interchangeable contract-এ interface ভালো। Closely related types-এর shared invariant/implementation থাকলে abstract class উপযুক্ত। শুধু unit test-এর জন্য প্রতিটি class-এর interface বানানো প্রয়োজন নেই।

## প্রশ্ন 22: Overloading ও overriding কী?

**উত্তর:** Overloading compile-time polymorphism—একই method name, ভিন্ন parameter list। Overriding runtime polymorphism—derived class base-এর `virtual`/`abstract` member-এর নতুন implementation দেয়। Return type একা বদলে overload করা যায় না।

```csharp
public abstract class Discount
{
    public abstract decimal Calculate(decimal total);
    public decimal Calculate(decimal total, decimal max) =>
        Math.Min(Calculate(total), max); // overload
}

public sealed class VipDiscount : Discount
{
    public override decimal Calculate(decimal total) => total * 0.10m;
}
```

## প্রশ্ন 23 ⭐: SOLID principles example-সহ ব্যাখ্যা করুন।

**উত্তর:**

- **S — Single Responsibility:** একটি module-এর পরিবর্তনের একটি মূল কারণ। Invoice calculation ও email পাঠানো আলাদা service।
- **O — Open/Closed:** নতুন behavior যোগে existing stable code কম বদলানো; যেমন নতুন `IDiscountStrategy` implementation।
- **L — Liskov Substitution:** subtype ব্যবহার করলে base contract ভাঙবে না। `Bird.Fly()` base হলে penguin contract ভাঙে।
- **I — Interface Segregation:** client-কে অপ্রয়োজনীয় method depend করাবেন না; বড় `IWorker` ভাগ করে `IPrinter`, `IScanner`।
- **D — Dependency Inversion:** high-level policy concrete low-level detail নয়, abstraction-এর ওপর নির্ভর করবে।

```csharp
public interface INotificationSender
{
    Task SendAsync(string message, CancellationToken ct);
}

public sealed class OrderProcessor(INotificationSender sender)
{
    public async Task ProcessAsync(CancellationToken ct)
    {
        // order business rules
        await sender.SendAsync("Order completed", ct);
    }
}
```

এখানে email থেকে SMS-এ যেতে `OrderProcessor` বদলাতে হয় না। তবে SOLID মানে অকারণে শত interface/class নয়; change pressure অনুযায়ী abstraction দরকার।

## প্রশ্ন 24: Composition over inheritance কেন বলা হয়?

**উত্তর:** Inheritance parent-child-এর শক্ত coupling এবং fragile hierarchy তৈরি করতে পারে। Composition-এ ছোট behavior object একত্রে সাজিয়ে runtime-এ বদলানো/test করা সহজ। সত্যিকারের “is-a” relation ও stable base contract হলে inheritance ব্যবহার করা যায়; behavior reuse-এর জন্য composition বেশি flexible।

## প্রশ্ন 25: Dependency inversion ও dependency injection কি একই?

**উত্তর:** না। Dependency Inversion একটি design principle—policy abstraction-এর ওপর নির্ভর করবে। Dependency Injection সেই dependency বাইরে থেকে দেওয়ার technique। Constructor injection, method injection বা property injection হতে পারে; constructor injection সবচেয়ে explicit এবং invalid object তৈরি ঠেকায়। DI container শুধু object graph বানাতে সাহায্য করে।

---

# 4. Collections, LINQ ও Generics

## প্রশ্ন 26 ⭐: Array, `List<T>`, `Dictionary<TKey,TValue>` ও `HashSet<T>` কখন?

**উত্তর:**

- Array: fixed-size, index access, কম overhead।
- `List<T>`: ordered dynamic collection; index O(1), মাঝখানে insert/remove O(n)।
- `Dictionary`: key দিয়ে average O(1) lookup; unique key।
- `HashSet`: unique value ও average O(1) membership test।

```csharp
var allowedIds = new HashSet<int>(requestedIds);
var filtered = products.Where(p => allowedIds.Contains(p.Id));
```

Repeated `List.Contains` O(n) হওয়ায় বড় nested filtering O(n×m) হতে পারে; `HashSet` দিয়ে প্রায় O(n+m) করা যায়। Big-O average; hash quality ও collisions প্রভাব ফেলে।

## প্রশ্ন 27: Generic কেন ব্যবহার করা হয়?

**উত্তর:** Type safety, code reuse এবং value type-এর boxing কমাতে generic ব্যবহার হয়। Constraint দিয়ে acceptable type ও available operation নির্ধারণ করা যায়।

```csharp
public interface IEntity { int Id { get; } }

public T? Find<T>(IEnumerable<T> items, int id) where T : class, IEntity =>
    items.FirstOrDefault(x => x.Id == id);
```

## প্রশ্ন 28 ⭐: `IEnumerable<T>` ও `IQueryable<T>`-এর পার্থক্য কী?

**উত্তর:** `IEnumerable` in-memory iteration-এর abstraction; LINQ delegate process-এর মধ্যে চলে। `IQueryable` expression tree রাখে; EF Core provider সেটিকে SQL-এ translate করতে পারে।

```csharp
IQueryable<Product> query = db.Products.Where(p => p.IsActive);
var items = await query
    .OrderBy(p => p.Id)
    .Select(p => new ProductDto(p.Id, p.Name))
    .Take(20)
    .ToListAsync(ct); // এখানেই SQL execute
```

আগে `ToList()` করলে বাকি filter memory-তে হবে। Repository থেকে unrestricted `IQueryable` leak করলে data-access boundary দুর্বল হয়; controlled query/service method অনেক ক্ষেত্রে ভালো।

## প্রশ্ন 29 ⭐: Deferred execution কী?

**উত্তর:** অনেক LINQ operator (`Where`, `Select`) query define করে, তখনই execute করে না। Enumeration (`foreach`, `ToList`, `First`, `Count`) করলে execute হয়। ফলে source বদলালে পুনরায় enumeration-এ ফল বদলাতে পারে এবং database query একাধিকবার যেতে পারে।

```csharp
var query = numbers.Where(x => x > 5); // এখনো execute নয়
var snapshot = query.ToList();          // materialized snapshot
```

## প্রশ্ন 30: `First`, `FirstOrDefault`, `Single` ও `SingleOrDefault` কীভাবে বাছবেন?

**উত্তর:**

- `First`: অন্তত একটি চাই; না থাকলে exception; একাধিক থাকলে প্রথমটি।
- `FirstOrDefault`: না থাকলে default/null।
- `Single`: ঠিক একটি চাই; zero বা multiple হলে exception।
- `SingleOrDefault`: zero হলে default, multiple হলে exception।

Unique email-এর মতো invariant যাচাই করতে `SingleOrDefault` intent স্পষ্ট করে, তবে database-এ unique constraint-ই আসল guarantee। `FindAsync` primary key lookup-এ change tracker cache-ও পরীক্ষা করতে পারে।

## প্রশ্ন 31: `Select` ও `SelectMany`-এর পার্থক্য কী?

**উত্তর:** `Select` প্রতিটি item-কে একটি result-এ map করে; nested collection হলে nested result থাকে। `SelectMany` child collection-গুলো flatten করে একটি sequence বানায়।

```csharp
var orderLines = orders.SelectMany(
    order => order.Lines,
    (order, line) => new { order.Id, line.ProductId, line.Quantity });
```

SQL-এর `JOIN`/`CROSS APPLY`-জাতীয় shape তৈরিতে EF query-তে `SelectMany` দেখা যায়।

## প্রশ্ন 32: `Any()` বনাম `Count() > 0` কোনটি ভালো?

**উত্তর:** শুধু existence দরকার হলে `Any()` intent স্পষ্ট এবং প্রথম match পেলেই থামতে পারে। Database provider সাধারণত `EXISTS` বানায়। `Count()` সব matching row গণনা করতে পারে। Collection-এর `Count` property O(1) হলেও generic query-তে `Any` ভালো default।

---

# 5. Async, Threading ও Memory

## প্রশ্ন 33 ⭐: `async`/`await` কীভাবে কাজ করে? এটি কি নতুন thread তৈরি করে?

**উত্তর:** `async` method compiler-generated state machine-এ রূপান্তরিত হয়। অসম্পূর্ণ awaitable পেলে method caller-এর কাছে control ফিরিয়ে দেয়; কাজ শেষ হলে continuation চলে। `await` নিজে নতুন thread তৈরি করে না। Network/database I/O চলার সময় thread আটকে না রেখে server অন্য request process করতে পারে।

```csharp
public async Task<ProductDto?> GetAsync(int id, CancellationToken ct)
{
    return await db.Products
        .Where(p => p.Id == id)
        .Select(p => new ProductDto(p.Id, p.Name))
        .SingleOrDefaultAsync(ct);
}
```

CPU-bound calculation async করলেই দ্রুত হয় না। Desktop/UI-তে responsiveness-এর জন্য বা controlled parallelism-এ `Task.Run` লাগতে পারে; ASP.NET Core request-এ CPU কাজকে নির্বিচারে `Task.Run` করলে thread-pool চাপ বাড়ে।

## প্রশ্ন 34 ⭐: `Task`, `Thread` ও ThreadPool-এর পার্থক্য কী?

**উত্তর:** `Thread` OS execution resource; তৈরি/রাখা ব্যয়বহুল। ThreadPool reusable worker thread রাখে। `Task` একটি asynchronous operation/future-এর abstraction—এটি thread-pool thread-এ CPU কাজ করতে পারে, আবার pure I/O operation-এর অপেক্ষায় কোনো thread দখল নাও করতে পারে। Application code সাধারণত `Task`-ভিত্তিক API ব্যবহার করে।

## প্রশ্ন 35: `Task.WhenAll` কখন ব্যবহার করবেন?

**উত্তর:** একে অন্যের ওপর নির্ভর না করা asynchronous operation concurrentভাবে অপেক্ষা করতে `WhenAll` ব্যবহার হয়। Sequential await-এর মোট সময় যোগ হয়; concurrent হলে প্রায় সবচেয়ে ধীর operation-এর সময় লাগে।

```csharp
Task<Customer> customerTask = customerApi.GetAsync(id, ct);
Task<IReadOnlyList<Order>> ordersTask = orderApi.GetAsync(id, ct);

await Task.WhenAll(customerTask, ordersTask);
return new Dashboard(await customerTask, await ordersTask);
```

একই EF Core `DbContext` দিয়ে parallel query করা যাবে না—এটি thread-safe নয়। External service rate limit, connection pool ও failure behavior বিবেচনা করতে হবে।

## প্রশ্ন 36 ⭐: Deadlock কী? `async` code-এ কীভাবে এড়াবেন?

**উত্তর:** দুই বা ততোধিক execution flow পরস্পরের resource/continuation-এর জন্য অনির্দিষ্টকাল অপেক্ষা করলে deadlock। Classic sync-over-async হলো `.Result`/`.Wait()` দিয়ে thread block করা, যখন continuation সেই context চায়।

```csharp
// খারাপ
var user = userService.GetAsync(id).Result;

// ভালো — async all the way
var user = await userService.GetAsync(id, ct);
```

ASP.NET Core-এ classic SynchronizationContext না থাকলেও blocking thread-pool starvation, latency ও exception wrapping ঘটায়। Lock সবসময় একই order-এ নেওয়া, transaction ছোট রাখা এবং database deadlock-এ safe retry গুরুত্বপূর্ণ।

## প্রশ্ন 37: `CancellationToken` কেন এবং কীভাবে ব্যবহার করবেন?

**উত্তর:** Client disconnect, timeout বা application shutdown হলে অপ্রয়োজনীয় কাজ cooperatively বন্ধ করতে token ব্যবহৃত হয়। Public async method-এ token নিন, downstream I/O call-এ pass করুন এবং long CPU loop-এ check করুন।

```csharp
public async Task<IResult> Search(
    string term, AppDbContext db, CancellationToken ct)
{
    var data = await db.Products
        .Where(x => x.Name.Contains(term))
        .Take(50)
        .ToListAsync(ct);
    return Results.Ok(data);
}
```

Cancellation সাধারণত error নয়; `OperationCanceledException`-কে অকারণে 500 log করবেন না। ইতোমধ্যে committed business operation blindly rollback/undo করাও ঠিক নয়।

## প্রশ্ন 38: Race condition ও thread safety কী?

**উত্তর:** ফল execution timing/order-এর ওপর নির্ভর করলে race condition। `count++` atomic নয়—read, increment, write হয়। Multiple thread shared mutable state বদলালে `lock`, `Interlocked`, concurrent collection বা immutable design দরকার।

```csharp
private int _requestCount;
public int Increment() => Interlocked.Increment(ref _requestCount);
```

Singleton service-এ request-specific mutable field রাখা common bug। Database concurrency শুধু process-level `lock` দিয়ে সমাধান হয় না; multiple server instance-এর জন্য constraint, transaction বা concurrency token দরকার।

## প্রশ্ন 39 ⭐: Garbage Collector কীভাবে কাজ করে? Generations কী?

**উত্তর:** GC managed heap-এর unreachable object শনাক্ত করে memory reclaim করে এবং কিছু heap compact করে। Generational hypothesis অনুযায়ী অধিকাংশ object দ্রুত মারা যায়:

- Gen 0: নতুন short-lived object
- Gen 1: Gen 0 ও long-lived object-এর buffer
- Gen 2: দীর্ঘজীবী object
- LOH: সাধারণত বড় object-এর জন্য আলাদা area

GC থাকা মানে memory leak অসম্ভব নয়; static collection, event subscription বা cache যদি reference ধরে রাখে, object reachable থাকে। Hot path-এ অপ্রয়োজনীয় allocation কমাবেন, কিন্তু measurement ছাড়া micro-optimization নয়।

## প্রশ্ন 40: `Span<T>` কী এবং কখন ব্যবহার করবেন?

**উত্তর:** `Span<T>` contiguous memory-এর allocation-free view। Array, stack memory বা string slice copy না করে parse/process করতে পারে। এটি `ref struct`, তাই heap-এ store, async boundary পার বা সাধারণ field হিসেবে রাখা যায় না। Performance-sensitive parsing-এ উপকারী; routine business code-এ প্রয়োজন না হলে simple code রাখুন।

```csharp
ReadOnlySpan<char> input = "2026-08-16";
int year = int.Parse(input[..4]); // substring allocation নেই
```

---

# 6. ASP.NET Core ও Web API

## প্রশ্ন 41 ⭐: ASP.NET Core request pipeline কী?

**উত্তর:** Request web server-এ এসে ordered middleware pipeline দিয়ে যায়; routing endpoint নির্বাচন করে, authentication identity বানায়, authorization access যাচাই করে, শেষে controller/minimal API handler response দেয়। Response বিপরীত পথে middleware দিয়ে ফেরে। Middleware order behavior ও security বদলায়।

```csharp
app.UseExceptionHandler();
app.UseHttpsRedirection();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```

Authentication authorization-এর আগে। Endpoint-এর পর এমন middleware রাখলে সেটি request-এর forward path-এ নাও চলতে পারে। Template/version অনুযায়ী কিছু middleware implicit বা ভিন্ন order হতে পারে—ধারণাটি বোঝানো জরুরি।

## প্রশ্ন 42 ⭐: Middleware কী? Custom middleware লিখুন।

**উত্তর:** Middleware request/response cross-cutting concern handle করে; যেমন exception, correlation ID, logging, authentication। এটি পরের middleware call করতে পারে বা short-circuit করতে পারে।

```csharp
public sealed class CorrelationMiddleware(RequestDelegate next)
{
    public async Task InvokeAsync(HttpContext context)
    {
        string id = context.Request.Headers["X-Correlation-Id"].FirstOrDefault()
                    ?? Guid.NewGuid().ToString("N");
        context.Response.Headers["X-Correlation-Id"] = id;
        using (context.RequestServices
               .GetRequiredService<ILogger<CorrelationMiddleware>>()
               .BeginScope(new Dictionary<string, object> { ["CorrelationId"] = id }))
        {
            await next(context);
        }
    }
}
```

## প্রশ্ন 43: Middleware, filter ও endpoint handler-এর পার্থক্য কী?

**উত্তর:** Middleware পুরো HTTP pipeline-এ কাজ করে এবং MVC-নিরপেক্ষ। MVC filter controller/action lifecycle, model binding result ও action metadata জানে। Endpoint handler business use case invoke করে। Global exception/logging middleware-তে; action-specific validation/authorization filter-এ; business rule service/handler-এ রাখা যায়।

## প্রশ্ন 44 ⭐: RESTful API-এর গুরুত্বপূর্ণ principles কী?

**উত্তর:** Resource-oriented URI, HTTP method semantics, stateless request, standard status code, representation (সাধারণত JSON), cacheability এবং uniform interface। URI-তে verb না দিয়ে noun ব্যবহার ভালো।

```text
GET    /api/orders/42       → order পড়া
POST   /api/orders          → order তৈরি
PUT    /api/orders/42       → পূর্ণ replacement semantics
PATCH  /api/orders/42       → আংশিক update
DELETE /api/orders/42       → delete
```

REST মানে শুধু CRUD নয়; domain action হলে `/orders/42/cancellation`-এর মতো sub-resource বা command endpoint পরিষ্কার হতে পারে।

## প্রশ্ন 45 ⭐: গুরুত্বপূর্ণ HTTP status code কীভাবে ব্যবহার করবেন?

**উত্তর:**

- `200 OK`: সফল read/update সঙ্গে response body
- `201 Created`: resource তৈরি; `Location` header ভালো practice
- `204 No Content`: সফল, body নেই
- `400 Bad Request`: malformed input/validation
- `401 Unauthorized`: আসলে unauthenticated—valid identity নেই
- `403 Forbidden`: identity আছে, permission নেই
- `404 Not Found`: resource নেই বা security কারণে প্রকাশ নয়
- `409 Conflict`: concurrency/unique/state conflict
- `422 Unprocessable Content`: syntactically valid কিন্তু semantic validation ব্যর্থ—team convention অনুযায়ী
- `429 Too Many Requests`: rate limit
- `500`: unexpected server error

সব failure-এ `200` দিয়ে custom flag পাঠানো HTTP semantics, monitoring ও client behavior দুর্বল করে।

## প্রশ্ন 46: PUT ও PATCH-এর পার্থক্য এবং idempotency কী?

**উত্তর:** PUT সাধারণত resource-এর complete replacement এবং idempotent—একই request একাধিকবার দিলে final state একই। PATCH partial modification; operation design-এর ওপর idempotent হতে বা না-ও পারে। GET, PUT, DELETE semanticভাবে idempotent; POST সাধারণত নয়। Payment/order creation retry-safe করতে idempotency key ব্যবহার করা যায়।

## প্রশ্ন 47 ⭐: Model binding ও model validation কীভাবে কাজ করে?

**উত্তর:** Model binding route, query, header, form/body থেকে .NET parameter/DTO বানায়। Validation binding-এর পর attributes/custom validator দিয়ে input rules যাচাই করে। `[ApiController]` invalid model state-এ automatic 400 দিতে পারে।

```csharp
public sealed record CreateProductRequest(
    [property: Required, StringLength(100)] string Name,
    [property: Range(0.01, 1_000_000)] decimal Price);

[HttpPost]
public async Task<ActionResult<ProductDto>> Create(
    CreateProductRequest request, CancellationToken ct) { /* ... */ }
```

DTO validation format/range যাচাই করে; “stock-এর চেয়ে বেশি issue করা যাবে না” domain/business rule service/domain layer-এ থাকে।

## প্রশ্ন 48: DTO কেন entity থেকে আলাদা রাখবেন?

**উত্তর:** DTO API contract নিয়ন্ত্রণ করে, over-posting ঠেকায়, sensitive/internal field লুকায়, payload ছোট করে এবং database model থেকে API version আলাদা evolve করতে দেয়। Entity সরাসরি নিলে client `IsAdmin`, `CostPrice`, audit field বা navigation graph পরিবর্তনের সুযোগ পেতে পারে।

```csharp
public record UserResponse(int Id, string DisplayName); // PasswordHash নেই
public record UpdateUserRequest(string DisplayName);    // IsAdmin নেই
```

## প্রশ্ন 49: API pagination কীভাবে design করবেন?

**উত্তর:** Page size limit, deterministic unique ordering, total count প্রয়োজন কি না এবং filter/sort whitelist ঠিক করতে হবে। Offset pagination সহজ কিন্তু deep page ধীর ও concurrent insert-এ duplicate/skip হতে পারে। Keyset/cursor pagination stable feed-এ ভালো।

```csharp
var page = await db.Products.AsNoTracking()
    .Where(p => p.Id > afterId)
    .OrderBy(p => p.Id)
    .Take(Math.Min(pageSize, 100))
    .Select(p => new ProductDto(p.Id, p.Name))
    .ToListAsync(ct);
```

## প্রশ্ন 50: API versioning কেন দরকার?

**উত্তর:** Breaking contract change চলমান client না ভেঙে release করতে। URL (`/v1/orders`), header বা media-type versioning করা যায়। Version শুধু দরকার হলে আনুন; additive optional field অনেক সময় breaking নয়। পুরোনো version-এর deprecation policy, telemetry ও migration documentation থাকা উচিত।

## প্রশ্ন 51: Minimal API বনাম Controller কখন?

**উত্তর:** Minimal API ছোট service, focused endpoint ও কম ceremony-তে ভালো। Controller বড় API-তে conventional grouping, filters, attributes এবং team familiarity দেয়। দুটো একই ASP.NET Core stack-এর ওপর; performance নয়, maintainability ও project complexity দেখে বেছে নিন। Business logic কোনোটিতেই endpoint method-এর মধ্যে জমাবেন না।

---

# 7. Dependency Injection ও Configuration

## প্রশ্ন 52 ⭐: Transient, Scoped ও Singleton lifetime ব্যাখ্যা করুন।

**উত্তর:**

- **Transient:** resolve প্রতি নতুন instance; lightweight stateless service।
- **Scoped:** web request প্রতি সাধারণত এক instance; `DbContext`-এর default ও উপযুক্ত lifetime।
- **Singleton:** application lifetime-এ এক instance; thread-safe হতে হবে এবং request-specific mutable state রাখা যাবে না।

```csharp
builder.Services.AddTransient<IEmailFormatter, EmailFormatter>();
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddSingleton<ISystemClock, SystemClock>();
```

Singleton সরাসরি scoped service depend করলে **captive dependency** হয়—scoped object ভুল lifetime-এ আটকে যায়। Background service-এ scope factory দিয়ে scope তৈরি করতে হয়।

## প্রশ্ন 53: Constructor injection কেন preferred?

**উত্তর:** Required dependency explicit করে, object সর্বদা valid থাকে, immutability ও unit testing সহজ হয়। Service Locator (`IServiceProvider.GetService` everywhere) dependency লুকায় এবং runtime failure বাড়ায়। অনেক constructor dependency থাকলে class-এর responsibility বেশি কি না দেখুন।

## প্রশ্ন 54: Options pattern কী?

**উত্তর:** Configuration section-কে strongly typed class-এ bind ও validate করে।

```csharp
builder.Services.AddOptions<SmtpOptions>()
    .BindConfiguration("Smtp")
    .Validate(x => x.Port is > 0 and <= 65535, "Invalid SMTP port")
    .ValidateOnStart();
```

`IOptions<T>` সাধারণত singleton snapshot, `IOptionsSnapshot<T>` scoped/request প্রতি refresh, `IOptionsMonitor<T>` change notification ও current value দেয়। Secret source control-এর `appsettings.json`-এ নয়; environment variable, user secrets বা secret manager-এ রাখুন।

## প্রশ্ন 55: `HttpClientFactory` কেন ব্যবহার করবেন?

**উত্তর:** প্রতিবার `new HttpClient()` ও dispose করলে underlying socket churn/port exhaustion হতে পারে; এক static client রাখলে DNS update handling সমস্যা হতে পারে। Factory handler lifetime manage করে, named/typed client, logging ও resilience configuration দেয়।

```csharp
builder.Services.AddHttpClient<PaymentClient>(client =>
{
    client.BaseAddress = new Uri(builder.Configuration["Payment:Url"]!);
    client.Timeout = TimeSpan.FromSeconds(10);
});
```

Retry কেবল transient failure ও safe/idempotent operation-এ; payment POST blindly retry করলে duplicate charge হতে পারে।

---

# 8. EF Core ও Database

## প্রশ্ন 56 ⭐: EF Core কী? `DbContext`-এর দায়িত্ব কী?

**উত্তর:** EF Core হলো ORM; .NET object ও relational database-এর mapping, LINQ translation, change tracking, relationship, migration ও transaction support দেয়। `DbContext` unit-of-work/change tracker-এর মতো কাজ করে এবং short-lived হওয়া উচিত। এটি thread-safe নয়।

## প্রশ্ন 57 ⭐: Tracking ও `AsNoTracking()`-এর পার্থক্য কী?

**উত্তর:** Tracking query-তে context entity snapshot/identity track করে; পরিবর্তন করে `SaveChanges` করলে update বের করতে পারে। Read-only query-তে `AsNoTracking()` tracking overhead ও memory কমায়।

```csharp
var products = await db.Products
    .AsNoTracking()
    .Where(p => p.IsActive)
    .Select(p => new ProductDto(p.Id, p.Name))
    .ToListAsync(ct);
```

Projection-এ শুধু scalar DTO নিলে entity tracking অনেক সময় এমনিতেও প্রয়োজন হয় না। Update workflow-তে tracked entity সুবিধাজনক।

## প্রশ্ন 58 ⭐: Eager, explicit ও lazy loading কী?

**উত্তর:**

- **Eager:** `Include` দিয়ে মূল query-র সঙ্গে related data।
- **Explicit:** পরে প্রয়োজনমতো `Entry(...).Collection(...).LoadAsync()`।
- **Lazy:** navigation access করলে স্বয়ংক্রিয় query; proxy/configuration লাগে।

Lazy loading serialization বা loop-এ অজান্তে N+1 query ঘটাতে পারে। API-তে প্রয়োজনীয় shape `Select` projection করা প্রায়ই নিরাপদ ও efficient। বড় multiple collection include-এ cartesian explosion হলে split query বিবেচনা করুন।

## প্রশ্ন 59 ⭐: N+1 query problem কী?

**উত্তর:** প্রথম query-তে N parent আনার পর প্রতিটি parent-এর child-এর জন্য আরও একটি query—মোট N+1 round trip। Latency দ্রুত বাড়ে। SQL logging/profiling দিয়ে ধরা যায়। Projection, suitable `Include`, batch query বা explicit preloading দিয়ে সমাধান করুন।

```csharp
var orders = await db.Orders
    .Select(o => new OrderSummary(
        o.Id,
        o.Customer.Name,
        o.Lines.Sum(l => l.Quantity * l.UnitPrice)))
    .ToListAsync(ct); // provider এক query shape translate করে
```

## প্রশ্ন 60: `SaveChanges()` কী করে? এটি কি transaction ব্যবহার করে?

**উত্তর:** Change tracker থেকে Added/Modified/Deleted entity শনাক্ত করে SQL command তৈরি ও execute করে। Provider support করলে একটি `SaveChanges` call-এর একাধিক change transaction-এ atomicভাবে হয়। একাধিক `SaveChanges`, raw SQL ও external step এক atomic database operation হলে explicit transaction লাগতে পারে। External API/database এক local transaction-এ atomic নয়; outbox/saga ভাবতে হয়।

## প্রশ্ন 61 ⭐: Migration কী? Production-এ কীভাবে চালাবেন?

**উত্তর:** Model change থেকে versioned schema change তৈরি করে। Development-এ migration generate ও review, staging-এ test, backup/rollback এবং production-safe script/deployment pipeline দরকার। App startup-এ সব instance auto-migrate করা race, permission ও long-lock risk তৈরি করতে পারে। Destructive column change expand-migrate-contract ধাপে করুন।

```powershell
dotnet ef migrations add AddOrderStatus
dotnet ef migrations script --idempotent
```

## প্রশ্ন 62: `IQueryable` query optimize কীভাবে করবেন?

**উত্তর:** প্রয়োজনীয় column project করুন, filter database-এ পাঠান, read-only হলে no-tracking, bounded pagination, proper index, query count/log/plan দেখুন, loop-এর query batch করুন। `ToList` খুব আগে নয়। Client-evaluable custom method SQL-এ translate নাও হতে পারে। Performance অনুমান নয়—generated SQL ও execution plan মাপুন।

## প্রশ্ন 63 ⭐: Optimistic concurrency কী? EF Core-এ কীভাবে করবেন?

**উত্তর:** ধরে নেয় conflict বিরল; read করার সময় version token নেয়, update-এর `WHERE`-এ token মিলিয়ে দেখে। অন্য কেউ বদলালে affected row zero এবং concurrency exception। SQL Server `rowversion` সাধারণ choice।

```csharp
public class Product
{
    public int Id { get; set; }
    public decimal Price { get; set; }
    [Timestamp] public byte[] Version { get; set; } = [];
}
```

Conflict হলে latest data reload, merge, user-কে conflict response বা safe retry—business rule অনুযায়ী। Blind last-write-wins data হারাতে পারে।

## প্রশ্ন 64 ⭐: Database index কী? সব column-এ index কেন নয়?

**উত্তর:** Index data lookup/order/join দ্রুত করার structure, কিন্তু storage নেয় এবং insert/update/delete-এ maintain করতে হয়। Selectivity, query predicate, join/order এবং execution plan দেখে index করুন। Composite index-এ column order গুরুত্বপূর্ণ। Function দিয়ে indexed column wrap বা leading wildcard search SARGability নষ্ট করতে পারে।

```sql
-- ভালো range predicate
WHERE CreatedAt >= @from AND CreatedAt < @to

-- প্রায়ই index seek বাধাগ্রস্ত করে
WHERE CAST(CreatedAt AS date) = @date
```

## প্রশ্ন 65: Primary key, unique key ও foreign key কী?

**উত্তর:** Primary key row-এর মূল identity, unique ও non-null। Unique constraint অন্য candidate key-এর uniqueness নিশ্চিত করে—যেমন normalized email। Foreign key parent-child referential integrity রাখে। Application check race condition আটকাতে পারে না; critical invariant database constraint-এও enforce করুন।

## প্রশ্ন 66 ⭐: Transaction এবং ACID কী?

**উত্তর:**

- **Atomicity:** সব operation সফল, নয়তো কিছুই নয়।
- **Consistency:** constraint/invariant valid state রাখে।
- **Isolation:** concurrent transaction পরস্পরকে কতটা দেখতে পাবে।
- **Durability:** commit-এর পর failure হলেও data টিকে থাকে।

Transaction যত ছোট রাখা যায় তত lock/contention কমে। Transaction-এর মধ্যে slow HTTP call/user input অপেক্ষা করা উচিত নয়। Isolation বাড়ালে consistency বাড়তে পারে, concurrency কমতে পারে।

## প্রশ্ন 67: SQL injection কীভাবে প্রতিরোধ করবেন?

**উত্তর:** User input string concatenation করে SQL বানালে input SQL structure বদলাতে পারে। Parameterized query/EF LINQ ব্যবহার করুন। Dynamic column/table নাম parameter করা যায় না; whitelist mapping দরকার।

```csharp
// নিরাপদ parameterization
var user = await db.Users
    .SingleOrDefaultAsync(u => u.Email == email, ct);
```

Stored procedure নিজে automatic নিরাপদ নয়; ভেতরে dynamic SQL concatenate করলে injection হতে পারে। Least-privilege database account-ও ক্ষতি সীমিত করে।

## প্রশ্ন 68: Stored procedure বনাম EF Core LINQ—কখন কোনটি?

**উত্তর:** LINQ maintainable domain CRUD, composability, refactoring ও testability-তে ভালো। Stored procedure complex set-based operation, controlled database contract, legacy integration বা measured performance case-এ উপকারী। “Procedure সবসময় দ্রুত” বা “ORM হলেই procedure দরকার নেই”—দুটিই ভুল। Team skill, deployment/versioning, query plan ও profiling দেখে সিদ্ধান্ত নিন; একই app-এ দুটো থাকতে পারে।

## প্রশ্ন 69: Repository pattern কি EF Core-এর সঙ্গে অবশ্যই দরকার?

**উত্তর:** না। `DbContext` নিজেই unit-of-work/repository-like abstraction। Generic repository অনেক সময় `Include`, projection ও efficient query capability লুকিয়ে leaky abstraction হয়। Complex domain boundary, multiple data source, reusable query specification বা test seam দরকার হলে focused repository উপকারী। শুধু fashion-এর জন্য CRUD wrapper নয়।

---

# 9. Security

## প্রশ্ন 70 ⭐: Authentication ও authorization-এর পার্থক্য কী?

**উত্তর:** Authentication যাচাই করে “আপনি কে”; authorization দেখে “আপনি কাজটি করতে পারবেন কি না”। JWT/cookie identity তৈরি করে, role/claim/policy access নির্ধারণ করে। `[Authorize]` শুধু authenticated নিশ্চিত করতে পারে; resource ownership-এর জন্য `order.UserId == currentUserId` বা resource-based policy দরকার।

## প্রশ্ন 71 ⭐: JWT কীভাবে কাজ করে? এর অংশ কী?

**উত্তর:** JWT সাধারণত `header.payload.signature`। Payload base64url encoded—encrypted নয়; secret data রাখা যাবে না। Server signature, issuer, audience, expiry ও algorithm যাচাই করে। Short-lived access token এবং securely stored/rotated refresh token ব্যবহার করা যায়। Logout/revocation ও key rotation design আলাদা করতে হয়।

**Common trap:** শুধু token decode করে claim পড়া validation নয়। HTTPS ছাড়া bearer token চুরি হতে পারে।

## প্রশ্ন 72: 401 ও 403-এর পার্থক্য কী?

**উত্তর:** Credential নেই/invalid/expired হলে 401। Authentication সফল কিন্তু required permission নেই হলে 403। এই distinction client-কে login refresh বনাম “access denied” action ঠিক করতে সাহায্য করে।

## প্রশ্ন 73: CORS কী? এটি কি authentication বা server-to-server security?

**উত্তর:** CORS browser-enforced policy; এক origin-এর frontend অন্য origin-এর resource call করতে পারবে কি না response header দিয়ে ঠিক হয়। Postman/server-side client CORS দ্বারা আটকায় না। তাই CORS authentication নয়। Exact trusted origin/method/header allow করুন; credential-এর সঙ্গে wildcard origin ব্যবহার করবেন না।

## প্রশ্ন 74: Password কীভাবে store করবেন?

**উত্তর:** Plain text বা reversible encryption নয়; per-password salt-সহ slow adaptive password hashing algorithm ব্যবহার করুন। ASP.NET Core Identity vetted password hasher, lockout, token ও user management দেয়। Log/response-এ password বা hash নয়; password reset token short-lived ও single-use হওয়া উচিত।

## প্রশ্ন 75: CSRF, XSS ও SQL injection-এর পার্থক্য কী?

**উত্তর:**

- **CSRF:** browser-এর automatic cookie ব্যবহার করে victim দিয়ে unwanted request করানো; anti-forgery token, SameSite cookie, origin checks সাহায্য করে।
- **XSS:** attacker-controlled script browser-এ execute; output encoding, sanitization, CSP সাহায্য করে।
- **SQL injection:** input SQL command structure বদলায়; parameterization মূল প্রতিরোধ।

Bearer token header-ভিত্তিক API সাধারণত cookie-auth CSRF pattern থেকে আলাদা, কিন্তু token কোথায় রাখা ও XSS risk গুরুত্বপূর্ণ।

---

# 10. Architecture ও Design Patterns

## প্রশ্ন 76 ⭐: Layered/Clean Architecture-এর উদ্দেশ্য কী?

**উত্তর:** Business rules-কে framework, UI ও database detail থেকে আলাদা রেখে change ও test সহজ করা। একটি সাধারণ dependency direction:

```text
API/Presentation → Application → Domain
Infrastructure ────────────────┘ (interface implement করে)
```

- Domain: entity, value object, domain rule
- Application: use case, command/query, interface
- Infrastructure: EF Core, email, file, external API
- API: HTTP mapping, authentication, response

Clean Architecture মানে প্রতিটি project-এ চারটি assembly বাধ্যতামূলক নয়। ছোট CRUD app-এ feature folders/modular monolith যথেষ্ট হতে পারে। আসল লক্ষ্য boundary ও dependency direction; folder ceremony নয়।

## প্রশ্ন 77: Domain model ও anemic model কী?

**উত্তর:** Rich domain model state change method-এর মাধ্যমে invariant রক্ষা করে। Anemic model শুধু getter/setter data bag; সব rule service-এ ছড়িয়ে যায়। Complex business domain-এ behavior entity/value object-এর কাছে রাখলে consistency বাড়ে। Simple CRUD/reporting system-এ anemic DTO/entity সবসময় খারাপ নয়।

```csharp
public sealed class Order
{
    public OrderStatus Status { get; private set; }

    public void Cancel(DateTime now)
    {
        if (Status == OrderStatus.Shipped)
            throw new DomainException("Shipped order cannot be cancelled.");
        Status = OrderStatus.Cancelled;
    }
}
```

## প্রশ্ন 78 ⭐: CQRS কী? কখন ব্যবহার করবেন?

**উত্তর:** Command (state change) এবং Query (read) model/handler আলাদা করা। একই database দিয়েও logical CQRS করা যায়। এতে use case পরিষ্কার, read projection optimize এবং আলাদা scaling সম্ভব। কিন্তু handler/DTO/infrastructure complexity বাড়ে। Complex workflows বা read/write shape খুব আলাদা হলে উপকারী; ছোট CRUD-এ service method যথেষ্ট। CQRS মানেই microservice বা event sourcing নয়।

## প্রশ্ন 79: Unit of Work কী?

**উত্তর:** এক business operation-এর changes সংগ্রহ করে একসঙ্গে commit/rollback করার pattern। EF Core `DbContext` tracked changes এবং `SaveChanges` দিয়ে এই ভূমিকা পালন করে। Application-level abstraction বানালে transaction boundary স্পষ্ট করুন; repository প্রতি আলাদা context নিলে atomicity ভাঙতে পারে।

## প্রশ্ন 80 ⭐: Singleton, Factory, Strategy ও Decorator pattern example দিন।

**উত্তর:**

- **Singleton:** এক shared instance; DI lifetime দিয়ে manage করা ভালো। Global mutable state এড়িয়ে চলুন।
- **Factory:** creation logic/implementation selection encapsulate করে।
- **Strategy:** interchangeable algorithm; যেমন payment/discount calculation।
- **Decorator:** একই interface wrap করে logging, caching, retry ইত্যাদি যোগ করে।

```csharp
public interface IDiscountStrategy
{
    decimal Apply(decimal total);
}

public sealed class RegularDiscount : IDiscountStrategy
{
    public decimal Apply(decimal total) => total;
}

public sealed class EidDiscount : IDiscountStrategy
{
    public decimal Apply(decimal total) => total * 0.90m;
}
```

Pattern-এর নাম বলাই যথেষ্ট নয়; কোন change/coupling problem সমাধান করছে বলতে হবে।

## প্রশ্ন 81: Microservice বনাম monolith—কীভাবে সিদ্ধান্ত নেবেন?

**উত্তর:** Modular monolith এক deployable unit; local call/transaction সহজ এবং operational cost কম। Microservice independently deploy/scale ও team ownership দেয়, কিন্তু distributed transaction, latency, observability, versioning, eventual consistency ও DevOps burden বাড়ায়। পরিষ্কার business boundary, independent deployment/scale need এবং mature operation ছাড়া microservice premature হতে পারে।

## প্রশ্ন 82: Cache-aside pattern কী? কী সমস্যা হতে পারে?

**উত্তর:** প্রথমে cache দেখুন; miss হলে database থেকে পড়ুন এবং cache-এ রাখুন। Write-এর পরে invalidate/update করতে হয়। Stale data, cache stampede, serialization/version, memory ও invalidation কঠিন অংশ।

```csharp
var key = $"product:{id}";
var item = await cache.GetStringAsync(key, ct);
if (item is not null) return JsonSerializer.Deserialize<ProductDto>(item);

var dto = await LoadFromDatabase(id, ct);
if (dto is not null)
    await cache.SetStringAsync(key, JsonSerializer.Serialize(dto),
        new DistributedCacheEntryOptions
        { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5) }, ct);
```

Memory cache single instance-এর; distributed environment-এ shared cache প্রয়োজন হতে পারে। সব data cache করবেন না—read frequency, staleness tolerance ও measured bottleneck দেখুন।

## প্রশ্ন 83: Outbox pattern কী সমস্যার সমাধান করে?

**উত্তর:** Database update এবং message broker publish দুটো আলাদা system; একটি সফল অন্যটি ব্যর্থ হলে inconsistency হয়। Outbox-এ business change ও event record একই DB transaction-এ save হয়; background publisher পরে event broker-এ পাঠায়। Delivery at-least-once হতে পারে, তাই consumer idempotent হওয়া জরুরি।

## প্রশ্ন 84: Idempotency কীভাবে implement করবেন?

**উত্তর:** একই logical request repeat হলেও duplicate side effect না হওয়া। Client একটি idempotency key পাঠায়; server key + user/operation-এর unique record ও prior response/status রাখে। একই key, ভিন্ন payload reject করতে hash রাখা যায়। Database unique constraint race আটকায়। Payment, order creation ও webhook consumer-এ অত্যন্ত গুরুত্বপূর্ণ।

---

# 11. Testing, Logging ও DevOps

## প্রশ্ন 85 ⭐: Unit, integration ও end-to-end test-এর পার্থক্য কী?

**উত্তর:**

- **Unit:** ছোট unit isolated, দ্রুত; pure business rule।
- **Integration:** real boundary interaction; database mapping/query, API pipeline, broker integration।
- **End-to-end:** deployed-like system-এর user flow; সবচেয়ে বেশি confidence কিন্তু ধীর/fragile।

Test pyramid-এ বহু unit, প্রয়োজনীয় integration এবং কম critical E2E থাকে। EF query behavior যাচাইয়ে শুধু mocked `DbSet` যথেষ্ট নয়; actual provider/container database বেশি reliable।

## প্রশ্ন 86: ভালো unit test-এর বৈশিষ্ট্য কী? AAA কী?

**উত্তর:** Fast, isolated, repeatable, self-checking ও behavior-focused। AAA হলো Arrange, Act, Assert। Implementation detail নয় observable behavior test করুন।

```csharp
[Fact]
public void Apply_WhenVip_ReturnsTenPercentDiscount()
{
    // Arrange
    var strategy = new VipDiscount();

    // Act
    decimal result = strategy.Calculate(1_000m);

    // Assert
    Assert.Equal(100m, result);
}
```

Test name scenario ও expected outcome বললে failure diagnosis সহজ হয়।

## প্রশ্ন 87: Mock, stub ও fake কী?

**উত্তর:** Stub predetermined data দেয়; mock interaction verify করে; fake lightweight working implementation, যেমন in-memory repository। External boundary—email, clock, payment gateway—replace করা যৌক্তিক। নিজের সব class mock করলে brittle test হয়। State/result verify করা interaction count-এর চেয়ে অনেক সময় বেশি robust।

## প্রশ্ন 88 ⭐: Logging best practice কী?

**উত্তর:** Structured logging ব্যবহার করুন; searchable property placeholder দিন। Appropriate level, correlation/trace ID, duration এবং business identifier রাখুন। Password, token, full card, sensitive personal data log করবেন না। একই exception প্রতিটি layer-এ log করে duplicate noise নয়; context যেখানে সবচেয়ে useful সেখানে log করুন।

```csharp
logger.LogInformation(
    "Order {OrderId} completed for Customer {CustomerId} in {ElapsedMs} ms",
    order.Id, order.CustomerId, elapsed.TotalMilliseconds);
```

String interpolation করলে structured property হারাতে পারে এবং disabled log level-এও formatting cost হতে পারে।

## প্রশ্ন 89: Health check কী?

**উত্তর:** Liveness বলে process চলছে কি না; readiness বলে traffic নেওয়ার মতো dependencies/configuration প্রস্তুত কি না। Database/broker-এর expensive check প্রতিটি liveness probe-এ দিলে transient dependency issue-তে orchestration restart storm ঘটাতে পারে। Endpoint access ও returned detail নিরাপদ রাখুন।

## প্রশ্ন 90: CI/CD pipeline-এ কী কী ধাপ রাখবেন?

**উত্তর:** Restore → compile → static analysis/lint → unit test → integration/security checks → immutable artifact/container build → environment deploy → migration strategy → smoke/health check → monitored rollout/rollback। Secret pipeline variable/secret store-এ; artifact একবার build করে environment-এ promote করলে consistency বাড়ে।

## প্রশ্ন 91: Docker image optimize কীভাবে করবেন?

**উত্তর:** Multi-stage build, runtime-only final image, pinned/supported base, non-root user, `.dockerignore`, layer caching, no secret in image, health/readiness ও resource limits। Container ephemeral—local file-এ durable state ধরে রাখবেন না। Image scan করুন এবং base/dependency patch plan রাখুন।

## প্রশ্ন 92: Observability-এর তিন pillar কী?

**উত্তর:** Logs ঘটনা/detail, metrics aggregate trend/alert, traces distributed request path দেখায়। Correlation/trace ID তিনটিকে যুক্ত করে। শুধু exception log observability নয়; latency percentile, error rate, traffic এবং saturation monitor করতে হয়। Alert actionable symptom/SLO-এর ওপর হলে noise কমে।

---

# 12. Practical Coding Questions

## প্রশ্ন 93 ⭐: একটি string reverse করুন—Unicode caveat-সহ।

**সাধারণ interview solution:**

```csharp
static string Reverse(string input)
{
    ArgumentNullException.ThrowIfNull(input);
    char[] chars = input.ToCharArray();
    Array.Reverse(chars);
    return new string(chars);
}
```

Time O(n), extra space O(n)। তবে `char` UTF-16 code unit; emoji বা combining character ভাঙতে পারে। Human-visible text element ঠিক রাখতে `StringInfo`-ভিত্তিক grapheme enumeration দরকার। Interview-এ requirement জিজ্ঞেস করলে এই awareness bonus।

## প্রশ্ন 94: Palindrome check লিখুন—space/case ignore করে।

```csharp
static bool IsPalindrome(string text)
{
    if (text is null) return false;

    int left = 0, right = text.Length - 1;
    while (left < right)
    {
        while (left < right && !char.IsLetterOrDigit(text[left])) left++;
        while (left < right && !char.IsLetterOrDigit(text[right])) right--;

        if (char.ToUpperInvariant(text[left]) !=
            char.ToUpperInvariant(text[right]))
            return false;

        left++;
        right--;
    }
    return true;
}
```

Two-pointer solution time O(n), extra space O(1)। Locale-specific requirement হলে invariant comparison যথেষ্ট কি না clarify করুন।

## প্রশ্ন 95: Array থেকে duplicate বের করুন।

```csharp
static IReadOnlyCollection<int> FindDuplicates(IEnumerable<int> values)
{
    var seen = new HashSet<int>();
    var duplicates = new HashSet<int>();

    foreach (int value in values)
        if (!seen.Add(value))
            duplicates.Add(value);

    return duplicates;
}
```

Average time O(n), space O(n)। `GroupBy(x => x).Where(g => g.Count() > 1)` concise, কিন্তু interview-এ HashSet solution complexity বোঝায়। Duplicate একবার নাকি occurrence count-সহ চাই—requirement জিজ্ঞেস করুন।

## প্রশ্ন 96: Character frequency count করুন।

```csharp
static Dictionary<char, int> Frequency(string text)
{
    var result = new Dictionary<char, int>();
    foreach (char c in text)
        result[c] = result.GetValueOrDefault(c) + 1;
    return result;
}
```

Case/space ignore, Unicode normalization এবং output order requirement আগে পরিষ্কার করুন।

## প্রশ্ন 97: দ্বিতীয় সর্বোচ্চ distinct number বের করুন।

```csharp
static int SecondLargest(IEnumerable<int> values)
{
    int? largest = null;
    int? second = null;

    foreach (int n in values)
    {
        if (largest is null || n > largest)
        {
            if (n != largest) second = largest;
            largest = n;
        }
        else if (n < largest && (second is null || n > second))
        {
            second = n;
        }
    }

    return second ?? throw new InvalidOperationException(
        "At least two distinct values are required.");
}
```

এক pass O(n), space O(1)। সব value একই হলে exception/nullable—contract ঠিক করতে হবে। Sorting solution O(n log n)।

## প্রশ্ন 98: দুটি sorted array merge করুন।

```csharp
static int[] Merge(int[] a, int[] b)
{
    var result = new int[a.Length + b.Length];
    int i = 0, j = 0, k = 0;

    while (i < a.Length && j < b.Length)
        result[k++] = a[i] <= b[j] ? a[i++] : b[j++];
    while (i < a.Length) result[k++] = a[i++];
    while (j < b.Length) result[k++] = b[j++];

    return result;
}
```

Time O(n+m), output ছাড়া extra working space O(1)। Input sorted—এই precondition উল্লেখ করুন।

## প্রশ্ন 99: Producer-consumer-এর আধুনিক C# example দিন।

```csharp
var channel = Channel.CreateBounded<Job>(100);

async Task ProduceAsync(Job job, CancellationToken ct) =>
    await channel.Writer.WriteAsync(job, ct);

async Task ConsumeAsync(CancellationToken ct)
{
    await foreach (var job in channel.Reader.ReadAllAsync(ct))
        await ProcessAsync(job, ct);
}
```

Bounded channel backpressure দেয়—consumer ধীর হলে unlimited memory growth ঠেকায়। Multiple consumer, completion এবং error shutdown policy define করতে হবে। In-process queue durable নয়; process crash-এ job হারানো চলবে না হলে broker/database-backed queue ব্যবহার করুন।

## প্রশ্ন 100: Thread-safe in-memory cache-এর সহজ example দিন।

```csharp
private readonly ConcurrentDictionary<int, ProductDto> _cache = new();

public ProductDto GetOrAdd(int id) =>
    _cache.GetOrAdd(id, key => LoadProduct(key));
```

`GetOrAdd`-এর factory concurrent race-এ একাধিকবার execute হতে পারে, যদিও একটি value store হয়। Expensive I/O exactly-once ধরে নেওয়া যাবে না। Async cache-এ `Lazy<Task<T>>`, keyed lock বা established caching library বিবেচনা করুন; failure/cancellation entry eviction গুরুত্বপূর্ণ।

---

# 13. Scenario-based Questions

## প্রশ্ন 101 ⭐: API production-এ slow—কীভাবে diagnose করবেন?

**উত্তর:** অনুমান করে code rewrite নয়; request path মাপব।

1. Scope: কোন endpoint, percentile, সময়, tenant/payload, recent deployment?
2. Metrics/traces: CPU, memory/GC, thread pool, request queue, dependency latency।
3. Logs: correlation ID দিয়ে slow request ও error মিলাই।
4. Database: query count, generated SQL, execution plan, blocking, index, connection pool।
5. External HTTP: DNS/connect/TTFB, timeout, retry amplification।
6. Reproduce/load test; change-এর আগে baseline, পরে compare।

Common causes: N+1, unbounded result, missing index, sync-over-async, connection exhaustion, large serialization, repeated remote call।

## প্রশ্ন 102: একই order দুইবার তৈরি হচ্ছে—কীভাবে ঠিক করবেন?

**উত্তর:** Client retry/double-click/network timeout ধরব। `Idempotency-Key` গ্রহণ, database-এ `(UserId, Key)` unique constraint, request hash ও result/status সংরক্ষণ করব। একই key আবার এলে stored result দেব; payload বদলালে conflict। শুধু “আগে আছে কি” query করে তারপর insert race-safe নয়—unique constraint দরকার। Downstream message consumer-ও event ID দিয়ে deduplicate করবে।

## প্রশ্ন 103 ⭐: দুই user একই product-এর শেষ stock কিনছে—কী করবেন?

**উত্তর:** Application read-then-write (`if stock > 0`) race-safe নয়। Database-এ atomic conditional update করুন:

```sql
UPDATE Products
SET Stock = Stock - @quantity
WHERE Id = @id AND Stock >= @quantity;

IF @@ROWCOUNT = 0
    THROW 50001, 'Insufficient stock', 1;
```

Order/stock changes একই transaction-এ রাখুন। Alternative optimistic concurrency token বা appropriate isolation/locking। Multiple service/database হলে reservation, saga ও expiry দরকার হতে পারে।

## প্রশ্ন 104: External payment সফল, কিন্তু database save ব্যর্থ—কীভাবে design করবেন?

**উত্তর:** Database transaction দিয়ে external provider rollback করা যায় না। Payment API-তে idempotency key, local payment state machine (`Pending`, `Authorized`, `Captured`, `Failed`), provider reference, webhook reconciliation এবং compensating refund/void workflow রাখব। Outbox দিয়ে state-change event reliable publish করব। Unknown timeout-এ পুনরায় charge না করে provider status query/reconcile করব।

## প্রশ্ন 105: Background job-এ scoped `DbContext` কীভাবে ব্যবহার করবেন?

```csharp
public sealed class CleanupWorker(
    IServiceScopeFactory scopeFactory,
    ILogger<CleanupWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            await using var scope = scopeFactory.CreateAsyncScope();
            var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
            await CleanupAsync(db, stoppingToken);
            await Task.Delay(TimeSpan.FromMinutes(5), stoppingToken);
        }
    }
}
```

Hosted service singleton, তাই constructor-এ scoped context capture নয়। প্রতিটি unit/job-এ scope; exception handling, cancellation, overlap prevention এবং multi-instance coordination বিবেচনা করুন। Durable critical job-এর জন্য proper scheduler/queue ভালো।

## প্রশ্ন 106: Large file upload API কীভাবে নিরাপদ করবেন?

**উত্তর:** পুরো file memory-তে buffer না করে stream, request/file size limit, allowed extension-এর সঙ্গে magic signature/content validation, generated safe filename, path traversal প্রতিরোধ, malware scan, separate/quarantine storage এবং authorization। User file web root-এ executable নামে রাখবেন না। Timeout/cancellation, partial cleanup ও object storage direct upload ভাবুন।

## প্রশ্ন 107: একটি endpoint-এ intermittent 500—কী তথ্য চাইবেন?

**উত্তর:** Exact time/timezone, route/method, correlation/trace ID, sanitized request characteristics, response status, deployment version, instance, exception type/stack, dependency status, reproduction frequency। Structured logs ও distributed trace দিয়ে request-এর dependency span মিলিয়ে root cause আলাদা করব। Sensitive payload production chat/log-এ কপি করব না।

## প্রশ্ন 108: Legacy monolith refactor কোথা থেকে শুরু করবেন?

**উত্তর:** Big-bang rewrite নয়। Tests/observability দিয়ে behavior baseline, high-change/high-pain boundary চিহ্নিত, modularize, dependency direction ঠিক, strangler pattern-এ এক use case বের করা। Database coupling ও deployment risk মাপব। Business value এবং reversible ছোট step অগ্রাধিকার; শুধু নতুন technology ব্যবহারের জন্য rewrite নয়।

## প্রশ্ন 109: Memory usage ক্রমে বাড়ছে—কীভাবে diagnose করবেন?

**উত্তর:** Working set আর managed heap আলাদা দেখি; GC heap size/generation/allocation rate, dump comparison ও reference path inspect করি। Suspect: unbounded cache/static dictionary, event subscription, retained request object, timer, large object allocation, undisposed native resource। শুধু `GC.Collect()` fix নয়; root reference বা retention policy ঠিক করতে হবে। Load pattern ও container limit-ও পরীক্ষা করি।

## প্রশ্ন 110: Code review-তে কী কী দেখবেন?

**উত্তর:** Correctness ও edge case, security/authorization, transaction/concurrency, API compatibility, error/cancellation, query/performance, resource lifetime, test adequacy, readability এবং observability। Style-only comment automated formatter/analyzer-এ দিন। Comment actionable ও reason-সহ; বড় architectural issue আলাদা আলোচনা।

---

# 14. Rapid-fire Questions

নিচের উত্তরগুলো দ্রুত revision-এর জন্য; interview-এ follow-up এলে উপরের বিস্তারিত নীতি ও নিজের project example যোগ করবেন।

## প্রশ্ন 111: `sealed` class কেন?

Inheritance বন্ধ করে; invariant রক্ষা, intent পরিষ্কার এবং runtime optimization-এর সুযোগ দিতে পারে। সব class অকারণে seal নয়—extension requirement বিবেচনা করুন।

## প্রশ্ন 112: `virtual`, `override` ও `new` কী?

`virtual` override অনুমতি দেয়; `override` runtime polymorphic slot replace করে; `new` base member hide করে এবং reference-এর compile-time type অনুযায়ী surprising result দিতে পারে।

## প্রশ্ন 113: `is` ও `as` operator কী?

`is` type/pattern check এবং variable bind করে। `as` compatible reference/nullable conversion; ব্যর্থ হলে null। Modern pattern matching সাধারণত পরিষ্কার।

## প্রশ্ন 114: Tuple কখন ব্যবহার করবেন?

ছোট local/method result-এ `(bool Success, int Value)` সুবিধাজনক। Public/domain contract বড় হলে named record/class versioning ও meaning-এ ভালো।

## প্রশ্ন 115: `yield return` কী?

Iterator state machine বানিয়ে lazy একে একে item দেয়; পুরো collection আগে allocate করতে হয় না। Enumeration-এর সময় exception/source access ঘটে।

## প্রশ্ন 116: Covariance ও contravariance কী?

Covariance (`out`) বেশি derived result-কে base হিসেবে ব্যবহার; যেমন `IEnumerable<string>` → `IEnumerable<object>`। Contravariance (`in`) base input handler-কে derived input-এর জায়গায় ব্যবহার; যেমন `Action<object>` → `Action<string>`।

## প্রশ্ন 117: `init` setter কী?

Object initialization-এর সময় set, পরে সাধারণভাবে পরিবর্তন নয়; immutable DTO/value model তৈরিতে সহায়ক। Reference property-এর ভেতরের mutable object নিজে immutable হয়ে যায় না।

## প্রশ্ন 118: Partial class কী?

এক type-এর definition একাধিক file-এ ভাগ হয়; generated code ও user code আলাদা রাখতে বেশি ব্যবহৃত। Runtime-এ একটিই type হয়।

## প্রশ্ন 119: Reflection কী?

Runtime-এ type metadata inspect/invoke; serializer, DI, mapper ব্যবহার করে। Flexible হলেও compile-time safety কম, trimming/AOT ও performance concern থাকতে পারে।

## প্রশ্ন 120: Attribute কী?

Type/member-এ declarative metadata; যেমন `[Authorize]`, `[Obsolete]`। নিজে behavior চালায় না—কোনো framework/reflection consumer attribute পড়ে কাজ করে।

## প্রশ্ন 121: `DateTime` বনাম `DateTimeOffset`?

নির্দিষ্ট instant/log/audit-এর জন্য `DateTimeOffset` বা UTC timestamp ভালো। Pure local date-এর জন্য `DateOnly`; time-of-day-এর জন্য `TimeOnly`। Time zone business rule আলাদা সংরক্ষণ করুন।

## প্রশ্ন 122: `decimal` বনাম `double`?

Money/base-10 exactness-এ `decimal`; scientific calculation/large range/performance-এ `double`। Floating-point equality-তে tolerance দরকার হতে পারে।

## প্রশ্ন 123: `Guid` primary key-এর trade-off কী?

Distributed generation ও non-guessable ID সুবিধা; random GUID clustered index fragmentation/size বাড়ায়। Sequential GUID/UUID variant, suitable clustering বা internal bigint + external GUID বিবেচনা করা যায়।

## প্রশ্ন 124: `ConfigureAwait(false)` কী?

Continuation original synchronization context capture না করার অনুরোধ। Reusable library/UI context-এ প্রাসঙ্গিক; ASP.NET Core-এ সাধারণত custom SynchronizationContext নেই, তাই app code-এ লাভ সীমিত।

## প্রশ্ন 125: `async void` কেন বিপজ্জনক?

Await/catch/compose করা যায় না এবং exception caller task-এ আসে না। Event handler ছাড়া `Task` return করুন।

## প্রশ্ন 126: `lock`-এর মধ্যে `await` করা যায় না কেন?

Monitor thread-affine এবং await-এ method suspend হয়। Async mutual exclusion-এর জন্য `SemaphoreSlim.WaitAsync` ব্যবহার করা যায়; critical section ছোট রাখুন।

## প্রশ্ন 127: `ConcurrentDictionary` থাকলেই compound operation safe?

প্রতিটি supported operation thread-safe, কিন্তু `ContainsKey` তারপর index set—দুটি মিলে atomic নয়। `GetOrAdd`, `AddOrUpdate` বা external synchronization ব্যবহার করুন।

## প্রশ্ন 128: `record` কি সম্পূর্ণ immutable?

না। Positional/init property assignment সীমিত, কিন্তু mutable property/list রাখা যায়। Deep immutability আলাদাভাবে design করতে হয়।

## প্রশ্ন 129: `required` member কী?

Object creation-এর সময় caller-কে member initialize করতে compile-time বাধ্য করে। Runtime deserialization/validation guarantee আলাদা।

## প্রশ্ন 130: `using` statement ও using directive?

Directive namespace/type import করে; statement/declaration `IDisposable` resource scope শেষে dispose করে। একই keyword, সম্পূর্ণ আলাদা কাজ।

## প্রশ্ন 131: `IEnumerable` multiple enumeration সমস্যা কী?

প্রতিবার database/network/expensive iterator আবার চলতে পারে বা ফল বদলাতে পারে। একাধিকবার দরকার হলে উপযুক্ত জায়গায় `ToList` materialize করুন।

## প্রশ্ন 132: `ToListAsync` কেন ব্যবহার করবেন?

Database I/O-এর সময় thread block না করে asynchronously materialize করে। Query build করা async নয়; actual execution terminal operation-এ।

## প্রশ্ন 133: `Include` সবসময় দরকার?

না। DTO projection-এ navigation column সরাসরি select করা যায়। পুরো entity graph update/tracking দরকার হলে Include উপযোগী। Unnecessary Include payload বাড়ায়।

## প্রশ্ন 134: EF Core client evaluation কী?

SQL-এ translate না হওয়া expression client-এ চালানো। Modern EF Core critical query অংশ translate না হলে সাধারণত exception দেয়; ইচ্ছাকৃত boundary `AsEnumerable` দিলে সব পরের processing memory-তে—data size বুঝে করুন।

## প্রশ্ন 135: Connection pooling কী?

Physical DB connection reuse করে open cost কমায়। `DbConnection`/context দ্রুত dispose করলে connection pool-এ ফেরে। Long transaction/reader ও pool-size mismatch exhaustion ঘটাতে পারে।

## প্রশ্ন 136: Database deadlock হলে কী করবেন?

Transaction ছোট, object access order consistent, suitable index ও isolation; deadlock graph inspect। Victim transaction safe হলে bounded jittered retry। Root cause না দেখে unlimited retry নয়।

## প্রশ্ন 137: Soft delete-এর trade-off কী?

Audit/restore সুবিধা; কিন্তু সব query-তে filter, unique constraint, relation ও storage complexity। EF global query filter সাহায্য করে, তবু admin/restore path সতর্ক।

## প্রশ্ন 138: Global query filter কী?

Entity query-তে automatic predicate, যেমন `!IsDeleted` বা tenant ID। `IgnoreQueryFilters` bypass করতে পারে; security boundary হিসেবে শুধু এটিতে নির্ভর করা বিপজ্জনক।

## প্রশ্ন 139: Multi-tenancy-তে প্রধান ঝুঁকি কী?

Cross-tenant data leak। Tenant identity trusted claim/domain থেকে resolve, প্রতিটি read/write-এ enforce, cache key ও unique index tenant-aware, tests ও database-level isolation option বিবেচনা করতে হবে। Client body-এর tenant ID বিশ্বাস নয়।

## প্রশ্ন 140: Rate limiting কেন?

Abuse, accidental flood ও resource exhaustion কমায়। IP/user/API key/endpoint অনুযায়ী fixed/sliding/token bucket policy; `429` ও প্রয়োজনমতো retry guidance। এটি capacity planning বা authentication-এর বিকল্প নয়।

## প্রশ্ন 141: Response compression-এর trade-off কী?

Bandwidth কমায়, CPU বাড়ায়; ইতোমধ্যে compressed image/video-তে লাভ কম। HTTPS compression-এ secret ও attacker-controlled content এক response-এ থাকলে side-channel risk বিচার করতে হয়।

## প্রশ্ন 142: OpenAPI/Swagger কী?

Machine-readable API contract; documentation, client generation ও testing সাহায্য করে। Production exposure/auth policy ঠিক করুন এবং annotations/schema যেন actual behavior-এর সঙ্গে মেলে।

## প্রশ্ন 143: `ProblemDetails` কী?

HTTP API error-এর standard shape (`type`, `title`, `status`, `detail`, `instance`, extensions)। Consistent error parsing সহজ হয়; internal stack/SQL detail client-কে নয়।

## প্রশ্ন 144: Feature flag কী?

Deploy থেকে feature release আলাদা করে, gradual rollout/kill switch দেয়। Flag owner, expiry ও cleanup না থাকলে permanent branching debt হয়। Authorization-এর বিকল্প নয়।

## প্রশ্ন 145: Blue-green ও canary deployment কী?

Blue-green দুই environment-এর traffic switch করে সহজ rollback; resource বেশি লাগে। Canary অল্প traffic/user-এ নতুন version দিয়ে metrics দেখে ধীরে বাড়ায়; routing/observability বেশি sophisticated লাগে।

## প্রশ্ন 146: Semantic versioning কী?

`MAJOR.MINOR.PATCH`: breaking, backward-compatible feature, backward-compatible fix। বাস্তবে API/package compatibility policy পরিষ্কার থাকাই মূল।

## প্রশ্ন 147: `git merge` ও `rebase` পার্থক্য?

Merge histories যুক্ত করে merge commit ও original ancestry রাখে। Rebase commits নতুন base-এ replay করে linear history, commit identity বদলায়। Shared published branch rebase/force-push team policy ছাড়া নয়।

## প্রশ্ন 148: SOLID follow করেও code খারাপ হতে পারে?

হ্যাঁ—অতিরিক্ত abstraction, interface explosion, indirect flow, ভুল boundary। Principle context ও change reason অনুযায়ী প্রয়োগ; simplicity/YAGNI-ও গুরুত্বপূর্ণ।

## প্রশ্ন 149: Clean code বলতে কী বোঝেন?

Intent-revealing নাম, ছোট cohesive unit, explicit error/side effect, consistent convention, প্রয়োজনীয় tests এবং সহজ change। শুধু method line count বা comment বেশি হওয়া clean code নয়।

## প্রশ্ন 150: Interview-এ কোনো প্রশ্নের উত্তর না জানলে কী করবেন?

সৎভাবে সীমা বলুন, related known concept থেকে reasoning করুন, assumption clarify করুন এবং কীভাবে verify করবেন বলুন। ভুল confidence-এর চেয়ে structured problem solving বেশি মূল্যবান।

---

# 15. Interview প্রস্তুতি Checklist

## 7 দিনের focused revision plan

| দিন | মূল বিষয় | Practical কাজ |
|---|---|---|
| ১ | CLR, C# types, OOP, SOLID | ১০টি ছোট C# example লিখুন |
| ২ | Collections, LINQ, async/await | LINQ query ও concurrent API calls লিখুন |
| ৩ | ASP.NET Core pipeline, REST, validation | ছোট CRUD API বানান |
| ৪ | DI, EF Core, SQL, transaction | pagination ও concurrency যোগ করুন |
| ৫ | JWT/security, architecture, patterns | auth flow diagram ও project explanation তৈরি করুন |
| ৬ | Testing, logging, Docker/CI | unit + integration test ও Dockerfile লিখুন |
| ৭ | Coding + scenario + mock interview | ৩০টি উত্তর উচ্চস্বরে বলুন |

## নিজের project নিয়ে যে উত্তরগুলো প্রস্তুত রাখবেন

1. Project-এর business problem এবং আপনার exact দায়িত্ব কী ছিল?
2. Request database পর্যন্ত কীভাবে flow করত?
3. সবচেয়ে কঠিন bug কী ছিল এবং evidence দিয়ে কীভাবে root cause বের করেছেন?
4. Performance কোথায় improve করেছেন? Before/after measurement কী?
5. Authentication/authorization ও sensitive data কীভাবে protect করেছেন?
6. Transaction/concurrency কীভাবে handle করেছেন?
7. কী test লিখেছেন এবং কোন bug test ধরেছিল?
8. Deployment ও rollback কীভাবে হতো?
9. আবার করলে architecture-এ কী বদলাতেন এবং কেন?

## Answer template

কোনো technical প্রশ্নে ৬০–৯০ সেকেন্ডের উত্তর:

> “`AsNoTracking` read-only EF query-তে change tracking বন্ধ করে। এতে memory ও tracking overhead কমে। যেমন product list endpoint-এ entity update করব না, তাই projection-এর সঙ্গে এটি ব্যবহার করি। তবে একই context-এ entity modify করে `SaveChanges` করতে চাইলে tracking দরকার হতে পারে। অর্থাৎ সব query-তে blindly নয়, use case অনুযায়ী।”

## Coding interview checklist

- Requirement ও input constraints পরিষ্কার করেছি?
- Null, empty, duplicate, overflow ও invalid input ধরেছি?
- Brute-force বলার পর better approach ব্যাখ্যা করেছি?
- Time ও space complexity বলেছি?
- Meaningful name ও ছোট test case দিয়েছি?
- Production version-এ concurrency/security/localization issue আছে কি বলেছি?

## শেষ মুহূর্তের সবচেয়ে গুরুত্বপূর্ণ 20 topic

1. CLR/JIT/GC
2. Value বনাম reference type
3. String immutability
4. Exception ও disposal
5. OOP + SOLID
6. Interface বনাম abstract class
7. Collections ও Big-O
8. LINQ deferred execution
9. `IEnumerable` বনাম `IQueryable`
10. `async`/`await`, cancellation, deadlock
11. Middleware pipeline
12. REST status code ও DTO validation
13. DI lifetime ও captive dependency
14. EF tracking, N+1, projection
15. Transaction, index ও concurrency
16. Authentication বনাম authorization, JWT
17. SQL injection ও data protection
18. Clean Architecture ও CQRS trade-off
19. Unit/integration test ও structured logging
20. নিজের project-এর measurable challenge/solution

---

## সমাপ্তি

ভালো interview answer শুধু definition নয়। Interviewer দেখতে চান আপনি:

- requirement পরিষ্কার করতে পারেন;
- correctness, security ও performance-এর trade-off বোঝেন;
- production failure diagnose করতে পারেন;
- simple solution দিয়ে শুরু করে প্রয়োজন অনুযায়ী design উন্নত করেন;
- নিজের সিদ্ধান্তের কারণ ও limitation পরিষ্কারভাবে বলতে পারেন।

এই গাইডের ১৫০টি প্রশ্ন একবারে মুখস্থ না করে topic ধরে practice করুন। Code নিজে run করা এবং নিজের project-এর example দিয়ে উত্তর দেওয়া—এই দুইটি প্রস্তুতি সবচেয়ে বেশি পার্থক্য তৈরি করবে।
