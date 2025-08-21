| Layer | Responsibility | Example Components |
|-------|----------------|-------------------|
| **Data Definition** | Test case modeling | `ITestData` |
| **Strategy** | Processing rules | `IDataStrategy`|
| **Transormation** | Data row conversion | `ITestDataRow` |
| **Composition** | Test data assembly | `IDataRowHolder` |
| **Execution** | Parameter generation | `DynamicDataRowSource` |  

---

[← Previous](Framework-Portability-By-Design) | [Back](Architectural-Principles-Realized) | [Next →](Fail-Fast-&-Explicit-Validation)
