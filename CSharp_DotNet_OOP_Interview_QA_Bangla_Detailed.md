# C# ও .NET OOP Interview প্রশ্নোত্তর
## Beginner থেকে Advanced — বিস্তারিত বাংলা ব্যাখ্যা ও সহজ উদাহরণ

> **কীভাবে পড়বেন:** শুধু সংজ্ঞা মুখস্থ করবেন না। প্রতিটি concept নিজের ভাষায় ব্যাখ্যা, একটি বাস্তব উদাহরণ এবং প্রয়োজনে ছোট C# code লিখতে পারলেই interview-এ ভালো করবেন। এই গাইডে code example শুধু C#/.NET-এ দেওয়া হয়েছে।

---

## সূচিপত্র

1. OOP-এর মৌলিক ধারণা
2. Class, Object, Constructor ও Member
3. Encapsulation ও Abstraction
4. Inheritance ও Polymorphism
5. Interface ও Abstract Class
6. C# Type System ও Object Behavior
7. Association, Aggregation ও Composition
8. SOLID ও ভালো Object Design
9. Generics, Delegate, Event ও Lambda
10. Exception, Resource ও Dependency Management
11. Design Pattern
12. Advanced ও Scenario-Based প্রশ্ন
13. গুরুত্বপূর্ণ Coding Problems
14. Rapid Revision

---

# 1. OOP-এর মৌলিক ধারণা

## প্রশ্ন 1: OOP কী?

**উত্তর:**

OOP বা Object-Oriented Programming হলো এমন একটি programming approach যেখানে software-কে কিছু object-এর সমষ্টি হিসেবে design করা হয়। প্রতিটি object-এর নিজস্ব **data/state** এবং সেই data নিয়ে কাজ করার **behavior/method** থাকে।

উদাহরণ হিসেবে একটি ব্যাংকিং system-এ `BankAccount` object-এর state হতে পারে account number ও balance; behavior হতে পারে deposit ও withdraw।

```csharp
public class BankAccount
{
    public string AccountNumber { get; }
    public decimal Balance { get; private set; }

    public BankAccount(string accountNumber)
    {
        AccountNumber = accountNumber;
    }

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount));

        Balance += amount;
    }
}
```

এখানে data ও behavior একই class-এর মধ্যে রাখা হয়েছে।

## প্রশ্ন 2: OOP কেন ব্যবহার করা হয়?

**উত্তর:**

OOP বড় software-কে ছোট ও অর্থপূর্ণ unit-এ ভাগ করতে সাহায্য করে। এর প্রধান সুবিধা:

- code reuse করা যায়;
- পরিবর্তনের প্রভাব সীমিত রাখা যায়;
- business concept code-এ সহজে প্রকাশ করা যায়;
- testing ও maintenance সহজ হয়;
- একাধিক developer আলাদা component নিয়ে কাজ করতে পারে।

তবে ছোট script-এ অপ্রয়োজনীয় class ও abstraction তৈরি করলে code বরং জটিল হতে পারে। OOP একটি tool—সব সমস্যার একমাত্র সমাধান নয়।

## প্রশ্ন 3: OOP-এর চারটি pillar কী?

**উত্তর:**

1. **Encapsulation:** data ও behavior একসঙ্গে রেখে invalid access/change নিয়ন্ত্রণ করা।
2. **Abstraction:** অপ্রয়োজনীয় implementation detail লুকিয়ে প্রয়োজনীয় interface দেখানো।
3. **Inheritance:** base type-এর behavior গ্রহণ বা extend করা।
4. **Polymorphism:** একই contract ব্যবহার করে ভিন্ন implementation চালানো।

সহজ উদাহরণ: `IPaymentProcessor` interface-এর `Pay()` method card, mobile banking ও cash implementation-এ ভিন্নভাবে কাজ করতে পারে। Caller শুধু `Pay()` জানে—এটি abstraction ও polymorphism।

## প্রশ্ন 4: Procedural programming ও OOP-এর পার্থক্য কী?

**উত্তর:**

Procedural programming-এ মূল গুরুত্ব function/procedure ও ধাপে ধাপে কাজের ওপর। OOP-তে data এবং সংশ্লিষ্ট behavior object-এর মধ্যে সংগঠিত হয়।

যেমন procedural approach-এ আলাদা `Withdraw(account, amount)` function থাকতে পারে। OOP-তে `account.Withdraw(amount)` বললে account নিজেই তার rule রক্ষা করে। তবে দুই approach পরস্পরের শত্রু নয়; একটি OOP application-এর method-এর ভেতরে procedural logic থাকতেই পারে।

## প্রশ্ন 5: Class ও object কী?

**উত্তর:**

Class হলো object তৈরির blueprint বা type definition। Object হলো সেই class-এর একটি runtime instance।

```csharp
public class Product
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

var pen = new Product { Name = "Pen", Price = 10m };
var book = new Product { Name = "Book", Price = 100m };
```

এখানে `Product` class; `pen` ও `book` দুটি আলাদা object।

## প্রশ্ন 6: Object-এর state, behavior ও identity কী?

**উত্তর:**

- **State:** object-এর বর্তমান data; যেমন account balance।
- **Behavior:** object কী কাজ করতে পারে; যেমন deposit।
- **Identity:** একই data থাকলেও কোন নির্দিষ্ট object সেটি।

দুটি `Employee` object-এর name ও salary একই হতে পারে, কিন্তু employee ID ভিন্ন হলে business identity ভিন্ন। Reference type-এর default equality আবার সাধারণত reference identity দেখে—business identity নয়।

## প্রশ্ন 7: Message passing বলতে কী বোঝায়?

**উত্তর:**

এক object অন্য object-এর method call করে তাকে কাজের অনুরোধ জানালে conceptually message passing বলা হয়।

```csharp
order.Confirm();
emailService.SendConfirmation(order);
```

এখানে caller implementation-এর প্রতিটি ধাপ না জেনে public operation call করছে। পরিষ্কার public method object collaboration বোঝাতে সাহায্য করে।

## প্রশ্ন 8: Object-oriented analysis ও design কী?

**উত্তর:**

Analysis-এ business domain-এর actor, entity, rule ও use case বোঝা হয়। Design-এ এগুলোকে class, interface, relationship ও responsibility-তে রূপান্তর করা হয়।

উদাহরণ: Library system analysis-এ Member বই ধার নেয় এবং overdue হলে fine হয়। Design-এ `Member`, `BookCopy`, `Loan`, `FinePolicy` type হতে পারে। Database table দেখে অন্ধভাবে class বানানো ভালো domain design নয়।

## প্রশ্ন 9: Cohesion কী?

**উত্তর:**

একটি class-এর member-গুলো একই সুস্পষ্ট দায়িত্বের সঙ্গে কতটা সম্পর্কিত—তাই cohesion। High cohesion ভালো।

`InvoiceCalculator` শুধু invoice total/tax হিসাব করলে cohesive। একই class যদি invoice হিসাব, email, database backup ও user login করে, সেটি low cohesion বা God class।

## প্রশ্ন 10: Coupling কী?

**উত্তর:**

একটি component অন্য component-এর concrete detail-এর ওপর কতটা নির্ভরশীল—তাই coupling। Loose coupling পরিবর্তন ও testing সহজ করে।

```csharp
public interface IMessageSender
{
    Task SendAsync(string message);
}

public class OrderService
{
    private readonly IMessageSender _sender;

    public OrderService(IMessageSender sender) => _sender = sender;
}
```

`OrderService` সরাসরি `EmailSender` তৈরি না করায় email-এর বদলে SMS বা test fake দেওয়া যায়।

---

# 2. Class, Object, Constructor ও Member

## প্রশ্ন 11: Field, property ও method-এর পার্থক্য কী?

**উত্তর:**

Field সরাসরি data store করে। Property controlled access দেয় এবং validation/computed value দিতে পারে। Method behavior প্রকাশ করে। Public data সাধারণত field হিসেবে expose না করে property বা meaningful method দিয়ে নিয়ন্ত্রণ করা ভালো।

```csharp
public class Employee
{
    private decimal _salary;                 // field
    public string Name { get; init; } = ""; // property
    public decimal Salary => _salary;         // read-only property

    public void IncreaseSalary(decimal amount) // method
    {
        if (amount <= 0) throw new ArgumentException("Amount must be positive.");
        _salary += amount;
    }
}
```

## প্রশ্ন 12: Constructor কী?

**উত্তর:**

Constructor object তৈরির সময় valid initial state নিশ্চিত করে। এর নাম class-এর নামের মতো, return type থাকে না।

```csharp
public class Customer
{
    public string Name { get; }

    public Customer(string name)
    {
        if (string.IsNullOrWhiteSpace(name))
            throw new ArgumentException("Name is required.", nameof(name));

        Name = name;
    }
}
```

Constructor-এর পরে object যেন invalid না থাকে—এটি ভালো design।

## প্রশ্ন 13: Constructor-এর ধরন কী কী?

**উত্তর:**

C#-এ parameterless, parameterized, static এবং user-defined copy-style constructor দেখা যায়। C#-এ C++-এর মতো built-in copy constructor rule নেই; প্রয়োজন হলে নিজে লিখতে হয়।

```csharp
public class Point
{
    public int X { get; }
    public int Y { get; }

    public Point() : this(0, 0) { }
    public Point(int x, int y) => (X, Y) = (x, y);
    public Point(Point other) : this(other.X, other.Y) { }
}
```

## প্রশ্ন 14: Static constructor কী?

**উত্তর:**

Static constructor type প্রথমবার ব্যবহারের আগে একবার runtime দ্বারা চালানো হয়। এর access modifier বা parameter থাকে না এবং সরাসরি call করা যায় না। Static data initialize করতে ব্যবহার করা যায়।

```csharp
public class TaxSettings
{
    public static decimal DefaultRate { get; }

    static TaxSettings()
    {
        DefaultRate = 0.15m;
    }
}
```

ব্যর্থ static constructor type-টিকে unusable করতে পারে, তাই ভারী বা failure-prone কাজ না করাই ভালো।

## প্রশ্ন 15: Constructor chaining কী?

**উত্তর:**

এক constructor থেকে একই class-এর অন্য constructor call করতে `this(...)`, আর base class constructor call করতে `base(...)` ব্যবহার করা হয়। এতে duplicate initialization কমে।

```csharp
public class Manager : Employee
{
    public string Department { get; }

    public Manager(string name, string department)
        : base(name)
    {
        Department = department;
    }
}
```

## প্রশ্ন 16: Private constructor কেন ব্যবহার করা হয়?

**উত্তর:**

বাইরে থেকে সরাসরি object creation বন্ধ করতে private constructor ব্যবহার করা যায়। Factory method, Singleton বা শুধু static member-যুক্ত class-এর কিছু design-এ এটি দেখা যায়। তবে শুধু static utility হলে `static class` অধিক স্পষ্ট।

## প্রশ্ন 17: Destructor/finalizer কী?

**উত্তর:**

C# finalizer (`~ClassName`) garbage collection-এর সময় unmanaged resource cleanup-এর শেষ নিরাপত্তা হিসেবে চলতে পারে। কখন চলবে নিশ্চিত নয় এবং performance cost আছে। সাধারণ application code-এ `IDisposable`, `using` ও `SafeHandle` পছন্দ করা উচিত।

## প্রশ্ন 18: `this` keyword কী?

**উত্তর:**

`this` বর্তমান object-কে বোঝায়। Field ও parameter-এর নাম আলাদা করা, অন্য constructor call করা বা বর্তমান instance pass করতে ব্যবহৃত হয়। Static member-এ current instance নেই, তাই `this` ব্যবহার করা যায় না।

## প্রশ্ন 19: Static class ও instance class-এর পার্থক্য কী?

**উত্তর:**

Static class instantiate বা inherit করা যায় না এবং সব member static হয়। Stateless helper/extension method-এর জন্য ব্যবহার করা যায়। Instance class আলাদা state বহন করে এবং interface implement/DI করা যায়; testability দরকার হলে instance service সাধারণত ভালো।

## প্রশ্ন 20: Partial class কী?

**উত্তর:**

একই class-এর definition একাধিক file-এ ভাগ করতে `partial` ব্যবহার করা হয়; compile-এর সময় এক type হয়। Generated code ও custom code আলাদা রাখতে উপকারী। এটি খারাপভাবে বড় class লুকানোর উপায় হওয়া উচিত নয়।

## প্রশ্ন 21: Nested class কী?

**উত্তর:**

এক class-এর ভেতরে অন্য class declare করলে nested class। Helper type শুধু outer type-এর implementation detail হলে উপকারী। Nested class স্বয়ংক্রিয়ভাবে outer object-এর instance ধরে না; প্রয়োজন হলে reference দিতে হয়।

