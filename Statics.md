[← Architecture](Architecture) | [Types](Types) | [Project Ecosystem →](Project-Ecosystem)

---
**Statics Namespace**
---
(Implementations)  

[Statics Class Diagrams](Statics-Class-Diagrams)  

[Source code](https://github.com/CsabaDu/CsabaDu.DynamicTestData/tree/master/Statics)  

---
#### **`ArgsCode` Enum**:
- **Purpose**: Specifies whether the test data object array contains the `ITestData` instance itself or just its properties. This code determines how test data will be processed by the `IDataStrategy`.
- **Values**:
  - **`Instance`**: Indicates that the test data object array contains the complete `ITestData` instance. When this code is used, the `PropsCode` values are ignored.
  - **`Properties`**: Indicates that the test data object array contains only specific properties of the `ITestData` instance. Which properties are included is determined by the `PropsCode` value.

---
#### **`PropsCode` Enum**:
- **Purpose**: Specifies which properties of an `ITestData` instance should be included in the test data object array when `ArgsCode.Properties` is used. This works in conjunction with `IDataStrategy`.
- **Values**:
  - **`TestCaseName`**: Includes all properties of the `ITestData` instance in the test data object array, including the `TestCaseName` property. This is the most comprehensive inclusion option. *(Designed for using in MSTest framework, in combination with the `GetDisplayName` method of `DynamicDataAttribute`.)*
  - **`Expected`**: Includes all properties of the `ITestData` instance except the `TestCaseName` property. This is useful when the test case name isn't needed to be contained by the test data object array. *(Designed for using in xUnit in general, and in xUnit.v3, in combination with `ITheoryDataRow`.)*
  - **`Returns`**: Includes the `Expected` property only if the `ITestData` instance implements `ITestDataReturns`. Otherwise, the `Expected` property is excluded. *Designed for using in NUnit farmework where `TestCaseData` type supports simplified assertion of expected `ValueType` test case results.*
  - **`Throws`**: Includes the `Expected` property only if the `ITestData` instance implements `ITestDataThrows`. Otherwise, the `Expected` property is excluded.

---
#### **`Extensions` Static Class**
- **Purpose**: Provides extension methods for adding elements to object arrays and validating `ArgsCode` and `PropsCode` enum parameters.  
- **Methods**:  
- *`object?[]` extension*  
  - **`object?[] Add<T>(this object?[], ArgsCode, T?)`**: Conditionally adds a parameter to an arguments array based on the specified `ArgsCode`:  
    - For `ArgsCode.Instance`: Returns the original array reference without modification.  
    - For `ArgsCode.Properties`: Creates and returns a new array instance, with the specified parameter added.  
- *`ArgsCode` extensions*  
  - **`ArgsCode Defined(this ArgsCode, string)`**: Validates that the `ArgsCode` value is defined in the enumeration. This is typically used to ensure valid strategy configuration in `IDataStrategy`. 
  - **`InvalidEnumArgumentException GetInvalidEnumArgumentException(this ArgsCode, string)`**: Creates a standardized invalid enumeration exception for `ArgsCode` values. Used throughout the test data framework to maintain consistent error reporting. 
- *`PropsCode` extensions* 
  - **`PropsCode Defined(this PropsCode, string)`**: Validates that the `PropsCode` value is defined in the enumeration. This ensures proper property filtering behavior in `IDataStrategy` implementations. 
  - **`InvalidEnumArgumentException GetInvalidEnumArgumentException(this PropsCode, string)`**: Creates a standardized invalid enumeration exception for `PropsCode` values. Used throughout the test data framework to maintain consistent error reporting. 

---

[Next →](TestDataTypes)

