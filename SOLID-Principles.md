- **Single Responsibility**  
  Each component has one clear purpose:
  - `DynamicDataSource` → Strategy management  
  - `DynamicDataRowSource` → Typed row composition  
  - `DynamicObjectArraySource` → Parameter generation  
      
- **Open/Closed**  
  Extensible through interfaces (`ITestDataRow`, `IDataRowHolder`) without modifying core logic  

- **Liskov Substitution**  
  All test data implementations seamlessly substitute `ITestData` base contracts  

- **Interface Segregation**  
  Minimal, focused interfaces (`IRows<TRow>` for rows, `ITestDataRows` for enumeration)  

- **Dependency Inversion**  
  High-level modules depend on abstractions (`IDataStrategy`), not concrete implementations  

---

[← Previous](Zero External Dependencies**](Zero-External-Dependencies) | [Back](Architectural-Principles-Realized) | [Next →](Immutability-&-Thread-Safety-By-Design)