## প্রশ্ন 22: Access modifier কী কী?

**উত্তর:**

- `public`: সব জায়গা থেকে access করা যায়।
- `private`: শুধু declaring type-এর মধ্যে।
- `protected`: declaring ও derived type-এ।
- `internal`: একই assembly-তে।
- `protected internal`: একই assembly **অথবা** derived type-এ।
- `private protected`: একই assembly-এর derived type-এ।

Default হিসেবে সবচেয়ে সীমিত access দিয়ে শুরু করা ভালো।

## প্রশ্ন 23: Auto-property ও full property কী?

**উত্তর:**

Auto-property-তে compiler backing field তৈরি করে: `public string Name { get; set; }`। Validation বা custom logic দরকার হলে explicit fieldসহ full property ব্যবহার করি। Property getter-এ expensive I/O বা surprising side effect রাখা উচিত নয়।

## প্রশ্ন 24: `get`, `set` ও `init` কী?

**উত্তর:**

`get` value পড়ে, `set` object-এর lifetime-এ value বদলাতে দেয়, আর `init` শুধু initialization-এর সময় set করতে দেয়।

```csharp
public class UserProfile
{
    public required string Name { get; init; }
    public string? Phone { get; set; }
}

var user = new UserProfile { Name = "Rizve" };
```

## প্রশ্ন 25: Read-only object কীভাবে তৈরি করবেন?

**উত্তর:**

Constructor বা `init` দিয়ে initial value নিয়ে setter না দেওয়া যায়। তবে property-তে mutable list দিলে caller list বদলাতে পারে, তাই immutable collection/read-only view বা defensive copy দরকার।

```csharp
public sealed class Money
{
    public decimal Amount { get; }
    public string Currency { get; }

    public Money(decimal amount, string currency) =>
        (Amount, Currency) = (amount, currency);
}
```

## প্রশ্ন 26: Object initializer কী?

**উত্তর:**

Object তৈরির সময় accessible property set করার সংক্ষিপ্ত syntax। এটি constructor-এর পরে setter/init call করে; constructor-এর validation-এর বিকল্প নয়। Required invariant constructor-এ রাখা নিরাপদ।

## প্রশ্ন 27: `required` member কী?

**উত্তর:**

`required` compiler-কে জানায় object initialization-এর সময় member set করা আবশ্যক। এটি compile-time সাহায্য, runtime validation নয়। Deserialization বা reflection scenario-তে আলাদা validation লাগতে পারে।

## প্রশ্ন 28: Extension method কী?

**উত্তর:**

Existing type পরিবর্তন বা inherit না করে method-call syntax-এ helper যোগ করা যায়। Static class-এর static method-এর প্রথম parameter-এ `this` থাকে।

```csharp
public static class StringExtensions
{
    public static bool HasValue(this string? value) =>
        !string.IsNullOrWhiteSpace(value);
}
```

Extension method private state access করতে পারে না এবং একই নামের instance method থাকলে instance method প্রাধান্য পায়।

## প্রশ্ন 29: Operator overloading কী?

**উত্তর:**

নিজস্ব type-এর জন্য `+`, `-`, `==` ইত্যাদির behavior সংজ্ঞায়িত করা যায়। আচরণটি intuitive হতে হবে।

```csharp
public readonly record struct Money(decimal Amount)
{
    public static Money operator +(Money a, Money b) =>
        new(a.Amount + b.Amount);
}
```

অস্বাভাবিক operator behavior readability নষ্ট করে।

## প্রশ্ন 30: Method signature কী দিয়ে গঠিত?

**উত্তর:**

C# overload resolution-এর জন্য method name, type parameter count এবং parameter-এর সংখ্যা/type/modifier গুরুত্বপূর্ণ। Return type method signature-এর ভিত্তিতে overload আলাদা করতে পারে না। তাই শুধু return type বদলে দুটি overload লেখা যায় না।

---

# 3. Encapsulation ও Abstraction

## প্রশ্ন 31: Encapsulation কী?

**উত্তর:**

Data ও সংশ্লিষ্ট behavior একই unit-এ রাখা এবং object-এর state কীভাবে বদলাবে তা নিয়ন্ত্রণ করাই encapsulation। শুধু field `private` করলেই পূর্ণ encapsulation হয় না; meaningful method দিয়ে business rule রক্ষা করতে হয়।

```csharp
public class InventoryItem
{
    public int Quantity { get; private set; }

    public void Issue(int amount)
    {
        if (amount <= 0) throw new ArgumentOutOfRangeException(nameof(amount));
        if (amount > Quantity) throw new InvalidOperationException("Insufficient stock.");
        Quantity -= amount;
    }
}
```

Public setter দিলে negative stock ঢুকতে পারত। `Issue()` invariant রক্ষা করছে।

## প্রশ্ন 32: Data hiding ও encapsulation কি একই?

**উত্তর:**

সম্পর্কিত, কিন্তু একই নয়। Data hiding access modifier দিয়ে internal data লুকায়। Encapsulation আরও বিস্তৃত—data ও behavior একত্র করে valid operation-এর মাধ্যমে state নিয়ন্ত্রণ করে। Private field + এমন public setter যা যেকোনো invalid value নেয়, সেটি weak encapsulation।

## প্রশ্ন 33: Abstraction কী?

**উত্তর:**

Complex implementation detail লুকিয়ে caller-কে প্রয়োজনীয় সহজ contract দেখানো abstraction। যেমন caller `paymentService.Pay(order)` জানে; gateway authentication, retry ও network protocol জানে না। Interface, abstract class এবং পরিষ্কার public API দিয়ে abstraction প্রকাশ করা যায়।

## প্রশ্ন 34: Encapsulation ও abstraction-এর পার্থক্য কী?

**উত্তর:**

Encapsulation মূলত object-এর state ও access রক্ষা করে—**কীভাবে data নিরাপদ থাকবে**। Abstraction caller-এর কাছে প্রয়োজনীয় behavior দেখিয়ে detail লুকায়—**কী ব্যবহার করতে হবে**। একটি ভালো class একই সঙ্গে দুটোই করতে পারে।

## প্রশ্ন 35: Invariant কী?

**উত্তর:**

Object valid থাকতে যে rule সব সময় সত্য হতে হবে সেটি invariant। যেমন account balance overdraft limit-এর নিচে যাবে না, order-এর total negative হবে না। Constructor ও public method-এ rule enforce করে object-কে invalid state-এ যেতে না দেওয়াই ভালো।

## প্রশ্ন 36: Tell, Don't Ask principle কী?

**উত্তর:**

Object-এর data বাইরে এনে caller দিয়ে সিদ্ধান্ত না করিয়ে object-কে কাজটি করতে বলা।

```csharp
// দুর্বল: caller object-এর rule চালাচ্ছে
if (account.Balance >= amount)
    account.Balance -= amount;

// ভালো
account.Withdraw(amount);
```

এতে rule এক জায়গায় থাকে। তবে report/query DTO-তে data পড়া স্বাভাবিক; principle-টি অন্ধ নিয়ম নয়।

## প্রশ্ন 37: Anemic domain model কী?

**উত্তর:**

যে domain object-এ শুধু getter/setter থাকে, business behavior service-এ ছড়িয়ে থাকে তাকে anemic model বলা হয়। Complex domain-এ এতে invariant রক্ষা কঠিন হয়। Simple CRUD application-এ data-centric model অবশ্য সব সময় ভুল নয়; complexity অনুযায়ী design করতে হয়।

---

# 4. Inheritance ও Polymorphism

## প্রশ্ন 38: Inheritance কী?

**উত্তর:**

Derived class base class-এর accessible member গ্রহণ করে এবং behavior extend/override করতে পারে। এটি প্রকৃত **is-a** relationship-এ উপযোগী।

```csharp
public abstract class Employee
{
    public string Name { get; }
    protected Employee(string name) => Name = name;
    public abstract decimal CalculatePay();
}

public sealed class SalariedEmployee : Employee
{
    public decimal MonthlySalary { get; }
    public SalariedEmployee(string name, decimal salary) : base(name) =>
        MonthlySalary = salary;
    public override decimal CalculatePay() => MonthlySalary;
}
```

## প্রশ্ন 39: C# কি multiple class inheritance সমর্থন করে?

**উত্তর:**

না, একটি class সরাসরি একটিমাত্র base class inherit করতে পারে। তবে একাধিক interface implement করতে পারে। Multiple implementation inheritance-এর diamond ambiguity এড়াতে এই design। Behavior reuse-এর জন্য composition-ও ব্যবহার করা যায়।

## প্রশ্ন 40: `is-a` ও `has-a` relationship কী?

**উত্তর:**

`SalariedEmployee is an Employee`—এটি inheritance/is-a। `Car has an Engine`—এটি composition/has-a। শুধু code reuse-এর জন্য is-a না হলে inheritance ব্যবহার করা উচিত নয়; has-a হলে composition ভালো।

## প্রশ্ন 41: Polymorphism কী?

**উত্তর:**

একই contract/reference দিয়ে বিভিন্ন concrete object-এর ভিন্ন behavior চালাতে পারাই polymorphism।

```csharp
public interface INotificationSender
{
    Task SendAsync(string message);
}

public class EmailSender : INotificationSender
{
    public Task SendAsync(string message) => Task.CompletedTask;
}

public class SmsSender : INotificationSender
{
    public Task SendAsync(string message) => Task.CompletedTask;
}
```

Caller `INotificationSender` ব্যবহার করলে কোন sender চলছে তা না জেনেও কাজ করতে পারে।

## প্রশ্ন 42: Compile-time ও runtime polymorphism কী?

**উত্তর:**

Method/operator overloading-কে সাধারণত compile-time polymorphism বলা হয়; compiler parameter দেখে method নির্বাচন করে। Method overriding/interface implementation runtime polymorphism; runtime object-এর actual type অনুযায়ী implementation চলে।

## প্রশ্ন 43: Method overloading কী?

**উত্তর:**

একই scope-এ একই নামের method, কিন্তু ভিন্ন parameter signature থাকলে overloading।

```csharp
public decimal Calculate(decimal price) => price;
public decimal Calculate(decimal price, decimal discount) => price - discount;
```

শুধু optional parameter দিয়ে অতিরিক্ত ambiguous overload তৈরি না করে API স্পষ্ট রাখতে হবে।

## প্রশ্ন 44: Method overriding কী?

**উত্তর:**

Base class-এর `virtual` বা `abstract` member derived class-এ `override` দিয়ে নতুন implementation করা। Base reference দিয়ে call করলেও runtime derived implementation চালায়।

```csharp
public class Document
{
    public virtual string Export() => "Plain document";
}

public class PdfDocument : Document
{
    public override string Export() => "PDF document";
}

Document document = new PdfDocument();
Console.WriteLine(document.Export()); // PDF document
```

## প্রশ্ন 45: `virtual`, `override` ও `abstract` কী?

**উত্তর:**

`virtual` base implementation দেয় কিন্তু override-এর অনুমতি রাখে। `abstract` implementation ছাড়া derived class-কে implement করতে বাধ্য করে। `override` inherited virtual/abstract member-এর নতুন implementation। Abstract member শুধু abstract class-এ থাকতে পারে।

## প্রশ্ন 46: Method hiding এবং overriding-এর পার্থক্য কী?

**উত্তর:**

`new` দিয়ে base member hide করলে compile-time reference type অনুযায়ী method নির্বাচিত হয়। `override` করলে runtime object type অনুযায়ী হয়।

```csharp
public class Base
{
    public virtual void A() => Console.WriteLine("Base A");
    public void B() => Console.WriteLine("Base B");
}

public class Child : Base
{
    public override void A() => Console.WriteLine("Child A");
    public new void B() => Console.WriteLine("Child B");
}

Base value = new Child();
value.A(); // Child A
value.B(); // Base B
```

সাধারণত hiding বিভ্রান্তিকর; ইচ্ছাকৃত না হলে এড়িয়ে চলা ভালো।

## প্রশ্ন 47: `sealed` class ও sealed override কী?

**উত্তর:**

`sealed class` inherit করা যায় না। `sealed override` method-টিকে পরবর্তী derived class-এ আর override করতে দেয় না। Security/invariant, value-like type বা design intent স্পষ্ট করতে ব্যবহার হতে পারে; ভবিষ্যৎ extension অকারণে বন্ধ করা উচিত নয়।

## প্রশ্ন 48: Base class constructor কি inherit হয়?

**উত্তর:**

না। Derived constructor `base(...)` দিয়ে accessible base constructor call করে। Object creation-এ আগে base অংশ initialize হয়, তারপর derived অংশ। Base-এর parameterless constructor না থাকলে derived constructor-কে স্পষ্টভাবে base constructor call করতে হয়।

