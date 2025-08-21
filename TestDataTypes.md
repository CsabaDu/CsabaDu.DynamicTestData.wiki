[← Architecture](Architecture) | [Types](Types) | [Sample Codes →](Sample-Codes)

---
**TestDataTypes.Interfaces Namespace**
---
(Interfaces)  

[TestDataTypes Interfaces Class Diagrams](TestDataTypes-Interfaces-Class-Diagrams)  

[Source code](https://github.com/CsabaDu/CsabaDu.DynamicTestData/tree/master/TestDataTypes/Interfaces) 

---

#### **`INamedTestCase`**
 - **Purpose**: Represents a test case that provides a display name for identification and reporting purposes. Extends `IEquatable<T>` to allow comparison of test cases based on their names. Combines the capability to provide a human-readable test case name with equality comparison functionality.
 - **Methods**:
   - **`string GetTestCaseName()`**: Generates a complete, descriptive name for the test case suitable for display in test runners.

#### **`ITestData`**
 - **Purpose**: Core interface representing test data with basic test case functionality. Extends `INamedTestCase` to provide a unique name for the test case.
 - **Property**:
   - **`string Definition`**: Gets the description of the test scenario being verified.
 - **Methods**:
   - **`object?[] ToArgs(ArgsCode)`**: Converts the test case to an array of arguments based on the specified `ArgsCode` parameter.
   - **`object?[] ToParams(ArgsCode, PropsCode)`**: Converts the test case to parameters with precise control over included elements.

#### **`ITestData<out TResult>`**
 - **Purpose**: Represents a generic test data interface that extends `ITestData` with the generic type of the expected non-nullable result of the test case.
 - **Properties**:
   - **`string TestCaseName`**: Gets the complete display name of the test case.
   - **`TResult Expected`**: Gets the expected result of the test case.

#### **`ITestData<out TResult, out T1, out T2, ..., out T9>`**
 - **Purpose**: Represent generic test data interfaces that extend `ITestData<TResult>` with 1-9 typed test parameters.
 - **Properties**:
   - **`T1? Arg1`, `T2? Arg2`, ..., `T9? Arg9`**: Get the respective typed arguments of the test case.
   
#### **`IExpected`**
 - **Purpose**: Represents a base interface for test data that has a primary test parameter for test case result.
 - **Methods**:
   - **`object GetExpected()`**: Returns the expected value of the test case.

#### **`ITestDataReturns`**
 - **Purpose**: Marker interface for test cases validating method return values. Inherits from `IExpected` and marks test data designed to return a value. 
 
#### **`ITestDataReturns<out TStruct>`**
 - **Purpose**: A generic interface that inherits from `ITestDataReturns`, for test cases expecting specific non-nullable value type returns.

#### **`ITestDataThrows`**
 - **Purpose**: Marker interface for test cases validating method return values. Inherits from `IExpected` and marks test data designed to throw an exception.
  
#### **`ITestDataThrows<out TException>`**
 - **Purpose**: A generic interface that inherits from `ITestDataThrows`, for test cases expecting specific `Exception` throws.

---

[← Previous](Statics) | [Next →](DataStrategyTypes)