[← 📐 Architecture](02-📐-Architecture) | [🔍 Types](03-🔍-Types) | [🌐 Project Ecosystem →](04-🌐-Project-Ecosystem)

---
**DataStrategyTypes.Interfaces Namespace**
---
(Interfaces)  

[DataStrategyTypes Interfaces Class Diagrams](DataStrategyTypes-Interfaces-Class-Diagrams)  

[Source code](https://github.com/CsabaDu/CsabaDu.DynamicTestData/tree/master/DataStrategyTypes/Interfaces) 

---

#### **`IDataStrategy`**
 - **Purpose**: Represents a strategy for processing test data, defining how an `ITestData` instance should be turned into test data row. Extends `IEquatable<T>` to allow comparison of strategies.
 - **Properties**:
   - **`ArgsCode ArgsCode`**: Gets the `ITestData` instance processing strategy code.
   - **`PropsCode PropsCode`**: Gets the property inclusion strategy code. 

---
**DataStrategyTypes Namespace**
---
(Implementations)  

[DataStrategyTypes Class Diagrams](DataStrategyTypes-Class-Diagrams)  

[Source code](https://github.com/CsabaDu/CsabaDu.DynamicTestData/tree/master/DataStrategyTypes) 

---

#### **`DataStrategy` Sealed Record**
 - **Purpose**: A sealed record implementation of `IDataStrategy` that strictly follows the Flyweight design pattern, providing a shared set of predefined, immutable strategy instances. 
 - **Constructors**:
   - **`private DataStrategy(ArgsCode, PropsCode)`** (Private visibility to enforce the Flyweight pattern, ensuring that instances are shared and reused rather than created anew.)
   - **`static DataStrategy()`** (Initializes the private static readonly collection of the `DataStrategy` instances for all `ArgsCode` and `PropsCode` combinations.)
 - **Properties**:
   - **`ArgsCode ArgsCode`**: Gets the `ITestData` instance processing strategy code.
   - **`PropsCode PropsCode`**: Gets the property inclusion strategy code.
 - **Methods**:
   - **`bool Equals(IDataStrategy?)`**: Determines whether the specified `DataStrategy` is equal to the current instance. 
   - **`override sealed int GetHashCode()`**: Serves as the default hash function, based on the combination of `ArgsCode` and `PropsCode`. 
   - **`static IDataStrategy GetStoredDataStrategy(ArgsCode, PropsCode)`**:  Retrieves a shared Flyweight instance based on explicit `ArgsCode` and `PropsCode`values. 
   - **`static IDataStrategy GetStoredDataStrategy(IDataStrategy)`**: Retrieves a shared Flyweight instance that matches the provided strategy.
   - **`static IDataStrategy GetStoredDataStrategy(ArgsCode?, IDataStrategy)`**: Retrieves a shared Flyweight instance based on the provided arguments, with optional `ArgsCode`.

---

[← Previous](TestDataTypes) | [Next →](TestDataRows)