## প্রশ্ন 49: `protected` কখন ব্যবহার করবেন?

**উত্তর:**

Derived class-এর extension point হিসেবে member দিতে `protected` ব্যবহার করা যায়। তবে বেশি protected state base implementation-এর সঙ্গে derived class-কে tightly coupled করে। Protected field-এর বদলে protected method/property দিয়ে invariant রক্ষা করা ভালো।

## প্রশ্ন 50: Upcasting ও downcasting কী?

**উত্তর:**

Derived object-কে base/interface reference-এ নেওয়া upcasting; এটি implicit ও safe। Base reference থেকে derived type-এ নেওয়া downcasting; runtime-এ ব্যর্থ হতে পারে।

```csharp
Employee employee = new SalariedEmployee("Asha", 50000m); // upcast

if (employee is SalariedEmployee salaried)                // safe pattern
    Console.WriteLine(salaried.MonthlySalary);
```

বারবার downcast প্রয়োজন হলে abstraction দুর্বল হওয়ার সম্ভাবনা আছে।

## প্রশ্ন 51: `is` ও `as` operator কী?

**উত্তর:**

`is` type test ও pattern matching করে। `as` compatible reference/nullable type-এ cast করে; ব্যর্থ হলে exception না দিয়ে null দেয়। Modern C#-এ `is Type variable` সাধারণত পরিষ্কার। Value type-এর non-nullable cast-এ `as` ব্যবহার করা যায় না।

## প্রশ্ন 52: Covariance ও contravariance সহজভাবে কী?

**উত্তর:**

Covariance (`out`) আরও derived output type-কে base output হিসেবে ব্যবহার করতে দেয়; যেমন `IEnumerable<string>`-কে `IEnumerable<object>`। Contravariance (`in`) base input গ্রহণকারীকে derived input-এর জায়গায় ব্যবহার করতে পারে; যেমন `IComparer<object>` নির্দিষ্ট ক্ষেত্রে `IComparer<string>` হিসেবে। এটি generic interface/delegate-এর type safety বজায় রেখে flexibility দেয়।

## প্রশ্ন 53: Composition over inheritance বলতে কী বোঝায়?

**উত্তর:**

Behavior reuse-এর জন্য deep inheritance hierarchy না বানিয়ে ছোট object compose করা অনেক সময় ভালো।

```csharp
public class Car
{
    private readonly IEngine _engine;
    public Car(IEngine engine) => _engine = engine;
    public void Start() => _engine.Start();
}
```

Engine পরিবর্তন/test করা সহজ। তবে প্রকৃত stable is-a relation ও substitutability থাকলে inheritance যথার্থ।

---

# 5. Interface ও Abstract Class

## প্রশ্ন 54: Interface কী?

**উত্তর:**

Interface একটি capability/contract প্রকাশ করে—implementation ব্যবহারকারীকে concrete class না জানলেও চলে। একটি class একাধিক interface implement করতে পারে। Modern C# interface default implementation রাখতে পারে, তবে shared mutable instance state রাখে না।

```csharp
public interface IPrintable
{
    void Print();
}
```

## প্রশ্ন 55: Abstract class কী?

**উত্তর:**

Abstract class instantiate করা যায় না। এটি abstract member-এর পাশাপাশি field, constructor এবং implemented member রাখতে পারে। একই family-র type-এর common state ও behavior share করতে উপযোগী।

## প্রশ্ন 56: Interface ও abstract class-এর পার্থক্য কী?

**উত্তর:**

Interface capability/contract এবং multiple implementation-এর জন্য ভালো। Abstract class closely related type-এর shared state, constructor ও common implementation দেয়। একটি class একটিমাত্র class inherit কিন্তু একাধিক interface implement করতে পারে। “Can do” হলে interface, “is a base family with shared implementation” হলে abstract class ভাবা যায়।

## প্রশ্ন 57: কখন interface ব্যবহার করবেন?

**উত্তর:**

যখন multiple implementation, DI, test double, plugin boundary বা unrelated type-এ একই capability দরকার। যেমন `IPaymentGateway`, `IClock`, `IFileStorage`। প্রতিটি class-এর জন্য অকারণে `IClassName` বানালে abstraction-এর value থাকে না।

## প্রশ্ন 58: কখন abstract class ব্যবহার করবেন?

**উত্তর:**

Derived type-গুলোর common invariant, protected extension point, constructor ও behavior থাকলে abstract class উপযোগী। যেমন বিভিন্ন report-এর common validation/export flow, কিন্তু data-building step আলাদা।

## প্রশ্ন 59: Interface-এ method implement করা যায় কি?

**উত্তর:**

Modern C#-এ default interface member implementation সম্ভব। এটি interface evolution-এ সহায়ক, কিন্তু class-এর shared stateful logic-এর সাধারণ replacement নয়। Implementing class নিজের implementation দিলে সেটিই ব্যবহৃত হয়। Version/runtime compatibility বিবেচনা করতে হয়।

## প্রশ্ন 60: Explicit interface implementation কী?

**উত্তর:**

Interface member class-এর public API-তে সরাসরি না দেখিয়ে শুধু interface reference দিয়ে ব্যবহার করতে চাইলে explicit implementation করি। দুই interface-এ একই member name কিন্তু আলাদা অর্থ থাকলেও উপকারী।

```csharp
public interface IPrinter { void Execute(); }
public interface IScanner { void Execute(); }

public class Device : IPrinter, IScanner
{
    void IPrinter.Execute() => Console.WriteLine("Printing");
    void IScanner.Execute() => Console.WriteLine("Scanning");
}
```

## প্রশ্ন 61: Marker interface কী?

**উত্তর:**

কোনো member ছাড়া শুধু type-কে চিহ্নিত করা interface-কে marker interface বলে। কিছু framework/policy-তে ব্যবহৃত হলেও attribute অনেক ক্ষেত্রে বেশি স্পষ্ট ও metadata বহনে সক্ষম। Behavior contract না থাকলে বিকল্প বিবেচনা করা উচিত।

## প্রশ্ন 62: Interface Segregation কেন গুরুত্বপূর্ণ?

**উত্তর:**

বড় interface implementer-কে অপ্রয়োজনীয় method-এর ওপর নির্ভর করতে বাধ্য করে। ছোট client-specific interface করলে dependency পরিষ্কার ও test সহজ হয়।

```csharp
public interface IReadable<T> { T Get(int id); }
public interface IWritable<T> { void Save(T item); }
```

Read-only service-কে `Save` implement করতে হচ্ছে না।

## প্রশ্ন 63: Abstract method ও virtual method-এর পার্থক্য কী?

**উত্তর:**

Abstract method-এর base implementation নেই এবং concrete derived class-কে implement করতেই হয়। Virtual method-এর default implementation থাকে; derived class চাইলে override করে। Mandatory variation হলে abstract, sensible default থাকলে virtual।

## প্রশ্ন 64: একটি abstract class কি interface implement করতে পারে?

**উত্তর:**

হ্যাঁ। Abstract class interface-এর কিছু/all member implement করতে পারে অথবা implementation derived class-এর জন্য abstract রেখে দিতে পারে। এতে common flow base class-এ এবং variation derived class-এ রাখা যায়।

## প্রশ্ন 65: Interface reference কেন concrete reference-এর চেয়ে উপকারী?

**উত্তর:**

Caller কেবল প্রয়োজনীয় contract জানে, ফলে implementation বদলানো, mock/fake দেওয়া ও dependency direction নিয়ন্ত্রণ সহজ হয়। তবে concrete type সত্যিই স্থিতিশীল এবং কোনো alternative/test boundary নেই হলে interface বাধ্যতামূলক নয়।

---

# 6. C# Type System ও Object Behavior

## প্রশ্ন 66: Value type ও reference type-এর পার্থক্য কী?

**উত্তর:**

Value type variable value ধারণ করে এবং assignment-এ value copy হয়। `struct`, `enum`, `int`, `bool` value type। Reference type variable object-এর reference ধারণ করে; `class`, `array`, `delegate`, `string` reference type।

```csharp
int a = 10;
int b = a;
b = 20; // a এখনো 10

var p1 = new Person { Name = "A" };
var p2 = p1;
p2.Name = "B"; // p1.Name-ও B, কারণ একই object
```

শুধু “value type stack-এ, reference type heap-এ” বলা নির্ভুল নয়; storage execution context ও runtime optimization-এর ওপর নির্ভর করতে পারে।

## প্রশ্ন 67: Class ও struct-এর পার্থক্য কী?

**উত্তর:**

Class reference type, inheritance সমর্থন করে এবং null হতে পারে। Struct value type, copy-by-value এবং অন্য class/struct inherit করতে পারে না, তবে interface implement করতে পারে। ছোট, immutable, value-like data—যেমন coordinate—struct হতে পারে। বড় mutable struct এড়ানো ভালো।

## প্রশ্ন 68: Record কী?

**উত্তর:**

Record data-centric type, যা default value-based equality, concise syntax ও non-destructive mutation (`with`) দেয়।

```csharp
public record Address(string City, string Country);

var first = new Address("Dhaka", "Bangladesh");
var second = first with { City = "Chattogram" };
```

Entity-তে identity গুরুত্বপূর্ণ হলে class; value object/DTO-তে record ভালো হতে পারে। Record class নিজে deep immutable নয়—mutable member থাকলে সতর্ক হতে হয়।

## প্রশ্ন 69: `record class` ও `record struct` কী?

**উত্তর:**

`record class` reference type এবং `record struct` value type। দুটোই record-এর value-oriented সুবিধা দেয়, কিন্তু copy/null/inheritance behavior তাদের class/struct nature অনুযায়ী। বড় data-তে record struct copy cost বিবেচনা করতে হয়।

## প্রশ্ন 70: Boxing ও unboxing কী?

**উত্তর:**

Value type-কে `object` বা compatible interface-এ রূপান্তরে value heap object-এ wrap হলে boxing। সেখান থেকে original value type বের করা unboxing। ভুল type-এ unbox করলে exception হয়। Generic collection, যেমন `List<int>`, পুরোনো `ArrayList`-এর boxing এড়ায়।

## প্রশ্ন 71: `object`, `dynamic` ও `var`-এর পার্থক্য কী?

**উত্তর:**

`object` সব type-এর base type; member ব্যবহার করতে compile-time cast লাগতে পারে। `dynamic` member binding runtime-এ করে, ভুল হলে runtime exception। `var` compiler-inferred static type—type safety হারায় না। `var` ও `dynamic` এক জিনিস নয়।

## প্রশ্ন 72: `Equals()` ও `==`-এর পার্থক্য কী?

**উত্তর:**

Behavior type-এর implementation-এর ওপর নির্ভর করে। সাধারণ class-এর default `Equals`/`==` reference identity তুলনা করে; string ও record value equality দেয়। Custom equality করলে `Equals`, `GetHashCode` এবং প্রয়োজন হলে `==`/`!=` consistent রাখতে হয়।

## প্রশ্ন 73: `GetHashCode()` কেন গুরুত্বপূর্ণ?

**উত্তর:**

`Dictionary` ও `HashSet` bucket নির্বাচন করতে hash code ব্যবহার করে। দুটি object `Equals`-এ equal হলে তাদের hash code অবশ্যই সমান হতে হবে। Hash-based collection-এ key ঢোকানোর পরে equality-তে ব্যবহৃত mutable field বদলালে item খুঁজে পাওয়া কঠিন হতে পারে।

## প্রশ্ন 74: Shallow copy ও deep copy কী?

**উত্তর:**

Shallow copy outer object copy করলেও nested reference একই object-কে point করে। Deep copy nested object-ও স্বাধীনভাবে copy করে।

```csharp
public class Order
{
    public List<string> Items { get; init; } = new();

    public Order DeepCopy() => new()
    {
        Items = new List<string>(Items)
    };
}
```

Serialization দিয়ে blind deep copy ধীর ও behavior-sensitive হতে পারে; explicit copy intent পরিষ্কার।

## প্রশ্ন 75: String কেন immutable?

**উত্তর:**

String তৈরির পরে content বদলায় না; operation নতুন string দেয়। এতে sharing/interning, hashing, security ও thread-safe reading সহজ হয়। Loop-এ অনেক concatenation হলে `StringBuilder` ব্যবহার করা যায়।

## প্রশ্ন 76: `const`, `readonly` ও `static readonly` কী?

**উত্তর:**

`const` compile-time constant এবং implicit static। `readonly` field declaration বা instance constructor-এ set হয়; প্রতি object-এ আলাদা হতে পারে। `static readonly` type initialization-এ runtime value নিতে পারে এবং type-জুড়ে এক instance থাকে। Public library-তে পরিবর্তনযোগ্য constant-এর জন্য public `const` versioning সমস্যা করতে পারে।

