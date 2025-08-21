The following sample code demonstrates how to use:
- `TestDataReturns<>` type
- in combination with the `DynamicObjectArrayRowSource` class
- for testing in *xUnit*,
- overriding the default data strategy with the `GetRow` method.

***DynamicObjectArrayRowSource** child class*: 
```csharp
public class BirthDayDynamicObjectArrayRowSource(ArgsCode argsCode, PropsCode propsCode)
: DynamicObjectArrayRowSource(argsCode, propsCode)
{
    private static readonly DateOnly Today =
        DateOnly.FromDateTime(DateTime.Now);

    // Optional 'ArgsCode' and 'PropsCode' parameters can be used 
    // to override the default data strategy.
    public IEnumerable<object?[]>? GetCompareToArgs(
        ArgsCode? argsCode = null,
        PropsCode? propsCode = null)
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

        // Temporarily override the data strategy using the 'GetRows' method.
        // If both 'argsCode' and 'propsCode' are null or match the default values,
        // the default strategy is retained; otherwise, the specified values are applied.
        return GetRows(argsCode, propsCode);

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

***xUnit** test class*: 
```csharp
namespace CsabaDu.DynamicTestData.SampleCodes.NUnit.UnitTests;

[TestFixture]
public class BirthdayTests_xUnit_ObjectArrayRows
{
   // Default data strategy setup.
    private static BirthDayDynamicObjectArrayRowSource DataSource
    => new(ArgsCode.Instance, PropsCode.Expected);

    public void Dispose()
    {
        DataSource.ResetDataHolder();
        GC.SuppressFinalize(this);
    }

    // Optional 'ArgsCode' parameter overrides the default data strategy.
    public static IEnumerable<object?[]>? CompareToArgs
    => DataSource.GetCompareToArgs(ArgsCode.Instance);

    [Theory, MemberTestData(nameof(CompareToArgs))]
    public void CompareTo_validArgs_returnsExpected(
        TestDataReturns<int, DateOnly, BirthDay> testData)
    {
        // Arrange
        string name = "valid name";
        DateOnly dateOfBirth = testData.Arg1;
        BirthDay sut = new(name, dateOfBirth);
        BirthDay? other = testData.Arg2;

        // Act
        var actual = sut.CompareTo(other);

        // Assert
        Assert.Equal(expected, actual);
    }
}
```

***VisualStudio Test Explorer** screen*:  

![xUnit_TestDataReturns_Instance](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/Support/xUnit_TestDataReturns_Instance.png)

---

[Back](Temporary-DataStrategy-Overriding)