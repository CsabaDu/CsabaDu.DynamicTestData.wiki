[← Project Ecosystem](Project-Ecosystem) | [Architecture](Architecture) | [Types →](Types)

---
The project uses consistent generic type parameter names with specific semantic meaning: 

| Type Parameter | Constraint | Usage Context | Purpose |
|---------------|------------|---------------|---------|
| **`TStruct`** | `where TStruct : struct` | Methods and types ending with `Returns` | Non-nullable `ValueType` expected as test return value |
| **`TException`** | `where TException : Exception` | Methods and types ending with `Throws` | Expected `Exception` type to be thrown |
| **`T1`-`T9`** | *(none)* | `ITestData` concrete implementations and test data generation | General purpose test parameters of any type |
| **`TTestData`** | `where TTestData : notnull, ITestData` | `ITestDataRow` and `IDataRowHolder` implementations, `DynamicDataRowSource` derivates | Concrete immutable implementations of `ITestData` |
| **`TRow`** | *(none)* | `ITestDataRow` and `IDataRowHolder` implementations, `DynamicDataRowSource` derivates  | Types convertible to executable test data rows |  

**Key characteristics**:  
- **`TStruct`** is exclusively used for value return type scenarios  
- **`TException`** appears only in exception testing contexts  
- **Consistent suffix rules**:  
  - `Returns` → Always uses `TStruct`  
  - `Throws` → Always uses `TException`  
  - `DataRow` → Always uses `TRow`  

> **Implementation Note**: In concrete implementations, `TTestData` is always paired with `TRow` as correlated generic type parameters, where `TTestData` represents the input test case and `TRow` represents its executable output form.  

**This convention ensures**:  
- Immediate recognition of test intent through type names  
- Compile-time safety for value/exception scenarios  
- Consistent patterns across all test data generators  
- Improved code readability and maintainability  
- Intuitive framework usage through predictable type relationships  
- Faster onboarding through consistent type naming  

---

[← Previous](1.-Install-The-NuGet-Package) | [Next →](3.-Declare-The-Data-Source-In-Your-Test-Class)