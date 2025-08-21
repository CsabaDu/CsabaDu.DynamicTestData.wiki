The following sample code demonstrates how to use:
- `TestDataReturns<>` type
- in combination with the `DynamicObjectArrayRowSource` class
- for testing in *NUnit*,
- using `ArgsCode.Instance`.

***DynamicObjectArrayRowSource** child class*:  

```csharp
namespace CsabaDu.DynamicTestData.SampleCodes.DynamicDataSources;

public class BirthDayDynamicObjectArrayRowSource(ArgsCode argsCode, PropsCode propsCode)
: DynamicObjectArrayRowSource(argsCode, propsCode)
{
    private static readonly DateOnly Today =
        DateOnly.FromDateTime(DateTime.Now);

    // 'TestDataReturns<int, DateOnly, BirthDay>' type usage.
    // Valid 'string name' parameter should be declared and initialized within the test method.
    public IEnumerable<object?[]>? GetCompareToArgs()
    {
        string name = "valid name";
        DateOnly dateOfBirth = Today.AddDays(-1);

        // other is null => returns 1
        string definition = "other is null";
        int expected = -1;
        BirthDay? other = null;
        add();

        // this.DateOfBirth is greater than other.DateOfBirth => returns -1
        definition = "this.DateOfBirth is greater than other.DateOfBirth";
        other = new(name, dateOfBirth.AddDays(1));
        add();

        // this.DateOfBirth is equal with other.DateOfBirth => return 0
        definition = "this.DateOfBirth is equal with other.DateOfBirth";
        expected = 0;
        other = new(name, dateOfBirth);
        add();

        // this.DateOfBirth is less than other.DateOfBirth => returns 1
        definition = "this.DateOfBirth is less than other.DateOfBirth";
        expected = 1;
        other = new(name, dateOfBirth.AddDays(-1));
        add();

        return GetRows(null);

        #region Local Methods
        void add()
        => AddReturns(
            definition,
            expected,
            dateOfBirth,
            other);
        #endregion
    }
}
```

***NUnit** test class*:  

```csharp
using CsabaDu.DynamicTestData.TestDataTypes;

namespace CsabaDu.DynamicTestData.SampleCodes.NUnit.UnitTests;

[TestFixture]
public class BirthdayTests_NUnit_ObjectArrayRows
{
    private static BirthDayDynamicObjectArrayRowSource DataSource
    => new(ArgsCode.Instance, default);

    [OneTimeTearDown]
    public void OneTimeTearDown()
    {
        DataSource.ResetDataHolder();
    }

    public static IEnumerable<object?[]>? CompareToArgs
    => DataSource.GetCompareToArgs();

    [TestCaseSource(nameof(CompareToArgs))]
    public void CompareTo_validArgs_returnsExpected(
        TestDataReturns<int, DateOnly, BirthDay> testData)
    {
        // Arrange
        string name = "valid name";
        DateOnly dateOfBirth = testData.Arg1;
        BirthDay? other = testData.Arg2;
        BirthDay sut = new(name, dateOfBirth);

        // Act
        var actual = sut.CompareTo(other);

        // Assert
        Assert.That(actual, Is.EqualTo(testData.Expected));
    }
}
```

***VisualStudio Test Explorer** screen*:  

![NUnit_TestDataReturns_Instance](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/Support/NUnit_TestDataReturns_Instance.png)

---

[← Previous](General-Purpose-TestData-Usage-in-MSTest-with-DynamicObjectArraySource) | [Back](Usage) | [Next →](TestDataThrows-Usage-in-xUnit-with-DynamicExpectedObjectArrayRowSource)