## প্রশ্ন 77: Nullable value ও nullable reference type কী?

**উত্তর:**

`int?` হলো `Nullable<int>`—value না থাকাও প্রকাশ করে। Nullable reference annotation-এ `string?` null অনুমোদিত এবং `string` non-null intent দেখায়; compiler warning দেয়। এটি runtime null check স্বয়ংক্রিয়ভাবে করে না।

## প্রশ্ন 78: Pattern matching কীভাবে OOP-তে সাহায্য করে?

**উত্তর:**

`is`, `switch` pattern দিয়ে type/property অনুযায়ী পরিষ্কার branching করা যায়। তবে নতুন subtype যোগ হলেই সব switch বদলাতে হলে polymorphic method ভালো হতে পারে। Closed set ও data-oriented transformation-এ pattern matching যথার্থ।

```csharp
decimal GetDiscount(Customer customer) => customer switch
{
    { IsVip: true } => 0.20m,
    { YearsActive: >= 5 } => 0.10m,
    _ => 0m
};
```

---

# 7. Association, Aggregation ও Composition

## প্রশ্ন 79: Association কী?

**উত্তর:**

দুটি independent object একে অন্যের সঙ্গে কাজ করলে association। যেমন Doctor ও Patient-এর appointment relationship। একে অপরের lifecycle owner হওয়া বাধ্যতামূলক নয়। One-to-one, one-to-many বা many-to-many হতে পারে।

## প্রশ্ন 80: Aggregation কী?

**উত্তর:**

Aggregation দুর্বল whole-part relationship। Whole না থাকলেও part স্বাধীনভাবে থাকতে পারে। যেমন `Team`-এ `Player` আছে; team ভেঙে গেলেও player থাকতে পারে। Code-এ reference/collection দেখে aggregation বনাম association সব সময় নিশ্চিত হয় না; lifecycle semantics গুরুত্বপূর্ণ।

## প্রশ্ন 81: Composition কী?

**উত্তর:**

Composition শক্ত whole-part ownership; part-এর lifecycle whole-এর সঙ্গে ঘনিষ্ঠ। যেমন `Order` তার `OrderLine` own করে—order ছাড়া line-এর business অর্থ নেই।

```csharp
public class Order
{
    private readonly List<OrderLine> _lines = new();
    public IReadOnlyCollection<OrderLine> Lines => _lines.AsReadOnly();

    public void AddProduct(Product product, int quantity)
    {
        _lines.Add(new OrderLine(product.Id, quantity, product.Price));
    }
}
```

## প্রশ্ন 82: Association, aggregation ও composition-এর মূল পার্থক্য কী?

**উত্তর:**

Association শুধু collaboration। Aggregation-এ whole-part সম্পর্ক আছে কিন্তু part স্বাধীন। Composition-এ whole part-এর lifecycle ও ownership নিয়ন্ত্রণ করে। Interview-এ UML diamond মুখস্থের পাশাপাশি lifecycle example বলবেন।

## প্রশ্ন 83: Dependency relationship কী?

**উত্তর:**

এক type সাময়িকভাবে অন্য type ব্যবহার করলে dependency। Method parameter/local variable হিসেবে service ব্যবহার উদাহরণ। Association সাধারণত দীর্ঘমেয়াদি field reference; dependency আরও ক্ষণস্থায়ী হতে পারে।

## প্রশ্ন 84: Inheritance-এর বদলে composition কেন পছন্দ করা হয়?

**উত্তর:**

Composition runtime-এ behavior বদলানো, ছোট component test করা এবং deep hierarchy এড়ানো সহজ করে। Inheritance base implementation change-এর সঙ্গে derived class-কে tightly couple করতে পারে। তবে genuine stable is-a relation ও shared invariant থাকলে inheritance এখনও ভালো tool।

---

# 8. SOLID ও ভালো Object Design

## প্রশ্ন 85: SOLID কী?

**উত্তর:**

SOLID পাঁচটি object-design guideline:

- Single Responsibility Principle
- Open/Closed Principle
- Liskov Substitution Principle
- Interface Segregation Principle
- Dependency Inversion Principle

লক্ষ্য maintainability ও change isolation; প্রতিটি ছোট program-এ অনেক layer/interface বানানো নয়।

## প্রশ্ন 86: Single Responsibility Principle (SRP) কী?

**উত্তর:**

একটি class-এর পরিবর্তনের একটি সুসংগত কারণ থাকা উচিত। Invoice calculation, database save ও email পাঠানো এক class-এ থাকলে তিন ভিন্ন stakeholder/reason-এ বদলাবে। `InvoiceCalculator`, repository ও notifier আলাদা করলে দায়িত্ব পরিষ্কার হয়। SRP মানে “এক class-এ এক method” নয়।

## প্রশ্ন 87: Open/Closed Principle (OCP) কী?

**উত্তর:**

Software entity extension-এর জন্য open, existing tested code modification-এর জন্য closed হওয়া উচিত।

```csharp
public interface IDiscountPolicy
{
    decimal Calculate(Order order);
}

public class VipDiscount : IDiscountPolicy
{
    public decimal Calculate(Order order) => order.Total * 0.10m;
}
```

নতুন policy যোগ করতে giant `if/else` বদলানোর বদলে নতুন implementation যোগ করা যায়। তবে সম্ভাব্য প্রতিটি ভবিষ্যৎ change আগেই abstract করা overengineering।

## প্রশ্ন 88: Liskov Substitution Principle (LSP) কী?

**উত্তর:**

Derived type-কে base type-এর জায়গায় বসালে program-এর প্রত্যাশিত correctness নষ্ট হওয়া যাবে না। Derived class base precondition শক্ত, postcondition দুর্বল বা valid operation অকারণে unsupported করতে পারবে না। Classic সমস্যা: `Square : Rectangle`, যেখানে width আলাদা বদলানোর expectation ভেঙে যায়। আলাদা shape abstraction ভালো হতে পারে।

## প্রশ্ন 89: Interface Segregation Principle (ISP) কী?

**উত্তর:**

Client-কে তার প্রয়োজন নেই এমন method-এর ওপর নির্ভর করতে বাধ্য করা উচিত নয়। `IWorker`-এ `Work`, `Eat`, `Sleep` থাকলে robot অপ্রয়োজনীয় method পায়। `IWorkable` ও প্রয়োজনমতো অন্য interface ভাগ করা ভালো।

## প্রশ্ন 90: Dependency Inversion Principle (DIP) কী?

**উত্তর:**

High-level business policy low-level detail-এর ওপর সরাসরি নির্ভর করবে না; দুটোই abstraction-এর ওপর নির্ভর করবে।

```csharp
public class CheckoutService
{
    private readonly IPaymentGateway _gateway;
    public CheckoutService(IPaymentGateway gateway) => _gateway = gateway;
}
```

`CheckoutService` নিজে `BkashGateway` বানাচ্ছে না। Business logic stable থাকে, gateway বদলানো যায়।

## প্রশ্ন 91: Dependency Inversion ও Dependency Injection কি একই?

**উত্তর:**

না। DIP একটি design principle—dependency abstraction-এর দিকে যাবে। DI dependency object বাইরে থেকে দেওয়ার technique। Constructor injection ব্যবহার করলেই design ভালো হবে না; ভুল abstraction inject করলেও DIP-এর উদ্দেশ্য পূরণ নাও হতে পারে।

## প্রশ্ন 92: DRY কী?

**উত্তর:**

Don't Repeat Yourself—একই knowledge/business rule একাধিক জায়গায় না রাখা। দেখতে একই code হলেও পরিবর্তনের কারণ আলাদা হলে জোর করে abstraction করা উচিত নয়। ভুল abstraction অনেক সময় সামান্য duplication-এর চেয়ে ক্ষতিকর।

## প্রশ্ন 93: KISS কী?

**উত্তর:**

Keep It Simple—প্রয়োজন পূরণ করে এমন সবচেয়ে সহজ পরিষ্কার design বেছে নেওয়া। ভবিষ্যতের অনুমানভিত্তিক complexity, অতিরিক্ত layer ও clever code এড়ানো। Simple মানে careless নয়; security ও correctness বাদ দেওয়া নয়।

## প্রশ্ন 94: YAGNI কী?

**উত্তর:**

You Aren't Gonna Need It—বর্তমানে প্রয়োজন নেই এমন speculative feature/extension তৈরি না করা। প্রয়োজন এলে refactor করা যায় এমন পরিষ্কার design রাখি, কিন্তু সব সম্ভাব্য future case আগেই build করি না।

## প্রশ্ন 95: Law of Demeter কী?

**উত্তর:**

এক object যেন তার সরাসরি collaborator-এর সঙ্গে কথা বলে, collaborator-এর ভেতরের object chain ঘেঁটে না যায়। `order.Customer.Address.Country.Code`-এর ওপর business service নির্ভর করলে coupling বাড়ে। `order.GetShippingRegion()`-এর মতো meaningful behavior উপকারী হতে পারে। প্রতিটি property chain স্বয়ংক্রিয়ভাবে ভুল নয়, বিশেষ করে read model-এ।

## প্রশ্ন 96: God object কী?

**উত্তর:**

অত্যধিক দায়িত্ব, data ও dependency এক class-এ জমা হলে God object। এটি পরিবর্তন, testing ও বোঝা কঠিন করে। Use case, cohesive service, policy ও domain object-এ দায়িত্ব ভাগ করে incremental refactor করতে হয়।

## প্রশ্ন 97: Primitive obsession কী?

**উত্তর:**

Domain concept-এর জন্য সর্বত্র `string`, `decimal`, `int` ব্যবহার করে rule ছড়িয়ে দেওয়াকে primitive obsession বলে। `EmailAddress`, `Money`, `ProductCode` value object validation ও meaning এক জায়গায় রাখতে পারে। খুব সাধারণ data-তে অকারণ wrapper না বানানোও জরুরি।

## প্রশ্ন 98: Favor object behavior over public setters কেন?

**উত্তর:**

`order.Status = "Paid"` যেকোনো invalid transition অনুমতি দিতে পারে। `order.MarkAsPaid(paymentId)` method current state, amount ও audit rule যাচাই করে meaningful operation প্রকাশ করে। এতে invariant এক জায়গায় থাকে।

## প্রশ্ন 99: Rich domain model কখন ব্যবহার করবেন?

**উত্তর:**

Complex business rule, lifecycle, calculation ও invariant থাকলে behavior-rich entity/value object উপকারী। শুধুমাত্র data-entry CRUD/reporting system-এ অতিরিক্ত domain layer প্রয়োজন নাও হতে পারে। Domain complexity অনুযায়ী pattern নির্বাচন করতে হয়।

## প্রশ্ন 100: Clean code-এর OOP-সম্পর্কিত লক্ষণ কী?

**উত্তর:**

অর্থপূর্ণ নাম, ছোট cohesive class, স্পষ্ট responsibility, controlled state, কম dependency, predictable method, focused interface এবং testable business rule। শুধু method ছোট বা design pattern বেশি হলেই clean code হয় না; code সহজে বোঝা ও নিরাপদে বদলানো যায় কি না সেটি আসল।

---

# 9. Generics, Delegate, Event ও Lambda

## প্রশ্ন 101: Generics কী?

**উত্তর:**

Type-safe reusable class/method তৈরিতে generic type parameter ব্যবহার করা হয়। একই logic বিভিন্ন type-এ চলে, cast ও boxing কমে।

```csharp
public class Result<T>
{
    public bool IsSuccess { get; init; }
    public T? Value { get; init; }
    public string? Error { get; init; }
}
```

`Result<Product>` ও `Result<Order>` একই pattern type safety-সহ ব্যবহার করতে পারে।

## প্রশ্ন 102: Generic constraint কী?

**উত্তর:**

Type parameter কী capability/type হতে পারবে তা `where` constraint নির্ধারণ করে।

```csharp
public static T Create<T>() where T : class, new()
{
    return new T();
}
```

`class`, `struct`, `notnull`, `unmanaged`, base class, interface ও `new()` constraint আছে। প্রয়োজন ছাড়া constraint না দিলে API flexible থাকে।

## প্রশ্ন 103: Generic collection non-generic collection-এর চেয়ে ভালো কেন?

**উত্তর:**

`List<int>` compile-time type safety দেয় এবং value type boxing এড়ায়। পুরোনো `ArrayList`-এ object থাকায় runtime cast error ও allocation হতে পারে। তাই modern code-এ generic collection পছন্দ করা হয়।

## প্রশ্ন 104: Delegate কী?

**উত্তর:**

