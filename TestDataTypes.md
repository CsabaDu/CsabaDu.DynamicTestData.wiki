[← Architecture](Architecture) | [Types](Types) | [Project Ecosystem →](Project-Ecosystem)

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

---
#### **`ITestData`**
 - **Purpose**: Core interface representing test data with basic test case functionality. Extends `INamedTestCase` to provide a unique name for the test case.
 - **Property**:
   - **`string Definition`**: Gets the description of the test scenario being verified.
 - **Methods**:
   - **`object?[] ToArgs(ArgsCode)`**: Converts the test case to an array of arguments based on the specified `ArgsCode` parameter.
   - **`object?[] ToParams(ArgsCode, PropsCode)`**: Converts the test case to parameters with precise control over included elements.

---
#### **`ITestData<out TResult>`**
 - **Purpose**: Represents a generic test data interface that extends `ITestData` with the generic type of the expected non-nullable result of the test case.
 - **Properties**:
   - **`string TestCaseName`**: Gets the complete display name of the test case.
   - **`TResult Expected`**: Gets the expected result of the test case.

---
#### **`ITestData<out TResult, out T1, out T2, ..., out T9>`**
 - **Purpose**: Represent generic test data interfaces that extend `ITestData<TResult>` with 1-9 typed test parameters.
 - **Properties**:
   - **`T1? Arg1`, `T2? Arg2`, ..., `T9? Arg9`**: Get the respective typed arguments of the test case.

---
#### **`IExpected`**
 - **Purpose**: Represents a base interface for test data that has a primary test parameter for test case result.
 - **Methods**:
   - **`object GetExpected()`**: Returns the expected value of the test case.

---
#### **`ITestDataReturns`**
 - **Purpose**: Marker interface for test cases validating method return values. Inherits from `IExpected` and marks test data designed to return a value. 

---
#### **`ITestDataReturns<out TStruct>`**
 - **Purpose**: A generic interface that inherits from `ITestDataReturns`, for test cases expecting specific non-nullable value type returns.

---
#### **`ITestDataThrows`**
 - **Purpose**: Marker interface for test cases validating method return values. Inherits from `IExpected` and marks test data designed to throw an exception.

---
#### **`ITestDataThrows<out TException>`**
 - **Purpose**: A generic interface that inherits from `ITestDataThrows`, for test cases expecting specific `Exception` throws.

---
**TestDataTypes Namespace**
---
(Implementations)  

[TestDataTypes Class Diagrams](TestDataTypes-Class-Diagrams)  

