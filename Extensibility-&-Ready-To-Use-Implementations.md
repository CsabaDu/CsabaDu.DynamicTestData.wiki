[← Quick Start Guide](Quick-Start-Guide) | [Architecture](Architecture) | [Types →](Types)

---

The architecture enables framework-specific extensions by design. Production-ready implementations available:

---
#### **NUnit**
- Source Code: [CsabaDu.DynamicTestData.NUnit](https://github.com/CsabaDu/CsabaDu.DynamicTestData.NUnit)
- Purpose: Supports and extends `TestCaseData`
- Key Features:
  - **TestDataTypes**
    - `TestCaseTestData<TTestData>`
  - **TestDataRows**
    - `TestCaseDataRow<TTestData>`
    - `TestCaseTestDataRow<TTestData>`
  - **DataRowHolders**
    - `TestCaseTestDataRowHolder<TTestData>`
  - **DynamicDataSources**
    - `DynamicTestCaseTestDataRowSource`  

---
#### **xUnit**
- Source Code: [CsabaDu.DynamicTestData.xUnit](https://github.com/CsabaDu/CsabaDu.DynamicTestData.xUnit)
- Purpose:
  - Supports and extends `TheoryData`
  - Extends `MemberDataAttributeBase`
- Key Features:
  - **DataRowHolders.Interfaces**
    - `ITheoryTestData`
  - **DataRowHolders**
    - `TheoryTestData<TTestData>`
  - **DynamicDataSources**
    - `DynamicTheoryDataHolder`
    - `DynamicTheoryTestDataHolder`
  - **Attributes**
    - `MemberTestDataAttribute` 

---
#### **xUnit.v3**
- Source Code: [CsabaDu.DynamicTestData.xUnit.v3](https://github.com/CsabaDu/CsabaDu.DynamicTestData.xUnit.v3)
- Purpose:
  - Supports `TheoryData` and `TheoryDataRow`
  - Implements `ITheoryDataRow`
  - Extends `TheoryDataBase` and `MemberDataAttributeBase`
- Key Features:
  - **TestDataRows.Interfaces**
    - `ITheoryTestDataRow`
  - **TestDataRows**
    - `TheoryTestDataRow<TTestData>`
  - **DataRowHolders**
    - `TheoryTestData<TTestData>`
  - **DynamicDataSources**
    - `DynamicTheoryTestDataHolder`
  - **Attributes**
    - `MemberTestDataAttribute`  

---

These extensions **prove the architecture's adaptability** while **providing turnkey solutions** for major .NET test frameworks. These code bases may serve as **reference implementations for custom adapters** of custom test data / data row types, or **for custom test data sources**, available now or in the future.

Namespaces of the extensions have same names and structures as the core framework, ensuring **consistent usage patterns** and **seamless integration** with the `CsabaDu.DynamicTestData` ecosystem.

See a wide range of practical usage of the native `CsabaDu.DynamicTestData` and the framework-specific extensions in the [Sample Code Library](https://github.com/CsabaDu/CsabaDu.DynamicTestData.SampleCodes).

---

[← Previous](Architectural-Principles-Realized)