Delegate হলো type-safe method reference। নির্দিষ্ট signature-এর method variable-এ রাখা, parameter হিসেবে পাঠানো বা callback হিসেবে চালানো যায়।

```csharp
public delegate decimal PriceRule(decimal price);

static decimal TenPercentOff(decimal price) => price * 0.90m;

PriceRule rule = TenPercentOff;
Console.WriteLine(rule(100m)); // 90
```

## প্রশ্ন 105: `Action`, `Func` ও `Predicate` কী?

**উত্তর:**

এগুলো built-in generic delegate। `Action` value return করে না; `Func` শেষ generic parameter-এর type return করে; `Predicate<T>` একটি `T` নিয়ে `bool` ফেরায়।

```csharp
Action<string> log = message => Console.WriteLine(message);
Func<int, int, int> add = (a, b) => a + b;
Predicate<int> isEven = number => number % 2 == 0;
```

## প্রশ্ন 106: Multicast delegate কী?

**উত্তর:**

এক delegate-এ একাধিক method যোগ করা যায় এবং invocation-এ ক্রমানুসারে চলে। Return value থাকলে direct call-এ শেষ handler-এর result পাওয়া যায়; exception হলে পরের handler নাও চলতে পারে। তাই result/exception-sensitive flow-এ invocation list সচেতনভাবে handle করতে হয়।

## প্রশ্ন 107: Event কী?

**উত্তর:**

Event publisher-subscriber notification model দেয় এবং delegate-এর ওপর তৈরি। বাইরে থেকে subscriber handler add/remove করতে পারে, কিন্তু event raise করতে পারে না।

```csharp
public class Order
{
    public event EventHandler? Confirmed;

    public void Confirm()
    {
        // state change ও validation
        Confirmed?.Invoke(this, EventArgs.Empty);
    }
}
```

Long-lived publisher থেকে unsubscribe না করলে subscriber memory-তে আটকে থাকতে পারে।

## প্রশ্ন 108: Delegate ও event-এর পার্থক্য কী?

**উত্তর:**

Delegate variable caller assign, replace ও invoke করতে পারে। Event বাইরে শুধু subscribe/unsubscribe করতে দেয়; declaring type-ই raise করে। Notification প্রকাশের জন্য event safer encapsulation দেয়।

## প্রশ্ন 109: Lambda expression কী?

**উত্তর:**

Lambda হলো concise anonymous function, যেমন `x => x * 2`। LINQ, callback ও event handler-এ ব্যবহৃত হয়। বড় multi-step business logic lambda-তে গুঁজে না দিয়ে named method দিলে readability ও testing বাড়ে।

## প্রশ্ন 110: Closure কী?

**উত্তর:**

Lambda যখন তার বাইরের local variable capture করে, তখন closure তৈরি হয়। Captured variable-এর lifetime বাড়তে পারে এবং loop/concurrency-তে surprising result হতে পারে।

```csharp
int factor = 2;
Func<int, int> multiply = value => value * factor;
factor = 3;
Console.WriteLine(multiply(5)); // 15; variable capture হয়েছে
```

---

# 10. Exception, Resource ও Dependency Management

## প্রশ্ন 111: Exception handling-এর OOP সুবিধা কী?

**উত্তর:**

Exception type error category ও context encapsulate করে এবং call stack দিয়ে propagate হতে পারে। Caller যেটি অর্থপূর্ণভাবে handle করতে পারে সেটি catch করে। Business validation-এর expected outcome সব সময় exception হওয়া দরকার নেই; result type-ও ব্যবহার করা যায়।

## প্রশ্ন 112: Custom exception কখন লিখবেন?

**উত্তর:**

Caller যদি নির্দিষ্ট domain/application failure আলাদাভাবে handle করতে পারে তখন custom exception যুক্তিযুক্ত—যেমন `InsufficientStockException`। শুধু message বদলাতে প্রতিটি error-এর class বানানোর দরকার নেই। Standard exception যথার্থ হলে সেটিই ব্যবহার করি।

```csharp
public sealed class InsufficientStockException : Exception
{
    public InsufficientStockException(int available, int requested)
        : base($"Available {available}, requested {requested}.") { }
}
```

## প্রশ্ন 113: `throw;` ও `throw ex;`-এর পার্থক্য কী?

**উত্তর:**

Catch-এর মধ্যে `throw;` original stack trace বজায় রেখে rethrow করে। `throw ex;` stack trace reset করে diagnosis কঠিন করতে পারে। নতুন contextual exception wrap করলে original exception-কে `innerException` হিসেবে দিতে হয়।

## প্রশ্ন 114: `finally` কী কাজে লাগে?

**উত্তর:**

Exception হোক বা না হোক cleanup চালানোর জন্য `finally`। তবে disposable resource-এর জন্য `using` সাধারণত পরিষ্কার। Process crash-এর মতো পরিস্থিতিতে finally চলবেই—এমন absolute guarantee নেই।

## প্রশ্ন 115: `IDisposable` ও `using` কী?

**উত্তর:**

File handle, stream, database connection ইত্যাদি resource deterministicভাবে ছাড়তে `IDisposable.Dispose()` ব্যবহার হয়। `using` scope শেষে exception হলেও dispose নিশ্চিত করার syntax।

```csharp
using var stream = File.OpenRead("data.txt");
// stream ব্যবহার
```

নিজের class disposable dependency own করলে dispose করা দরকার; DI container-owned service নিজে dispose করা উচিত নয়।

## প্রশ্ন 116: Finalizer ও Dispose pattern-এর পার্থক্য কী?

**উত্তর:**

Dispose caller-এর মাধ্যমে deterministic cleanup; finalizer GC-এর মাধ্যমে অনির্দিষ্ট সময়ে fallback cleanup। সরাসরি unmanaged resource own না করলে finalizer দরকার হয় না। SafeHandle ব্যবহার preferred। Full dispose pattern inheritance ও unmanaged ownership থাকলে প্রয়োজন।

## প্রশ্ন 117: Dependency Injection কী?

**উত্তর:**

Class নিজের dependency বানানোর বদলে বাইরে থেকে নেয়। Constructor injection required dependency স্পষ্ট ও object-কে valid রাখে। Property injection optional dependency-তে হতে পারে, তবে null/partial state risk আছে। Method injection operation-specific dependency-তে কাজে লাগে।

## প্রশ্ন 118: Service Locator কেন anti-pattern ধরা হয়?

**উত্তর:**

Class constructor-এ dependency না দেখিয়ে global container থেকে runtime-এ service খুঁজলে hidden dependency ও runtime failure বাড়ে। Test setup ও code বোঝা কঠিন হয়। Composition root-এ dependency resolve করে constructor-এ দেওয়া পরিষ্কার।

## প্রশ্ন 119: Transient, Scoped ও Singleton lifetime কী?

**উত্তর:**

Transient প্রতিবার resolve-এ নতুন instance। Scoped একটি scope—ASP.NET Core-এ সাধারণত request—জুড়ে একই instance। Singleton application lifetime-এ এক instance। Singleton thread-safe হতে হবে এবং scoped service সরাসরি capture করা যাবে না; এটিকে captive dependency problem বলে।

## প্রশ্ন 120: Constructor-এ dependency বেশি হলে কী বোঝায়?

**উত্তর:**

Class-এর দায়িত্ব বেশি বা abstraction ভুলভাবে ভাগ হয়েছে—এমন design smell হতে পারে। Related responsibility/use case আলাদা করা, facade-এর আড়ালে লুকানো নয় বরং cohesion বিশ্লেষণ করা দরকার। তবে orchestration service-এ কিছু dependency স্বাভাবিক।

## প্রশ্ন 121: Mock, stub ও fake কী?

**উত্তর:**

Stub predetermined data দেয়। Mock interaction/কল হয়েছে কি না verify করে। Fake হালকা কিন্তু working implementation, যেমন in-memory repository। আচরণ যাচাইয়ের প্রয়োজন অনুযায়ী test double বাছি; implementation detail অতিরিক্ত mock করলে test brittle হয়।

## প্রশ্ন 122: Testable OOP code কেমন?

**উত্তর:**

Explicit dependency, deterministic behavior, controlled side effect, ছোট public contract ও business rule infrastructure থেকে আলাদা থাকে। `DateTime.Now`, static global state বা সরাসরি file/network call লুকিয়ে থাকলে test কঠিন; `IClock` বা suitable abstraction দেওয়া যায় যখন বাস্তব প্রয়োজন আছে।

---

# 11. Design Pattern

## প্রশ্ন 123: Design pattern কী?

**উত্তর:**

বারবার দেখা design problem-এর পরিচিত solution template। এটি copy-paste code বা বাধ্যতামূলক architecture নয়। Problem, trade-off ও context বুঝে pattern ব্যবহার করতে হয়; pattern-এর নাম জানাই design skill নয়।

## প্রশ্ন 124: Factory pattern কী?

**উত্তর:**

Object creation complex বা type নির্বাচন runtime input-এর ওপর নির্ভর করলে factory creation logic encapsulate করে।

```csharp
public interface IReportExporter { byte[] Export(); }

public static class ExporterFactory
{
    public static IReportExporter Create(string format) => format.ToLowerInvariant() switch
    {
        "pdf" => new PdfExporter(),
        "excel" => new ExcelExporter(),
        _ => throw new NotSupportedException($"Format '{format}' is not supported.")
    };
}
```

অনেক type/DI থাকলে dictionary বা container registration ব্যবহার করা যায়।

## প্রশ্ন 125: Singleton pattern কী?

**উত্তর:**

এক type-এর এক instance ও global access নিশ্চিত করার pattern। Configuration cache-এর মতো কিছু ক্ষেত্রে ব্যবহার হলেও global mutable state, hidden dependency ও testing সমস্যা সৃষ্টি করে। ASP.NET Core-এ সাধারণত DI container-এর singleton lifetime ব্যবহার করা ভালো। Singleton মানেই thread-safe নয়।

## প্রশ্ন 126: Strategy pattern কী?

**উত্তর:**

একই কাজের বিভিন্ন algorithm আলাদা class-এ রেখে runtime-এ নির্বাচন করা Strategy। যেমন discount, tax বা shipping calculation। Giant condition কমে এবং প্রতিটি strategy আলাদাভাবে test করা যায়।

```csharp
public interface IShippingCost
{
    decimal Calculate(decimal weight);
}

public sealed class ExpressShipping : IShippingCost
{
    public decimal Calculate(decimal weight) => 100m + weight * 20m;
}
```

## প্রশ্ন 127: Observer pattern কী?

**উত্তর:**

Publisher-এর state/event বদলালে একাধিক subscriber notification পায়। C# event, `IObservable<T>` বা message broker দিয়ে করা যায়। Subscriber failure, ordering, duplicate delivery ও unsubscribe/lifecycle বিবেচনা করতে হয়।

## প্রশ্ন 128: Repository pattern কী?

**উত্তর:**

Domain/application layer-কে persistence query ও collection-like access abstraction দেয়। Complex domain boundary বা multiple data source-এ উপকারী। EF Core-এর `DbContext` নিজেই repository/unit-of-work বৈশিষ্ট্য দেয়, তাই শুধু প্রতিটি EF method wrap করা generic repository অনেক সময় value না দিয়ে limitation বাড়ায়।

## প্রশ্ন 129: Unit of Work pattern কী?

**উত্তর:**

এক business operation-এর একাধিক change track করে এক transaction boundary-তে commit/rollback করা। EF Core `DbContext` এই ভূমিকা পালন করে। Long-lived context stale tracking ও memory সমস্যা করতে পারে; scope ছোট রাখা ভালো।

## প্রশ্ন 130: Adapter pattern কী?

**উত্তর:**

এক incompatible interface-কে application-এর প্রত্যাশিত interface-এ রূপান্তর করে। যেমন third-party SMS SDK-কে নিজের `INotificationSender` adapter-এ wrap করা। এতে vendor detail application logic-এ ছড়ায় না।

## প্রশ্ন 131: Decorator pattern কী?

**উত্তর:**

একই interface implement করে inner object-কে wrap করে behavior যোগ করে। Logging, caching, retry বা validation cross-cutting behavior যোগ করতে উপকারী।

```csharp
public sealed class LoggingSender : INotificationSender
{
    private readonly INotificationSender _inner;
    private readonly ILogger<LoggingSender> _logger;

    public LoggingSender(INotificationSender inner, ILogger<LoggingSender> logger) =>
        (_inner, _logger) = (inner, logger);

    public async Task SendAsync(string message)
    {
        _logger.LogInformation("Sending notification");
        await _inner.SendAsync(message);
    }
}
```

## প্রশ্ন 132: Facade pattern কী?

**উত্তর:**

