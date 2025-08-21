| Layer | Responsibility | Example Components |
|-------|----------------|-------------------|
| **Data Definition** | Test case modeling | `ITestData` |
| **Strategy** | Processing rules | `IDataStrategy`|
| **Transormation** | Data row conversion | `ITestDataRow` |
| **Composition** | Test data assembly | `IDataRowHolder` |
| **Execution** | Parameter generation | `DynamicDataRowSource` |  

---

[← Previous](SOLID-Principles) | [Back](Architectural-Principles-Realized) | [Next →](Immutability-&-Thread-Safety-By-Design)
