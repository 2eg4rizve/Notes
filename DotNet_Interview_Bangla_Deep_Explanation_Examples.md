# .NET Interview Preparation — গভীর বাংলা ব্যাখ্যা ও বাস্তব উদাহরণ

> এই নোটটি শুধু ছোট সংজ্ঞা মুখস্থ করার জন্য নয়। প্রতিটি বিষয় **কী, কেন, কীভাবে কাজ করে, কখন ব্যবহার হয়, কোথায় ভুল হয়, বাস্তব উদাহরণ, code example এবং interview-এ কীভাবে উত্তর দেবেন**—এই ধারায় ব্যাখ্যা করা হয়েছে।

## এই নোটের বিশেষ বৈশিষ্ট্য

- একই বিষয়ের ছড়ানো ও duplicate note এক জায়গায় সাজানো হয়েছে।
- প্রচলিত ভুল ধারণা আলাদা করে সংশোধন করা হয়েছে।
- Code শুধু দেওয়া হয়নি; code-এর গুরুত্বপূর্ণ অংশের কাজও ব্যাখ্যা করা হয়েছে।
- প্রতিটি বড় প্রশ্নের শেষে interview-ready সংক্ষিপ্ত উত্তর আছে।
- Beginner যেন বুঝতে পারে, আবার interview follow-up এলেও যেন উত্তর দিতে পারে—দুই দিকই রাখা হয়েছে।

## গুরুত্বপূর্ণ সতর্কতা

এই কয়েকটি প্রচলিত statement পুরোপুরি সঠিক নয়:

1. **“Value type সবসময় Stack-এ থাকে”** — ভুল। Value type কোথায় থাকবে তা context-এর ওপর নির্ভর করে। Class-এর field হলে value type-ও heap object-এর অংশ।
2. **“Reference variable সবসময় Stack-এ থাকে”** — ভুল। Local variable, closure, object field ইত্যাদি অনুযায়ী storage বদলায়।
3. **“GC থাকলে memory leak হয় না”** — ভুল। কোনো unwanted object-এর reference ধরে রাখলে GC সেটিকে delete করতে পারে না।
4. **“async/await কাজ background thread-এ চালায়”** — সবসময় নয়। I/O operation অপেক্ষার সময় কোনো thread আটকে না-ও থাকতে পারে।
5. **“Struct ব্যবহার করলেই performance ভালো”** — ভুল। বড় বা mutable struct copy cost ও bug বাড়াতে পারে।
6. **“Singleton সবসময় fast”** — object কম তৈরি হলেও thread-safety ও shared-state সমস্যা তৈরি হতে পারে।

---

# Part 1: .NET Platform, CLR, CIL, JIT ও BCL

## প্রশ্ন ১: .NET কী এবং আমরা .NET কেন ব্যবহার করি?

### সহজ উত্তর

.NET হলো Microsoft-এর তৈরি একটি development platform। C#-এর মতো language ব্যবহার করে Web API, MVC application, desktop software, background service, cloud application, microservice এবং আরও অনেক ধরনের software তৈরি করা যায়।

.NET শুধু একটি programming language নয়। C# হলো language; আর .NET-এর মধ্যে runtime, compiler, library, SDK ও development tools আছে।

### একটি সহজ তুলনা

একটি গাড়ি তৈরি করার কথা ভাবুন:

- **C# language** হলো গাড়ি তৈরির instruction বা design language।
- **Compiler** হলো সেই design-কে usable parts-এ রূপান্তরকারী factory।
- **CLR** হলো engine এবং control system, যা গাড়ি চালায়।
- **BCL** হলো আগে থেকে তৈরি wheel, brake, light, seat-এর collection।
- **.NET SDK** হলো পুরো tool box, যা দিয়ে build, test এবং run করা হয়।

### .NET ব্যবহারের প্রধান কারণ

#### ১. Cross-platform

Modern .NET application Windows, Linux এবং macOS-এ চালানো যায়। Development Windows-এ করে Linux server বা container-এ deploy করা সম্ভব।

#### ২. High performance

ASP.NET Core high-performance web framework। JIT optimization, asynchronous I/O, efficient garbage collector এবং runtime improvements বড় workload handle করতে সাহায্য করে। তবে শুধু framework দ্রুত হলেই application দ্রুত হবে না; database query, network call এবং application design-ও গুরুত্বপূর্ণ।

#### ৩. Built-in ecosystem

File handling, JSON, networking, cryptography, collection, threading, logging, dependency injection এবং web development-এর জন্য অনেক সুবিধা আগে থেকেই আছে।

#### ৪. Strong typing

অনেক ভুল compile time-এ ধরা পড়ে। যেমন:

```csharp
int age = "Twenty Five";
```

এই code compile হবে না, কারণ string-কে সরাসরি int variable-এ রাখা যায় না। Error production-এ যাওয়ার আগেই ধরা পড়ে।

#### ৫. একই ecosystem-এ বিভিন্ন application

একজন C# developer একই fundamental knowledge দিয়ে Web API, MVC, Worker Service বা cloud function তৈরি করতে পারেন।

### একটি ছোট .NET program

```csharp
Console.Write("আপনার নাম লিখুন: ");
string? name = Console.ReadLine();

if (string.IsNullOrWhiteSpace(name))
{
    Console.WriteLine("নাম দেওয়া হয়নি।");
}
else
{
    Console.WriteLine($"স্বাগতম, {name}!");
}
```

**সম্ভাব্য output:**

```text
আপনার নাম লিখুন: Rahat
স্বাগতম, Rahat!
```

এখানে `Console`, `string` এবং `string.IsNullOrWhiteSpace`—সব BCL-এর অংশ। C# syntax compiler বুঝে IL-এ convert করবে এবং CLR program চালাবে।

### Interview-ready answer

> “.NET হলো একটি cross-platform, open-source development platform। C#-এর মতো language, CLR runtime, BCL এবং SDK ব্যবহার করে web, desktop, cloud ও background application তৈরি করা যায়। আমি .NET বেছে নেব কারণ এটি strongly typed, high-performance, mature tooling সমৃদ্ধ এবং ASP.NET Core, EF Core ও built-in dependency injection-এর মাধ্যমে production application তৈরি সহজ করে।”

---

## প্রশ্ন ২: .NET Framework, .NET Core এবং modern .NET-এর পার্থক্য কী?

### .NET Framework

.NET Framework হলো পুরোনো Windows-focused implementation। পুরোনো ASP.NET Web Forms, ASP.NET MVC 5, Windows Forms, WPF এবং অনেক enterprise legacy software-এ এটি দেখা যায়। এটি এখনও কিছু পুরোনো system maintain করতে প্রয়োজন হতে পারে।

### .NET Core

.NET Core ছিল নতুন cross-platform ও open-source redesign। এটি Windows, Linux এবং macOS-এ চলতে পারে। ASP.NET Core-এর মাধ্যমে high-performance web application এবং container-friendly service তৈরি জনপ্রিয় হয়। `.NET Core 1.x` থেকে `.NET Core 3.1` পর্যন্ত এই naming ব্যবহৃত হয়েছিল।

### Modern .NET

.NET 5 থেকে product name থেকে “Core” বাদ দেওয়া হয়। অর্থাৎ .NET 5, .NET 6 ইত্যাদি unified modern .NET platform-এর release। তবে web framework-এর নাম এখনও **ASP.NET Core**, আর ORM-এর নাম **Entity Framework Core**।

### তুলনামূলক table

| বিষয় | .NET Framework | .NET Core | Modern .NET |
|---|---|---|---|
| Platform | প্রধানত Windows | Cross-platform | Cross-platform |
| Project type | Legacy enterprise/Windows | Modern web/cloud-এর শুরু | Web, cloud, desktop, service, container |
| Open-source | আংশিক | হ্যাঁ | হ্যাঁ |
| Side-by-side runtime | সীমিত | সমর্থিত | সমর্থিত |
| নতুন project | সাধারণত নয় | পুরোনো নাম/version | সাধারণ পছন্দ |

### কখন .NET Framework নিতে হতে পারে?

- Application পুরোনো Web Forms ব্যবহার করে।
- এমন third-party library আছে যা modern .NET support করে না।
- পুরোনো WCF server বা Windows-specific dependency replace করা সম্ভব নয়।
- Existing system migration-এর budget বা business reason নেই।

### কখন modern .NET?

নতুন Web API, microservice, cloud app, containerized service, background worker অথবা cross-platform application-এর জন্য supported modern .NET সাধারণ choice।

### Interview-ready answer

> “.NET Framework হলো মূলত Windows-only legacy platform। .NET Core cross-platform ও open-source journey শুরু করে। .NET 5 থেকে এগুলো unified modern .NET নামে এগিয়েছে। নতুন application-এর জন্য supported modern .NET নেব, কিন্তু legacy dependency থাকলে .NET Framework maintain করতে হতে পারে।”

---

## প্রশ্ন ৩: CLR কী? CLR-এর দায়িত্ব কী কী?

### সংজ্ঞা

CLR-এর পূর্ণরূপ **Common Language Runtime**। এটি .NET application-এর execution engine। C# compiler যে IL তৈরি করে, CLR সেটিকে load ও execute করার environment দেয়।

“CLR C# code-কে machine code বানায়”—এই কথাটি আংশিক ঠিক। আরও নির্ভুলভাবে বলা উচিত: CLR execution environment পরিচালনা করে এবং CLR-এর JIT compiler প্রয়োজনীয় IL-কে native machine code-এ compile করে।

### CLR-এর প্রধান দায়িত্ব

#### ১. Assembly load করা

Application চালানোর সময় CLR প্রয়োজনীয় `.dll` এবং `.exe` assembly load করে, metadata পড়ে এবং type resolve করে।

#### ২. JIT compilation

Method execute হওয়ার প্রয়োজন হলে তার IL native machine code-এ compile করা হয়।

#### ৩. Memory management

Managed heap-এ object allocation এবং garbage collection পরিচালনা করে। Unreachable managed object-এর memory reclaim করতে GC ব্যবহার করে।

#### ৪. Exception handling

`try`, `catch`, `finally` এবং managed stack unwinding-এর consistent behavior দেয়।

#### ৫. Type safety

Invalid type operation কমায়। Metadata ও runtime type information ব্যবহার করে safe execution নিশ্চিত করতে সাহায্য করে।

#### ৬. Thread management

Thread pool, task scheduling-এর runtime support এবং synchronization primitive দেয়। OS thread scheduling অবশ্য operating system করে।

#### ৭. Interoperability

P/Invoke বা COM interop-এর মাধ্যমে unmanaged/native code-এর সঙ্গে কাজ করা যায়।

#### ৮. Diagnostics ও performance support

Profiling, debugging, event tracing এবং runtime counters-এর support দেয়।

### Execution flow

```text
C# Source Code (.cs)
        ↓
Roslyn C# Compiler
        ↓
CIL/IL + Metadata (.dll/.exe)
        ↓
CLR Assembly Loader
        ↓
JIT Compiler
        ↓
Native Machine Code
        ↓
CPU Execution
```

### বাস্তব উদাহরণ

```csharp
static int Add(int first, int second)
{
    return first + second;
}

Console.WriteLine(Add(10, 20));
```

Build-এর সময় `Add` method IL-এ রূপান্তরিত হয়। Program চালানোর সময় CLR assembly load করে। `Add` প্রথমবার প্রয়োজন হলে JIT তার IL-কে বর্তমান CPU architecture-এর machine code-এ রূপান্তর করে। এরপর CPU result হিসাব করে।

**Output:**

```text
30
```

### Common mistake

**ভুল:** CLR শুধুমাত্র Garbage Collector।

**সঠিক:** GC CLR-এর একটি গুরুত্বপূর্ণ subsystem; CLR আরও অনেক execution responsibility পালন করে।

### Interview-ready answer

> “CLR হলো .NET-এর managed execution environment। এটি assembly load, JIT compilation, garbage collection, exception handling, type safety, thread-pool support এবং native interoperability পরিচালনা করে। C# compiler IL তৈরি করে; runtime-এ CLR-এর JIT সেই IL-এর প্রয়োজনীয় method-কে native machine code-এ compile করে।”

---

## প্রশ্ন ৪: BCL কী? Framework library না থাকলে কী সমস্যা হতো?

### সংজ্ঞা

BCL-এর পূর্ণরূপ **Base Class Library**। এটি .NET-এর fundamental reusable types এবং APIs-এর collection। Developer-কে প্রতিবার file পড়া, list তৈরি, date calculate, HTTP call, JSON serialize বা encryption-এর basic implementation নতুন করে লিখতে হয় না।

### BCL-এর কিছু পরিচিত namespace ও কাজ

| Namespace/Type | ব্যবহার |
|---|---|
| `System` | primitive types, `Console`, `DateTime`, exception |
| `System.Collections.Generic` | `List<T>`, `Dictionary<TKey,TValue>` |
| `System.IO` | file, directory, stream |
| `System.Net.Http` | HTTP request |
| `System.Text` | encoding, `StringBuilder` |
| `System.Text.Json` | JSON serialize/deserialize |
| `System.Threading.Tasks` | `Task`, async programming |
| `System.Security.Cryptography` | hashing ও cryptography primitives |

### File handling example

```csharp
string path = "employees.txt";
string[] employees = { "Rahat", "Nila", "Karim" };

await File.WriteAllLinesAsync(path, employees);
string[] savedEmployees = await File.ReadAllLinesAsync(path);

foreach (string employee in savedEmployees)
{
    Console.WriteLine(employee);
}
```

**Output:**

```text
Rahat
Nila
Karim
```

এখানে file create, encoding, stream open/close এবং asynchronous I/O-এর low-level logic BCL handle করছে।

### Interview-ready answer

> “BCL হলো .NET-এর reusable fundamental library। Collection, file I/O, networking, text, date, threading এবং JSON-এর মতো common কাজের ready-made, tested API দেয়। ফলে developer business problem-এ focus করতে পারে এবং একই type system সব .NET language ব্যবহার করতে পারে।”

---

## প্রশ্ন ৫: CIL/IL কী এবং .NET application সরাসরি machine code-এ compile হয় না কেন?

### সংজ্ঞা

CIL-এর পূর্ণরূপ **Common Intermediate Language**। একে সাধারণভাবে IL-ও বলা হয়। এটি CPU-specific final machine instruction নয়; .NET runtime বুঝতে পারে এমন intermediate instruction set।

### কেন intermediate language?

#### ১. Platform independence

একই IL assembly supported runtime থাকা বিভিন্ন operating system ও CPU architecture-এ run করতে পারে। Runtime সেই platform অনুযায়ী native code তৈরি করে।

#### ২. Multi-language support

C#, F# বা Visual Basic—ভিন্ন source language একই CTS-compatible IL ও metadata তৈরি করতে পারে। তাই একটি language-এর library অন্য .NET language থেকে ব্যবহার করা যায়।

#### ৩. Runtime optimization

JIT runtime environment, actual CPU এবং execution information অনুযায়ী optimization করতে পারে।

#### ৪. Rich metadata

Assembly-তে type, method, property, reference ও attribute সম্পর্কে metadata থাকে। Reflection, serialization, DI framework এসব metadata ব্যবহার করে।

### একটি ধারণাগত IL example

C#:

```csharp
int total = 10 + 20;
Console.WriteLine(total);
```

এর IL ধারণাগতভাবে constant load, addition, local store এবং method call instruction ধারণ করবে। Developer সাধারণত IL হাতে লেখেন না; compiler তৈরি করে।

### Cross-platform বিষয়ে গুরুত্বপূর্ণ nuance

IL থাকলেই application সব platform-এ চলবে—এমন নিশ্চয়তা নেই। যদি application Windows Registry, COM component বা Windows-only native DLL ব্যবহার করে, তাহলে code cross-platform নাও হতে পারে। Platform independence runtime ও used dependencies—দুটোর ওপর নির্ভর করে।

### Interview-ready answer

> “CIL হলো compiler-generated intermediate code, যা assembly-তে metadata-এর সঙ্গে থাকে। এটি CPU-specific নয়। CLR runtime-এ JIT-এর মাধ্যমে current platform-এর machine code তৈরি করে। এই model cross-platform execution, multi-language interoperability এবং runtime optimization সহজ করে।”

---

## প্রশ্ন ৬: JIT Compiler কীভাবে কাজ করে? সব method কি একসঙ্গে compile হয়?

### সংজ্ঞা

JIT-এর পূর্ণরূপ **Just-In-Time Compiler**। এটি IL method-কে native machine code-এ রূপান্তর করে যখন execution-এর জন্য method প্রয়োজন হয়। সাধারণ ধারণায় সব method application startup-এ একসঙ্গে compile হয় না।

### Method প্রথমবার call হলে

ধরুন assembly-তে ৫০০টি method আছে, কিন্তু একটি request-এ মাত্র ৩০টি method দরকার। JIT প্রয়োজনীয় method-গুলো compile করতে পারে। Compile করা native code process memory-তে থেকে পরবর্তী call-এ reuse হতে পারে।

### Tiered compilation-এর ধারণা

Modern runtime দ্রুত startup-এর জন্য প্রথমে তুলনামূলক দ্রুত compile করা code চালাতে পারে। যে method বারবার চলে বা “hot” হয়, তাকে পরে বেশি optimized version-এ compile করতে পারে। Exact behavior runtime/version/configuration অনুযায়ী বদলাতে পারে।

### JIT-এর সুবিধা

- Current CPU instruction set অনুযায়ী optimize করতে পারে।
- শুধু ব্যবহৃত code compile করা যায়।
- Runtime profile দেখে hot method optimize করার সুযোগ থাকে।

### অসুবিধা বা trade-off

- প্রথম call-এ compilation cost বা startup delay থাকতে পারে।
- Native code memory নেয়।
- কিছু deployment scenario-তে predictable startup দরকার হয়।

### AOT কী?

AOT বা Ahead-of-Time compilation build/publish-এর সময় code native form-এ compile করতে পারে। Startup ও memory-এর কিছু সুবিধা হতে পারে, কিন্তু reflection/dynamic code compatibility, binary size এবং build complexity trade-off হতে পারে। সব project-এ AOT automatically best নয়।

### Interview-ready answer

> “JIT runtime-এ IL method-কে current platform-এর native code-এ compile করে। সাধারণত method প্রয়োজন হলে compile হয় এবং compiled code reuse করা যায়। Modern runtime tiered compilation দিয়ে startup এবং optimized steady-state performance balance করতে পারে। AOT আগে compile করে startup improve করতে পারে, তবে compatibility ও size trade-off আছে।”

---

## প্রশ্ন ৭: CTS এবং CLS কী? দুটির মধ্যে সম্পর্ক কী?

### CTS — Common Type System

