[← Documentation Index](Home) | [Quick Start Guide](Quick-Start-Guide) | [Project Ecosystem →](Project-Ecosystem)

---
- Create a static instance of your custom data source class  
- Initialize it with:
  - **First parameter** (choose based on display name needs):  
    - `ArgsCode.Instance` - for descriptive display names (without parameters)  
    - `ArgsCode.Properties` - to include parameter values in display names
  - **Second parameter** (considered just when using `ArgsCode.Properties`):  
    - `PropsCode.Expected` - excludes test case name (recommended for simplicity)  
    - `PropsCode.TestCaseName` - includes test case name as the first element, for descriptive display names with parameters   

>**Cleanup Requirement**  
> When using `DynamicObjectArrayRowSource`, implement cleanup to reset the internal data holder between test runs:  
> - **MSTest**: Use `[ClassCleanup]`  
> - **NUnit**: Use `[OneTimeTearDown]`  
> - **xUnit / xUnit.v3**: Implement `IDisposable` or `IAsyncLifetime`  
>
> In each case, call `ResetDataHolder()` on the data source instance to ensure a clean state.

---

```csharp
using CsabaDu.DynamicTestData.DynamicDataSources;
using CsabaDu.DynamicTestData.Statics;

// Example MSTest test class
[TestClass]
public MyTestClass
{
    // Static instance of the data source with ArgsCode.Instance
    private static MyTestDataRowSource DataSource
        => new(ArgsCode.Instance, PropsCode.Expected);

    // Cleanup method to reset the data holder
    [ClassCleanup]
    public static void Cleanup()
    {
        DataSource.ResetDataHolder();
    }

    // Test methods using the data source here
}
```

---

[← Previous](Create-A-Dynamic-Data-Source-Class) | [Next →](Prepare-Test-Methods-And-Run-Tests)