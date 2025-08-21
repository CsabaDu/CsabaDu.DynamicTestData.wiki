[← Documentation Index](Home) | [Quick Start Guide](Quick-Start-Guide) | [Project Ecosystem →](Project-Ecosystem)

---
In the test class -  

- **Expose test data** via static `IEnumerable<object?[]>` property or method  

- **Write the test method** and define parameters in accordance with the data strategy:  
  - **With `ArgsCode.Instance`**:
    - Add a single strongly-typed `testData` parameter of type `ITestData`
    - Access values via properties like `Expected`, `Arg1`, `Arg2`, etc.  
  - **With `ArgsCode.Properties`**:
    - Add individual parameters in the same order as defined
    - Access them directly by name  

- **Apply the correct attribute** based on your test framework:  

| Framework | Attribute |
|----------|-----------|
| MSTest   | `[DynamicData]` |
| NUnit    | `[TestCaseSource]` |
| xUnit / xUnit.v3 | `[MemberData]` |

- **Run test.**

---

```csharp
    // Example test data source member for the test method
    private static IEnumerable<object?[]> MyDataSourceProperty
        => DataSource.MyDataSourceMethod();

    // Example test method with ArgsCode.Instance
    [TestMethod, DynamicData(nameof(MyDataSourceProperty))]
    public void MyClassTest_DoSomething_returnsExpected(TestDataReturns<int, string> testData)
    {
        // Arrange
        var sut = new MyClass();
        var fooBar = testData.Arg1;

        // Act
        var actual = sut.DoSomething(fooBar);

        // Assert
        Assert.AreEqual(testData.Expected, actual);
    }

    // == VisualStudio Test Explorer will display the test names as: ==

    // MyClassTest_DoSomething_returnsExpected(null does nothing => returns 0)
    // MyClassTest_DoSomething_returnsExpected(foo does something => returns 1)
    // MyClassTest_DoSomething_returnsExpected(bar does something else => returns 42)
```

---

[← Previous](Declare-The-Data-Source-In-Your-Test-Class)