CTS বলে .NET-এ type কীভাবে define, represent এবং interact করবে। Value type, reference type, inheritance, visibility, method signature—এসবের common rules দেয়।

```csharp
int first = 10;
System.Int32 second = 20;
Console.WriteLine(first + second);
```

C#-এর `int` হলো `System.Int32`-এর keyword alias। Runtime perspective-এ দুটো একই CTS type।

### CLS — Common Language Specification

CTS অনেক বড় rule set। সব .NET language CTS-এর প্রতিটি feature সমানভাবে প্রকাশ নাও করতে পারে। CLS হলো language interoperability-এর জন্য common subset/rules। Public library CLS-friendly হলে বিভিন্ন .NET language থেকে ব্যবহার সহজ হয়।

### Dictionary analogy

- **CTS** = একটি বড় dictionary এবং সম্পূর্ণ grammar।
- **CLS** = সবাই যে common vocabulary ও grammar বুঝতে রাজি হয়েছে।

### Example

কোনো language একটি unsigned numeric type সম্পূর্ণ support না করলে public API-তে এমন type ব্যবহার interoperability কমাতে পারে। Internal implementation-এ ব্যবহার সমস্যা নাও হতে পারে; public contract-এ consumer language বিবেচনা করতে হয়।

### Interview-ready answer

> “CTS .NET-এর complete type system—সব type কীভাবে declare ও behave করবে তা নির্ধারণ করে। CLS CTS-এর common subset, যা cross-language public API compatibility বাড়ায়। অর্থাৎ সব CLS rule CTS-এর অংশ, কিন্তু CTS-এর সব feature CLS-compliant নাও হতে পারে।”

---

# Part 2: Managed Code, Memory, GC, Stack ও Heap

## প্রশ্ন ৮: Managed code এবং unmanaged code কী?

### Managed code

যে code CLR-এর managed execution environment-এ চলে তাকে managed code বলা হয়। C# দিয়ে modern .NET application-এর অধিকাংশ code managed। CLR type safety, exception, managed memory allocation এবং garbage collection support দেয়।

### Unmanaged code

যে native code CLR-এর managed rules-এর বাইরে চলে তাকে unmanaged code বলা হয়। C/C++ native library, operating-system API বা hardware-specific library উদাহরণ হতে পারে। Unmanaged memory/resource-এর lifetime developer বা native library-কে সঠিকভাবে handle করতে হয়।

### গুরুত্বপূর্ণ correction: Managed code-এ memory leak হতে পারে

এটি বলা ভুল যে managed code কখনো memory leak করে না। GC শুধু **unreachable** managed object clean করতে পারে। Application যদি অপ্রয়োজনীয় object-এর reference ধরে রাখে, সেটি reachable থাকবে এবং GC delete করবে না।

```csharp
public static class BadCache
{
    // Eviction না থাকলে list ক্রমাগত বড় হতে পারে।
    public static List<byte[]> Items { get; } = new();
}

for (int i = 0; i < 10_000; i++)
{
    BadCache.Items.Add(new byte[100_000]);
}
```

এখানে static list প্রতিটি array-এর reference ধরে রাখে। GC দেখবে object-গুলো এখনও reachable, তাই memory reclaim করবে না। এটি managed memory retention/leak-এর উদাহরণ।

### Managed wrapper-এর ভিতরে unmanaged resource

`FileStream`, database connection বা socket C# object হলেও ভিতরে OS file handle/socket-এর মতো unmanaged resource ব্যবহার করতে পারে। তাই দ্রুত cleanup-এর জন্য `Dispose`/`using` দরকার।

```csharp
using FileStream stream = File.OpenRead("report.pdf");
Console.WriteLine(stream.Length);
```

Scope শেষ হলে `Dispose()` call হয় এবং file handle দ্রুত release হয়। Managed `FileStream` object-এর memory পরে GC reclaim করতে পারে।

### তুলনা

| বিষয় | Managed code | Unmanaged code |
|---|---|---|
| Execution | CLR-এর অধীনে | Native/OS environment |
| Managed memory | GC সাহায্য করে | Manual/native ownership rules |
| Type safety | Runtime support বেশি | Language/runtime অনুযায়ী |
| Resource cleanup | GC + `Dispose` pattern | Manual/native API |
| Example | C# business code | Native C/C++ DLL |

### Interview-ready answer

> “Managed code CLR-এর অধীনে চলে এবং GC managed object memory reclaim করে। Unmanaged code native environment-এ চলে এবং resource ownership manual হতে পারে। তবে managed code memory-leak-proof নয়—static cache বা event subscription unwanted reference ধরে রাখলে GC object collect করতে পারে না। File handle বা connection-এর মতো resource `IDisposable` দিয়ে deterministicভাবে release করতে হয়।”

---

## প্রশ্ন ৯: Stack এবং Heap কী? Value type কি সবসময় Stack-এ থাকে?

### Stack-এর সহজ ধারণা

প্রতিটি thread-এর execution stack থাকে। Method call হলে একটি stack frame তৈরি হতে পারে, যেখানে return information ও কিছু local data থাকে। Method return করলে frame pop হয়। Stack allocation/deallocation খুব efficient, কারণ LIFO pattern অনুসরণ করে।

### Heap-এর সহজ ধারণা

Managed heap-এ সাধারণত object allocate হয়, যার lifetime method call-এর বাইরে যেতে পারে। GC reachable object রেখে unreachable object-এর memory reclaim করে।

### প্রচলিত কিন্তু ভুল rule

```text
Value type = Stack
Reference type = Heap
```

এটি beginner shortcut হলেও technical interview-এ পুরোপুরি সঠিক নয়। Type semantics এবং storage location এক বিষয় নয়।

### Example ১: Local value

```csharp
static void Calculate()
{
    int count = 10;
    double price = 50.5;
}
```

এই local value-গুলো implementation অনুযায়ী stack/register-এ থাকতে পারে। JIT optimization exact location বদলাতে পারে।

### Example ২: Class-এর ভেতরে value-type field

```csharp
public class Employee
{
    public int Id { get; set; }
    public decimal Salary { get; set; }
}

var employee = new Employee { Id = 1, Salary = 50_000m };
```

`Employee` object managed heap-এ allocate হলে তার `Id` এবং `Salary` value-type field-ও সেই object-এর memory-এর অংশ। এগুলো আলাদা করে stack-এ থাকে না।

### Example ৩: Array-এর value types

```csharp
int[] numbers = new int[1_000];
```

Array reference type এবং তার element storage managed heap-এ থাকে। Element `int` হলেও array-এর অংশ হিসেবে heap-এ আছে।

### Example ৪: Boxing

```csharp
int number = 10;
object boxed = number;
```

Boxing-এর সময় value copy করে একটি managed object তৈরি হয়। Boxed value heap object-এর মধ্যে থাকে।

### Stack বনাম Heap table

| বিষয় | Stack | Managed Heap |
|---|---|---|
| Ownership | সাধারণত thread-specific | Process-এর managed threads share করতে পারে |
| Lifetime | Stack frame/scope execution-সংশ্লিষ্ট | Reachability ও GC-সংশ্লিষ্ট |
| Allocation | সাধারণত খুব দ্রুত | দ্রুত হতে পারে, পরে GC cost আছে |
| Size | তুলনামূলক সীমিত | বড় dynamic object graph |
| Management | Frame pop | Garbage Collector |

### Interview-ready answer

> “Stack method call frame ও thread-local execution data-এর জন্য ব্যবহৃত হয়, আর managed heap সাধারণত object allocation-এর জন্য। তবে value type সবসময় stack-এ—এটি ভুল। Value type local হলে stack/register-এ থাকতে পারে, class field বা array element হলে heap object-এর অংশ হয়, boxing হলেও heap-এ যায়। Value বনাম reference মূলত copy ও identity semantics বোঝায়, শুধু storage location নয়।”

---

## প্রশ্ন ১০: Garbage Collector কীভাবে কাজ করে? Gen 0, Gen 1 ও Gen 2 কেন?

### GC কী?

Garbage Collector হলো CLR-এর automatic managed-memory manager। Application যে managed object আর ব্যবহার করতে পারবে না, তার memory reclaim করে। Developer-কে C/C++-এর মতো প্রতিটি managed object-এর জন্য `free` বা `delete` call করতে হয় না।

### GC কীভাবে বুঝে object প্রয়োজন নেই?

GC সাধারণত কিছু **root** থেকে reference graph অনুসরণ করে। Root হতে পারে active stack reference, static field, CPU register বা runtime handle। Root থেকে পৌঁছানো যায় এমন object reachable বা live। যেগুলোতে পৌঁছানো যায় না, সেগুলো collect করা যায়।

```csharp
void CreateTemporaryReport()
{
    var report = new byte[10_000];
    // Method শেষে report-এর reference আর কোথাও না থাকলে
    // object ভবিষ্যৎ GC collection-এর candidate।
}
```

Method শেষ হওয়া মাত্র GC অবশ্যই object delete করবে না। Object unreachable হলে পরবর্তী উপযুক্ত collection-এ reclaim হতে পারে।

### Generations কেন?

Runtime একটি বাস্তব observation কাজে লাগায়: অধিকাংশ নতুন object খুব অল্প সময় বাঁচে। একে generational hypothesis বলা হয়।

#### Generation 0

নতুন ও short-lived object প্রথমে সাধারণত Gen 0-তে থাকে। Gen 0 collection তুলনামূলক frequent এবং ছোট area scan করে বলে cheap। Request DTO, temporary string/list প্রভৃতি দ্রুত unreachable হতে পারে।

#### Generation 1

Gen 0 collection survive করা object promotion পেয়ে Gen 1-এ যেতে পারে। এটি short-lived ও long-lived object-এর মাঝামাঝি buffer-এর মতো।

#### Generation 2

দীর্ঘদিন live object Gen 2-এ যায়। Application-wide service, long-lived cache বা configuration object এখানে থাকতে পারে। Gen 2 collection বড় area inspect করতে পারে বলে বেশি expensive।

### Large Object Heap

বড় object সাধারণত আলাদা large-object area-এ allocate হতে পারে। বারবার বড় array/string তৈরি memory pressure ও fragmentation বাড়াতে পারে। Exact threshold/runtime behavior implementation detail হিসেবে বদলাতে পারে, তাই hard-coded assumption নয়—measurement দরকার।

### GC pause কেন হয়?

Memory graph নিরাপদভাবে inspect/relocate করতে runtime-কে কিছু phase-এ managed execution pause করতে হতে পারে। Modern GC concurrent/background technique ব্যবহার করে pause কমানোর চেষ্টা করে। অতিরিক্ত allocation মানে বেশি collection pressure এবং latency বাড়ার সম্ভাবনা।

### GC কখন চলে?

“Heap পুরো ভরে গেলেই শুধু GC চলে”—এটি অতিরিক্ত সরল। Allocation budget, generation pressure, system memory pressure, runtime mode ও explicit requestসহ বিভিন্ন কারণে collection হতে পারে। `GC.Collect()` সাধারণ application code-এ manually call করা উচিত নয়, কারণ runtime সাধারণত উপযুক্ত সময় ভালো বোঝে।

### Memory leak example: Event subscription

```csharp
public sealed class Publisher
{
    public event EventHandler? Updated;
    public void RaiseUpdated() => Updated?.Invoke(this, EventArgs.Empty);
}

public sealed class Subscriber
{
    public void Handle(object? sender, EventArgs e) { }
}

var publisher = new Publisher();
var subscriber = new Subscriber();
publisher.Updated += subscriber.Handle;
```

Publisher দীর্ঘদিন বেঁচে থাকলে তার event delegate subscriber-এর reference ধরে রাখে। Subscriber অন্যভাবে দরকার না হলেও collect হবে না, যতক্ষণ unsubscribe বা publisher release না হয়।

```csharp
publisher.Updated -= subscriber.Handle;
```

### GC performance-এর practical best practice

- Unbounded cache/list রাখবেন না; size/expiry policy দিন।
- Hot path-এ unnecessary temporary allocation profiling-এর পরে কমান।
- বড় buffer বারবার create না করে safe pooling বিবেচনা করা যায়।
- `StringBuilder`, `Span<T>` ইত্যাদি প্রয়োজনমতো ব্যবহার করুন।
- Struct blindly ব্যবহার করবেন না; size, copy frequency ও semantics দেখুন।
- `IDisposable` resource সময়মতো dispose করুন।
- Memory issue হলে profiler/dump দিয়ে retained reference খুঁজুন।

### Interview-ready answer

> “GC managed heap-এর unreachable object reclaim করে। Root থেকে reference graph অনুসরণ করে live object নির্ধারণ করে। অধিকাংশ object short-lived বলে generations ব্যবহার করা হয়—নতুন object Gen 0, survivor Gen 1 এবং long-lived object Gen 2-এ promote হতে পারে। এতে প্রতিবার পুরো heap scan করতে হয় না। কিন্তু reference ধরে রাখলে managed leak হতে পারে, আর file handle বা DB connection-এর জন্য Dispose দরকার।”

---

## প্রশ্ন ১১: Value type এবং reference type-এর আসল পার্থক্য কী?

### মূল পার্থক্য: Copy semantics

Value type variable assign করলে সাধারণভাবে value copy হয়। Reference type variable assign করলে object-এর reference copy হয়। ফলে দুটি reference একই object-কে নির্দেশ করতে পারে।

### Value type example

```csharp
int first = 10;
int second = first;

second = 50;

Console.WriteLine(first);
Console.WriteLine(second);
```

**Output:**

```text
10
50
```

`second = first` করার সময় 10 value copy হয়েছে। পরে `second` বদলালে `first` বদলায়নি।

### Reference type example

```csharp
public sealed class Person
{
    public string Name { get; set; } = string.Empty;
}

var firstPerson = new Person { Name = "Rahat" };
var secondPerson = firstPerson;

secondPerson.Name = "Nila";

Console.WriteLine(firstPerson.Name);
Console.WriteLine(secondPerson.Name);
```

**Output:**

```text
Nila
Nila
```

এখানে দ্বিতীয় `Person` object তৈরি হয়নি। `secondPerson`-এ একই object-এর reference copy হয়েছে। তাই একটি variable দিয়ে property পরিবর্তন করলে অন্য variable দিয়েও পরিবর্তিত value দেখা যায়।

### সাধারণ value types

`byte`, `int`, `long`, `float`, `double`, `decimal`, `bool`, `char`, `enum`, custom `struct`, `DateTime`, `Guid`।

### সাধারণ reference types

`class`, `string`, array, delegate, interface reference, record class।

### Parameter pass-এর গুরুত্বপূর্ণ বিষয়

C# default-এ argument **by value** pass করে। Reference type argument pass করলেও reference-এর একটি copy method-এ যায়। Method object mutate করতে পারে, কিন্তু parameter-কে নতুন object দিলে caller variable বদলায় না।

```csharp
static void Change(Person person)
{
    person.Name = "Changed";             // caller-এর object mutate করে
    person = new Person { Name = "New" }; // local reference-ই বদলায়
}

var person = new Person { Name = "Old" };
Change(person);
Console.WriteLine(person.Name);
```

**Output:**

```text
Changed
```

### Interview-ready answer

> “Value type assignment-এ value copy হয়, তাই copy-গুলো independent। Reference type assignment-এ reference copy হয়, তাই দুই variable একই object নির্দেশ করতে পারে। এটি storage location-এর চেয়ে বেশি গুরুত্বপূর্ণ distinction। Reference type method-এ পাঠালেও default-এ reference নিজেই by value pass হয়; object mutate করা যায়, কিন্তু parameter reassign করলে caller variable বদলায় না।”

---

## প্রশ্ন ১২: Class এবং Struct-এর পার্থক্য কী? কখন কোনটি ব্যবহার করবেন?

### Class

Class একটি reference type। সাধারণত identity, shared reference, inheritance এবং complex mutable lifecycle প্রয়োজন হলে class ব্যবহার করা হয়। Employee, Order, Customer, DbContext এবং service class ভালো উদাহরণ।

```csharp
public sealed class Employee
{
    public int Id { get; init; }
    public string Name { get; set; } = string.Empty;
    public decimal Salary { get; private set; }

    public void IncreaseSalary(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount));

        Salary += amount;
    }
}
```

এখানে Employee-এর identity আছে এবং সময়ের সঙ্গে salary change হতে পারে। একই employee object বিভিন্ন service/reference দিয়ে ব্যবহার করা যৌক্তিক।

### Struct

Struct একটি value type। ছোট, value-like, সাধারণত immutable data-এর জন্য উপযোগী। যেমন coordinate, color, measurement বা ছোট identifier wrapper।

```csharp
public readonly struct Point
{
    public Point(int x, int y)
    {
        X = x;
        Y = y;
    }

    public int X { get; }
    public int Y { get; }
}

var p1 = new Point(10, 20);
var p2 = p1; // value copy
```

### কেন বড় mutable struct বিপজ্জনক?

Struct assignment ও parameter passing-এ copy হতে পারে। বড় struct হলে copy cost বাড়ে। Mutable struct copy পরিবর্তন করলে original না বদলানো unexpected bug তৈরি করতে পারে।

```csharp
public struct Counter
{
    public int Value { get; set; }
}

var first = new Counter { Value = 10 };
var second = first;
second.Value++;

Console.WriteLine(first.Value);  // 10
Console.WriteLine(second.Value); // 11
```

### Inheritance

Class অন্য class inherit করতে পারে। Struct অন্য class/struct inherit করতে পারে না, কারণ সব struct `System.ValueType` lineage-এর অংশ; তবে interface implement করতে পারে।

### Nullability

Class reference null হতে পারে যদি nullable rules allow করে। Non-nullable struct সরাসরি null নয়, তবে `Point?` বা `Nullable<Point>` null হতে পারে।

### সিদ্ধান্ত নেওয়ার guideline

Struct বিবেচনা করুন যদি type:

- logically একটি single value represent করে;
- ছোট হয়;
- immutable হয়;
- frequently boxed না হয়;
- identity-এর বদলে value equality উপযুক্ত হয়।

অন্যথায় class safer default। “Struct Stack-এ যায়, তাই fast”—শুধু এই কারণে struct নির্বাচন করা উচিত নয়।

### Interview-ready answer

> “Class reference type এবং identity, inheritance ও shared mutable object-এর জন্য ভালো। Struct value type; copy-by-value semantics এবং ছোট immutable value-এর জন্য ভালো। Struct সবসময় stack-এ থাকে না। বড় বা mutable struct copy cost ও surprising behavior তৈরি করতে পারে, তাই শুধু performance-এর ধারণায় struct নয়—domain semantics ও measurement দেখে সিদ্ধান্ত নেব।”

---

## প্রশ্ন ১৩: Boxing এবং Unboxing কী? Performance কেন কমতে পারে?

### Boxing