Complex subsystem-এর ওপর simplified entry point দেয়। যেমন checkout facade inventory, payment ও shipment coordinate করে। Facade business logic-এর dumping ground/God service হয়ে গেলে responsibility ভাগ করতে হয়।

## প্রশ্ন 133: Template Method pattern কী?

**উত্তর:**

Base class algorithm-এর skeleton নির্ধারণ করে, কিছু step derived class override করে। Inheritance-based হওয়ায় tightly coupled হতে পারে; variation runtime-এ বদলাতে হলে Strategy ভালো।

## প্রশ্ন 134: Builder pattern কী?

**উত্তর:**

অনেক optional/configuration step-সহ complex object ধাপে ধাপে তৈরি করতে Builder ব্যবহৃত হয়। Fluent API readable হতে পারে। সাধারণ তিন-property DTO-তে builder অপ্রয়োজনীয় ceremony।

## প্রশ্ন 135: Command pattern কী?

**উত্তর:**

একটি request-কে object হিসেবে encapsulate করে। Queue, retry, logging, undo বা handler dispatch-এ উপকারী। যেমন `ApprovePurchaseOrderCommand` এবং তার handler। শুধু প্রতিটি method call-এর জন্য command class বানানো দরকার নেই।

## প্রশ্ন 136: State pattern কী?

**উত্তর:**

Object-এর behavior তার state অনুযায়ী অনেক বদলালে state-গুলো আলাদা object-এ রাখা হয়। Order Draft, Confirmed, Shipped, Cancelled state-এর valid transition আলাদা হতে পারে। অল্প কয়েকটি simple transition-এ enum ও guarded method-ই যথেষ্ট।

## প্রশ্ন 137: Proxy pattern কী?

**উত্তর:**

Real object-এর মতো interface দিয়ে access control, lazy loading, remote call বা caching নিয়ন্ত্রণ করে proxy। EF lazy-loading proxy উদাহরণ। Hidden database call/N+1-এর মতো surprise সৃষ্টি হতে পারে, তাই behavior বুঝে ব্যবহার করতে হয়।

## প্রশ্ন 138: Mediator pattern কী?

**উত্তর:**

Object-গুলো সরাসরি একে অন্যের ওপর নির্ভর না করে mediator-এর মাধ্যমে communicate করে। Request/handler architecture-এ coupling কমতে পারে। কিন্তু প্রতিটি trivial call mediator দিয়ে পাঠালে flow অনুসরণ করা কঠিন ও overhead বাড়তে পারে।

## প্রশ্ন 139: Pattern ও anti-pattern-এর পার্থক্য কী?

**উত্তর:**

Pattern context-এ প্রমাণিত useful solution। Anti-pattern দেখতে সুবিধাজনক হলেও নিয়মিত ক্ষতিকর ফল দেয়—যেমন God object, Service Locator, shared mutable global state। কোনো approach context ছাড়া স্বয়ংক্রিয়ভাবে pattern/anti-pattern নয়; consequence ব্যাখ্যা করতে হবে।

## প্রশ্ন 140: কোন design pattern সবচেয়ে গুরুত্বপূর্ণ?

**উত্তর:**

একটি “সেরা” pattern নেই। Interview-এ Strategy, Factory, Observer, Adapter, Decorator, Repository ও Unit of Work-এর problem, example ও trade-off জানা বেশি দরকার। Pattern-এর নাম দিয়ে design শুরু না করে পরিবর্তনের কারণ ও object responsibility দিয়ে শুরু করি।

---

# 12. Advanced ও Scenario-Based প্রশ্ন

## প্রশ্ন 141: Entity ও Value Object-এর পার্থক্য কী?

**উত্তর:**

Entity-র পরিচয়/identity সময়ের সঙ্গে স্থায়ী—যেমন `CustomerId`; property বদলালেও একই customer। Value Object-এর পরিচয় তার সব value—যেমন Money(100, BDT)। Value object সাধারণত immutable এবং value equality দেয়।

```csharp
public readonly record struct Money(decimal Amount, string Currency)
{
    public Money Add(Money other)
    {
        if (Currency != other.Currency)
            throw new InvalidOperationException("Currency must match.");

        return this with { Amount = Amount + other.Amount };
    }
}
```

## প্রশ্ন 142: Domain Service কী?

**উত্তর:**

গুরুত্বপূর্ণ domain operation যদি স্বাভাবিকভাবে একটি entity/value object-এর দায়িত্ব না হয়, domain service-এ রাখা যায়। এটি সাধারণত stateless। যেমন currency conversion policy দুই Money/Rate-এর সমন্বয় করতে পারে। সব logic service-এ দিয়ে entity-কে data bag বানানো উচিত নয়।

## প্রশ্ন 143: Application Service ও Domain Service-এর পার্থক্য কী?

**উত্তর:**

Application service use case orchestrate করে—load, permission, transaction, save, notification। Domain service pure business rule/decision ধারণ করে। Application service infrastructure coordinate করতে পারে; domain service ideally domain concept-এ সীমাবদ্ধ থাকে।

## প্রশ্ন 144: Aggregate কী?

**উত্তর:**

Consistency boundary হিসেবে একগুচ্ছ entity/value object-এর cluster, যার একটি Aggregate Root থাকে। বাইরের code root-এর মাধ্যমে change করে। যেমন `Order` root তার `OrderLine` নিয়ন্ত্রণ করে। এক transaction-এ aggregate invariant রক্ষা করা হয়; aggregate অকারণে বড় হলে concurrency ও loading সমস্যা বাড়ে।

## প্রশ্ন 145: Object invariant ও database constraint দুটোই কেন?

**উত্তর:**

Object rule দ্রুত feedback ও domain clarity দেয়। কিন্তু concurrent request, অন্য application বা migration object layer bypass করতে পারে; database constraint final integrity guard। যেমন unique product code application-এ validate এবং database-এ unique index—দুটিই রাখা ভালো।

## প্রশ্ন 146: Mutable ও immutable object-এর trade-off কী?

**উত্তর:**

Immutable object thread-safe sharing, equality ও reasoning সহজ করে; change-এ নতুন object লাগে। Mutable object frequently changing entity/large structure-এ practical, কিন্তু controlled method ও synchronization দরকার। Value object সাধারণত immutable, entity controlled mutable হতে পারে।

## প্রশ্ন 147: Thread-safe class কী?

**উত্তর:**

একাধিক thread একই instance ব্যবহার করলেও invariant ও result সঠিক থাকলে thread-safe। Immutable state, local variable, concurrent collection, lock বা atomic operation ব্যবহার করা যায়। Singleton service-এ shared mutable field বিশেষ ঝুঁকিপূর্ণ।

## প্রশ্ন 148: Race condition-এর OOP design solution কী?

**উত্তর:**

Mutable state সীমিত করা, operation atomic করা এবং concurrency responsibility একটি স্পষ্ট component-এ encapsulate করা। In-process `lock` বহু server instance-এর database race ঠেকায় না; database transaction/version/conditional update লাগতে পারে।

## প্রশ্ন 149: Object pool কী?

**উত্তর:**

তৈরি করা ব্যয়বহুল ও reusable object বারবার allocate না করে pool থেকে নেওয়া ও ফেরত দেওয়া। .NET নিজেই connection/thread pool ব্যবহার করে। নিজের pooling premature optimization হতে পারে; state reset, concurrency ও leak সামলাতে হয়। Measure ছাড়া ব্যবহার নয়।

## প্রশ্ন 150: Reflection কী?

**উত্তর:**

Runtime-এ type metadata, member ও attribute inspect/instantiate করার API। Serializer, DI container, mapper ও plugin discovery-তে ব্যবহৃত হয়। Compile-time safety কম, performance cost ও trimming/AOT concern থাকতে পারে; hot path-এ cache/source generation বিবেচনা করা যায়।

## প্রশ্ন 151: Attribute কী?

**উত্তর:**

Type/member-এর সঙ্গে declarative metadata যুক্ত করে। `[Required]`, `[Authorize]`, `[Obsolete]` উদাহরণ। Attribute নিজে সাধারণত behavior চালায় না; framework/reflection সেটি পড়ে behavior প্রয়োগ করে। Business logic attribute-এ লুকিয়ে না রাখাই ভালো।

## প্রশ্ন 152: Serialization-এ OOP-এর কী সমস্যা হতে পারে?

**উত্তর:**

Private constructor/setter, circular reference, polymorphic type, version change ও sensitive property সমস্যা করতে পারে। Domain entity সরাসরি API-তে serialize না করে DTO ব্যবহার, explicit mapping ও allow-listed polymorphism ভালো। Deserialized object-এর invariant পুনরায় validate করতে হয়।

## প্রশ্ন 153: Circular dependency কী?

**উত্তর:**

`A` যদি `B`-এর ওপর এবং `B` আবার `A`-এর ওপর নির্ভর করে, circular dependency। এতে construction, testing ও change কঠিন হয়। দায়িত্ব ভুলভাবে ভাগ হয়েছে কি না দেখব; event, mediator বা ছোট shared abstraction ব্যবহার হতে পারে—কেবল DI trick দিয়ে cycle লুকাব না।

## প্রশ্ন 154: Temporal coupling কী?

**উত্তর:**

Method-গুলো নির্দিষ্ট গোপন order-এ call না করলে object ভুল কাজ করলে temporal coupling। যেমন `Initialize()` না ডেকে `Run()` করলে crash। Constructor/factory দিয়ে ready object তৈরি বা state machine দিয়ে valid transition স্পষ্ট করা ভালো।

## প্রশ্ন 155: Null Object pattern কী?

**উত্তর:**

Null check ছড়ানোর বদলে interface-এর no-operation implementation দেওয়া হয়। যেমন `NullLogger` কিছু করে না। এতে flow সহজ হতে পারে, কিন্তু required dependency missing থাকা silently লুকানো উচিত নয়।

## প্রশ্ন 156: Method parameter বেশি হলে কী করবেন?

**উত্তর:**

Parameter-গুলো একটি meaningful concept কিনা দেখে parameter object/value object বানাতে পারি। Class-এর responsibility বেশি কি না দেখব। শুধু সব parameter একটি `Options` bag-এ ঢুকিয়ে problem লুকাব না। Required ও optional data স্পষ্ট রাখতে হবে।

## প্রশ্ন 157: Boolean parameter কেন design smell হতে পারে?

**উত্তর:**

`GenerateReport(true, false)` call site অর্থহীন এবং method দুই behavior করছে বোঝাতে পারে। Enum/options বা আলাদা named method—`GenerateSummary()`—স্পষ্ট। তবে simple well-named optional flag সব সময় ভুল নয়।

## প্রশ্ন 158: Base class change করলে derived class ভেঙে যাওয়াকে কী বলা হয়?

**উত্তর:**

Fragile base class problem। Derived class base implementation detail-এর ওপর নির্ভর করলে ছোট base change-এ আচরণ বদলে যায়। Public/protected contract ছোট রাখা, composition এবং thorough tests ঝুঁকি কমায়।

## প্রশ্ন 159: Diamond problem কী?

**উত্তর:**

Multiple class inheritance-এ দুই parent একই base implementation বহন করলে কোন path-এর member চলবে—এই ambiguity diamond problem। C# multiple class inheritance দেয় না। Multiple interface default member conflict হলে implementing class-কে resolution দিতে হতে পারে।

## প্রশ্ন 160: Object slicing C#-এ হয় কি?

**উত্তর:**

C++-এর value-copy base object-এর মতো সাধারণ class slicing C# reference type-এ হয় না; base reference actual derived object-ই ধরে। তবে derived data বাদ দিয়ে আলাদা base DTO/map/copy করলে semantic data loss হতে পারে। Struct copy-র behavior আলাদা।

## প্রশ্ন 161: `ICloneable` কেন সাধারণত recommend করা হয় না?

**উত্তর:**

Contract বলে না clone shallow না deep। Caller-এর expectation অস্পষ্ট হয়। Explicit `DeepCopy()`, copy constructor বা immutable record-এর `with` বেশি পরিষ্কার।

## প্রশ্ন 162: Domain event ও C# event কি একই?

**উত্তর:**

না। Domain event business-এ ঘটে যাওয়া গুরুত্বপূর্ণ fact—যেমন `OrderConfirmed`; এটি transaction/outbox/message handler-এ ব্যবহৃত হতে পারে। C# event in-memory language mechanism। Domain event C# event দিয়ে implement করা সম্ভব, কিন্তু persistence/reliability boundary আলাদা বিষয়।

## প্রশ্ন 163: যদি অনেক `if (type == ...)` থাকে, কী refactor করবেন?

**উত্তর:**

