

By default, the **data strategy** - defined by `ArgsCode` and `PropsCode` - is provided by the dynamic data source classes and set during their initialization. These values determine the **type and content of each data row**, influencing how test arguments and expected results are structured.

Nevertheless, **CsabaDu.DynamicTestData** offers a **temporary overriding option** for these strategies, enabling fine-grained control over individual test cases.

There are two mechanisms for this:

---
[**`DynamicObjectArraySource` DataStrategy Overriding**](DynamicObjectArraySource-DataStrategy-Overriding)  
---
* **When extending the base`DynamicDataSource` or its non-generic derivatives**:  

  Use the base class method **`WithOptionalDataStrategy<T>([NotNull] Func<T>, string, ArgsCode?, PropsCode?)`** to override the strategy temporarily for a specific test data row.


[**`DynamicObjectArrayRowSource` DataStrategy Overriding**](DynamicObjectArrayRowSource-DataStrategy-Overriding)  
---
* **When extending any derivative of `DynamicDataRowSource`**:  

  Use the **`IRow<TRow>.GetRow(ArgsCode?)`** or **`IRow<TRow>.GetRow(ArgsCode?, PropsCode?)`** method to retrieve a test data row formatted according to the specified strategy.  

---
These mechanisms allow developers to override the default behavior without modifying the global configuration of the data source.

---

[Back](Advanced-Usage) | [Next →](Generate-Custom-Display-Name-when-Using-Argscode.Properties)