Value type-কে `object` বা implemented interface reference হিসেবে ব্যবহার করতে একটি wrapper object-এ copy করা হলে boxing হয়।

```csharp
int number = 10;
object boxedNumber = number;
```

এখানে `number`-এর value একটি object representation-এ copy হয়েছে। `boxedNumber` original local-এর address নয়।

### প্রমাণ: Original value বদলাবে না

```csharp
int number = 10;
object boxed = number;
number = 50;

Console.WriteLine(boxed);
Console.WriteLine(number);
```

**Output:**

```text
10
50
```

### Unboxing

Boxed object থেকে exact compatible value type বের করতে explicit cast লাগে।

```csharp
object boxed = 10;
int result = (int)boxed;
```

ভুল type cast করলে runtime exception:

```csharp
object boxed = 10;
long result = (long)boxed; // InvalidCastException
```

Box-এর ভেতরের exact type `int`; সরাসরি `long` unbox করা যায় না। আগে int হিসেবে unbox করে পরে numeric conversion করতে হবে।

```csharp
long result = (int)boxed;
```

### Performance impact

- Heap allocation হতে পারে।
- Value copy হয়।
- পরে GC pressure বাড়ে।
- Unboxing-এ type check/cast লাগে।

একবার boxing নিয়ে ভয় পাওয়ার প্রয়োজন নেই। কিন্তু high-frequency loop-এ হাজার/লাখ boxing allocation performance কমাতে পারে। Generic collection এই সমস্যা কমায়।

```csharp
// পুরোনো non-generic style: value boxing হতে পারে
ArrayList oldList = new();
oldList.Add(10);

// Generic: int সরাসরি int হিসেবে থাকে
List<int> numbers = new();
numbers.Add(10);
```

### Interview-ready answer

> “Boxing হলো value type-কে object বা interface representation-এ copy করা, এবং unboxing হলো boxed value-কে exact value type-এ cast করে বের করা। Boxing allocation ও copy এবং unboxing runtime type check তৈরি করতে পারে। Hot path-এ বেশি হলে GC pressure বাড়ে, তাই generic collection/API ব্যবহার করে unnecessary boxing এড়াই।”

---

## প্রশ্ন ১৪: `string` immutable কেন? `StringBuilder` কখন দরকার?

### Immutable মানে কী?

String object তৈরি হওয়ার পর তার character content পরিবর্তন হয় না। যে operation দেখতে string পরিবর্তন করছে, সেটি সাধারণত নতুন string result তৈরি করে।

```csharp
string name = "Rahat";
string upper = name.ToUpperInvariant();

Console.WriteLine(name);  // Rahat
Console.WriteLine(upper); // RAHAT
```

`ToUpperInvariant()` original `name` বদলায়নি; নতুন result দিয়েছে।

### Concatenation-এর ভিতরে কী হয়?

```csharp
string message = "Hello";
message = message + " Rahat";
```

দ্বিতীয় line-এ পুরোনো `Hello` object পরিবর্তন না করে `Hello Rahat` content-এর নতুন string result তৈরি হয় এবং `message` নতুন reference নেয়। পুরোনো string অন্য reference না থাকলে future GC candidate।

### String immutable হওয়ার সুবিধা

- Multiple code নিরাপদে একই string share করতে পারে।
- Hash code ও dictionary key behavior stable থাকে।
- String intern pool সম্ভব হয়।
- Security-sensitive text path/connection string unexpected mutation থেকে রক্ষা পায়।
- Concurrent read সহজ।

### Loop-এ সমস্যা

```csharp
string csv = string.Empty;
for (int i = 1; i <= 10_000; i++)
{
    csv += i + ",";
}
```

প্রতিবার বড় হতে থাকা content copy করে নতুন string তৈরি হতে পারে। বহু temporary allocation ও total copying cost বাড়ে।

### StringBuilder solution

```csharp
var builder = new StringBuilder();

for (int i = 1; i <= 10_000; i++)
{
    builder.Append(i);
    builder.Append(',');
}

string csv = builder.ToString();
```

`StringBuilder` internal character buffer reuse/expand করে। প্রতিটি append-এ সম্পূর্ণ final string নতুন করে তৈরি করার প্রয়োজন কমে। শেষে একবার `ToString()` final immutable string দেয়।

### সব concatenation-এ কি StringBuilder?

না।

```csharp
string fullName = firstName + " " + lastName;
string message = $"Order {orderId} created";
```

অল্প কয়েকটি known concatenation compiler/runtime efficiently handle করতে পারে। Simple code-এর readability নষ্ট করে অকারণে `StringBuilder` নয়। বড় loop বা incremental unknown-size text building-এ এটি বেশি উপকারী।

### Interview-ready answer

> “String immutable, অর্থাৎ তৈরি হওয়ার পর content বদলায় না; পরিবর্তনধর্মী operation নতুন string দেয়। এতে safe sharing, stable hashing ও thread-safe reading সুবিধা হয়। কিন্তু loop-এ repeated concatenation temporary allocation ও copying বাড়ায়, তাই বড় incremental text তৈরিতে StringBuilder ব্যবহার করি। দুই-তিনটি simple concatenation-এ StringBuilder প্রয়োজন নেই।”

---

## প্রশ্ন ১৫: Constructor কী? পাঁচ ধরনের constructor example-সহ ব্যাখ্যা করুন।

### Constructor-এর মূল ধারণা

Constructor class-এর একটি special member, যা `new` দিয়ে object তৈরি ও initialize করার সময় চলে। এর নাম সাধারণত class-এর নামের মতো এবং return type লেখা হয় না। Constructor object-কে valid initial state-এ আনার জায়গা।

### ১. Parameterless বা default-style constructor

```csharp
public class Employee
{
    public string Name { get; set; }

    public Employee()
    {
        Name = "Unknown";
        Console.WriteLine("Employee created");
    }
}

var employee = new Employee();
Console.WriteLine(employee.Name);
```

**Output:**

```text
Employee created
Unknown
```

যদি কোনো instance constructor নিজে না লেখেন, compiler একটি implicit parameterless constructor দিতে পারে। কিন্তু parameterized constructor লিখলে সেই implicit constructor আর automatic নাও থাকে।

### ২. Parameterized constructor

Required data নিয়ে valid object তৈরি করে।

```csharp
public class Employee
{
    public Employee(string name, decimal salary)
    {
        if (string.IsNullOrWhiteSpace(name))
            throw new ArgumentException("Name is required", nameof(name));
        if (salary < 0)
            throw new ArgumentOutOfRangeException(nameof(salary));

        Name = name;
        Salary = salary;
    }

    public string Name { get; }
    public decimal Salary { get; }
}

var employee = new Employee("Rahat", 50_000m);
```

এই design-এ invalid name/salary দিয়ে object তৈরি ঠেকানো হয়েছে।

### ৩. Copy constructor pattern

C# class-এর জন্য language automatic copy constructor দেয় না; developer pattern হিসেবে লিখতে পারেন।

```csharp
public class Employee
{
    public Employee(string name) => Name = name;
    public Employee(Employee source) => Name = source.Name;

    public string Name { get; set; }
}

var first = new Employee("Rahat");
var copy = new Employee(first);
copy.Name = "Nila";

Console.WriteLine(first.Name); // Rahat
Console.WriteLine(copy.Name);  // Nila
```

Nested reference property থাকলে shallow copy বনাম deep copy ঠিক করতে হবে।

### ৪. Static constructor

Type প্রথম ব্যবহারের আগে static initialization-এর জন্য runtime একবার চালায়। Parameter/access modifier লেখা যায় না এবং সরাসরি call করা যায় না।

```csharp
public class TaxCalculator
{
    public static readonly decimal VatRate;

    static TaxCalculator()
    {
        VatRate = 0.15m;
        Console.WriteLine("Static initialization");
    }
}
```

Static constructor throw করলে type initialization failure হতে পারে; heavy I/O এখানে বিপজ্জনক।

### ৫. Private constructor

Class-এর বাইরে `new` ঠেকায়। Static factory, controlled creation বা singleton implementation-এ দেখা যায়।

```csharp
public sealed class AppSettings
{
    private AppSettings() { }

    public static AppSettings Instance { get; } = new();
}
```

তবে ASP.NET Core-এ singleton object নিজে বানানোর চেয়ে DI container-এর `AddSingleton` অধিকাংশ service-এর জন্য ভালো, কারণ test ও dependency management সহজ হয়।

### Constructor chaining

```csharp
public class Product
{
    public Product(string name) : this(name, 0m) { }

    public Product(string name, decimal price)
    {
        Name = name;
        Price = price;
    }

    public string Name { get; }
    public decimal Price { get; }
}
```

Repeated initialization logic কমে।

### Interview-ready answer

> “Constructor object creation-এর সময় initial valid state তৈরি করে। Parameterless, parameterized, developer-defined copy constructor, runtime-called static constructor এবং controlled creation-এর private constructor দেখা যায়। Constructor-এ required dependency ও invariant নেওয়া ভালো, তবে slow network/database call করা উচিত নয়।”

---

## প্রশ্ন ১৬: Primary Constructor কী?

Primary constructor class/struct declaration-এর সঙ্গে parameter declare করার concise syntax। Parameter class body-তে ব্যবহার করা যায়।

```csharp
public sealed class Greeter(string prefix)
{
    public string Greet(string name)
    {
        return $"{prefix}, {name}!";
    }
}

var greeter = new Greeter("Hello");
Console.WriteLine(greeter.Greet("Rahat"));
```

**Output:**

```text
Hello, Rahat!
```

### গুরুত্বপূর্ণ nuance

Primary constructor parameter automatic public property নয়। `prefix` parameter class body-তে ব্যবহার হয়েছে, কিন্তু `greeter.prefix` public member নয়। Property চাইলে explicit property লিখতে হবে।

```csharp
public sealed class Employee(string name)
{
    public string Name { get; } =
        string.IsNullOrWhiteSpace(name)
            ? throw new ArgumentException("Name required", nameof(name))
            : name;
}
```

### কখন ব্যবহার করবেন?

- Dependency নেওয়া ছোট service/class।
- Boilerplate constructor assignment কমাতে।
- Simple immutable initialization।

Validation বা বহু initialization step থাকলে normal constructor অনেক সময় বেশি readable।

---

## প্রশ্ন ১৭: `readonly`, `const` এবং `static readonly`-এর পার্থক্য কী?

### `const`

Compile-time constant। Declaration-এ value দিতে হয়, implicitly static, এবং limited compile-time types ব্যবহার করা যায়।

```csharp
public const int MaximumPageSize = 100;
```

Consumer assembly-তে const value inline হতে পারে। Library const বদলালে consumer rebuild না করলে পুরোনো value থাকতে পারে। Public evolving value-এর জন্য `static readonly` নিরাপদ হতে পারে।

### Instance `readonly`

Field declaration বা instance constructor-এ assign করা যায়। প্রতিটি object-এর value আলাদা হতে পারে; পরে reassign করা যায় না।

```csharp
public sealed class Order
{
    private readonly Guid _id;

    public Order()
    {
        _id = Guid.NewGuid();
    }
}
```

### `static readonly`

পুরো type-এর জন্য একটি value; declaration বা static constructor-এ set হয়। Runtime-calculated value নিতে পারে।

```csharp
public static readonly DateTime ApplicationStartedAt = DateTime.UtcNow;
```

### Readonly reference মানে object immutable নয়

```csharp
private readonly List<string> _names = new();

public void Add(string name)
{
    _names.Add(name); // বৈধ: list object mutate হচ্ছে
    // _names = new List<string>(); // অবৈধ: field reassign
}
```

`readonly` reference reassign ঠেকায়, referenced object-এর content পরিবর্তন নয়।

### Interview-ready answer

> “const compile-time এবং implicitly static; readonly instance field constructor-এ set হয়ে পরে reassign হয় না; static readonly type-level runtime value। Readonly reference object-কে deep immutable করে না—শুধু field-কে অন্য reference দেওয়া ঠেকায়।”

---

# Part 3: OOP, Interface, Coupling ও Polymorphism

## প্রশ্ন ১৮: Encapsulation কী? শুধু field private করাই কি যথেষ্ট?

### সংজ্ঞা

Encapsulation হলো object-এর state ও সেই state পরিবর্তনের valid behavior এক জায়গায় রাখা, এবং বাইরের code-কে controlled access দেওয়া। শুধু data লুকানো নয়; invalid state তৈরি হওয়া ঠেকানোই মূল উদ্দেশ্য।

### খারাপ design

```csharp
public class BankAccount
{
    public decimal Balance { get; set; }
}

var account = new BankAccount();
account.Balance = -1_000_000m;
```

যে কেউ negative বা arbitrary balance বসাতে পারে। Business invariant সুরক্ষিত নয়।

### Encapsulated design

```csharp
public sealed class BankAccount
{
    public decimal Balance { get; private set; }

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount),
                "Deposit must be positive.");

        Balance += amount;
    }

    public bool TryWithdraw(decimal amount)
    {
        if (amount <= 0 || amount > Balance)
            return false;

        Balance -= amount;
        return true;
    }
}

var account = new BankAccount();
account.Deposit(1_000m);
bool success = account.TryWithdraw(200m);

Console.WriteLine(success);
Console.WriteLine(account.Balance);
```

**Output:**

```text
True
800
```

### কেন ভালো?

- Balance বাইরে থেকে arbitrary set করা যায় না।
- Deposit rule এক জায়গায়।
- Withdrawal-এর insufficient balance rule object নিজে enforce করে।
- Future-এ audit event বা fee calculation একই method-এ যোগ করা যায়।

### Interview-ready answer

> “Encapsulation হলো state ও behavior class-এর মধ্যে রেখে state change controlled করা। Private field শুধু mechanism; আসল লক্ষ্য invariant রক্ষা। যেমন Balance-এর public setter না দিয়ে Deposit ও Withdraw method-এ positive amount এবং sufficient balance validate করলে invalid account state তৈরি করা যায় না।”

---

## প্রশ্ন ১৯: Inheritance কী? কখন inheritance ব্যবহার না করাই ভালো?

### সংজ্ঞা

Inheritance-এ derived/child class base/parent class-এর accessible member পায় এবং behavior extend/override করতে পারে। এটি genuine “is-a” relationship প্রকাশ করতে পারে।

```csharp
public abstract class Employee
{
    protected Employee(string name) => Name = name;

    public string Name { get; }
    public abstract decimal CalculateMonthlyPay();
}

public sealed class SalariedEmployee(string name, decimal salary)
    : Employee(name)
{
    public override decimal CalculateMonthlyPay() => salary;
}

public sealed class HourlyEmployee(string name, decimal rate, int hours)
    : Employee(name)
{
    public override decimal CalculateMonthlyPay() => rate * hours;
}
```

### Access modifier বিষয়ে

- `private` member child class সরাসরি access করতে পারে না।
- `protected` child class access করতে পারে।
- `public` সবাই access করতে পারে।
- Base class public/protected behavior child পায়; private state base-এর method দিয়ে ব্যবহৃত হতে পারে।

### Inheritance-এর সমস্যা

- Child base implementation-এর সঙ্গে tightly coupled হয়।
- Base change বহু derived class-এ ripple effect দিতে পারে।
- Deep hierarchy বুঝতে কঠিন।
- শুধু code reuse-এর জন্য ভুল “is-a” relation তৈরি হয়।

### Composition alternative

```csharp
public interface IPayCalculator
{
    decimal Calculate();
}

public sealed class Employee
{
    private readonly IPayCalculator _calculator;

    public Employee(string name, IPayCalculator calculator)
    {
        Name = name;
        _calculator = calculator;
    }

    public string Name { get; }
    public decimal GetPay() => _calculator.Calculate();
}
```

Calculator object বদলে behavior বদলানো যায়; Employee hierarchy বাড়ে না।

### Interview-ready answer

> “Inheritance genuine is-a relation এবং stable common contract থাকলে useful। Derived class base behavior reuse বা override করে। কিন্তু এটি tight coupling ও fragile hierarchy তৈরি করতে পারে। শুধু behavior reuse-এর জন্য composition/strategy বেশি flexible; তাই composition over inheritance একটি useful guideline, absolute rule নয়।”

---

## প্রশ্ন ২০: Polymorphism কী? Compile-time ও runtime polymorphism কী?

### সহজ অর্থ

Polymorphism মানে “একই interface বা operation, ভিন্ন object অনুযায়ী ভিন্ন behavior”। Caller common contract ব্যবহার করে; actual implementation পরিবর্তিত হতে পারে।

### Compile-time polymorphism: Method overloading

```csharp
public sealed class Calculator
{
    public int Add(int a, int b) => a + b;
    public decimal Add(decimal a, decimal b) => a + b;
    public int Add(int a, int b, int c) => a + b + c;
}

var calculator = new Calculator();
Console.WriteLine(calculator.Add(2, 3));
Console.WriteLine(calculator.Add(2.5m, 3.5m));
```

Compiler argument count/type দেখে কোন overload call হবে ঠিক করে। Return type শুধু বদলে overload করা যায় না।

### Runtime polymorphism: Method overriding

```csharp
public abstract class Payment
{
    public abstract void Pay(decimal amount);
}

public sealed class CardPayment : Payment
{
    public override void Pay(decimal amount) =>
        Console.WriteLine($"Card payment: {amount}");
}

public sealed class MobilePayment : Payment
{
    public override void Pay(decimal amount) =>
        Console.WriteLine($"Mobile payment: {amount}");
}

Payment payment = new MobilePayment();
payment.Pay(500m);
```

**Output:**

```text
Mobile payment: 500
```

Variable-এর compile-time type `Payment`, actual object `MobilePayment`; runtime override নির্বাচন করেছে।

### বাস্তব সুবিধা

```csharp
static void Checkout(Payment payment, decimal total)
{
    payment.Pay(total);
}
```

Checkout method card/mobile সম্পর্কে জানে না। নতুন payment type যোগ করলে common contract দিয়ে ব্যবহার করা যায়।

### Interview-ready answer

> “Polymorphism একই contract দিয়ে ভিন্ন implementation ব্যবহার করতে দেয়। Method overloading-এ compiler parameter দেখে method নির্বাচন করে—এটি compile-time polymorphism। Virtual/abstract method override-এ actual object type অনুযায়ী runtime implementation চলে—এটি runtime polymorphism।”

---

## প্রশ্ন ২১: Abstraction কী? Encapsulation থেকে আলাদা কীভাবে?

### Abstraction

Abstraction complex implementation detail লুকিয়ে user/client-কে প্রয়োজনীয় operation বা contract দেখায়। গাড়ি চালাতে driver-কে engine combustion algorithm জানতে হয় না; steering, brake ও accelerator জানলেই হয়।

```csharp
public interface IEmailSender
{
    Task SendAsync(string recipient, string message,
        CancellationToken cancellationToken);
}
```