[Source code](https://github.com/CsabaDu/CsabaDu.DynamicTestData/tree/master/TestDataTypes)   

---
#### **`TestData` Abstract Record**
 - **Purpose**: Abstract base record representing test case data with core functionality for test argument generation. Implements `ITestData`.
 - **Constructor**:
   - **`TestData(string)`** (primary constructor). 
 - **Property**:
   - **`string Definition`**: Gets the description of the test scenario being verified.
 - **Methods**:
   - **`bool Equals(INamedTestCase?)`**: Determines equality with another `INamedTestCase` based on test case name comparison.
   - **`override int GetHashCode()`**: Generates a hash code derived from the return value of the `GetTestCaseName()` method.
   - **`virtual object?[] ToArgs(ArgsCode)`**: Converts the test data to an argument array based on the specified `ArgsCode` parameter.
   - **`object?[] ToParams(ArgsCode, PropsCode)`**: Converts the test data to a parameter array with precise control over included properties.
   - **`override sealed string ToString()`**: Overrides and seals the `ToString()` method to return the value of `GetTestCaseName()` method.
   - **`abstract string GetTestCaseName()`**: Gets the unique name identifying this test case..

---
#### **`TestData<T1>` Record**
 - **Purpose**: Represents a concrete record for general purpose test cases with one strongly-typed argument. Inherits from `TestData` and implements `ITestData<string, T1>`.
 - **Constructor**:
   - **`TestData<T1>(string, string, T1?)`** (primary constructor). 
 - **Properties**:
   - **`string Expected`**: Gets the literal description of the expected result of the test case.
   - **`string TestCaseName`**: Gets the complete formatted display name of the test case.
   - **`T1? Arg1`**: Gets first strongly-typed parameter of the test case.  
 - **Methods**:
   - **`override sealed string GetTestCaseName()`**: Returns the value of the `TestCaseName` property.
   - **`override object?[] ToArgs(ArgsCode)`**: Overrides the base method to add the respective arguments to the array.

---
#### **`TestData<T1, T2, T3, ..., T9>` Records**
 - **Purpose**: Represent concrete records for general purpose test cases with two to nine strongly-typed arguments.
 - **Constructor**:
   - **`TestData<T1, T2, T3, ..., T9>(string, string, T1?, T2?, T3?, ..., T9?)`** (primary constructor). 
 - **Properties**:
    - **`T2? Arg2`, `T3? Arg3`, ..., `T9? Arg9`**: Get the respective arguments of the test case.
 - **Method**:
   - **`override object?[] ToArgs(ArgsCode)`**: Overrides the base method to add the respective arguments to the array.

---
#### **`TestDataReturns<TStruct>` Abstract Record**
 - **Purpose**: Abstract base record for test data that expects a non-nullable `ValueType` return result.
 - **Constructor**:
   - **`TestDataReturns<TStruct>(string, TStruct)`** (primary constructor). 
 - **Properties**:
   - **`TStruct Expected`**: The primary test parameter.
   - **`string TestCaseName`**: Gets the complete formatted display name of the test case, including the expected return value.
 - **Methods**
   - **`override object?[] ToArgs(ArgsCode)`**: Adds the expected return value to the argument array when `ArgsCode.Properties` is specified.
   - **`object GetExpected()`**: Returns the value of the `Expected` property as `object`.
   - **`override sealed string GetTestCaseName()`**: Returns the value of the `TestCaseName` property.

---
#### **`TestDataReturns<TStruct, T1, T2, ..., T9>` Records**
 - **Purpose**: Represent concrete records for test data that returns a non-nullable `ValueType` with one to nine additional strongly-typed arguments.
 - **Constructor**:
   - `TestDataReturns<TStruct, T1, T2, ..., T9>(string, TStruct, T1?, T2?, ..., T9?)` (primary constructor). 
 - **Properties**:
   - **`T1? Arg1`, `T2? Arg2`, ..., `T9? Arg9`**: Get the respective arguments of the test case.
 - **Method**:
   - **`override object?[] ToArgs(ArgsCode)`**: Overrides the base method to add the respective arguments to the array.

---
#### **`TestDataThrows<TException>` Abstract Record**
 - **Purpose**: Represents an abstract base record for test data that expects `Exception` throwing behavior.
 - **Constructor**:
   - **`TestDataThrows<TException>(string, TException)`** (primary constructor). 
 - **Properties**:
   - **`TException Expected`**: The primary test parameter.
   - **`string TestCaseName`**: Gets the complete formatted display name of the test case, including the expected `Exception` name.
 - **Methods** (New v1.5.0):
   - **`object GetExpected()`**: Returns the value of the `Expected` property as `object`.
   - **`override sealed string GetTestCaseName()`**: Returns the value of the `TestCaseName` property.

---
#### **`TestDataThrows<TException, T1, T2, ..., T9>` Records**
 - **Purpose**: Represent concrete records for test data that throws `Exception` with one to nine additional arguments.
 - **Constructor**:
   - **`TestDataThrows<TException, T1, T2, ..., T9>(string, TException, T1?, T2?, ..., T9?)`** (primary constructor). 
 - **Properties**:
   - **`T1? Arg1`, `T2? Arg2`, ..., `T9? Arg9`**: Get the respective arguments of the test case.
 - **Method**:
   - **`override object?[] ToArgs(ArgsCode)`**: Overrides the base method to add the respective arguments to the array.

---
#### **`TestDataFactory` Static Class**
 - **Purpose**: Provides static methods to create `ITestData` instances.
 - **Methods**:
   - **`static TestData<T1, T2, ..., T9> CreateTestData<T1, T2, ..., T9>(string, string, T1?, T2?, ..., T9?)`**: Create general `TestData<>` instances with one to nine arguments.
   - **`static TestDataReturns<TStruct, T1, T2, ..., T9> CreateTestDataReturns<TStruct, T1, T2, ..., T9>(string, TStruct, T1?, T2?, ..., T9?)`**: Create `TestDataReturns<>` instances with one to nine arguments.
   - **`static TestDataThrows<TException, T1, T2, ..., T9> CreateTestDataThrows<TException, T1, T2, ..., T9>(string, TException, T1?, T2?, ..., T9?)`**: Creates `TestDataThrows<>` instances with one to nine arguments.

---

[← Previous](Statics) | [Next →](DataStrategyTypes)