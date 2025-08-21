[← Quick Start Guide](Quick-Start-Guide) | [Architecture](Architecture) | [Types →](Types)

---
The test data types follow a four-layer inheritance structure:  

---
#### **1. Base Layer (Core)**  
   Each concrete test data instance of all test data types can be accessed through the **base non-generic `ITestData` interface**.  

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Core.svg)  

---
#### **2. Vertical Inheritance (Depth)**  
   Each type extends its predecessor with one additional type parameter.  

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Depth.svg)  

---
#### **3. Horizontal Specialization (Breadth)**  
   Each concrete variant implements its corresponding generic `ITestData<TResult, T1, ..., T9>` interface.  

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Breadth.svg)  

---
#### **4. Specialization Markers (Pattern Matchable)**  
   Only specialized test data types implement `IExpected` interface and a derived marker interface for specific test case expectations:  
   - `ITestDataReturns` for test cases expecting a return value  
   - `ITestDataThrows` for test cases expecting an exception to be thrown  

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Markers.svg)  

The specialized test data types can be accessed through the `IExpected` interface, and through the inherited corresponding `ITestDataReturns` and `ITestDataThrows` marker interfaces. This enables pattern matching.  

---
Type Discrimination Flow:  

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Choice.svg)  

---
This architecture enables type-safe test data composition while maintaining intuitive hierarchy, where each concrete test record can be accessed either through:  
 - The non-generic `ITestData` base interface for **reflection or dynamic handling**, or  
 - The strongly-typed `ITestData<TExpected, T1, ..., T9>` interface for **compile-time-safe** operations without purpose specialization, or  
 - The specialization marker interfaces `IExpected`, `ITestDataReturns` and `ITestDataThrows` for **specific test case result** expectations, or  
 - The actual concrete generic type for **type-safe** operations.  

---

[← Previous](Type-Naming-Conventions) | [Next →](Self-Documenting-Test-Cases)