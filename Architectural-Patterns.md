[← 🚀 Quick Start Guide](01-🚀-Quick-Start-Guide) | [📐 Architecture](02-📐-Architecture) | [🔍 Types →](03-🔍-Types)

This project leverages five core design patterns to enable flexible test data generation:  

---
#### **1. Strategy Pattern**  
   - *Implementation*: `IDataStrategy` with `ArgsCode`/`PropsCode`  
   - *Purpose*: Decouples data processing rules (e.g., argument validation, property inclusion) from test generation logic and allows `DynamicDataSource` to control test data row generation as strategy provider 
   - *Benefit*: Lets flexible controll over data row generation via data source  

---
#### **2. Composite Pattern**  
   - *Implementation*: `DynamicDataRowSource` + `IDataRowHolder<TRow>` hierarchy  
   - *Purpose*: Treats individual test cases (`ITestData`) and collections uniformly  
   - *Benefit*: Simplifies complex test scenario management  

---
#### **3. Specialized Abstract Factory Pattern**  
   - *Implementation*: `ITestDataRowFactory<TRow, TTestData>` implementation in `DataRowHolder<TRow, TTestData>` derived classes 
   - *Purpose*: Creates consistent test data structures while hiding instantiation details  
   - *Benefit*: Enforces type safety across `DynamicDataSource` derived classes  

---
#### **4. Memento Pattern**  
   - *Implementation*: `DataStrategyMemento` in `DynamicDataSource`  
   - *Purpose*: Temporarily override strategies with automatic rollback  
   - *Benefit*: Ensures thread-safe, side-effect-free spot strategy customization  

---
#### **5. Flyweight Pattern**  
   - *Implementation*: Immutable `DataStrategy` record with static readonly default instances  
   - *Purpose*: Minimize memory usage by reusing shared strategy instances across test executions  
   - *Benefit*: Eliminates redundant allocations while maintaining thread safety through intrinsic immutability  

---

These patterns work together to:  
- **Isolate concerns** (Strategy)  
- **Manage complexity** (Composite)  
- **Ensure consistency** (Abstract Factory)  
- **Preserve state** (Memento)  
- **Optimize memory** (Flyweight)

---

[Next →](Type-Naming-Conventions)