Caller জানে `SendAsync` দিয়ে email পাঠানো যায়। SMTP connection, authentication, retry বা provider API-এর detail interface লুকায়।

### Encapsulation বনাম Abstraction

| বিষয় | Encapsulation | Abstraction |
|---|---|---|
| প্রশ্ন | State কীভাবে সুরক্ষিত? | Client কী ব্যবহার করবে? |
| Focus | Data + valid behavior | Essential contract |
| Mechanism | private field, controlled method | interface, abstract class, public API |
| Example | Balance private | `Withdraw()` operation প্রকাশ |

দুটি একসঙ্গে কাজ করে। `BankAccount` balance encapsulate করে; `Deposit`/`Withdraw` abstraction দেয়।

### Interview-ready answer

> “Abstraction প্রয়োজনীয় capability দেখায় এবং implementation detail লুকায়। Encapsulation object-এর state ও invariant controlled access-এর মাধ্যমে রক্ষা করে। ATM-এর Withdraw operation abstraction, আর balance সরাসরি set করতে না দিয়ে validation দিয়ে বদলানো encapsulation।”

---

## প্রশ্ন ২২: Interface কী? Interface কীভাবে loose coupling ও polymorphism দেয়?

### Interface হলো contract

Interface বলে implementation-কে কোন member provide করতে হবে। Caller implementation detail নয়, contract-এর ওপর depend করতে পারে। Interface নিজে সাধারণত object create করার concrete recipe নয়। Modern C# interface কিছু default/static member support করলেও business abstraction-এর মূল ধারণা contract।

```csharp
public interface IAnimal
{
    void MakeSound();
}

public sealed class Dog : IAnimal
{
    public void MakeSound() => Console.WriteLine("Bark");
}

public sealed class Cat : IAnimal
{
    public void MakeSound() => Console.WriteLine("Meow");
}
```

### একই interface দিয়ে multiple object handle

```csharp
IAnimal[] animals = { new Dog(), new Cat() };

foreach (IAnimal animal in animals)
{
    animal.MakeSound();
}
```

**Output:**

```text
Bark
Meow
```

Loop concrete type জানে না। এটিই interface-based polymorphism।

### Multiple interface

একটি class একাধিক interface implement করতে পারে:

```csharp
public interface IPrintable { void Print(); }
public interface IExportable { void Export(); }

public sealed class Report : IPrintable, IExportable
{
    public void Print() { }
    public void Export() { }
}
```

C# class একসঙ্গে একটি base class inherit করতে পারে, কিন্তু multiple interface implement করতে পারে।

### Loose coupling example

```csharp
public interface ILogger
{
    void Log(string message);
}

public sealed class FileLogger : ILogger
{
    public void Log(string message) =>
        Console.WriteLine($"File: {message}");
}

public sealed class DatabaseLogger : ILogger
{
    public void Log(string message) =>
        Console.WriteLine($"Database: {message}");
}

public sealed class UserService
{
    private readonly ILogger _logger;

    public UserService(ILogger logger)
    {
        _logger = logger;
    }

    public void CreateUser(string name)
    {
        _logger.Log($"User {name} created");
    }
}
```

`UserService` FileLogger-এর ওপর সরাসরি depend করে না। Configuration/DI-তে implementation বদলালেও service-এর business code বদলাতে হয় না।

### Interface কখন unnecessary?

প্রতিটি class-এর জন্য mechanical `IClassName` বানানো দরকার নেই। Multiple implementation, external boundary, test seam বা architectural boundary না থাকলে concrete class যথেষ্ট হতে পারে। অযথা interface code navigation ও complexity বাড়ায়।

### Interview-ready answer

> “Interface একটি contract, যা implementing class-কে নির্দিষ্ট capability দিতে বাধ্য করে। Caller concrete class নয় interface-এর ওপর depend করলে implementation বদলানো সহজ হয় এবং loose coupling পাওয়া যায়। একই interface-এর Dog ও Cat-কে IAnimal হিসেবে ব্যবহার runtime polymorphism দেয়। তবে meaningful boundary ছাড়া প্রতিটি class-এর interface বানানো overengineering।”

---

## প্রশ্ন ২৩: Abstract class এবং Interface-এর পার্থক্য কী?

### Abstract class

Direct object তৈরি করা যায় না। Shared field, constructor, implemented method এবং abstract method রাখতে পারে। Closely related types-এর common state/behavior থাকলে উপযোগী।

```csharp
public abstract class NotificationSender
{
    protected NotificationSender(string senderName)
    {
        SenderName = senderName;
    }

    protected string SenderName { get; }

    protected void Validate(string message)
    {
        if (string.IsNullOrWhiteSpace(message))
            throw new ArgumentException("Message required");
    }

    public abstract Task SendAsync(string message);
}
```

### Interface

Capability contract হিসেবে ভালো এবং এক class একাধিক interface implement করতে পারে। Shared instance state/constructor দেয় না।

```csharp
public interface INotificationSender
{
    Task SendAsync(string message);
}
```

### তুলনা

| বিষয় | Abstract class | Interface |
|---|---|---|
| Object | সরাসরি তৈরি নয় | সরাসরি তৈরি নয় |
| Constructor | থাকতে পারে | instance constructor নেই |
| Instance field/state | থাকতে পারে | instance field নয় |
| Multiple use | এক base class | বহু interface implement |
| Best fit | Related family + shared implementation | Capability/contract + interchangeable implementation |

### সিদ্ধান্ত

- “এটি কী?” এবং shared state/behavior—abstract base class বিবেচনা।
- “এটি কী করতে পারে?” এবং alternative implementation—interface বিবেচনা।
- দুটো একসঙ্গেও হতে পারে: abstract base class একটি interface implement করে common behavior দিতে পারে।

### Interview-ready answer

> “Interface capability contract এবং multiple implementation/multiple interface support-এর জন্য ভালো। Abstract class related type family-তে shared state, constructor ও common implementation দিতে পারে। একটি class একটি base class inherit করে, কিন্তু বহু interface implement করতে পারে। Choice reuse-এর চেয়ে domain relation ও change requirement দেখে করব।”

---

## প্রশ্ন ২৪: Tight Coupling, Loose Coupling এবং Ripple Effect কী?

### Coupling কী?

Coupling মাপে একটি module/class অন্য module-এর concrete detail-এর ওপর কতটা নির্ভরশীল। Dependency সম্পূর্ণ এড়ানো যায় না; software component কাজ করতে একে অন্যকে ব্যবহার করে। লক্ষ্য হলো dependency clear, minimal এবং stable boundary-র দিকে রাখা।

### Tight coupling example

```csharp
public sealed class UserService
{
    private readonly FileLogger _logger = new FileLogger();

    public void CreateUser(string name)
    {
        // user creation logic
        _logger.Log($"Created {name}");
    }
}
```

সমস্যা:

- `UserService` নিজে FileLogger তৈরি করছে।
- DatabaseLogger/CloudLogger দিতে UserService বদলাতে হবে।
- Unit test-এ real file behavior এড়ানো কঠিন।
- FileLogger constructor বদলালে UserService-ও বদলাতে পারে।

### Loose coupling

```csharp
public sealed class UserService(ILogger logger)
{
    public void CreateUser(string name)
    {
        logger.Log($"Created {name}");
    }
}
```

Dependency বাইরে থেকে আসে এবং stable abstraction-এর ওপর নির্ভর করে।

### Ripple effect

পানিতে পাথর ফেললে ঢেউ চারদিকে ছড়ায়—software-এ একটি ছোট class/change-এর কারণে অনেক unrelated module পরিবর্তন করতে হলে সেটি ripple effect। Tight coupling ripple effect বাড়ায়।

উদাহরণ: PaymentGateway-এর constructor change করায় OrderService, InvoiceService, ReportController ও tests—সব পরিবর্তন করতে হচ্ছে। Factory/DI boundary থাকলে পরিবর্তন composition root-এ সীমিত হতে পারে।

### Loose coupling মানে zero coupling নয়

Interface-ও dependency। কিন্তু interface তুলনামূলক stable contract, implementation detail বদলালেও consumer অপরিবর্তিত থাকতে পারে। অতিরিক্ত abstraction আবার indirect complexity তৈরি করে।

### Interview-ready answer

> “Coupling হলো module-গুলোর dependency-এর মাত্রা। Concrete class নিজে create ও internal detail জানলে tight coupling হয়, ফলে change-এর ripple effect বাড়ে। Interface এবং dependency injection দিয়ে dependency explicit ও replaceable করলে loose coupling হয়। তবে zero coupling সম্ভব নয়; stable meaningful boundary তৈরি করাই লক্ষ্য।”

---

## প্রশ্ন ২৫: SOLID principles বাস্তব project example-সহ ব্যাখ্যা করুন।

### S — Single Responsibility Principle

একটি class-এর পরিবর্তনের একটি প্রধান কারণ থাকা উচিত। এটি “একটি method” নয়; cohesive responsibility বোঝায়।

**খারাপ:** `InvoiceService` invoice calculate, database save, PDF generate ও email—সব করে। Tax rule, DB, PDF library বা email provider—যেকোনো পরিবর্তনে একই class বদলায়।

**ভালো decomposition:**

```csharp
public interface IInvoiceCalculator
{
    Invoice Calculate(Order order);
}

public interface IInvoiceRepository
{
    Task SaveAsync(Invoice invoice, CancellationToken ct);
}

public interface IInvoicePdfGenerator
{
    byte[] Generate(Invoice invoice);
}
```

প্রতিটি component-এর আলাদা reason to change।

### O — Open/Closed Principle

Stable tested code modification কম করে নতুন behavior extension-এর মাধ্যমে যোগ করার ব্যবস্থা।

```csharp
public interface IVatStrategy
{
    decimal Calculate(decimal amount);
}

public sealed class StandardVat : IVatStrategy
{
    public decimal Calculate(decimal amount) => amount * 0.15m;
}

public sealed class ExemptVat : IVatStrategy
{
    public decimal Calculate(decimal amount) => 0m;
}
```

নতুন VAT policy-তে বড় `switch`-এ পুরোনো calculation বদলানোর বদলে নতুন strategy যোগ করা যায়। তবে type মাত্র দুটো এবং change unlikely হলে strategy hierarchy অতিরিক্ত হতে পারে।

### L — Liskov Substitution Principle

Base type-এর জায়গায় subtype বসালে expected contract ভাঙবে না।

**ভুল design:**

```csharp
public class Bird
{
    public virtual void Fly() { }
}

public class Penguin : Bird
{
    public override void Fly() =>
        throw new NotSupportedException();
}
```

Caller সব Bird উড়বে ধরে নিলে Penguin substitution contract ভাঙে। ভালো model:

```csharp
public interface IBird { }
public interface IFlyingBird : IBird { void Fly(); }

public sealed class Eagle : IFlyingBird
{
    public void Fly() { }
}

public sealed class Penguin : IBird { }
```

### I — Interface Segregation Principle

Consumer-কে অপ্রয়োজনীয় method implement/depend করাবেন না।

**খারাপ:**

```csharp
public interface IMachine
{
    void Print();
    void Scan();
    void Fax();
}
```

SimplePrinter-কে Scan/Fax-এর fake implementation দিতে হবে। ভালো:

```csharp
public interface IPrinter { void Print(); }
public interface IScanner { void Scan(); }
public interface IFax { void Fax(); }
```

### D — Dependency Inversion Principle

High-level business policy low-level concrete detail-এর ওপর নয়, abstraction-এর ওপর depend করবে।

```csharp
public interface IPaymentGateway
{
    Task<string> ChargeAsync(decimal amount, CancellationToken ct);
}

public sealed class CheckoutService(IPaymentGateway gateway)
{
    public Task<string> CheckoutAsync(decimal amount, CancellationToken ct)
        => gateway.ChargeAsync(amount, ct);
}
```

High-level checkout policy payment provider SDK সরাসরি জানে না। Infrastructure adapter interface implement করে।

### SOLID-এর ভুল ব্যবহার

- প্রতিটি এক-line class-এর interface বানানো।
- একটি simple use case ১৫ layer পার করা।
- Future-এ হয়তো লাগবে ভেবে unused abstraction তৈরি।
- Pattern follow করতে business flow unreadable করা।

SOLID guideline; simplicity, cohesion, testability ও real change pressure-এর সঙ্গে balance করতে হয়।

### Interview-ready answer

> “SOLID maintainable object design-এর পাঁচ guideline: SRP responsibility cohesive রাখে, OCP extension সহজ করে, LSP subtype contract রক্ষা করে, ISP client-specific ছোট interface দেয়, এবং DIP high-level policy-কে abstraction-এর ওপর রাখে। আমি এগুলো blindly class count বাড়াতে নয়, change impact ও coupling কমাতে ব্যবহার করি।”

---

# Part 4: Delegate, Generics, LINQ, Reflection ও Modern Memory APIs

## প্রশ্ন ২৬: Delegate কী? কেন method-কে variable-এর মতো রাখা দরকার?

### সংজ্ঞা

Delegate একটি type-safe method reference। কোন signature-এর method রাখা যাবে delegate type সেটি নির্ধারণ করে। পরে method call করা, parameter হিসেবে পাঠানো বা callback register করা যায়।

```csharp
public delegate void MessageDelegate(string message);

static void PrintMessage(string message)
{
    Console.WriteLine(message);
}

MessageDelegate handler = PrintMessage;
handler("Hello from delegate");
```

**Output:**

```text
Hello from delegate
```

### Method parameter হিসেবে delegate

```csharp
static void ProcessOrder(int orderId, Action<string> notify)
{
    Console.WriteLine($"Processing order {orderId}");
    notify($"Order {orderId} completed");
}

ProcessOrder(101, message => Console.WriteLine($"SMS: {message}"));
ProcessOrder(102, message => Console.WriteLine($"Email: {message}"));
```

`ProcessOrder` notification কীভাবে যাবে জানে না। Caller behavior pass করছে। এটি callback এবং strategy-like flexibility।

### `Action`, `Func`, `Predicate`

- `Action<T>` parameter নেয়, value return করে না।
- `Func<T, TResult>` parameter নেয় এবং result return করে। শেষ generic type result।
- `Predicate<T>` একটি `T` নিয়ে `bool` দেয়।

```csharp
Func<int, int, int> add = (a, b) => a + b;
Predicate<int> isAdultAge = age => age >= 18;
Action<string> print = Console.WriteLine;

Console.WriteLine(add(10, 20));
Console.WriteLine(isAdultAge(25));
print("Done");
```

### Multicast delegate ও exception nuance

এক delegate একাধিক method refer করতে পারে। Invocation list order-এ চলে; একটি handler exception ছুড়লে পরের handler নাও চলতে পারে। Return value থাকা multicast delegate-এ direct call-এর result সাধারণত শেষ handler-এর result—তাই business result aggregation-এর জন্য পরিষ্কার design দরকার।

### Delegate বনাম Event

Event delegate-এর ওপর publish/subscribe restriction। Class-এর বাইরে subscriber subscribe/unsubscribe করতে পারে, কিন্তু publisher-এর event invoke করতে পারে না।

### Interview-ready answer

> “Delegate type-safe method reference। Callback, event, strategy এবং LINQ lambda-এর ভিত্তি। Action result ছাড়া, Func result-সহ common built-in delegate। Method parameter হিসেবে delegate দিলে caller behavior inject করতে পারে, ফলে code flexible হয়।”

---

## প্রশ্ন ২৭: Generics কী এবং কেন ব্যবহার করা হয়?

### Generics ছাড়া সমস্যা

```csharp
public static void Print(int value) => Console.WriteLine(value);
public static void Print(string value) => Console.WriteLine(value);
public static void Print(decimal value) => Console.WriteLine(value);
```

একই logic type অনুযায়ী বারবার লেখা হচ্ছে। `object` নিলে compile-time type safety কমে এবং value type boxing হতে পারে।

### Generic method

```csharp
public static void Print<T>(T value)
{
    Console.WriteLine(value);
}

Print(10);
Print("Rahat");
Print(50.75m);
```

Compiler call অনুযায়ী type infer করে। এক implementation বহু type-এর সঙ্গে type-safeভাবে কাজ করে।

### Generic class

```csharp
public sealed class Result<T>
{
    private Result(bool success, T? data, string? error)
    {
        Success = success;
        Data = data;
        Error = error;
    }

    public bool Success { get; }
    public T? Data { get; }
    public string? Error { get; }

    public static Result<T> Ok(T data) => new(true, data, null);
    public static Result<T> Fail(string error) => new(false, default, error);
}

Result<int> result = Result<int>.Ok(42);
```

একই `Result<T>` ProductDto, UserDto বা int result carry করতে পারে।

### Generic constraint

```csharp
public interface IEntity
{
    int Id { get; }
}

public static T? FindById<T>(IEnumerable<T> items, int id)
    where T : class, IEntity
{
    return items.FirstOrDefault(item => item.Id == id);
}
```

Constraint compiler-কে জানায় `T` reference type এবং `IEntity` implement করে; তাই `item.Id` নিরাপদে ব্যবহার করা যায়।

### সুবিধা

- Code reuse
- Compile-time type safety
- Cast কমে
- Value type boxing কমতে পারে
- Reusable collection/algorithm

### Interview-ready answer

> “Generics type parameter দিয়ে একই class/method বহু type-এর জন্য reusable ও compile-time type-safe করে। Object-based API-এর cast ও boxing কমায়। Constraint দিয়ে T-এর required capability নির্ধারণ করা যায়, যেমন `where T : IEntity`।”

---

## প্রশ্ন ২৮: LINQ কী? Deferred Execution কেন গুরুত্বপূর্ণ?

### LINQ-এর পূর্ণরূপ

**Language Integrated Query**। C# syntax ও strongly typed operator ব্যবহার করে collection, database provider, XML ইত্যাদির data filter, project, group, sort ও aggregate করা যায়।

```csharp
var employees = new List<EmployeeDto>
{
    new(1, "Rahat", 55_000m),
    new(2, "Nila", 70_000m),
    new(3, "Karim", 45_000m)
};

var highPaidNames = employees
    .Where(e => e.Salary >= 50_000m)
    .OrderByDescending(e => e.Salary)
    .Select(e => e.Name)
    .ToList();

public record EmployeeDto(int Id, string Name, decimal Salary);
```

Result: `Nila`, `Rahat`।

### Operator breakdown

- `Where`: condition অনুযায়ী filter।
- `OrderByDescending`: descending sort।
- `Select`: Employee থেকে শুধু Name projection।
- `ToList`: query execute/materialize করে list বানায়।

### Deferred execution

অনেক LINQ operator call করার সময় result calculate করে না; query recipe তৈরি করে। Enumeration বা terminal operation-এ execute হয়।

