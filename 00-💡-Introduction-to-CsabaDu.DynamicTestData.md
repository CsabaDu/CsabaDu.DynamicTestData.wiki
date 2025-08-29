
**CsabaDu.DynamicTestData** is a flexible and extensible framework designed to facilitate dynamic, data-driven testing in the .NET ecosystem. It provides a unified model for generating, managing, and consuming test data across MSTest, NUnit, xUnit, and xUnit.v3—whether your tests are simple or highly structured.

### 🔑 Key Features

- **Dynamic Test Data Generation**  
  Unlike xUnit’s `TheoryData`, which supports dynamic execution of statically defined data, this framework enables true dynamic generation of test data—built at runtime, shaped by strategy, and reusable across test methods and frameworks.

- **Descriptive, Unique Test Names**  
  Test cases are intrinsically named using an overridden `ToString()` method, producing readable, traceable, and unique display names. Custom naming strategies are also supported for full control over test output.

- **Dedicated Support for Specialized Test Scenarios**  
  - **Returns**: Classic data-driven tests where expected return values are validated against inputs.  
  - **Throws**: Exception-based tests that assert not only the type but also the details of thrown exceptions.

- **Portable & Reusable Data Sources**  
  Test data can be consumed via framework-specific row sources or through fully framework-agnostic object arrays—making it easy to integrate with MSTest, NUnit, xUnit, and xUnit.v3.  
  Once defined, the same test data logic can be reused across multiple test methods, classes, and even frameworks—reducing duplication and improving maintainability.

- **Type Safety & Thread Safety**  
  Strongly-typed test data ensures compile-time safety, while `AsyncLocal` strategy management guarantees thread-safe execution in parallel and asynchronous environments.

- **Scalable from Simple to Complex**  
  Whether you're writing a one-off test or building a reusable test suite, the framework supports lightweight usage patterns and scales effortlessly to complex, strategy-driven scenarios.

---

## 🌟 Advantages of CsabaDu.DynamicTestData

### ✅ Framework-Agnostic by Design  
Works seamlessly with MSTest, NUnit, xUnit, and xUnit.v3—without requiring framework-specific interfaces. Even basic usage (e.g. `DynamicObjectArraySource`) is fully portable and minimal to integrate.

### 🧩 Extensibility Through Strategy  
Built around abstract types and design patterns (Strategy, Composite, Memento), allowing developers to customize behavior, extend test data logic, and adapt to evolving test needs.

### 🧠 Flexible Data Modeling  
The **data strategy pattern** allows test parameters to be dynamically mapped from constructor arguments or properties—giving developers control over how test data is structured and consumed.

### 📐 Conventional TestData Creation Pattern  
Test data is created using a consistent and conventional pattern. This structure promotes **predictability**, making it easy for developers to understand how test cases are built, and enhances **readability** by clearly separating test logic from data setup.  

### 🛠️ Zero Dependencies  
Pure .NET implementation with no third-party packages—ensuring lightweight integration and full control over the codebase.

---

## ⚠️ Disadvantages of CsabaDu.DynamicTestData

While the framework offers powerful abstractions for dynamic, type-safe, and reusable test data, it introduces trade-offs that reflect its design philosophy. These are not limitations in capability, but considerations in complexity, learning curve, and developer expectations.

---

### 🧠 Advanced Abstractions  
The framework introduces concepts like strategy codes (`ArgsCode`, `PropsCode`), generic test data types (`TestDataReturns<>`, `TestDataThrows<>`), and row sources. These abstractions offer flexibility and extensibility, but may require orientation for developers unfamiliar with design patterns or generic programming.

---

### 🧩 Perceived Setup Overhead  
For very simple tests, the initial setup—defining factory methods, holder classes, and strategy codes—may seem excessive.  
However, if you're already generating dynamic test data manually (e.g. using `yield return` with `object?[]`), this framework often **reduces total effort** by centralizing logic, automating naming, and improving reuse.

---

### 🔍 Debugging Complexity  
Test failures may involve tracing through layered abstractions such as strategy resolution, property mapping, or row source logic.  
Auto-generated display names via `ToString()` help clarify test intent, but misconfigured strategies or mismatched values can obscure the root cause. Exception scenarios (e.g. `TestDataThrows<>`) are well-supported but require understanding of expected vs. actual behavior encapsulation.

---

### 🛠️ Framework Integration (Optional, Not Required)  
Full-featured integration (e.g. using `TestCaseData` or `DynamicTheoryDataHolder`) requires framework-specific row sources and attributes.  
However, **basic usage via `DynamicObjectArraySource` is fully framework-agnostic**, requires no custom attributes, and integrates seamlessly with MSTest, NUnit, xUnit, and xUnit.v3—making it ideal for lightweight or exploratory testing.

---

### 🧪 Test Method Signature Style  
Test methods typically accept a single `TTestData` parameter, which encapsulates all test inputs.  
Thanks to the **data strategy pattern**, this parameter can dynamically map values from constructor arguments or properties—allowing concise, readable signatures like:

```csharp
[Theory, MemberTestData(nameof(BirthDayConstructorInvalidArgs))]
public void Ctor_invalidArgs_throwsArgumentException(ArgumentException expected, string? name)
```

This preserves clarity while enabling flexible test data modeling. Developers unfamiliar with encapsulated test inputs may need time to adjust.

---

### 📦 Beta Stability  
As the framework is currently in beta (v2.0.5), long-term API stability and enterprise adoption may be cautious.  
That said, the project is actively maintained, with growing documentation, extension repositories, and a clear roadmap toward MVP finalization.

---
