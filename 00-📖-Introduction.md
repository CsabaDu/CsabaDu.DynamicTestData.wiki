[🚀 Quick Start Guide →](01-🚀-Quick-Start-Guide)

---
**CsabaDu.DynamicTestData** is a flexible and extensible framework designed to facilitate dynamic, data-driven testing in the .NET ecosystem. It provides a unified model for generating, managing, and consuming test data across MSTest, NUnit, xUnit, and xUnit.v3 - whether your tests are simple or highly structured.

---
### 🔑 Key Features

* #### **Dynamic Test Data Generation**  
  Unlike xUnit’s `TheoryData`, which supports dynamic execution of statically defined data, this framework enables true dynamic generation of test data - built at runtime, shaped by strategy, and reusable across test methods and frameworks.

* #### **Descriptive, Unique Test Names**  
  Test cases are intrinsically named using an overridden `ToString()` method, producing readable, traceable, and unique display names. Custom naming strategies are also supported for full control over test output.

* #### **Dedicated Support for Specialized Test Scenarios**  
  - **Returns**: Classic data-driven tests where expected return values are validated against inputs.  
  - **Throws**: Exception-based tests that assert not only the type but also the details of thrown exceptions.

* #### **Portable & Reusable Data Sources**  
  Test data can be consumed via framework-specific row sources or through fully framework-agnostic object arrays - making it easy to integrate with _MSTest_, _NUnit_, _xUnit_, and _xUnit.v3_. Once defined, the same test data logic can be reused across multiple test methods, classes, and even frameworks - reducing duplication and improving maintainability.

* #### **Type Safety & Thread Safety**  
  Strongly-typed test data ensures compile-time safety, while immutable types and `AsyncLocal` strategy management guarantees thread-safe execution in parallel and asynchronous environments.

* #### **Scalable from Simple to Complex**  
  Whether you're writing a one-off test or building a reusable test suite, the framework supports lightweight usage patterns and scales effortlessly to complex, strategy-driven scenarios.

* #### **Tailored Abstractions for Framework-Specific Extensions**  
  Includes dedicated abstractions for _NUnit_, _xUnit_, and _xUnit.v3_ - such as interfaces and abstract classes of data rows, row holders and dynamic data sources - allowing seamless alignment with each framework’s native test infrastructure.

---
### ⚖️ Trade-Offs & Considerations  

While the framework offers powerful abstractions and extensible model for dynamic, type-safe, and reusable test data for testing across .NET frameworks, it introduces trade-offs that reflect its design philosophy. These are not limitations in capability, but considerations in complexity, learning curve, and developer expectations.

#### 📖 [Advantages of CsabaDu.DynamicTestData](00.01-📖-Advantages-of-CsabaDu.DynamicTestData)
#### 📖 [Disadvantages of CsabaDu.DynamicTestData](00.02-📖-Disadvantages-of-CsabaDu.DynamicTestData)

---

### ✅ When to Use vs. ❌ When Not to Use CsabaDu.DynamicTestData

#### ✅ **Use It When**:
- You need **strongly-typed, reusable test data** across multiple test methods or frameworks.
- Your test cases involve **complex input combinations**, return values, or exception scenarios.
- You want **self-documenting test names** via `ToString()` for better traceability.
- You're **already generating dynamic test data manually** (e.g. `yield return`) and want to reduce boilerplate.
- You need **thread-safe execution** in async or parallel test environments.
- You want to **encapsulate test logic** using design patterns like Strategy, Composite, or Memento.
- You plan to support **multiple test frameworks** with shared test data logic.
- You want to **shift test parameters** flexibly between constructor arguments and properties using the data strategy pattern.
- You want a consistent, long-term **solution for dynamic data-driven testing that integrates smoothly with your chosen test framework** - using built-in extension points for _MSTest_, _NUnit_, _xUnit_, and _xUnit.v3_, or the [ready-to-use extensions](https://github.com/CsabaDu/CsabaDu.DynamicTestData/wiki/02.08-%F0%9F%93%90-Extensibility-&-Ready-to-Use-Implementations).

#### ❌ **Avoid It When**:
- Your tests are extremely simple and static, with no reuse or dynamic input.
- You prefer flat, unpacked parameters and don’t need encapsulation or abstraction.
- You’re unfamiliar with or unwilling to adopt design patterns or generic programming concepts.
- You need immediate results and don’t have time to learn the framework’s structure (e.g. strategy codes, row sources).
- You're working in a constrained environment where introducing new abstractions is discouraged.

---
#### ❔ **Decision Flow: Should You Use _CsabaDu.DynamicTestData_?**

![CsabaDu_DynamicTestData_UseWhen](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_UseWhen.svg)  