```csharp
var numbers = new List<int> { 1, 2, 3 };
IEnumerable<int> query = numbers.Where(n => n > 1);

numbers.Add(4);

foreach (int n in query)
    Console.WriteLine(n);
```

**Output:**

```text
2
3
4
```

Query define করার পরে 4 যোগ হলেও enumeration-এর সময় source-এর current data পড়েছে। Snapshot চাইলে আগে `ToList()` করতে হতো।

### Multiple enumeration সমস্যা

```csharp
var query = db.Employees.Where(e => e.IsActive);
int count = await query.CountAsync();
var items = await query.ToListAsync();
```

এটি দুটি database query। কখন materialize হচ্ছে তা বুঝতে হবে। Total count ও page data সত্যিই দুটো দরকার হলে ঠিক, accidental হলে performance issue।

### LINQ সবসময় foreach-এর চেয়ে ভালো?

LINQ readable declarative transformation-এ ভালো। Very hot loop, complex stateful algorithm বা allocation-sensitive code-এ `foreach` পরিষ্কার/দ্রুত হতে পারে। Measurement ছাড়া micro-optimization নয়।

### Interview-ready answer

> “LINQ C#-এর strongly typed query feature। Where, Select, GroupBy, OrderBy দিয়ে collection বা provider data query করা যায়। অনেক operator deferred—query define হয়, enumeration/ToList/First-এ execute হয়। তাই source change, multiple enumeration এবং database round trip বুঝে materialization point ঠিক করতে হয়।”

---

## প্রশ্ন ২৯: `IEnumerable<T>`, `IQueryable<T>` এবং `List<T>`-এর পার্থক্য কী?

### `List<T>`

এটি concrete in-memory collection। Item add/remove, index access এবং iteration করা যায়। Data ইতোমধ্যে process memory-তে আছে।

```csharp
List<int> numbers = new() { 10, 20, 30 };
numbers.Add(40);
Console.WriteLine(numbers[1]); // 20
```

### `IEnumerable<T>`

Sequence iterate করার abstraction। এটি list, array, generator বা database result materialized sequence হতে পারে। LINQ-to-Objects-এ predicate compiled delegate হিসেবে process-এর মধ্যে চলে।

```csharp
IEnumerable<int> evenNumbers = numbers.Where(n => n % 2 == 0);
```

### `IQueryable<T>`

Query expression tree representation বহন করে। EF Core-এর provider expression tree inspect করে SQL-এ translate করতে পারে।

```csharp
IQueryable<Employee> query = db.Employees
    .Where(e => e.Salary >= 50_000m)
    .OrderBy(e => e.Id);

List<EmployeeDto> result = await query
    .Select(e => new EmployeeDto(e.Id, e.Name, e.Salary))
    .ToListAsync();
```

Conceptual SQL:

```sql
SELECT Id, Name, Salary
FROM Employees
WHERE Salary >= 50000
ORDER BY Id;
```

Database filter করে শুধু প্রয়োজনীয় row/column পাঠায়।

### আপনার নোটের একটি গুরুত্বপূর্ণ correction

```csharp
IEnumerable<Employee> query = db.Employees.Where(e => e.Age > 30);
```

শুধু variable-এর declared type `IEnumerable` করলেই “সব data আগে memory-তে load” হবে—এমন নয়। Right side যদি EF `IQueryable` query হয় এবং এখনো enumeration/materialization না হয়, provider query translate করতে পারে। কিন্তু `AsEnumerable()` বা `ToList()`-এর পরে subsequent operation in-memory হতে পারে। Exact expression chain দেখুন।

```csharp
var badForLargeData = db.Employees
    .AsEnumerable()              // provider boundary
    .Where(e => CustomCheck(e)); // এরপর client-side C# filtering
```

### Comparison table

| বিষয় | `List<T>` | `IEnumerable<T>` | `IQueryable<T>` |
|---|---|---|---|
| প্রকৃতি | Concrete collection | Iteration abstraction | Query expression abstraction |
| সাধারণ স্থান | Memory | Memory/stream | Database/provider |
| Add/Remove | হ্যাঁ | Interface-এ নয় | নয় |
| Query execution | LINQ-to-Objects | Enumeration-এ | Provider terminal call-এ |
| Predicate | Delegate | Delegate | Expression tree |

### Interview-ready answer

> “List concrete in-memory mutable collection। IEnumerable iteration abstraction এবং LINQ-to-Objects-এর ভিত্তি। IQueryable expression tree ধরে, যা EF provider SQL-এ translate করে; ToListAsync-এর মতো terminal operation-এ execute হয়। Database query-তে filtering/projection materialization-এর আগে রাখি যাতে কাজ DB-তে হয়।”

---

## প্রশ্ন ৩০: Extension Method কী? LINQ-এর সঙ্গে সম্পর্ক কী?

Extension method static method হলেও instance method-এর মতো call করা যায়। Existing type modify/inherit না করে helper behavior যোগ করা যায়।

```csharp
public static class StringExtensions
{
    public static bool HasText(this string? value)
    {
        return !string.IsNullOrWhiteSpace(value);
    }
}

string? name = "Rahat";
Console.WriteLine(name.HasText());
```

`this string? value` প্রথম parameter extension target নির্ধারণ করে। Compile-এর পরে এটি static method call-এর মতোই।

### LINQ সম্পর্ক

`Where`, `Select`, `OrderBy` ইত্যাদি `IEnumerable<T>`/`IQueryable<T>`-এর extension method হিসেবে expose করা হয়। তাই:

```csharp
numbers.Where(n => n > 10)
```

দেখতে instance call হলেও এটি LINQ static extension method resolution।

### সীমাবদ্ধতা

- Type-এর private member access করতে পারে না।
- Matching instance member থাকলে instance member priority পায়।
- Namespace import না করলে discover নাও হতে পারে।
- Business behavior ভুল জায়গায় ছড়িয়ে দিতে পারে; extension dumping ground নয়।

---

## প্রশ্ন ৩১: Reflection কী এবং কখন ব্যবহার হয়?

Reflection runtime-এ assembly/type metadata inspect করার capability। Type-এর property, method, attribute, constructor ইত্যাদি জানা এবং কিছু ক্ষেত্রে dynamically invoke/create করা যায়।

```csharp
public sealed class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
}

Type type = typeof(Product);
Console.WriteLine(type.Name);

foreach (PropertyInfo property in type.GetProperties())
{
    Console.WriteLine($"{property.Name}: {property.PropertyType.Name}");
}
```

**Output:**

```text
Product
Id: Int32
Name: String
```

### কোথায় ব্যবহৃত হয়?

- Serializer property খুঁজে data map করে।
- DI container constructor inspect করে dependency resolve করে।
- ORM entity mapping/attribute inspect করে।
- Test framework `[Fact]`/attribute দেখে test খুঁজে।
- Plugin system assembly থেকে implementation খুঁজতে পারে।

### Trade-off

- Compile-time safety কমে; rename/runtime failure হতে পারে।
- Direct call-এর তুলনায় overhead থাকতে পারে।
- Private detail access করলে encapsulation ভাঙে।
- Trimming বা AOT scenario-তে dynamically discovered member remove হতে পারে; metadata preservation দরকার হতে পারে।

Application business code-এ direct generic/interface solution সম্ভব হলে reflection-এর চেয়ে সেটি সহজ। Framework/infrastructure boundary-তে reflection যৌক্তিক।

---

## প্রশ্ন ৩২: `Span<T>` এবং `Memory<T>` কী? কেন দ্রুত হতে পারে?

### Span-এর মূল ধারণা

`Span<T>` contiguous memory-এর একটি view। Data copy না করে array/buffer-এর নির্দিষ্ট অংশ নিয়ে কাজ করা যায়।

```csharp
int[] numbers = { 1, 2, 3, 4, 5 };
Span<int> middle = numbers.AsSpan(1, 3); // [2, 3, 4]

middle[0] = 99;

Console.WriteLine(numbers[1]);
```

**Output:**

```text
99
```

`middle` নতুন int array নয়; original array-এর memory-এর view। তাই change original array-এ দেখা যায়।

### `ReadOnlySpan<T>`

একই ধরনের read-only view। Consumer content change করতে পারে না। String parsing-এ substring allocation কমাতে উপকারী।

```csharp
ReadOnlySpan<char> date = "2026-08-16";
int year = int.Parse(date[..4]);
int month = int.Parse(date.Slice(5, 2));
```

### Span-এর limitation

`Span<T>` একটি `ref struct`; সাধারণ heap object field-এ রাখা বা `await` boundary পার করা যায় না। কারণ এটি stack/native/managed memory-এর safe scoped reference ধরে রাখতে পারে।

### `Memory<T>`

Heap-storable memory representation; async operation ও method boundary পার করতে পারে। প্রয়োজনমতো `.Span` দিয়ে synchronous access পাওয়া যায়।

```csharp
static async Task<int> CountAsync(
    ReadOnlyMemory<byte> data,
    CancellationToken ct)
{
    await Task.Delay(10, ct);
    return data.Length;
}
```

### কখন ব্যবহার করবেন?

High-performance parser, network buffer, serialization, large array slicing বা measured allocation hotspot। সাধারণ CRUD business code-এ readability বেশি গুরুত্বপূর্ণ; benchmark/profile ছাড়া Span যোগ করা দরকার নেই।

### Interview-ready answer

> “Span contiguous memory-এর allocation-free scoped view। Slice করলে সাধারণত data copy হয় না, original buffer-এর অংশ দেখা হয়। এটি ref struct হওয়ায় async boundary বা heap field-এ রাখা যায় না। Memory<T> heap-storable এবং async-friendly; synchronous access-এ Span পাওয়া যায়। Parsing/buffer hot path-এ GC pressure কমাতে ব্যবহার করি।”

---

# Part 5: Async/Await, Task, Thread ও Resource Cleanup

## প্রশ্ন ৩৩: Synchronous এবং Asynchronous execution-এর পার্থক্য কী?

### Synchronous

Caller operation শেষ না হওয়া পর্যন্ত অপেক্ষা করে এবং সেই execution path পরের line-এ যায় না।

```csharp
string text = File.ReadAllText("large.txt");
Console.WriteLine(text.Length);
```

File read শেষ না হওয়া পর্যন্ত thread blocked থাকতে পারে। Desktop UI thread হলে window freeze হতে পারে; web server thread হলে অন্য request handle করার capacity কমতে পারে।

### Asynchronous

Operation complete না হওয়া পর্যন্ত thread block না করে control caller/runtime-এ ফিরতে পারে। Complete হলে continuation result process করে।

```csharp
string text = await File.ReadAllTextAsync("large.txt");
Console.WriteLine(text.Length);
```

### Restaurant analogy

Synchronous waiter রান্না শেষ না হওয়া পর্যন্ত kitchen-এর সামনে দাঁড়িয়ে থাকে। Asynchronous waiter order kitchen-এ দিয়ে অন্য customer-এর কাজ করে; খাবার ready হলে ফিরে আসে। রান্না “দ্বিতীয় waiter thread” করছে—analogy-তে এমন ধরে নেওয়া জরুরি নয়; মূল কথা waiting resource block নয়।

### Async মানে parallel নয়

Asynchrony waiting efficiency; parallelism একই সময়ে CPU-তে একাধিক computation। Database I/O await করা asynchronous, কিন্তু CPU calculation parallel নাও হতে পারে।

### Interview-ready answer

> “Synchronous operation complete না হওয়া পর্যন্ত caller execution আটকে রাখে। Asynchronous I/O অপেক্ষার সময় thread release করে অন্য কাজ করার সুযোগ দেয় এবং completion-এ continuation চলে। Async responsiveness ও server scalability বাড়াতে পারে; এটি নিজে parallel বা background thread-এর synonym নয়।”

---

## প্রশ্ন ৩৪: `async` এবং `await` ভিতরে কীভাবে কাজ করে?

Compiler async method-কে state machine-এ transform করে। Method চলতে চলতে incomplete awaitable পেলে current progress/state সংরক্ষণ করে caller-এর কাছে একটি `Task` ফেরত দিতে পারে। Awaited operation complete হলে state machine পরের অংশ চালায়।

```csharp
public static async Task<string> DownloadAsync(
    HttpClient client,
    string url,
    CancellationToken ct)
{
    Console.WriteLine("Download শুরু");
    string content = await client.GetStringAsync(url, ct);
    Console.WriteLine("Download শেষ");
    return content;
}
```

### Step-by-step

1. Method call হয় এবং প্রথম `await` পর্যন্ত synchronousভাবে চলে।
2. HTTP operation complete না হলে method incomplete `Task<string>` caller-কে দেয়।
3. Network response-এর জন্য request thread বসে থাকে না।
4. Response complete signal এলে continuation schedule হয়।
5. `content` পাওয়া যায়, পরের line চলে এবং Task result complete হয়।

### `async` keyword একা কী করে?

Method-এ await ব্যবহার ও Task-based transformation-এর অনুমতি দেয়। শুধু `async` লিখলেই method automatically background-এ যায় না। Await-এর আগের code caller thread-এই synchronous চলতে পারে।

### `await` বাদ দিলে কী হয়?

```csharp
Task saveTask = SaveAsync();
Console.WriteLine("Next line");
```

Task শুরু/returned হতে পারে এবং next line চলে। কিন্তু result/exception observe, ordering এবং lifetime handle করতে হবে। Fire-and-forget request code-এ exception হারানো, scoped service dispose হওয়া বা application shutdown-এ কাজ হারানোর risk আছে। Background কাজ durable queue/hosted service-এ পাঠানো ভালো।

### `async void`

Event handler ছাড়া এড়িয়ে চলুন। Caller await/catch/compose করতে পারে না।

```csharp
// ভালো
public async Task SaveAsync() { await ...; }

// শুধু UI/event signature প্রয়োজন হলে
private async void Button_Click(object sender, EventArgs e) { await ...; }
```

### Interview-ready answer

> “Compiler async method-কে state machine বানায়। Incomplete await পেলে state রেখে Task-এর মাধ্যমে control caller-কে ফেরায়; operation complete হলে continuation চলে। Await নতুন thread তৈরি করে না এবং await-এর আগের অংশ synchronousভাবে চলতে পারে। Async all the way রাখি, async void event handler ছাড়া ব্যবহার করি না।”

---

## প্রশ্ন ৩৫: `Task`, `Task<T>`, Thread এবং ThreadPool-এর পার্থক্য কী?

### Task

ভবিষ্যতে complete হবে এমন operation-এর representation। `Task` completion/failure/cancellation জানায় কিন্তু business result নেই। `Task<T>` completion-এর পর `T` result দেয়।

```csharp
public Task SaveAsync() => repository.SaveAsync();
public Task<int> CountAsync() => repository.CountAsync();
```

### Thread

OS-managed execution unit। প্রতিটি thread-এর stack এবং scheduling cost আছে। Direct thread তৈরি expensive এবং low-level control প্রয়োজন ছাড়া সাধারণ application code-এ কম ব্যবহার করা হয়।

### ThreadPool

Reusable worker thread pool। প্রতি ছোট কাজের জন্য নতুন OS thread তৈরি না করে queued CPU work existing worker execute করে।

### Task কি সবসময় ThreadPool ব্যবহার করে?

না। `Task.Run` CPU delegate সাধারণত ThreadPool-এ queue করে। কিন্তু async network/database I/O-এর Task response-এর অপেক্ষায় একটি worker thread ধরে রাখে না। Completion OS/runtime notification থেকে আসে।

```csharp
// CPU-bound work ThreadPool-এ পাঠায়
int result = await Task.Run(() => ExpensiveCalculation());

// I/O-bound; request চলাকালে dedicated thread দরকার নাও হতে পারে
string json = await httpClient.GetStringAsync(url);
```

ASP.NET Core request-এ I/O method-এর চারপাশে `Task.Run` দেওয়া সাধারণত unnecessary। CPU-heavy কাজ background queue/worker বা scalable compute boundary-তে নেওয়া যায়।

### Interview-ready answer

> “Thread OS execution resource; ThreadPool reusable thread রাখে। Task asynchronous operation-এর higher-level representation—thread নয়। Task.Run CPU delegate ThreadPool-এ চালায়, কিন্তু network/database I/O Task অপেক্ষার সময় thread দখল নাও করতে পারে। Task<T> completion-এর সঙ্গে T result দেয়।”

---

## প্রশ্ন ৩৬: Thread, concurrency, parallelism, context switching ও race condition কী?

### Concurrency বনাম Parallelism

Concurrency হলো একাধিক কাজের progress overlap করা। Parallelism হলো একই মুহূর্তে multiple CPU core-এ multiple computation চলা। Single core time-slicing করে concurrent feel দিতে পারে; multi-core সত্যিকারের parallel execution দিতে পারে।

### Context switching

OS scheduler এক thread থেকে অন্য thread-এ CPU execution বদলালে current state save ও next state restore হয়। অতিরিক্ত thread/context switch overhead বাড়ায়। তাই “more threads = always faster” ভুল।

### Shared heap, separate stacks

Threads একই process-এর heap object share করতে পারে, কিন্তু প্রত্যেক thread-এর নিজস্ব stack থাকে। Shared mutable data থেকেই race condition হতে পারে।

### Race condition example

```csharp
int counter = 0;

Parallel.For(0, 100_000, _ =>
{
    counter++;
});

Console.WriteLine(counter);
```

Expected 100000 হলেও কম হতে পারে, কারণ `counter++` একটি atomic operation নয়; read, increment, write step overlap করতে পারে।

### Fix

```csharp
int counter = 0;

Parallel.For(0, 100_000, _ =>
{
    Interlocked.Increment(ref counter);
});

Console.WriteLine(counter); // 100000
```

Complex shared invariant হলে `lock` লাগতে পারে:

```csharp
private readonly object _gate = new();
private decimal _balance;

public void Deposit(decimal amount)
{
    lock (_gate)
    {
        _balance += amount;
    }
}
```

### Process lock database race ঠেকায় না

Application-এর দুই server instance হলে তাদের `lock` object আলাদা। Shared stock/balance correctness-এর জন্য database conditional update, transaction, unique constraint বা distributed coordination দরকার।

### Interview-ready answer

> “Concurrency multiple কাজের overlapping progress, parallelism multiple core-এ একই সময়ে execution। OS time-slicing/context switching করে thread schedule করে। Thread-গুলো heap share করায় shared mutable state-এ race condition হতে পারে। Simple counter-এ Interlocked, compound invariant-এ lock ব্যবহার করি; distributed/database consistency-এর জন্য process lock যথেষ্ট নয়।”

---

## প্রশ্ন ৩৭: `ref`, `out` ও `in` parameter কী?

### `ref`

Caller আগে variable initialize করে। Method একই storage read ও write করতে পারে; change caller-এ দেখা যায়।

