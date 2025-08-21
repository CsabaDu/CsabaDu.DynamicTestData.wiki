[← Architecture](Architecture) | [Types](Types) | [Sample Codes →](Sample-Codes)

---
**TestDataRows.Interfaces Namespace**
---
(Interfaces)  

[TestDataRows Interfaces Class Diagrams](TestDataRows-Interfaces-Class-Diagrams)  

[Source code](https://github.com/CsabaDu/CsabaDu.DynamicTestData/tree/master/TestDataRows/Interfaces)    

---

#### **`ITestDataRow`**
 - **Purpose**: Represents a single test case's data with parameter retrieval capabilities. Implements `INamedTestCase` to provide consistent test case identification.
 - **Methods**:
   - **`object?[] GetParams(IDataStrategy)`**: Retrieves test parameters formatted according to the specified `IDataStrategy` parameter.
   - **`ITestData GetTestData()`**: Provides access to the complete `ITestData` instance.`ITestData`.

---
#### **`ITestDataRow<TRow>`**
 - **Purpose**: Represents a test data row that can be converted to a specific type using the given strategy. Extends `ITestDataRow`.
 - **Method**:
   - **`TRow Convert(IDataStrategy)`**: Converts this test data row to the specified type using the given `IDataStrategy`.

---
#### **`ITestDataRow<TRow, TTestData>`**
 - **Purpose**: Represents a test data row with associated strongly-typed `ITestData`. Extends `ITestDataRow<TRow>` to provide type safety and access to the underlying test data.
 - **Property**:
   - **`TTestData TestData`**: Gets the strongly-typed `ITestData` instance associated with this row. 

---
#### **`INamedTestDataRow<TRow>`**
 - **Purpose**: Represents a named test data row that provides conversion capabilities with test method context. Extends `ITestDataRow<TRow>` to include test method naming support.
 - **Methods**: 
     - **`TRow Convert(IDataStrategy, string?)`**: Converts the test data row to the target type with additional naming context.

---
**TestDataRows Namespace**
---
(Implementations)  

[TestDataRows Class Diagrams](DataStrategyTypes-Class-Diagrams)  

[Source code](https://github.com/CsabaDu/CsabaDu.DynamicTestData/tree/master/TestDataTypes/Interfaces) 

---

#### **

---

[← Previous](DataStrategyTypes) | [Next →](DataRowHolders)