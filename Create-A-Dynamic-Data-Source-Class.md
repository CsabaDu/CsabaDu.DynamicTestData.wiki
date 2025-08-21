[Quick Start Guide](Quick-Start-Guide) | [Architecture →](Architecture)

---
For each test class, define a corresponding data source class by extending one of the following:  

| Base Class | Purpose |
|------------|---------|
| `DynamicObjectArraySource` | Supports generating `IEnumerable<object?[]>` using `yield return` |
| `DynamicObjectArrayRowSource` | Uses `IDataRowHolder<object?[], TTestData>` to manage rows |


You need to declare a constructor in your extended data source class that accepts two parameters for default data strategy settings: `ArgsCode` and `PropsCode`.  

> It is recommended to use a primary constructor for this purpose, ensuring cleaner syntax and better integration with the data source logic.  

Create `IEnumerable<object?[]>` returning type methods in your data source classes to provide test data.  

---

#### Method Implementation

Within the `IEnumerable<object?[]>` returning type methods -  
- declare variables for the test parameters, 
- set them dynamically row by row, and
- add them to the data source using one of the following approaches:

  - **Using `DynamicObjectArraySource`**:
    - Use methods: `TestDataToParams`, `TestDataReturnsToParams`, `TestDataThrowsToParams`
    - Add rows with `yield return`

  - **Using `DynamicObjectArrayRowSource`**:
    - Use methods: `Add`, `AddReturns`, `AddThrows`
    - After the last row added, return rows with `GetRows(null)` 

---

#### Row Structure

Each row must follow this sequence:
1. **`string definition`** - description of the test case scenario 
2. **`TExpected expected`** - *non-nullable* expected result: 
   - `string` for general cases ( `Add`, `TestDataToParams`) 
   - `ValueType` for return-based tests (`AddReturns`, `TestDataReturnsToParams`) 
   - `Exception` for throw-based tests (`AddThrows`, `TestDataThrowsToParams`)  
3. **Test parameters** - any type  
   - Must include **1 to 9 parameters** per row,
   - in **consistent order**  


> To ensure **parameter order consistency** and enhance **readability**, it is recommended to define **local methods** within your data source methods.  

---

```csharp
using CsabaDu.DynamicTestData.DynamicDataSources;
using CsabaDu.DynamicTestData.Statics;

public class MyTestDataRowSource(ArgsCode argsCode, PropsCode propsCode)
  : DynamicObjectArrayRowSource(argsCode, propsCode)
{
    // Example 'ObjectArrayRow' data source method
    public IEnumerable<object?[]> MyDataSourceMethod()
    {
        string? fooBar = null;
        string definition = "null does nothing";
        int expected = 0;
        add();

        fooBar = "foo";
        definition = fooBar + " does something";
        ++expected;
        add();

        fooBar = "bar";
        definition = fooBar + " does something else";
        expected = 42;
        add();

        return GetRows(null);

        // Local method to add a row in consistent format
        void add()
            => AddReturns(
                definition,
                expected,
                fooBar);
    }
}
```

---

[← Previous](Install-The-NuGet-Package) | [Next →](Declare-The-Data-Source-In-Your-Test-Class)