```csharp
static void Increase(ref int value)
{
    value += 10;
}

int age = 20;
Increase(ref age);
Console.WriteLine(age); // 30
```

### `out`

Caller আগে initialize না করলেও হয়; method return-এর আগে অবশ্যই assign করবে। `TryParse` pattern-এ পরিচিত।

```csharp
static bool TryCalculateVat(decimal amount, out decimal vat)
{
    if (amount < 0)
    {
        vat = 0;
        return false;
    }

    vat = amount * 0.15m;
    return true;
}

if (TryCalculateVat(1_000m, out decimal vat))
    Console.WriteLine(vat); // 150
```

### `in`

Read-only reference হিসেবে pass। বড় struct copy এড়াতে use হতে পারে; method reassign/mutate করতে পারে না (কিছু defensive copy nuance থাকতে পারে)।

```csharp
static decimal Total(in LargePriceData data) =>
    data.Price * data.Quantity;
```

### Common correction

- `ref`: caller-এ আগে value থাকা বাধ্যতামূলক; method assign করতেই হবে এমন নয়।
- `out`: caller initialize করতে বাধ্য নয়; method অবশ্যই assign করবে।
- দুটোতেই call site-এ keyword লেখা হয়।

একাধিক related result হলে named record/tuple বেশি readable হতে পারে।

---

## প্রশ্ন ৩৮: `IDisposable`, `Dispose`, Finalizer এবং `using` কীভাবে কাজ করে?

### সমস্যা

GC managed memory reclaim করে, কিন্তু OS file handle, socket, native buffer বা database connection-এর মতো resource সীমিত এবং দ্রুত release করা দরকার। GC কখন চলবে deterministic নয়।

### `IDisposable`

Resource-owning type `Dispose()` contract implement করে। Consumer usage শেষে dispose করে।

```csharp
using FileStream stream = File.OpenRead("data.txt");
using var reader = new StreamReader(stream);
string content = reader.ReadToEnd();
```

Scope শেষ হলে reverse declaration order-এ dispose হয়। Exception হলেও compiler-generated `try/finally`-সদৃশ cleanup নিশ্চিত করে।

### Conceptual transformation

```csharp
var resource = new MyResource();
try
{
    resource.Use();
}
finally
{
    resource?.Dispose();
}
```

### Finalizer

```csharp
~NativeResourceOwner()
{
    // last-resort native cleanup
}
```

Finalizer GC finalization process-এ unknown time-এ চলে, overhead বাড়ায় এবং process shutdown-এ guarantee হিসেবে ধরা যায় না। Direct unmanaged handle owner হলে safe-handle pattern ব্যবহার করা ভালো। শুধু managed `IDisposable` field থাকলে নিজের finalizer সাধারণত দরকার নেই; Dispose-এ child dispose করুন।

### `IAsyncDisposable`

Cleanup নিজেই async—যেমন async flush/transaction close—হলে:

```csharp
await using var transaction = await db.Database.BeginTransactionAsync(ct);
await db.SaveChangesAsync(ct);
await transaction.CommitAsync(ct);
```

### Interview-ready answer

> “IDisposable deterministic resource cleanup-এর contract। using scope শেষে exception হলেও Dispose call করে। GC managed memory clean করলেও file handle/DB connection দ্রুত release-এর timing guarantee করে না। Finalizer last-resort এবং non-deterministic; direct unmanaged ownership ছাড়া সাধারণত লিখি না। Async cleanup হলে IAsyncDisposable ও await using ব্যবহার করি।”

---

## প্রশ্ন ৩৯: `try`, `catch`, `finally`, `throw`—best practice কী?

```csharp
try
{
    await ProcessPaymentAsync(ct);
}
catch (PaymentRejectedException ex)
{
    logger.LogWarning(ex, "Payment rejected for Order {OrderId}", orderId);
    return Results.Conflict(new { message = "Payment rejected" });
}
finally
{
    stopwatch.Stop();
}
```

### Flow

- `try`-তে exception না হলে `catch` skip।
- Matching exception হলে সেই `catch` চলে।
- `finally` normal completion বা handled/unhandled exception—দুই অবস্থাতেই cleanup-এর জন্য চলে; কিছু catastrophic termination exception আছে যেখানে process আর স্বাভাবিক flow guarantee করে না।

### `throw;` বনাম `throw ex;`

```csharp
catch (Exception)
{
    throw; // original stack trace preserve
}
```

`throw ex;` current point থেকে stack trace reset/alter করতে পারে, root cause diagnosis কঠিন হয়। Contextual custom exception করলে original exception inner exception হিসেবে দিন।

### Best practices

- যে exception handle/translate করতে পারবেন সেটিই catch করুন।
- `catch (Exception) { }` দিয়ে swallow নয়।
- Validation/control flow-তে expected branch-এর জন্য exception overuse নয়।
- Sensitive stack/SQL error client-কে পাঠাবেন না।
- ASP.NET Core-এ global exception handler দিয়ে consistent ProblemDetails দিন।

---

## প্রশ্ন ৪০: Async Stream কী? `IAsyncEnumerable<T>` কেন?

পুরো asynchronous dataset একসঙ্গে memory-তে materialize না করে item ready হওয়ার সঙ্গে consume করা যায়।

```csharp
public static async IAsyncEnumerable<int> GenerateAsync(
    [EnumeratorCancellation] CancellationToken ct = default)
{
    for (int i = 1; i <= 5; i++)
    {
        await Task.Delay(500, ct);
        yield return i;
    }
}

await foreach (int number in GenerateAsync(ct))
{
    Console.WriteLine(number);
}
```

প্রতি 500ms পরে একটি item আসে; সব পাঁচটি তৈরি হওয়া পর্যন্ত অপেক্ষা করে list বানানো হয় না।

### Use case

- Database result streaming
- Paginated remote data sequence
- Real-time event feed
- Large file record processing

### Trade-off

- Consumer ধীর হলে connection/resource দীর্ঘসময় open থাকতে পারে।
- Enumeration মাঝপথে বন্ধ/cancel হলে cleanup ঠিক হওয়া দরকার।
- API JSON serializer/hosting buffering করলে expected streaming নাও হতে পারে।
- একই stream সাধারণত multiple enumeration-এর জন্য নয়।

---

# Part 6: Dependency Injection এবং ASP.NET Core

## প্রশ্ন ৪১: Dependency Injection কী? Tight coupling কীভাবে কমায়?

Dependency হলো একটি class কাজ করতে যে object/service ব্যবহার করে। Injection মানে class নিজে সেটি `new` না করে বাইরে থেকে পায়। DI একটি technique/pattern; Dependency Inversion একটি broader design principle।

### Tight-coupled code

```csharp
public sealed class UserService
{
    private readonly FileLogger _logger;

    public UserService()
    {
        _logger = new FileLogger();
    }
}
```

UserService object creation policy এবং FileLogger detail দুটোই জানে। Cloud logger দিতে class edit করতে হবে। Test-এ fake logger দেওয়া যাবে না।

### Constructor injection

```csharp
public interface IAppLogger
{
    void Log(string message);
}

public sealed class UserService(IAppLogger logger)
{
    public void Create(string name)
    {
        if (string.IsNullOrWhiteSpace(name))
            throw new ArgumentException("Name required", nameof(name));

        logger.Log($"User {name} created");
    }
}
```

Composition root decide করবে কোন implementation যাবে। Required dependency constructor-এ visible, object valid এবং unit test সহজ।

### ASP.NET Core registration ও injection

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddScoped<IUserService, UserService>();
builder.Services.AddSingleton<IAppLogger, ConsoleAppLogger>();
builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
app.Run();
```

Controller:

```csharp
[ApiController]
[Route("api/users")]
public sealed class UsersController(IUserService service) : ControllerBase
{
    [HttpPost]
    public IActionResult Create(CreateUserRequest request)
    {
        service.Create(request.Name);
        return NoContent();
    }
}
```

Framework controller বানানোর সময় `IUserService` resolve করে এবং registered `UserService` inject করে। UserService-এর dependency-ও container recursively resolve করে।

### Service Locator কেন এড়াবেন?

Class-এর সব জায়গায় `IServiceProvider.GetService()` করলে dependency constructor-এ দেখা যায় না, runtime null/failure বাড়ে এবং test কঠিন হয়। Factory/optional dynamic resolution-এর নির্দিষ্ট case ছাড়া constructor injection ভালো default।

### Interview-ready answer

> “DI-তে class dependency নিজে তৈরি না করে বাইরে থেকে নেয়। ASP.NET Core container Program.cs registration থেকে object graph বানিয়ে constructor-এ inject করে। এতে concrete implementation coupling কমে, test double দেওয়া যায় এবং lifetime centrally manage হয়। Constructor injection required dependency explicit রাখে।”

---

## প্রশ্ন ৪২: `AddTransient`, `AddScoped`, `AddSingleton` বিস্তারিত ব্যাখ্যা করুন।

### Transient — resolve প্রতি নতুন

```csharp
builder.Services.AddTransient<IEmailFormatter, EmailFormatter>();
```

Container যতবার resolve করে ততবার নতুন instance। Lightweight stateless service-এ উপযোগী। Object expensive হলে বা এক operation-এ shared state দরকার হলে অযথা transient নয়।

### Scoped — scope/request প্রতি এক

```csharp
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddDbContext<AppDbContext>();
```

ASP.NET Core web app-এ সাধারণত একটি HTTP request একটি scope। একই request-এর ভেতরে scoped service যতবার resolve হয় একই instance; পরের request-এ নতুন। `DbContext`-এর জন্য উপযুক্ত, কারণ এক request/use case-এর change tracking ও unit-of-work boundary পাওয়া যায়।

### Singleton — app/container lifetime-এ এক

```csharp
builder.Services.AddSingleton<ISystemClock, SystemClock>();
```

সব request একই instance share করে। তাই singleton thread-safe হতে হবে। Request user ID, current order বা mutable `List` field রাখা data leak/race তৈরি করতে পারে। Singleton object কম তৈরি হলেও “অবশ্যই fast” নয়; lock contention ও memory retention হতে পারে।

### Captive dependency

```csharp
// ভুল design
public sealed class ReportCache(AppDbContext db); // singleton যদি হয়
```

Singleton constructor-এ scoped DbContext নিলে short-lived dependency পুরো app lifetime-এ capture হতে পারে বা container validation error দেয়। Background singleton service-এ scope factory:

```csharp
await using AsyncServiceScope scope = scopeFactory.CreateAsyncScope();
var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
```

### Lifetime rule

Long-lived service সরাসরি shorter-lived service capture করবে না। Dependency graph lifetime এবং thread-safety বুঝে register করতে হবে।

---

## প্রশ্ন ৪৩: Middleware কী? Request pipeline কীভাবে কাজ করে?

Middleware HTTP request/response pipeline-এর component। এটি request inspect/change করতে, response change করতে, next middleware call করতে বা request short-circuit করতে পারে।

```text
Client
  ↓ Request
Exception Middleware
  ↓
Authentication
  ↓
Authorization
  ↓
Endpoint/Controller
  ↑ Response
Logging/Exception middleware হয়ে Client
```

### Custom middleware

```csharp
public sealed class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;

    public RequestTimingMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context,
        ILogger<RequestTimingMiddleware> logger)
    {
        var stopwatch = Stopwatch.StartNew();
        try
        {
            await _next(context);
        }
        finally
        {
            stopwatch.Stop();
            logger.LogInformation(
                "{Method} {Path} returned {StatusCode} in {ElapsedMs} ms",
                context.Request.Method,
                context.Request.Path,
                context.Response.StatusCode,
                stopwatch.ElapsedMilliseconds);
        }
    }
}
```

Registration:

```csharp
app.UseMiddleware<RequestTimingMiddleware>();
```

`await _next(context)`-এর আগের code request forward path-এ, পরের code response ফিরে আসার path-এ চলে। `_next` call না করলে pipeline short-circuit।

### Order গুরুত্বপূর্ণ

```csharp
app.UseExceptionHandler();
app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```

Authorization-এর আগে authentication দরকার, কারণ identity তৈরি না হলে permission check অর্থহীন। Exception handler early হলে downstream exception catch করতে পারে।

### Common use

Global exception handling, correlation ID, request logging, authentication, CORS, rate limiting, compression। Business logic middleware-এ নয়।

---

## প্রশ্ন ৪৪: ASP.NET Core project-এর প্রধান file/folder কী করে?

### Modern project structure

- `Program.cs`: application entry, service registration, middleware/endpoint pipeline।
- `appsettings.json`: non-secret configuration defaults।
- `.csproj`: target framework, package/project reference, compiler/build setting।
- `Controllers`: MVC/API endpoint grouping।
- `Models/Entities`: domain/persistence model—project architecture অনুযায়ী।
- `Dtos/Contracts`: request/response shape।
- `Services`: use case/business orchestration।
- `Views`: MVC Razor view।
- `wwwroot`: public static CSS/JS/image।

পুরোনো ASP.NET Core project-এ `Startup.cs`-এর `ConfigureServices` ও `Configure` ছিল। Modern hosting model-এ অধিকাংশ setup `Program.cs`-এ থাকে; Startup ব্যবহার technically organize করা যেতে পারে, কিন্তু বাধ্যতামূলক নয়।

### Configuration warning

Database password, JWT signing key বা API secret source-controlled appsettings-এ রাখা উচিত নয়। Development user-secrets এবং production secret manager/environment variable ব্যবহার করুন।

---

## প্রশ্ন ৪৫: MVC এবং Web API-এর পার্থক্য কী?

### MVC

Server HTML view render করে। Razor engine HTML + C# template থেকে final page বানায়।

```text
Browser → Controller → Service/Model → Controller → Razor View → HTML
```

```csharp
public IActionResult Details(int id)
{
    ProductViewModel model = service.Get(id);
    return View(model);
}
```

### Web API

Data-centric endpoint সাধারণত JSON ও HTTP status code দেয়। React/Angular/mobile/other server UI/data ব্যবহার করে।

```csharp
[HttpGet("{id:int}")]
public async Task<ActionResult<ProductDto>> Get(int id, CancellationToken ct)
{
    ProductDto? product = await service.GetAsync(id, ct);
    return product is null ? NotFound() : Ok(product);
}
```

### Razor

```cshtml
@model ProductViewModel
<h1>@Model.Name</h1>
<p>Price: @Model.Price</p>
```

Razor server-side template engine; browser final HTML পায়। Razor Pages/MVC এবং API একই application-এও থাকতে পারে।

### ViewData ও ViewBag

দুটিই controller থেকে view-তে ছোট non-core data পাঠাতে পারে। ViewData dictionary-style, ViewBag dynamic wrapper। Strongly typed ViewModel main page data-এর জন্য নিরাপদ। “ViewBag temporary, ViewData dictionary”—শুধু এতটুকু নয়; দুটো একই request/view rendering context এবং compile-time safety কম।

---

## প্রশ্ন ৪৬: Routing এবং Model Binding কীভাবে কাজ করে?

### Routing

Incoming HTTP method ও URL দেখে endpoint নির্বাচন করে এবং route value বের করে।

```csharp
[ApiController]
[Route("api/products")]
public sealed class ProductsController : ControllerBase
{
    [HttpGet("{id:int}")]
    public IActionResult GetById(int id) => Ok(new { Id = id });
}
```

`GET /api/products/5` এ `{id:int}` route constraint 5-কে int হিসেবে match করে এবং action-এর `id` parameter-এ যায়।

### Model Binding

Route, query, header, form বা JSON body থেকে action parameter/DTO বানায় এবং string data target type-এ convert করে।

```csharp
public sealed record ProductSearchRequest(
    string? Term,
    decimal? MinimumPrice,
    int Page = 1);

[HttpGet]
public IActionResult Search([FromQuery] ProductSearchRequest request)
{
    return Ok(request);
}
```

Request:

```text
GET /api/products?term=phone&minimumPrice=10000&page=2
```

Binder `ProductSearchRequest` তৈরি করে। JSON create request:

```csharp
[HttpPost]
public IActionResult Create([FromBody] CreateProductRequest request) { ... }
```

### Validation আলাদা ধাপ

Binding data map/convert করে; validation rules valid কি না দেখে। `[ApiController]` invalid model state-এ automatic 400 দিতে পারে। Business rule—যেমন stock available—service/domain/database-এ যাচাই হয়।

---

## প্রশ্ন ৪৭: API, REST API, endpoint এবং stateless কী?

API হলো application-গুলোর communication contract। HTTP API-তে URL, method, header, body ও response দিয়ে যোগাযোগ হয়। Endpoint একটি নির্দিষ্ট address + HTTP method operation।

### REST resource-based design

```text
GET    /api/products       → list
GET    /api/products/10    → একটি product
POST   /api/products       → create
PUT    /api/products/10    → full replacement/update semantics
PATCH  /api/products/10    → partial update
DELETE /api/products/10    → delete
```

URL-এ `/getProducts` না লিখে resource noun ব্যবহার করা uniform design দেয়। তবে domain action resource হিসেবে `/orders/10/cancellation` হতে পারে।

### Stateless

প্রতিটি request বুঝতে প্রয়োজনীয় context request/token-এ থাকে; server previous request-এর conversational state ধরে operation বোঝার ওপর নির্ভর করে না। Stateless মানে server কোনো data রাখে না—এটি ভুল। Server database, cache, log রাখে; শুধু request interaction independent।

Authentication token/cookie প্রতিবার request-এ identity দেয়। Session ব্যবহার করলে architecture stateful element পায়; scale-out-এ shared session store/sticky session বিবেচনা করতে হয়।

### Status codes

- 200 successful read/update body
- 201 resource created; Location header
- 204 successful, body নেই
- 400 invalid request
- 401 authentication নেই/invalid
- 403 authenticated কিন্তু permission নেই
- 404 resource নেই
- 409 state/concurrency/duplicate conflict
- 500 unexpected server error

---

## প্রশ্ন ৪৮: `IActionResult`, `ActionResult<T>`, `Ok()` ও `JsonResult` কী?

`IActionResult` বিভিন্ন response type return করতে দেয়, কিন্তু success body-এর compile-time contract কম explicit।

```csharp
public IActionResult Get(int id)
{
    if (id <= 0) return BadRequest();
    return Ok(new ProductDto(id, "Keyboard"));
}
```

`ActionResult<T>` typed success response এবং status result দুটোই দেয়:

```csharp
public ActionResult<ProductDto> Get(int id)
{
    ProductDto? item = repository.Find(id);
    if (item is null) return NotFound();
    return Ok(item);
}
```

`Ok(object)` status 200 result এবং content negotiation/JSON formatting pipeline ব্যবহার করে। `new JsonResult(object)` সরাসরি JSON-oriented result। API controller-এ `Ok` সাধারণ, তবে exact behavior formatter/configuration অনুযায়ী। `return View()` MVC HTML view result; API data endpoint নয়।

---

## প্রশ্ন ৪৯: Cookie এবং Session-এর পার্থক্য কী? Session কি automatically secure?

### Cookie

Browser/client-এ ছোট data থাকে এবং matching request-এ server-এ পাঠানো হয়। Authentication cookie সাধারণত encrypted/signed ticket বা identifier বহন করতে পারে। `HttpOnly`, `Secure`, `SameSite`, expiry ও data protection গুরুত্বপূর্ণ। Sensitive plain data cookie-তে নয়।

### Session

Server-side/session store-এ data, client cookie-তে session identifier। Temporary multi-request data রাখতে পারে। Session “automatically secure” নয়—session ID theft, fixation, insecure cookie, oversized server state risk আছে।

### Scale-out

একাধিক server instance-এ in-memory session থাকলে পরের request অন্য instance-এ গেলে data পাওয়া নাও যেতে পারে। Distributed cache/Redis বা sticky session দরকার হতে পারে। Stateless API-তে session সাধারণত এড়িয়ে token/request-driven design ভালো।

---

## প্রশ্ন ৫০: Swagger এবং OpenAPI কী?

OpenAPI Specification API contract-এর machine-readable description: path, method, parameter, schema, response ও security scheme। Swagger ecosystem-এর UI/tooling সেই document পড়ে interactive documentation দেয়। দুটো exact synonym নয়।

```csharp
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}
```

### সুবিধা

- Browser থেকে endpoint test
- Frontend/client generation
- Contract review
- DTO/schema documentation

### Production caution

Swagger UI expose করা security policy অনুযায়ী; documentation authentication-এর বিকল্প নয়। Example secret/token include করবেন না। Generated schema actual runtime behavior-এর সঙ্গে মিলতে হবে।

---

# Part 7: Database, EF Core, Dapper ও SQL

## প্রশ্ন ৫১: EF Core, Dapper এবং Repository-এর ভূমিকা কী?

### EF Core

Full-featured ORM: LINQ-to-SQL translation, mapping, change tracking, relationship, migration এবং SaveChanges unit-of-work support দেয়। Business CRUD ও aggregate update-এ productive।

```csharp
var products = await db.Products
    .AsNoTracking()
    .Where(p => p.Price >= minimumPrice)
    .Select(p => new ProductDto(p.Id, p.Name, p.Price))
    .ToListAsync(ct);
