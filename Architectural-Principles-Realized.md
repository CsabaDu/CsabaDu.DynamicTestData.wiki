[← Quick Start Guide](Quick-Start-Guide) | [Architecture](Architecture) | [Types →](Types)

---
This project is meticulously designed to adhere to and exemplify the following foundational architectural principles (with examples):

* #### [**Zero External Dependencies**](Zero-External-Dependencies)
* #### [**Framework Portability by Design**](Framework-Portability-By-Design)
* #### [**High Maintainability Index**](High-Maintainability-Index)
* #### [**SOLID Principles**](SOLID-Principles)
* #### [**Separation of Concerns**](Separation-Of-Concerns)
* #### [**Type Safety & Null Safety by Design**](Type-Safety-&-Null-Safety-By-Design)
* #### [**Immutability & Thread Safety by Design**](Immutability-&-Thread-Safety-By-Design)
* #### [**Fail Fast & Explicit Validation**](Fail-Fast-&-Explicit-Validation)
* #### [**Performance Awareness**](Performance-Awareness)

---

The architecture achieves these goals while remaining lightweight and focused on its core mission: **type-safe, thread-safe, flexible dynymic test data generation** that supports both simple and complex data-driven testing scenarios: 

- **Support dynamic test data generation** (with flexible row and strategy management)
- **Maintain thread safety** (through immutability and `AsyncLocal<T>`)
- **Provide a clear, test-framework-agnostic API** (with `IDataRowHolder` and `ITestDataRow`)
- **Facilitate easy integration** with various test frameworks (MSTest, NUnit, xUnit, xUnit.v3)
- **Enable extensibility** (through interfaces, abstract types and generics)
- **Allow for future extensions** (e.g., new data strategies, row types) without breaking existing functionality  
---

[← Previous](Namespace-Dependency-Overview) | [Next →](Extensibility-&-Ready-To-Use-Implementations)