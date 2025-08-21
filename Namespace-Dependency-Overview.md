[← Quick Start Guide](Quick-Start-Guide) | [Architecture](Architecture) | [Types →](Types)

---
[***Namespace Visual Structure***](Namespace-Visual-Structure)

This diagram illustrates the namespace dependencies and architectural hierarchy. It showcases the layered structure, from foundational `Statics` (enums and utilities) to higher-level `DynamicDataSources`, with clear contracts (interfaces) and concrete implementations (records, classes). It is designed for seamless integration with MSTest, NUnit, xUnit, and xUnit.v3.  

Arrows denote dependencies, emphasizing a clean separation of concerns and modular design for test data generation and management, enforcing modularity and test-framework-agnostic extensibility.  

---
#### **Key Highlights** 

- **Statics**: Core enums (`ArgsCode`, `PropsCode`) and extensions.
- **TestDataTypes**: Interfaces (`ITestData`, `ITestDataReturns`, `ITestDataThrows`) paired with immutable record implementations.
- **DataStrategyTypes**: Strategy pattern for data handling (`IDataStrategy`).
- **TestDataRows**: Types to act as wrappers and converters for `ITestData` instances.
- **DataRowHolders**: Abstract classes and factories to provide `ITestDataRow` instances for consumption by classes inherit `IDynamicDataRowSource`.
- **DynamicDataSources**: Abstract classes for dynamic test data generation, and  bridges DataRowHolders with test frameworks by supplying various types of test data and test data rows.  

---
#### **Design Principles** 

- **Dependency Inversion** (interfaces drive dependencies)
- **Modularity** (clear separation between contracts and implementations)
- **Flexibility** (generic types and interfaces allow for diverse test data scenarios)
- **Extensibility** (abstract classes enable customization to support framework-specific adaptions)  

---

[← Previous](Interface-Structure-Overview) | [Next →](Architectural-Principles-Realized)