```

### Dapper

Micro ORM। SQL developer লেখে; Dapper parameter bind করে এবং result object-এ map করে। Change tracker/migration abstraction কম।

```csharp
const string sql = """
    SELECT Id, Name, Price
    FROM Products
    WHERE Price >= @MinimumPrice;
    """;

IEnumerable<ProductDto> products = await connection.QueryAsync<ProductDto>(
    sql, new { MinimumPrice = minimumPrice });
```

`Query/QueryAsync` result আনে; `Execute/ExecuteAsync` insert/update/delete-এর affected row count দেয়। Parameter ব্যবহার SQL injection প্রতিরোধে জরুরি।

### Repository

Pattern data-access boundary organize করতে পারে। কিন্তু EF Core `DbContext` ইতোমধ্যে repository/unit-of-work-like। Blind generic repository query capability লুকাতে পারে। Domain-specific repository meaningful হলে ব্যবহার:

```csharp
public interface IOrderRepository
{
    Task<Order?> GetForCheckoutAsync(int id, CancellationToken ct);
    void Add(Order order);
}
```

### কোনটি কখন?

EF Core সাধারণ CRUD ও relationship tracking; Dapper controlled hand-written query/read-heavy hot path; raw ADO.NET maximum low-level control। Profiling ও team maintainability দেখে নির্বাচন। একই project-এ hybrid সম্ভব।

---

## প্রশ্ন ৫২: View, Stored Procedure এবং Function-এর পার্থক্য কী?

### View

Saved query-এর virtual table abstraction। সাধারণ view result নিজে আলাদা data store না করে base table থেকে পড়ে (indexed/materialized feature আলাদা)। Repeated join ও permission boundary simplify করতে পারে। View automatic performance booster নয়।

```sql
CREATE VIEW dbo.HighSalaryEmployees
AS
SELECT Id, Name, Salary
FROM dbo.Employees
WHERE Salary >= 50000;
```

### Stored Procedure

Named executable SQL batch; parameter, multiple statement, transaction, insert/update/delete, result set/output parameter দিতে পারে।

```sql
CREATE PROCEDURE dbo.GetHighSalaryEmployees
    @MinSalary decimal(18,2)
AS
BEGIN
    SET NOCOUNT ON;

    SELECT Id, Name, Salary
    FROM dbo.Employees
    WHERE Salary >= @MinSalary
    ORDER BY Salary DESC;
END;
```

```sql
EXEC dbo.GetHighSalaryEmployees @MinSalary = 50000;
```

### Function

Value বা table result দেয় এবং query expression-এ ব্যবহার করা যায়; side-effect/data modification-এর restriction থাকে। Scalar function calculation এবং inline table-valued function reusable table expression দিতে পারে। Performance behavior function type/database version অনুযায়ী—execution plan দেখুন।

### সহজ সিদ্ধান্ত

- View: reusable read shape।
- Procedure: command/workflow/multiple SQL operation।
- Function: query-এর ভিতরে reusable calculation/table expression।

---

## প্রশ্ন ৫৩: SQL constraints কেন application validation-এর পরেও দরকার?

- Primary Key: row identity, unique এবং non-null।
- Foreign Key: parent-child referential integrity।
- Unique: duplicate business key আটকায়।
- Not Null: value mandatory।
- Check: row-level valid range/rule।
- Default: value না দিলে default।

```sql
CREATE TABLE Products
(
    Id int IDENTITY PRIMARY KEY,
    Name nvarchar(100) NOT NULL,
    Sku nvarchar(30) NOT NULL UNIQUE,
    Price decimal(18,2) NOT NULL CHECK (Price >= 0),
    CreatedAt datetime2 NOT NULL DEFAULT SYSUTCDATETIME()
);
```

Application validation user-friendly error দেয়, কিন্তু concurrent requests race করতে পারে বা অন্য import/script database লিখতে পারে। Database constraint final integrity boundary। Constraint error application meaningful 409/validation response-এ map করতে পারে।

---

## প্রশ্ন ৫৪: Clustered, Nonclustered index এবং multiple-index problem কী?

### Clustered index

Table row storage/order structure clustered key অনুযায়ী organized। একটি table-এ একটি clustered organization। Range scan ও ordered access-এ সাহায্য করতে পারে, কিন্তু key choice narrow, stable এবং sequential হলে সুবিধা।

### Nonclustered index

Key ও row locator-এর আলাদা structure। Filter, join, sort এবং covering query দ্রুত করতে পারে। Composite key order গুরুত্বপূর্ণ।

```sql
CREATE INDEX IX_Orders_CustomerId_CreatedAt
ON dbo.Orders(CustomerId, CreatedAt DESC)
INCLUDE (TotalAmount, Status);
```

### অনেক index কেন খারাপ?

প্রতি insert/update/delete-এ relevant index maintain করতে হয়। Storage, memory/cache pressure, write latency, fragmentation এবং optimizer complexity বাড়ে। Overlapping/unused index waste।

### Index automatic magic নয়

```sql
-- SARGable range
WHERE CreatedAt >= @From AND CreatedAt < @To

-- Column-এ function index seek বাধাগ্রস্ত করতে পারে
WHERE CAST(CreatedAt AS date) = @Date
```

Actual execution plan, query store/usage stats, selectivity ও workload দেখে index করুন। “Clustered = range, nonclustered = search” beginner shortcut; দুটোই বিভিন্ন query-তে কাজ করে।

---

## প্রশ্ন ৫৫: Transaction Log, Lock এবং concurrency problem কী?

### Transaction Log

Database change-এর log record durability, recovery ও rollback support করে। এটি সাধারণ application audit log-এর সমান নয়। Recovery model, backup এবং log management production DBA concern।

### Lock

Concurrent operation-এর conflict নিয়ন্ত্রণ করতে row/page/table/key range ইত্যাদিতে shared/exclusive lock হতে পারে। Lock মানে “এক সময়ে একজনই সব data পড়বে/লিখবে”—এত সরল নয়; lock mode ও isolation অনুযায়ী compatible access সম্ভব।

```sql
BEGIN TRANSACTION;

UPDATE dbo.Employees
SET Salary = 50000
WHERE Id = 1;

COMMIT;
```

Update exclusive lock ধরে রাখতে পারে commit পর্যন্ত। Long transaction blocking বাড়ায়।

### Lost update prevention

Stock read করে application-এ subtract নয়; atomic condition:

```sql
UPDATE dbo.Products
SET Stock = Stock - @Quantity
WHERE Id = @Id AND Stock >= @Quantity;

IF @@ROWCOUNT = 0
    THROW 50001, 'Insufficient stock', 1;
```

দুই user শেষ stock নিলে database atomicভাবে একজনকে success এবং অন্যজনকে fail করতে পারে।

### Deadlock

Transaction A resource 1 ধরে resource 2 চায়; B resource 2 ধরে resource 1 চায়। Database একটি victim rollback করে। Consistent access order, ছোট transaction, proper index এবং safe bounded retry সাহায্য করে।

---

## প্রশ্ন ৫৬: SQL interview queries—দ্বিতীয় সর্বোচ্চ, duplicate, RANK ও UNION

### দ্বিতীয় সর্বোচ্চ distinct salary

```sql
SELECT MAX(Salary) AS SecondHighestSalary
FROM dbo.Employees
WHERE Salary < (SELECT MAX(Salary) FROM dbo.Employees);
```

সব salary একই বা দুইটি distinct value না থাকলে null। Window function বেশি flexible:

```sql
WITH Ranked AS
(
    SELECT Name, Salary,
           DENSE_RANK() OVER (ORDER BY Salary DESC) AS SalaryRank
    FROM dbo.Employees
)
SELECT Name, Salary
FROM Ranked
WHERE SalaryRank = 2;
```

### Duplicate detection

```sql
SELECT Name, Salary, COUNT(*) AS DuplicateCount
FROM dbo.Employees
GROUP BY Name, Salary
HAVING COUNT(*) > 1;
```

### Duplicate delete—আগে backup/selection যাচাই

```sql
WITH Duplicates AS
(
    SELECT Id,
           ROW_NUMBER() OVER
           (
               PARTITION BY Name, Salary
               ORDER BY Id
           ) AS RowNumber
    FROM dbo.Employees
)
DELETE FROM Duplicates
WHERE RowNumber > 1;
```

Duplicate-এর business definition শুধু Name/Salary কি না নিশ্চিত করতে হবে। Production delete transaction/backup/audit policy ছাড়া নয়।

### `RANK` বনাম `DENSE_RANK`

Values: 100, 100, 90.

- `RANK`: 1, 1, 3—gap রাখে।
- `DENSE_RANK`: 1, 1, 2—gap রাখে না।

### `UNION` বনাম `UNION ALL`

`UNION` combined result থেকে duplicate remove করে, তাই sort/hash cost হতে পারে। `UNION ALL` সব row রাখে এবং সাধারণত দ্রুত। Duplicate remove দরকার না হলে `UNION ALL`। Column count ও compatible types মিলতে হবে।

### SQL Server note

`LIMIT ... OFFSET` SQL Server syntax নয়। SQL Server-এ `ORDER BY ... OFFSET ... FETCH` বা `TOP`/window function ব্যবহার হয়।

---

## প্রশ্ন ৫৭: Horizontal ও Vertical Partitioning কী?

### Horizontal partitioning

একই column structure-এর row-গুলো key/range অনুযায়ী ভাগ। যেমন yearly transaction partition বা tenant/shard অনুযায়ী row distribution। Large data maintenance, partition elimination বা scale-out-এ সাহায্য করতে পারে। Cross-partition query/transaction complex হতে পারে।

```text
Sales_2025: 2025 সালের rows
Sales_2026: 2026 সালের rows
```

Database table partitioning এবং application-level sharding এক নয়; partition একই DB logical table হতে পারে, sharding আলাদা server/database-এ data ভাগ করতে পারে।

### Vertical partitioning

Frequently used narrow column মূল table-এ; rarely used/large column আলাদা 1:1 table।

```text
Employees: Id, Name, DepartmentId
EmployeeProfiles: EmployeeId, Photo, Biography, LargeDocument
```

Common query ছোট row পড়তে পারে। কিন্তু profile দরকার হলে join লাগে এবং consistency/complexity বাড়ে। Measurement ছাড়া partitioning premature।

---

# Part 8: Architecture, Messaging, Caching ও Real-time

## প্রশ্ন ৫৮: Design Pattern কী? Singleton ও Factory বুঝিয়ে বলুন।

Design pattern common design problem-এর proven solution structure/idea; copy-paste ready algorithm নয়। Context না বুঝে pattern বসালে complexity বাড়ে।

### Singleton pattern

একটি class-এর এক shared instance এবং global access control। Manual implementation:

```csharp
public sealed class AppClock
{
    private AppClock() { }
    public static AppClock Instance { get; } = new();
    public DateTime UtcNow => DateTime.UtcNow;
}
```

ASP.NET Core service-এ `AddSingleton<IClock, SystemClock>()` ভালো, কারণ dependency explicit ও testable। Singleton shared mutable state রাখলে race, test interference ও hidden coupling হয়।

### Factory pattern

Object creation/selection encapsulate করে।

```csharp
public interface IPaymentProcessor { Task PayAsync(decimal amount); }

public sealed class PaymentProcessorFactory
{
    public IPaymentProcessor Create(string method) => method switch
    {
        "card" => new CardProcessor(),
        "mobile" => new MobileProcessor(),
        _ => throw new NotSupportedException($"Unknown method: {method}")
    };
}
```

Client কোন concrete class/constructor লাগবে জানে না। Implementation সংখ্যা বাড়লে DI keyed service বা dictionary strategy ভালো হতে পারে।

---

## প্রশ্ন ৫৯: CQRS কী এবং MediatR কি বাধ্যতামূলক?

CQRS command (state change) ও query (read) responsibility আলাদা করে।

```text
POST /orders → CreateOrderCommand → Handler → Database
GET /orders/5 → GetOrderQuery → Handler → Read projection
```

### সুবিধা

- Use case focused handler
- Read/write model আলাদা optimize
- Authorization/validation pipeline behavior
- Independent scale/storage সম্ভাবনা

### খরচ

- বেশি class/file/indirection
- Debug flow কঠিন
- Eventual consistency যদি separate store
- Simple CRUD-এ unnecessary ceremony

MediatR CQRS implement সহজ করতে mediator library, কিন্তু CQRS-এর definition নয়। Controller সরাসরি application service/handler call করেও CQRS separation হতে পারে। CQRS মানেই microservice বা event sourcing নয়।

---

## প্রশ্ন ৬০: Microservice-এর সুবিধা ও অসুবিধা কী?

### সুবিধা

- প্রয়োজনীয় service independent scale।
- Team ownership ও independent deployment।
- Failure isolation সম্ভব, যদি timeout/circuit breaker/bulkhead ঠিক থাকে।
- Boundary অনুযায়ী technology/storage নির্বাচন।

### বাস্তব অসুবিধা

- Network latency ও partial failure।
- Distributed tracing/logging দরকার।
- Cross-service transaction কঠিন; eventual consistency।
- Message/API versioning।
- Deployment, monitoring ও security overhead।
- Duplicate data ও reconciliation।

এক service fail হলে পুরো system fail করবে না—automatic নয়। Checkout synchronously পাঁচ service depend করলে একটি failure checkout fail করতে পারে। Resilience design দরকার। ছোট team/system-এর জন্য modular monolith প্রায়ই ভালো starting point।

---

## প্রশ্ন ৬১: Redis কী এবং caching কীভাবে করবেন?

Redis একটি high-speed in-memory data store। Cache, distributed session, counter, rate-limit state, sorted-set leaderboard, pub/sub ও stream use case আছে। In-memory বলে দ্রুত, কিন্তু network call, serialization ও memory limit আছে। Redis সবসময় primary relational database replacement নয়।

### Cache-aside flow

```text
Request → Cache lookup
          ├─ Hit → cached response
          └─ Miss → Database → Cache set → response