Variation সত্যিই type behavior হলে polymorphism/Strategy বিবেচনা করব। Closed, ছোট ও stable set হলে switch যথেষ্ট হতে পারে। প্রথমে condition-গুলো একই axis of change কি না দেখি; অন্ধভাবে subclass বানাই না।

## প্রশ্ন 164: যদি subclass base method-এ `NotSupportedException` দেয়, সমস্যা কী?

**উত্তর:**

এটি প্রায়ই LSP violation—base contract যে operation সমর্থন করে বলেছে derived তা পারে না। Interface ভাগ করা, hierarchy পুনর্গঠন বা capability composition করা উচিত। সব ক্ষেত্রে exception ভুল নয়, কিন্তু base contract-এ unsupported behavior স্পষ্ট থাকতে হবে।

## প্রশ্ন 165: একটি Order class-এ public `List<OrderLine>` দিলে সমস্যা কী?

**উত্তর:**

Caller validation ছাড়াই line add/remove করতে পারে, total/invariant ভেঙে যায়। Private list ও read-only exposure দিয়ে `AddItem`, `RemoveItem`, `ChangeQuantity` method-এ rule রাখব। `IReadOnlyCollection` expose করলেও underlying mutable list সরাসরি leak করা যাবে না।

## প্রশ্ন 166: Static helper কি OOP-বিরোধী?

**উত্তর:**

না। Pure, stateless deterministic helper—যেমন calculation/format—static হতে পারে। External I/O, time, configuration বা replaceable policy static global method-এ লুকালে testing/coupling সমস্যা হয়। Context অনুযায়ী সিদ্ধান্ত নিতে হবে।

## প্রশ্ন 167: সব class-এর interface দরকার কি?

**উত্তর:**

না। Multiple implementation, architectural boundary বা test seam না থাকলে concrete class যথেষ্ট। Entity/DTO/value object-এর interface সাধারণত দরকার নেই। Interface consumer-এর প্রয়োজনীয় abstraction প্রকাশ করবে, implementation-এর mirror নয়।

## প্রশ্ন 168: সব business logic service class-এ রাখা উচিত কি?

**উত্তর:**

না। যে rule entity-র state/invariant নিয়ন্ত্রণ করে সেটি entity/value object-এ থাকা ভালো। Cross-entity domain rule domain service-এ, use-case orchestration application service-এ। Infrastructure concern adapter/repository-তে রাখা যায়।

## প্রশ্ন 169: OOP-তে “program to an interface” মানে কী?

**উত্তর:**

Caller concrete implementation-এর detail নয়, প্রয়োজনীয় stable contract-এর ওপর নির্ভর করবে। এখানে “interface” শুধু C# `interface` keyword নয়; public abstraction/contract-ও বোঝাতে পারে। অপ্রয়োজনীয় abstraction নয়, change boundary-তে abstraction।

## প্রশ্ন 170: Interview-এ OOP design problem কীভাবে সমাধান করবেন?

**উত্তর:**

প্রথমে requirement ও পরিবর্তনের সম্ভাব্য axis জিজ্ঞেস করব। Entity/value, responsibility, invariant ও relationship নির্ধারণ করব। তারপর ছোট public contract, composition/inheritance choice এবং error case বলব। Code করার পরে নতুন requirement এলে design কীভাবে extend হবে ও কী test করব তা ব্যাখ্যা করব।

---

# 13. গুরুত্বপূর্ণ C#/.NET Coding Problems

## Coding 1: Encapsulation ব্যবহার করে Bank Account তৈরি করুন

```csharp
public sealed class BankAccount
{
    private readonly List<decimal> _transactions = new();

    public string AccountNumber { get; }
    public decimal Balance { get; private set; }
    public IReadOnlyList<decimal> Transactions => _transactions.AsReadOnly();

    public BankAccount(string accountNumber, decimal openingBalance = 0)
    {
        if (string.IsNullOrWhiteSpace(accountNumber))
            throw new ArgumentException("Account number is required.", nameof(accountNumber));
        if (openingBalance < 0)
            throw new ArgumentOutOfRangeException(nameof(openingBalance));

        AccountNumber = accountNumber;
        Balance = openingBalance;
        if (openingBalance > 0) _transactions.Add(openingBalance);
    }

    public void Deposit(decimal amount)
    {
        EnsurePositive(amount);
        Balance += amount;
        _transactions.Add(amount);
    }

    public void Withdraw(decimal amount)
    {
        EnsurePositive(amount);
        if (amount > Balance)
            throw new InvalidOperationException("Insufficient balance.");

        Balance -= amount;
        _transactions.Add(-amount);
    }

    private static void EnsurePositive(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount), "Amount must be positive.");
    }
}
```

**কী বোঝাবেন:** Balance-এর public setter নেই, transaction list সরাসরি mutable অবস্থায় expose করা হয়নি এবং সব state change valid method-এর মাধ্যমে হচ্ছে।

## Coding 2: Runtime polymorphism দিয়ে Area calculate করুন

```csharp
public abstract class Shape
{
    public abstract double CalculateArea();
}

public sealed class Circle : Shape
{
    public double Radius { get; }
    public Circle(double radius) => Radius = radius > 0
        ? radius
        : throw new ArgumentOutOfRangeException(nameof(radius));

    public override double CalculateArea() => Math.PI * Radius * Radius;
}

public sealed class Rectangle : Shape
{
    public double Width { get; }
    public double Height { get; }

    public Rectangle(double width, double height)
    {
        if (width <= 0 || height <= 0)
            throw new ArgumentOutOfRangeException(nameof(width));
        (Width, Height) = (width, height);
    }

    public override double CalculateArea() => Width * Height;
}

var shapes = new Shape[] { new Circle(2), new Rectangle(3, 4) };
foreach (var shape in shapes)
    Console.WriteLine(shape.CalculateArea());
```

**কী বোঝাবেন:** `Shape` reference থাকা সত্ত্বেও runtime actual object-এর override চলে। নতুন `Triangle` যোগ করলে loop বদলাতে হবে না।

## Coding 3: Interface ও Dependency Injection দিয়ে Notification Service

```csharp
public interface INotificationSender
{
    Task SendAsync(string recipient, string message, CancellationToken token);
}

public sealed class EmailSender : INotificationSender
{
    public Task SendAsync(string recipient, string message, CancellationToken token)
    {
        Console.WriteLine($"Email to {recipient}: {message}");
        return Task.CompletedTask;
    }
}

public sealed class RegistrationService
{
    private readonly INotificationSender _sender;

    public RegistrationService(INotificationSender sender) => _sender = sender;

    public async Task RegisterAsync(string email, CancellationToken token)
    {
        // User save করার logic
        await _sender.SendAsync(email, "Welcome!", token);
    }
}
```

ASP.NET Core registration:

```csharp
builder.Services.AddScoped<INotificationSender, EmailSender>();
builder.Services.AddScoped<RegistrationService>();
```

## Coding 4: Strategy pattern দিয়ে Discount তৈরি করুন

```csharp
public interface IDiscountStrategy
{
    decimal GetDiscount(decimal total);
}

public sealed class RegularDiscount : IDiscountStrategy
{
    public decimal GetDiscount(decimal total) => 0m;
}

public sealed class VipDiscount : IDiscountStrategy
{
    public decimal GetDiscount(decimal total) => total * 0.10m;
}

public sealed class PriceCalculator
{
    private readonly IDiscountStrategy _discount;
    public PriceCalculator(IDiscountStrategy discount) => _discount = discount;

    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal - _discount.GetDiscount(subtotal);
    }
}
```

**কী বোঝাবেন:** নতুন discount policy যোগ করতে `PriceCalculator` পরিবর্তন করতে হয় না; এটি polymorphism ও OCP-এর উদাহরণ।

## Coding 5: Factory দিয়ে Payment Processor নির্বাচন করুন

```csharp
public enum PaymentMethod { Card, MobileBanking }

public interface IPaymentProcessor
{
    Task ProcessAsync(decimal amount);
}

public sealed class PaymentProcessorFactory
{
    private readonly IReadOnlyDictionary<PaymentMethod, IPaymentProcessor> _processors;

    public PaymentProcessorFactory(IEnumerable<IPaymentProcessor> processors)
    {
        _processors = processors.ToDictionary(GetMethod);
    }

    public IPaymentProcessor Create(PaymentMethod method) =>
        _processors.TryGetValue(method, out var processor)
            ? processor
            : throw new NotSupportedException($"Payment method {method} is not supported.");

    private static PaymentMethod GetMethod(IPaymentProcessor processor) => processor switch
    {
        CardProcessor => PaymentMethod.Card,
        MobileBankingProcessor => PaymentMethod.MobileBanking,
        _ => throw new NotSupportedException(processor.GetType().Name)
    };
}
```

**উন্নতির আলোচনা:** Implementation নিজেই একটি `Method` property দিতে পারে বা keyed DI ব্যবহার করা যায়; factory-র type switch বড় হতে দেওয়া উচিত নয়।

## Coding 6: Generic Repository নয়—একটি focused repository contract লিখুন

```csharp
public interface IOrderRepository
{
    Task<Order?> GetForUpdateAsync(Guid orderId, CancellationToken token);
    Task<IReadOnlyList<Order>> GetPendingAsync(DateOnly date, CancellationToken token);
    Task SaveChangesAsync(CancellationToken token);
}
```

**কী বোঝাবেন:** `GetAll/Insert/Update` generic wrapper-এর বদলে business intent প্রকাশ করা query দেওয়া হয়েছে। Repository ব্যবহার বাধ্যতামূলক নয়; project architecture অনুযায়ী সরাসরি `DbContext`-ও ব্যবহার করা যায়।

## Coding 7: Value Object হিসেবে EmailAddress লিখুন

```csharp
public sealed record EmailAddress
{
    public string Value { get; }

    private EmailAddress(string value) => Value = value;

    public static EmailAddress Create(string value)
    {
        if (string.IsNullOrWhiteSpace(value))
            throw new ArgumentException("Email is required.", nameof(value));

        string normalized = value.Trim().ToLowerInvariant();
        if (!System.Net.Mail.MailAddress.TryCreate(normalized, out _))
            throw new ArgumentException("Email format is invalid.", nameof(value));

        return new EmailAddress(normalized);
    }

    public override string ToString() => Value;
}
```

**কী বোঝাবেন:** Valid object ছাড়া instance পাওয়া যায় না, normalized value ও value equality আছে। বাস্তব email validation business rule অনুযায়ী নির্ধারণ করতে হবে।

## Coding 8: Event দিয়ে Order confirmation জানান

```csharp
public sealed class OrderConfirmedEventArgs : EventArgs
{
    public Guid OrderId { get; }
    public OrderConfirmedEventArgs(Guid orderId) => OrderId = orderId;
}

public sealed class Order
{
    public Guid Id { get; } = Guid.NewGuid();
    public bool IsConfirmed { get; private set; }
    public event EventHandler<OrderConfirmedEventArgs>? Confirmed;

    public void Confirm()
    {
        if (IsConfirmed) return;
        IsConfirmed = true;
        Confirmed?.Invoke(this, new OrderConfirmedEventArgs(Id));
    }
}
```

**সতর্কতা:** এটি in-process event। Database commit-এর পরে reliable integration message দরকার হলে outbox/message broker design আলাদা হবে।

## Coding 9: Template Method দিয়ে Report generation

```csharp
public abstract class ReportGenerator
{
    public byte[] Generate()
    {
        var data = LoadData();
        Validate(data);
        return Render(data);
    }

    protected abstract IReadOnlyList<string> LoadData();
    protected virtual void Validate(IReadOnlyList<string> data)
    {
        if (data.Count == 0)
            throw new InvalidOperationException("No report data.");
    }
    protected abstract byte[] Render(IReadOnlyList<string> data);
}
```

**কী বোঝাবেন:** Overall algorithm fixed, variation protected abstract/virtual step-এ। Runtime strategy দরকার হলে composition বিবেচনা করবেন।

## Coding 10: Decorator দিয়ে Cached Product Service

```csharp
public interface IProductReader
{
    Task<ProductDto?> GetAsync(int id, CancellationToken token);
}

public sealed class CachedProductReader : IProductReader
{
    private readonly IProductReader _inner;
    private readonly IMemoryCache _cache;

    public CachedProductReader(IProductReader inner, IMemoryCache cache) =>
        (_inner, _cache) = (inner, cache);

    public async Task<ProductDto?> GetAsync(int id, CancellationToken token)
    {
        if (_cache.TryGetValue(id, out ProductDto? cached)) return cached;

        var product = await _inner.GetAsync(id, token);
        if (product is not null)
            _cache.Set(id, product, TimeSpan.FromMinutes(5));

        return product;
    }
}
```

**সতর্কতা:** Update হলে invalidation, permission-specific data এবং stale result সামলাতে হবে।

