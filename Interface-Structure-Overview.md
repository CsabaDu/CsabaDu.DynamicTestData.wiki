[← Quick Start Guide](Quick-Start-Guide) | [Architecture](Architecture) | [Types →](Types)

---
[***Interface Visual Structure***](Interface-Visual-Structure)

---
#### **Core Test Data Contracts (`TestDataTypes.Interfaces`)** 

**Base Contracts**
- **`IExpected`**: Root interface marking types as test expectations (success/error).
- **`INamedTestCase`**: Extends IEquatable<T>, enabling named test case comparisons.

**Test Data Specialization**
- **`ITestData`**: Core interface for test data, inheriting `INamedTestCase`.
  - **Generic variants**:
    - **`ITestData<TResult, T1...T9>`**: support strongly-typed test inputs.
- **`ITestDataReturns` / `ITestDataThrows`**: Specialize `IExpected` for success/error cases:
  - **`ITestDataReturns<TStruct>`**: For non-nullable `ValueType` results.
  - **`ITestDataThrows<TException>`**: For expected `Exception` results.

---
#### **Test Data Rows (`TestDataRows.Interfaces`)** 

**Row Conversion & Wrapping** 
- **`ITestDataRow`**: Wraps `ITestData` into framework-compatible rows (e.g., `object?[]`). 
  - **Generic variants**:
    - **`ITestDataRow<TRow>`**: Base for row type abstraction.
    - **`ITestDataRow<TRow, TTestData>`**: Binds rows to specific `ITestData` types.
- **`INamedTestDataRow<TRow>`**: Extends `ITestDataRow<TRow>` with named test case support.  

---
#### **Data Row Provisioning (`DataRowHolders.Interfaces`)**  

**Row Management & Factories**
- **`ITestDataRows`**: Root for row collection contracts.
- **`IDataRowHolder`**: Manages rows for dynamic data sources:
  - **Generic variants**
    - **`IDataRowHolder<TRow>`**: enforces type-safe row handling.
    - **`IDataRowHolder<TRow, TTestData>`**: enforces handling rows with strongly-typed `ITestData`.
- **`INamedDataRowHolder<TRow>`**: Extends `IDataRowHolder<TRow>` for named row scenarios.  

**Factory & Composition** 
- **`ITestDataRowFactory<TRow, TTestData>`**: Creates rows from `ITestData`.
- **`IAddTestData<TTestData>`**: Fluent API for adding test data to holders.  

**Collection Contracts** 
- **`IRows<TRow>`**: Exposes rows as `IEnumerable<TRow>`.
- **`INamedRows<TRow>`**: Provides enumeration of named rows.  

---
#### **Data Strategy (`DataStrategyTypes.Interfaces`)** 

- **`IDataStrategy`**: Configures data generation behavior (e.g., row members), implements `IEquatable<T>`.  

---
#### **Design Highlights**

**Separation of Concerns** 
- **`TestDataTypes`** define what to test.
- **`TestDataRows`** handle conversion to testable formats.
- **`DataRowHolders`** manage provisioning to frameworks.

**Extensibility** 
- Generics (`ITestData<TResult>`, `ITestDataRow<TRow>`) enable **type-safe** extensions.
- Interfaces **segregate roles** (e.g., `IAddTestData` vs. `IRows`).

**Test Framework Agnosticism** 
- `ITestDataRow` abstracts framework-specific row formats.
- `IDataRowHolder` isolates framework integration.

**Patterns** 
- **Strategy** (`IDataStrategy`)
- **Composite** (`IRows`).
- **Specialized Abstract Factory** (`ITestDataRowFactory<TRow, TTestData>`)

**Usage Flow**
  1. Define test data → `ITestData`/`ITestDataReturns`/`ITestDataThrows`.
  2. Convert to rows → `ITestDataRow` via `ITestDataRowFactory`.
  3. Provision to tests → `IDataRowHolder` → DynamicDataSources (e.g. `DynamicDataRowSource`).

This structure ensures reusability (share `ITestData` across frameworks) and maintainability (clear interface segregation). 

---

[← Previous](Self-Documenting-Test-Cases) | [Next →](Namespace-Dependency-Overview)