```

```csharp
public async Task<ProductDto?> GetProductAsync(int id, CancellationToken ct)
{
    string key = $"product:{id}";
    string? cached = await cache.GetStringAsync(key, ct);

    if (cached is not null)
        return JsonSerializer.Deserialize<ProductDto>(cached);

    ProductDto? product = await LoadFromDatabaseAsync(id, ct);
    if (product is null) return null;

    await cache.SetStringAsync(
        key,
        JsonSerializer.Serialize(product),
        new DistributedCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5)
        },
        ct);

    return product;
}
```

### কঠিন অংশ

- Update-এর পরে invalidate/update।
- Stale data tolerance।
- Cache stampede—এক key expire হলে বহু DB hit।
- Tenant/user-aware key।
- Serialization version।
- Redis down হলে fallback।
- Sensitive data ও access security।

Cache performance optimization; correctness-এর একমাত্র source নয়, যদি use case সেইভাবে design না করা হয়।

---

## প্রশ্ন ৬২: SignalR কী এবং Hub কীভাবে কাজ করে?

SignalR ASP.NET Core real-time communication abstraction। Server connected client-কে page refresh/polling ছাড়াই message push করতে পারে। WebSocket prefer করে; environment অনুযায়ী fallback transport ব্যবহার করতে পারে।

### Flow

```text
Browser/Mobile Client ⇄ SignalR Hub ⇄ Application Service ⇄ Database
```

```csharp
public sealed class NotificationHub : Hub
{
    public Task JoinOrderGroup(string orderId)
    {
        return Groups.AddToGroupAsync(Context.ConnectionId, $"order-{orderId}");
    }
}
```

Server service:

```csharp
public sealed class OrderNotifier(IHubContext<NotificationHub> hub)
{
    public Task NotifyStatusAsync(int orderId, string status)
    {
        return hub.Clients.Group($"order-{orderId}")
            .SendAsync("OrderStatusChanged", new { orderId, status });
    }
}
```

### Use case

Chat, live notification, dashboard, job progress, collaborative update।

### Security/scaling

Group join-এর আগে order access authorize করুন। Connection transient—reconnect handle করুন। Multiple server instance-এ backplane/managed SignalR service প্রয়োজন হতে পারে। SignalR durable message queue নয়; offline user delivery দরকার হলে notification persistence আলাদা।

---

## প্রশ্ন ৬৩: RabbitMQ কেন ব্যবহার করা হয়?

RabbitMQ message broker। Producer message exchange/queue-তে পাঠায়; consumer asynchronously process করে। Request-এর slow/non-immediate কাজ decouple করা যায়।

### Restaurant analogy

Customer order slip দেয়; waiter সঙ্গে সঙ্গে acknowledgement দেয়; kitchen queue থেকে পরে রান্না করে। Customer kitchen-এর সামনে অপেক্ষা করে না। তবে slip হারালে? cook ব্যর্থ হলে? duplicate order এলে? RabbitMQ design-এর আসল প্রশ্ন acknowledgement, durability, retry ও idempotency।

```text
API → OrderCreated message → Exchange → Queue → Worker → PDF/Email
```

### Reliable consumer steps

1. Message receive।
2. Validate এবং idempotency key/message ID check।
3. Business operation complete।
4. সফল হলে acknowledge।
5. Transient failure bounded retry; permanent failure dead-letter queue।

### Common mistake

- Publish করলেই exactly once processing ধরে নেওয়া। সাধারণত at-least-once delivery-তে duplicate সম্ভব।
- Infinite retry poison message দিয়ে queue block।
- Large file message body; object storage link ভালো।
- Database commit এবং publish atomic ধরে নেওয়া; outbox pattern লাগতে পারে।

---

## প্রশ্ন ৬৪: Application performance কীভাবে optimize করবেন?

“Struct ব্যবহার করুন, caching দিন, async করুন”—এগুলো blanket solution নয়। প্রথমে measurement।

### Diagnosis order

1. Slow endpoint/operation ও baseline latency নির্ধারণ।
2. Trace-এ DB, external API, serialization, queue time ভাগ।
3. CPU, allocation/GC, thread pool, connection pool metrics।
4. Query count, generated SQL, execution plan ও index।
5. Change-এর পরে before/after load test।

### Common improvements

- প্রয়োজনীয় column/row projection ও pagination।
- N+1 query দূর করা।
- Correct index।
- I/O-তে async end-to-end; `.Result/.Wait()` নয়।
- Stable repeated read-এ cache, correct invalidationসহ।
- HTTP/DB connection pool সঠিক ব্যবহার।
- Hot allocation-এ `StringBuilder`, pooling, `Span`—profiling-এর পরে।
- Batch network/database calls।

### Struct caveat

ছোট value-like type হলে struct ভালো; “stack-এ যাবে” ভেবে সব DTO/entity struct করলে copy, boxing, mutation এবং ORM/serializer complexity বাড়তে পারে।

### LINQ caveat

Small collection-এ foreach “অবশ্যই দ্রুত”—এভাবে rule নয়। Readability আগে; measured hot path হলে allocation/enumeration benchmark করুন। Database LINQ-তে সবচেয়ে গুরুত্বপূর্ণ generated SQL।

---

# Part 9: দ্রুত Interview Revision

## প্রশ্ন ৬৫: সবচেয়ে গুরুত্বপূর্ণ এক লাইনের উত্তর—কিন্তু follow-up-ready

1. **CLR:** .NET-এর managed execution engine; assembly loading, JIT, GC, exception ও runtime services পরিচালনা করে।
2. **BCL:** collection, file, network, text, JSON-এর reusable base APIs।
3. **CIL:** CPU-independent intermediate code, যাকে JIT native code-এ রূপান্তর করে।
4. **Managed code:** CLR-এর অধীনে চলে; GC থাকলেও retained reference memory leak করতে পারে।
5. **GC:** unreachable managed object reclaim করে; unmanaged resource-এর deterministic cleanup নয়।
6. **Value type:** assignment-এ value copy; সবসময় Stack-এ নয়।
7. **Reference type:** reference copy হয়; multiple variable একই object নির্দেশ করতে পারে।
8. **Interface:** capability contract; multiple implementation ও loose coupling দেয়।
9. **Delegate:** type-safe method reference/callback।
10. **DI:** dependency class নিজে তৈরি না করে বাইরে থেকে নেয়।
11. **LINQ:** strongly typed query operators; execution timing/provider বুঝতে হয়।
12. **IQueryable:** expression tree provider SQL-এর মতো backend query-তে translate করতে পারে।
13. **Async:** waiting-এর সময় thread block না করে scalability/responsiveness বাড়ায়; background thread synonym নয়।
14. **Task:** future completion/result represent করে; thread নয়।
15. **Middleware:** ordered HTTP pipeline component; request ও response process করে।
16. **REST:** resource-oriented uniform HTTP interface এবং stateless request semantics।
17. **EF Core:** mapping, LINQ translation, tracking, migration ও unit-of-work supportসহ ORM।
18. **Dapper:** hand-written parameterized SQL-এর result lightweightভাবে object map করে।
19. **Redis:** high-speed in-memory data store; cache consistency/expiry design জরুরি।
20. **RabbitMQ:** asynchronous message broker; retry, ack, DLQ ও idempotency দরকার।

---

# Part 10: Interview-এ উত্তর দেওয়ার সঠিক পদ্ধতি

## একটি ভালো উত্তরের ৭ ধাপ

ধরুন প্রশ্ন: “Dependency Injection কী?”

1. **Definition:** dependency বাইরে থেকে দেওয়া।
2. **Problem:** class নিজে concrete dependency বানালে tight coupling।
3. **Mechanism:** constructor injection ও DI container।
4. **Example:** `UserService(ILogger logger)`।
5. **Benefit:** replaceability, testability, lifetime management।
6. **Trade-off:** অতিরিক্ত abstraction/ভুল lifetime/captive dependency।
7. **Project experience:** “আমাদের API-তে DbContext scoped এবং stateless mapper transient ছিল।”

## মুখস্থ নয়, নিজের ভাষায় বলার template

> “সহজভাবে বলতে গেলে, ___ হলো ___. এটি দরকার হয় কারণ ___. যেমন আমাদের একটি ___ class যদি নিজে ___ তৈরি করে, তাহলে ___. তার বদলে ___ ব্যবহার করলে ___. তবে এখানে ___ সমস্যা হতে পারে, তাই আমি ___ বিবেচনা করি।”

## Code question-এর checklist

- Input null/empty হতে পারে?
- Duplicate বা negative value কীভাবে handle করব?
- Time complexity কী?
- Memory complexity কী?
- Concurrent request হলে safe?
- Database constraint আছে?
- Exception/cancellation কীভাবে হবে?
- Expected output দেখিয়েছি?

## শেষ কথা

Interview-এ শুধু বড় উত্তর দিলেই ভালো উত্তর হয় না। বড় উত্তরের ভিতরে সঠিক structure থাকতে হবে। প্রথমে ৩০–৬০ সেকেন্ডের clear answer দিন। Interviewer follow-up করলে internal behavior, code, trade-off এবং project example-এ যান। এই নোটের প্রতিটি section সেই deep follow-up প্রস্তুতির জন্য তৈরি।

---

# Part 11: অতিরিক্ত গুরুত্বপূর্ণ C# ও ERP প্রশ্ন

## প্রশ্ন ৬৬: Record এবং Class-এর equality পার্থক্য কী?

### Normal class

Normal class-এ default equality সাধারণত reference identity দেখে। Data একই হলেও আলাদা instance equal নাও হতে পারে।

```csharp
public sealed class CustomerClass
{
    public int Id { get; init; }
    public string Name { get; init; } = string.Empty;
}

var first = new CustomerClass { Id = 1, Name = "Rahat" };
var second = new CustomerClass { Id = 1, Name = "Rahat" };

Console.WriteLine(first == second); // False
```

### Record

Record data-centric type এবং generated value-based equality দেয়।

```csharp
public record CustomerRecord(int Id, string Name);

var first = new CustomerRecord(1, "Rahat");
var second = new CustomerRecord(1, "Rahat");

Console.WriteLine(first == second); // True

var updated = first with { Name = "Nila" };
Console.WriteLine(first.Name);   // Rahat
Console.WriteLine(updated.Name); // Nila
```

### Record কি immutable by default?

Positional record সাধারণত init-only generated property দেয়, কিন্তু record deep immutable নয়। Mutable list/property রাখা যায় এবং তার content বদলানো যায়।

```csharp
public record Team(List<string> Members);

var team = new Team(new List<string> { "Rahat" });
team.Members.Add("Nila"); // বৈধ
```

### কখন record?

DTO, message, command/query, immutable-like value object এবং data snapshot। EF entity-তে identity/tracking/mutation lifecycle থাকলে class সাধারণত সহজ। Record class-ও reference type—“record মানেই struct” নয়।

---

## প্রশ্ন ৬৭: Pattern Matching কী? Type, null, relational ও property pattern

Pattern matching একই syntax-এ type check, null check, value shape check এবং variable binding করতে দেয়।

### Type pattern

```csharp
static string Describe(object value)
{
    return value switch
    {
        int number => $"Integer: {number}",
        string text => $"Text: {text}",
        null => "No value",
        _ => "Unknown"
    };
}
```

### Relational pattern

```csharp
static string GetAgeGroup(int age) => age switch
{
    < 0 => throw new ArgumentOutOfRangeException(nameof(age)),
    < 13 => "Child",
    < 18 => "Teenager",
    < 60 => "Adult",
    _ => "Senior"
};
```

### Logical pattern

```csharp
if (number is > 0 and < 10)
    Console.WriteLine("1 থেকে 9");

if (name is not null)
    Console.WriteLine(name.Length);
```

### Property pattern

```csharp
if (order is { Status: OrderStatus.Pending, Total: > 10_000m })
{
    Console.WriteLine("Large pending order");
}
```

Pattern matching শুধু shortcut নয়; nested if/cast কমিয়ে intent স্পষ্ট করে এবং compiler type-flow analysis সাহায্য করে। তবে অত্যন্ত বড় switch expression business rules লুকিয়ে ফেললে strategy/polymorphism ভালো হতে পারে।

---

## প্রশ্ন ৬৮: Compile time এবং Runtime কী? C# কি compile time-এ machine code হয়?

### Compile time

Source compiler process করার সময় syntax, type checking, accessibility, overload resolution ইত্যাদি হয়। Normal .NET build-এ C# সাধারণত IL ও metadata-তে compile হয়—সরাসরি final CPU machine code বলা অসম্পূর্ণ।

```csharp
int age = "Twenty";
```

Compiler string থেকে int assignment reject করে। Program run হওয়ার আগেই error।

### Runtime

Compiled application execute হওয়ার সময় assembly load, JIT/AOT native code execution, object allocation এবং actual input/data processing হয়।

```csharp
int first = 10;
int second = 0;
Console.WriteLine(first / second);
```

Code type-correct বলে compile হয়, কিন্তু runtime-এ `DivideByZeroException`।

### আরও উদাহরণ

- Missing method/type assembly version issue runtime-এ হতে পারে।
- Invalid unboxing runtime exception।
- Null dereference runtime exception; nullable analysis warning compile time-এ আগে ধরতে পারে।
- AOT publish scenario-তে build-এর সময় native compilation হতে পারে, তাই pipeline mode অনুযায়ী nuance আছে।

---

## প্রশ্ন ৬৯: Private member, protected member এবং inheritance-এর interview traps

### Private field বাইরে থেকে access?

না। Declaring class-এর code access করে। Controlled public property/method দিতে হয়। Reflection বিশেষ permission/context-এ bypass করতে পারলেও normal object-oriented access নয় এবং design contract হিসেবে ধরা যাবে না।

```csharp
public sealed class Employee
{
    private decimal _salary;

    public decimal Salary => _salary;

    public void SetSalary(decimal salary)
    {
        if (salary < 0) throw new ArgumentOutOfRangeException(nameof(salary));
        _salary = salary;
    }
}
```

### Child parent-এর private member access?

সরাসরি নয়। Base class-এর public/protected method/property দিয়ে behavior ব্যবহার করতে পারে। `protected` derived type-কে access দেয়, কিন্তু অতিরিক্ত protected state coupling বাড়াতে পারে।

```csharp
public class Employee
{
    private decimal _salary;
    protected decimal ReadSalary() => _salary;
}

public sealed class Manager : Employee
{
    public decimal GetManagedSalary() => ReadSalary();
}
```

### Multiple inheritance

C# class একটি direct base class inherit করতে পারে; multiple interface implement করতে পারে। এটি diamond-state ambiguity কমায় এবং capability composition দেয়।

---

## প্রশ্ন ৭০: VAT ERP software কী কাজ করে? Interview-এ project কীভাবে ব্যাখ্যা করবেন?

VAT ERP software purchase, sales, inventory এবং accounts-এর transaction থেকে VAT-related calculation, record এবং regulatory report প্রস্তুতে সাহায্য করে। Bangladesh context-এ NBR-prescribed process ও Mushak form support থাকতে পারে। আইন/form/version পরিবর্তনশীল, তাই production implementation সর্বশেষ official NBR rule ও tax expert review অনুযায়ী হতে হবে।

### Core modules

#### ১. Product ও VAT configuration

Product/service অনুযায়ী VAT type/rate, exemption, supplementary duty বা effective date configuration। Rate hard-code না করে versioned master data রাখা দরকার।

#### ২. Purchase/Input VAT

Supplier invoice, purchase value, input VAT, eligibility এবং supporting document record।

#### ৩. Sales/Output VAT

Sales invoice-এ taxable value থেকে applicable output VAT হিসাব এবং customer document তৈরি।

#### ৪. Inventory integration

Raw material receipt, production consumption, finished goods এবং sales dispatch-এর stock movement tax record-এর সঙ্গে reconcile।

#### ৫. VDS

Applicable transaction-এ VAT deduction at source record, certificate/reference এবং payable adjustment। Rule transaction/vendor/service অনুযায়ী হতে পারে।

#### ৬. Mushak ও return reporting

Transaction data থেকে প্রয়োজনীয় register/form/periodic return প্রস্তুত। Form number ও field mapping change হতে পারে, তাই configurable reporting/versioning দরকার।

### VAT calculation example

শুধু illustrative example, legal rate নয়:

```csharp
public sealed record VatRule(decimal Rate, bool IsExempt);

public static decimal CalculateVat(decimal taxableValue, VatRule rule)
{
    if (taxableValue < 0)
        throw new ArgumentOutOfRangeException(nameof(taxableValue));

    if (rule.IsExempt)
        return 0m;

    return decimal.Round(
        taxableValue * rule.Rate,
        2,
        MidpointRounding.AwayFromZero);
}

decimal vat = CalculateVat(10_000m, new VatRule(0.15m, false));
Console.WriteLine(vat); // 1500.00
```

বাস্তব system-এ inclusive/exclusive price, discount allocation, rounding policy, effective date, currency এবং adjustment rule থাকতে পারে। তাই শুধু `amount * rate` পুরো domain নয়।

### Database consistency scenario

Sales invoice post হলে invoice, VAT ledger, stock issue এবং accounting journal consistent হতে হবে। একই database হলে transaction:

```text
Begin Transaction
  → Save invoice
  → Save invoice lines
  → Save VAT ledger
  → Reduce stock atomically
  → Save journal entries
Commit
```

যেকোনো step fail হলে rollback। External NBR API একই local transaction-এর অংশ নয়; outbox/retry/reconciliation প্রয়োজন হতে পারে।

### Interview-ready project answer

> “আমাদের VAT ERP-তে purchase থেকে input VAT, sales থেকে output VAT, inventory movement এবং accounting entry integrate করা ছিল। আমি API/service layer-এ invoice posting use case করেছি, যেখানে database transaction দিয়ে invoice, stock ও VAT ledger atomic রেখেছি। Rate effective-date master থেকে আসত, hard-code ছিল না। Duplicate submit ঠেকাতে unique invoice constraint এবং idempotency check ছিল, এবং monthly report query index/projection দিয়ে optimize করেছি।”

---

## প্রশ্ন ৭১: Authentication, Authorization ও API security-এর minimum কী জানা দরকার?

Authentication বলে user কে; authorization বলে সে operation করতে পারবে কি না। JWT payload encrypted নয়; signature validation, issuer, audience, expiry ও signing key যাচাই করতে হয়।

```csharp
[Authorize]
[HttpGet("{id:int}")]
public async Task<ActionResult<OrderDto>> Get(int id)
{
    string userId = User.FindFirstValue(ClaimTypes.NameIdentifier)!;
    OrderDto? order = await service.GetOwnedOrderAsync(id, userId);
    return order is null ? NotFound() : Ok(order);
}
```

শুধু `[Authorize]` identity নিশ্চিত করে; অন্য user-এর order ID দিয়ে access ঠেকাতে resource ownership check দরকার।

### Minimum checklist

- HTTPS
- Strong authentication/token validation
- Per-resource authorization
- DTO দিয়ে over-posting control
- Parameterized SQL
- Input validation ও output encoding
- Secret manager
- Password adaptive salted hash/ASP.NET Identity
- Rate limit
- Sensitive data log নয়
- Generic ProblemDetails; stack trace client-কে নয়

401 মানে valid authentication নেই; 403 মানে authenticated কিন্তু permission নেই। CORS browser policy, authentication নয়।

---

## প্রশ্ন ৭২: একটি complete ASP.NET Core request flow বলুন

ধরুন client `POST /api/products` JSON পাঠাল:

```json
{
  "name": "Keyboard",
  "price": 2500
}
```

### Step-by-step

1. Web server request গ্রহণ করে।
2. Exception/logging middleware correlation ও timing শুরু করে।
3. HTTPS/CORS/rate-limit policy প্রযোজ্য হয়।
4. Routing endpoint candidate চিহ্নিত করে।
5. Authentication token/cookie validate করে identity তৈরি করে।
6. Authorization policy access যাচাই করে।
7. Model binding JSON থেকে `CreateProductRequest` বানায়।
8. Model validation required/range check করে।
9. Controller application service call করে।
10. Service business rule চালায় ও repository/DbContext ব্যবহার করে।
11. EF Core parameterized INSERT execute করে এবং transaction/constraint database integrity রক্ষা করে।
12. Service DTO result দেয়।
13. Controller `CreatedAtAction` দিয়ে 201 + Location দেয়।
14. JSON formatter response serialize করে।
15. Middleware status/duration log করে response client-এ পাঠায়।

```csharp
[HttpPost]
public async Task<ActionResult<ProductDto>> Create(
    CreateProductRequest request,
    CancellationToken ct)
{
    ProductDto created = await service.CreateAsync(request, ct);

    return CreatedAtAction(
        nameof(GetById),
        new { id = created.Id },
        created);
}
```

### Layer responsibility

- Controller: HTTP input/output mapping।
- Service/application: use-case orchestration ও business rule।
- Domain: invariant/value behavior।
- EF/repository: persistence query/update।
- Database: durable constraint, transaction ও concurrency।
- Middleware: cross-cutting HTTP concern।

এই flow বলতে পারলে routing, middleware, DI, model binding, validation, service, EF ও status code—একসঙ্গে explain করা যায়।
