[← 🌍 Project Ecosystem](04-🌍-Project-Ecosystem) | [📚 Sample Codes](05-📚-Sample-Codes)

---
This section provides basic examples of how to use each `ITestData` type in combination with various dynamic data source class extensions. Examples are shown for **MSTest**, **NUnit**, and **xUnit**, demonstrating how the framework integrates seamlessly across popular .NET test frameworks.

The demonstrated test cases and usage patterns for data source classes in this section are **consistent across all supported test frameworks**. As a result, the data sources themselves are **highly portable**, allowing reuse across MSTest, NUnit, and xUnit with minimal changes. (In cases where framework-specific conditions apply, only the data strategy parameters may need adjustment to fulfill those requirements.) The specific examples shown were selected arbitrarily and are intended to illustrate general usage rather than framework-specific behavior.

In order to avoid code duplication, add the following Global Usings to your project:

```csharp
global using CsabaDu.DynamicTestData.DynamicDataSources;
global using CsabaDu.DynamicTestData.SampleCodes.Testables; // BirthDay class
global using CsabaDu.DynamicTestData.Statics;
```

> To ensure **parameter order consistency** and enhance **readability**, it is recommended to define **local methods** within your data source methods. This helps encapsulate logic and maintain clarity when assembling test data rows.  

---
* #### [General-purpose `TestData` Usage in _MSTest_ with `DynamicObjectArraySource`](General-Purpose-TestData-Usage-In-MSTest-with-DynamicObjectArraySource)
* #### [`TestDataReturns` Usage in _NUnit_ with `DynamicObjectArrayRowSource`](TestDataReturns-Usage-in-NUnit-with-DynamicObjectArrayRowSource)
* #### [`TestDataThrows` Usage in _xUnit_ with `DynamicExpectedObjectArrayRowSource`](testDataThrows-Usage-in-xUnit-with-DynamicExpectedObjectArrayRowSource)

---