## Coding 11: LSP violation ঠিক করুন

ভুল design:

```csharp
public class Bird { public virtual void Fly() { } }
public class Penguin : Bird
{
    public override void Fly() => throw new NotSupportedException();
}
```

ভালো design:

```csharp
public abstract class Bird { }
public interface IFlyingBird { void Fly(); }

public sealed class Sparrow : Bird, IFlyingBird
{
    public void Fly() => Console.WriteLine("Flying");
}

public sealed class Penguin : Bird
{
    public void Swim() => Console.WriteLine("Swimming");
}
```

**কী বোঝাবেন:** সব bird উড়তে পারে—এই ভুল base contract সরিয়ে capability আলাদা করা হয়েছে।

## Coding 12: Thread-safe counter লিখুন

```csharp
public sealed class SafeCounter
{
    private int _value;
    public int Value => Volatile.Read(ref _value);
    public int Increment() => Interlocked.Increment(ref _value);
}
```

**কী বোঝাবেন:** `++` read-modify-write atomic নয়। Simple integer counter-এ `Interlocked` lock-এর চেয়ে সরল। Complex multi-field invariant-এ lock বা অন্য synchronization লাগতে পারে।

---

# 14. আরও 30টি Rapid-Fire প্রশ্নোত্তর

## প্রশ্ন 171: Namespace কী?

**উত্তর:** Related type organize এবং naming conflict এড়ানোর logical container। Namespace assembly নয়; একই namespace একাধিক assembly-তে থাকতে পারে।

## প্রশ্ন 172: Assembly কী?

**উত্তর:** Compiled deployment/versioning unit—সাধারণত `.dll` বা `.exe`—যাতে IL, metadata ও manifest থাকে।

## প্রশ্ন 173: CLR কী?

**উত্তর:** Common Language Runtime .NET code execute, JIT compile, garbage collection, exception ও type safety পরিচালনা করে।

## প্রশ্ন 174: Managed ও unmanaged code কী?

**উত্তর:** CLR-এর management-এর অধীনে চলা code managed। Native OS/library code unmanaged হতে পারে; interop/resource cleanup-এ বেশি সতর্কতা দরকার।

## প্রশ্ন 175: `ref`, `out` ও `in` কী?

**উত্তর:** `ref` initialized variable read/write reference হিসেবে দেয়। `out` caller initialize না করলেও method-কে assign করতে হয়। `in` readonly reference হিসেবে পাঠায়; বড় struct copy কমাতে সহায়ক হতে পারে।

## প্রশ্ন 176: Pass by value বলতে কী?

**উত্তর:** C# parameter defaultভাবে value দ্বারা pass হয়। Reference type-এর ক্ষেত্রে object নয়, reference-এর value copy হয়; তাই object mutate করা যায়, কিন্তু parameter reassign করলে caller variable বদলায় না।

## প্রশ্ন 177: Optional ও named argument কী?

**উত্তর:** Optional parameter default value দেয়; named argument parameter name লিখে call order/readability নিয়ন্ত্রণ করে। Public API-তে optional default বদলালে compiled caller পুরোনো value embed করে রাখতে পারে।

## প্রশ্ন 178: Method ও local function-এর পার্থক্য কী?

**উত্তর:** Local function অন্য method-এর ভেতরে scoped helper এবং outer variable capture করতে পারে। Public/reusable behavior type member method হওয়া ভালো।

## প্রশ্ন 179: Indexer কী?

**উত্তর:** Object-কে array-এর মতো `obj[key]` syntax-এ access দিতে `this[...]` property। Collection-like type-এ উপকারী; surprising expensive lookup লুকানো উচিত নয়।

## প্রশ্ন 180: Enum কী?

**উত্তর:** Named integral constants-এর value type। Fixed known choice—যেমন `OrderStatus`—প্রকাশ করে। External input enum-defined কি না validate করতে হয়। Combination-এর জন্য `[Flags]` ব্যবহার করা যায়।

## প্রশ্ন 181: Sealed class test করা কঠিন কি?

**উত্তর:** নিজের behavior test করতে নয়। Mocking-by-inheritance বাধাগ্রস্ত হতে পারে, কিন্তু consumer-facing interface বা real lightweight object ব্যবহার করা যায়। Testabilityর জন্য অকারণে সব virtual করা উচিত নয়।

## প্রশ্ন 182: Virtual method constructor থেকে call করা ঝুঁকিপূর্ণ কেন?

**উত্তর:** Derived constructor চলার আগেই override call হতে পারে, ফলে derived field uninitialized থাকে। Constructor থেকে overridable member call এড়িয়ে চলা ভালো।

## প্রশ্ন 183: Object equality design-এ কোন field নেবেন?

**উত্তর:** Value object-এ তার অর্থ নির্ধারণকারী সব immutable component। Entity-তে stable identity। Mutable field hash key-তে ব্যবহার করলে collection ভেঙে যেতে পারে।

## প্রশ্ন 184: `ReferenceEquals` কী?

**উত্তর:** দুটি reference একই object instance নির্দেশ করে কি না যাচাই করে; overloaded `==` বা value equality দেখে না। Value type pass করলে boxing-এর কারণে ফল বিভ্রান্তিকর হতে পারে।

## প্রশ্ন 185: Abstract property থাকতে পারে কি?

**উত্তর:** হ্যাঁ। Abstract class-এ abstract getter/setter declaration দেওয়া যায় এবং concrete derived class implement করে।

## প্রশ্ন 186: Static member override করা যায় কি?

**উত্তর:** সাধারণ virtual dispatch দিয়ে না; static member type-এর সঙ্গে যুক্ত। Static abstract interface members generic math-এর মতো advanced scenario-তে আলাদা compile-time contract দেয়।

## প্রশ্ন 187: Private method override করা যায় কি?

**উত্তর:** না। Private member derived class-এর contract-এ দৃশ্যমান নয়। Override-এর জন্য member virtual/abstract এবং accessible হতে হবে।

## প্রশ্ন 188: Constructor virtual হতে পারে কি?

**উত্তর:** না। Constructor object তৈরি করে; object পুরো তৈরি হওয়ার আগে runtime polymorphic construction অর্থপূর্ণ নয়। Polymorphic creation-এর জন্য factory ব্যবহার করা যায়।

## প্রশ্ন 189: Interface-এর constructor থাকে কি?

**উত্তর:** Instance constructor থাকে না, কারণ interface instantiate হয় না। Implementing class নিজের constructor নির্ধারণ করে।

## প্রশ্ন 190: Abstract class-এর constructor থাকে কি?

**উত্তর:** হ্যাঁ। সরাসরি abstract object তৈরি না হলেও derived object তৈরির সময় base অংশ initialize করতে constructor চলে।

## প্রশ্ন 191: Abstract class sealed হতে পারে কি?

**উত্তর:** সাধারণ class একই সঙ্গে abstract ও sealed হতে পারে না—abstract-এর জন্য inheritance দরকার, sealed তা বন্ধ করে। `static class` metadata-তে abstract+sealed রূপে represent হলেও C# source-এ `static` লেখা হয়।

## প্রশ্ন 192: `new()` generic constraint কেন শেষে থাকে?

**উত্তর:** এটি parameterless public constructor-এর constraint এবং C# syntax rule অনুযায়ী constraint list-এর শেষে লিখতে হয়। `T` instantiate করতে সহায়তা করে।

## প্রশ্ন 193: Generic variance class-এ কাজ করে কি?

**উত্তর:** Variance annotation শুধু interface ও delegate generic type parameter-এ এবং reference type-এর ক্ষেত্রে কাজ করে। Generic class নিজে invariant।

## প্রশ্ন 194: Event thread-safe কি?

**উত্তর:** Event subscription/raise-এর সম্পূর্ণ workflow স্বয়ংক্রিয়ভাবে thread-safe নয়। Invocation-এর আগে local copy/null-conditional race কমায়, কিন্তু handler-এর state ও ordering আলাদা synchronization চাইতে পারে।

## প্রশ্ন 195: Domain model-এ public parameterless constructor কেন দেখা যায়?

**উত্তর:** কিছু ORM/serializer materialization-এর জন্য চায়। সম্ভব হলে private/protected constructor ও framework capability ব্যবহার করে domain invariant রক্ষা করি। Public empty constructor invalid object তৈরি করতে দিলে সমস্যা।

## প্রশ্ন 196: DTO ও domain entity-এর পার্থক্য কী?

**উত্তর:** DTO boundary পেরিয়ে data বহন করে এবং সাধারণত behavior কম। Domain entity identity, lifecycle ও business rule রক্ষা করে। API request সরাসরি entity-তে bind করলে over-posting ও coupling হতে পারে।

## প্রশ্ন 197: Circular reference serialization কীভাবে সামলাবেন?

**উত্তর:** DTO/projection দিয়ে প্রয়োজনীয় direction-এর data ফেরানো সেরা। Serializer reference-preserve/ignore option আছে, কিন্তু বিশাল graph বা অস্বচ্ছ API contract লুকাতে ব্যবহার করা উচিত নয়।

## প্রশ্ন 198: Polymorphism কি শুধু inheritance দিয়ে হয়?

**উত্তর:** না। Interface implementation, delegate/function এবং generic constraints-ও বিভিন্ন ধরনের polymorphic behavior দেয়। Subtype runtime polymorphism inheritance/interface-এ সবচেয়ে পরিচিত।

## প্রশ্ন 199: Method overloading কি return type দিয়ে সম্ভব?

**উত্তর:** না। Caller-এর assignment context সব সময় method selection নির্ভুল করতে পারে না, তাই parameter signature ভিন্ন হতে হবে।

## প্রশ্ন 200: OOP interview-এর সবচেয়ে গুরুত্বপূর্ণ উত্তর দেওয়ার formula কী?

**উত্তর:** **সংজ্ঞা → কেন দরকার → সহজ বাস্তব উদাহরণ → ছোট C# example → কখন ব্যবহার না করাই ভালো/trade-off।** এই পাঁচটি অংশে উত্তর দিলে মুখস্থ সংজ্ঞার চেয়ে গভীর বোঝাপড়া প্রকাশ পায়।

---

# 15. সবচেয়ে গুরুত্বপূর্ণ 30টি প্রশ্ন

সময় কম হলে আগে পড়ুন:

1. OOP ও এর চার pillar — প্রশ্ন 1–3
2. Class/object/state/behavior — প্রশ্ন 5–6
3. Cohesion ও coupling — প্রশ্ন 9–10
4. Constructor ও property — প্রশ্ন 12, 23–25
5. Encapsulation ও abstraction — প্রশ্ন 31–35
6. Inheritance ও composition — প্রশ্ন 38–40, 53
7. Polymorphism, overloading ও overriding — প্রশ্ন 41–47
8. Interface বনাম abstract class — প্রশ্ন 54–60
9. Value/reference, class/struct/record — প্রশ্ন 66–69
10. Equality ও copy — প্রশ্ন 72–74
11. Association/aggregation/composition — প্রশ্ন 79–84
12. SOLID — প্রশ্ন 85–91
13. Generics, delegate ও event — প্রশ্ন 101–110
14. Exception, Dispose ও DI lifetime — প্রশ্ন 111–121
15. Strategy, Factory, Observer ও Decorator — প্রশ্ন 124–131
16. Entity/value object ও aggregate — প্রশ্ন 141–145
17. Scenario/refactoring — প্রশ্ন 153–170

---

# 16. Interview-এর আগে Practice Checklist

- চার pillar নিজের project-এর example দিয়ে ব্যাখ্যা করুন।
- Overloading, overriding ও method hiding-এর code নিজ হাতে লিখুন।
- Interface বনাম abstract class-এর অন্তত তিনটি পার্থক্য বলুন।
- Composition কেন inheritance-এর চেয়ে ভালো হতে পারে—উদাহরণ দিন।
- পাঁচটি SOLID principle-এর problem ও refactoring example প্রস্তুত করুন।
- Value/reference copy, equality ও `GetHashCode` revise করুন।
- DI lifetime এবং disposable resource-এর ভুলগুলো বুঝুন।
- Strategy, Factory, Observer, Adapter ও Decorator code করুন।
- Bank account, shape, notification ও discount coding problem না দেখে লিখুন।
- নিজের project-এ কোন class কী responsibility পালন করে তা diagram ছাড়াই পরিষ্কার করে বলুন।

> **শেষ পরামর্শ:** “Inheritance code reuse করে” বা “Encapsulation data hide করে”—এতটুকু বলে থামবেন না। কোন problem সমাধান করে, C#-এ কীভাবে implement হয় এবং ভুল ব্যবহার করলে কী সমস্যা হয়—এই তিনটি অবশ্যই বলবেন।
