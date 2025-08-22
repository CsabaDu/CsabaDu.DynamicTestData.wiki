[← 📐 Architecture](02-📐-Architecture) | [🔍 Types](03-🔍-Types) | [🌐 Project Ecosystem →](04-🌐-Project-Ecosystem)

---
**DataRowHolders.Interfaces Namespace**
---
(Interfaces)  

[DataRowHolders Interfaces Class Diagrams](DataRowHolders-Interfaces-Class-Diagrams)  

[Source code](https://github.com/CsabaDu/CsabaDu.DynamicTestData/tree/master/DataRowHolders/Interfaces) 

---

#### **`ITestDataRows`**
 - **Purpose**: Provides access to test data rows and their processing strategy. 
 - **Methods**: 
   - **`IEnumerable<ITestDataRow>? GetTestDataRows()`**: Gets an enumerable collection of `ITestDataRow` instances. 
   - **`IDataStrategy GetDataStrategy(ArgsCode?)`**: Gets the `IDataStrategy` value to be used for processing test data rows, potentially modified by an `ArgsCode`. 
   - **`IDataStrategy GetDataStrategy(ArgsCode?, PropsCode?)`**: Gets the `IDataStrategy` value to be used for processing test data rows, potentially modified by an `ArgsCode` and a `PropsCode`. 

---
#### **`IRows<TRow>`**
 - **Purpose**: Represents an access provider to the data rows. 
 - **Method**: 
   - **`IEnumerable<TRow>? GetRows(ArgsCode?)`**: Retrieves a sequence of typed data rows configured by the given nullable `ArgsCode` parameter.  
   - **`IEnumerable<TRow>? GetRows(ArgsCode?, PropsCode?)`**: Retrieves a sequence of typed data rows configured by the given nullable `ArgsCode` and `PropsCode` parameter.  

---
#### **`INamedRows<TRow>`**
 - **Purpose**: Represents an access provider to the data rows which support generating a test case display name using the test method name.  
 - **Method**: 
   - **`IEnumerable<TRow>? GetRows(string?, ArgsCode?)`**: Retrieves a sequence of  typed data rows configured by the given nullable `Args  Code` parameter, with display names of the test cases, which are to be generated with the given test method name.
   - **`IEnumerable<TRow>? GetRows(string?, ArgsCode?, PropsCode?)`**: Retrieves a sequence of  typed data rows configured by the given nullable `Args  Code` and `PropsCode` parameter, with display names of the test cases, which are to be generated with the given test method name.

---
#### **`IAddTestData<TTestData>`**
 - **Purpose**: Represents a fluent API for adding test data to a data row holder. This interface is used to add test data rows to a collection of test data rows.
 - **Method**:
   - **`void Add(TTestData)`**: Adds a new test data instance to the collection. The type of the added test data is determined by the generic type parameter `TTestData`.

---
#### **`ITestDataRowFactory<TRow, TTestData>`**
 - **Purpose**: Factory for creating typed test data rows..   
 - **Method**: 
   - **`ITestDataRow<TRow, TTestData> CreateTestDataRow(TTestData)`**: Creates a new strongly-typed test data row instance associated with the specified `ITestData` value. 

---
#### **`IDataRowHolder`**
 - **Purpose**: Represents a container that holds test data rows along with their associated `IDataStrategy`. Extends `ITestDataRows` to provide direct access to the data strategy.  
 - **Property**: 
   - **`IDataStrategy DataStrategy`**: Gets the configured processing strategy associated with the test data rows.  

---
#### **`IDataRowHolder<TRow>`**
 - **Purpose**: Represents a typed container for test data rows that combines row access, data strategy management, and type information. Extends the non-generic `IDataRowHolder` with type-specific operations, and `IRows<TRow>` to provide access to typed data rows.   
 - **Method**: 
   - `IDataRowHolder<TRow> GetDataRowHolder(IDataStrategy)`: Gets or creates a new instance of the data row holder with the specified data strategy. 

---
#### **`IDataRowHolder<TRow, TTestData>`**
 - **Purpose**: Represents a strongly typed container for test data rows that combines collection functionality, row access, and test data row creation capabilities. Extends `IReadonlyCollection<ITestDataRow>` to provide a collection of base test data rows, `IDataRowHolder<TRow>` with additional functionality for managing strongly typed test data rows, 
   `IAddTestData<TTestData>` to provide a fluent API for adding test data, and `ITestDataRowFactory<TRow, TTestData>` to provide a factory for creating strongly typed test data rows.
 - This interface combines multiple test data capabilities:
    - Collection functionality (via `IReadOnlyCollection<ITestDataRow}>`),
    - Data strategy management (via `IDataRowHolder<TRow>`),
    - Test data row creation (via `ITestDataRowFactory<TRow, TTestData>`).  
 - **Method**: 
   - **`void Add(ITestDataRow<TRow, TTestData>)`**: Adds a new strongly typed test data row to the collection. 

---
#### **`INamedDataRowHolder<TRow>`**
 - **Purpose**: Represents a typed container for named test data rows which combine data strategy management with named test case access capabilities. Combines the data strategy management of `IDataRowHolder<TRow>` with the named test case retrieval of `INamedRows<TRow>` without introducing additional members.  

---
**DataRowHolders Namespace**
---
(Implementations)  

[DataRowHolders Class Diagrams](DataRowHolders-Class-Diagrams)  

[Source code](https://github.com/CsabaDu/CsabaDu.DynamicTestData/tree/master/DataRowHolders) 

---

#### **`DataRowHolder<TRow>` Abstract Class**
 - **Purpose**: Abstract base class for managing test data rows with a specific data strategy. Implements `IDataRowHolder<TRow>` and provides a foundation for strongly-typed data row holders.  
 - **Constructors**:
   - **`DataRowHolder(IDataStrategy)`** (primary constructor)
   - **`private protected DataRowHolder(ITestData, IDataStrategy)`**,
   - **`private protected DataRowHolder(IDataRowHolder?, IDataStrategy)`**. 
 - **Property**: 
   - **`IDataStrategy DataStrategy`**: Gets the configured data processing strategy.  
 - **Methods**:
   - **`IDataStrategy GetDataStrategy(ArgsCode?)`**: Gets the processing `IDataStrategy` value to, potentially modified by an `ArgsCode`. 
   - **`IDataStrategy GetDataStrategy(ArgsCode?, PropsCode?)`**: Gets the processing `IDataStrategy` value with property control. 
   - **`IEnumerable<TRow>? GetRows(ArgsCode?)`**: Retrieves data rows, optionally converted by `ArgsCode` parameter.  
   - **`IEnumerable<TRow>? GetRows(ArgsCode?, PropsCode?)`**: Retrieves data rows, optionally converted by `ArgsCode` and `PropsCode` parameter.  
   - **`abstract IDataRowHolder<TRow> GetDataRowHolder(IDataStrategy)`**: Gets this instance, or creates a new one with the specified strategy. 
   - **`abstract IEnumerable<ITestDataRow>? GetTestDataRows()`**: Gets an enumerable collection of all managed `ITestDataRow` instances or null if none available. 

---
#### **`DataRowHolder<TRow, TTestData>` Abstract Class**
 - **Purpose**: Abstract base class for managing strongly-typed test data rows. Extends `DataRowHolder<TRow>` and implements `IDataRowHolder<TRow, TTestData>` to provide additional functionality for strongly-typed test data management.
 - **Constructors**:
   - **`protected DataRowHolder(TTestData, IDataStrategy)`**,
   - **`protected DataRowHolder(IDataRowHolder, IDataStrategy)`**. 
 - **Property**: 
   - **`int Count`**: Gets the number of test data rows in the `IReadOnlyCollection<ITestDataRow>` collection.  
 - **Methods**:
   - **`void Add(TTestData)`**: Adds a new strongly-typed `ITestData` instance to the collection by creating and storing a new row.
   - **`void Add(ITestDataRow<TRow, TTestData>)`**: Adds a pre-created test data row to the collection. 
   - **`override sealed IEnumerable<ITestDataRow>? GetTestDataRows()`**: Gets the stored collection of `ITestDataRow` instances without any transormation. 
   - **`IEnumerator<ITestDataRow> GetEnumerator()`**: Returns an enumerator that iterates through the `ITestDataRow` collection.  
   - **`abstract ITestDataRow<TRow, TTestData> CreateTestDataRow(TTestData)`**: Creates a new test data row from the specified test data. 

---
#### **`ObjectArrayRowHolder<TTestData>` Class**
 - **Purpose**: A concrete implementation of `DataRowHolder<TRow, TTestData>`. Specialized for test data that will be converted to parameter arrays for test execution. 
 - **Constructors**:
   - **`ObjectArrayRowHolder(TTestData, IDataStrategy)`**,
   - **`ObjectArrayRowHolder(IDataRowHolder<object?[], TTestData>?, IDataStrategy)`**. 
 - **Methods**:
   - **`override IDataRowHolder<object?[]> GetDataRowHolder(IDataStrategy)`**: Gets this or creates a new data row holder with the specified processing data strategy. 
   - **`override ITestDataRow<object?[], TTestData> CreateTestDataRow(TTestData)`**: Creates a new test data row of object array from the specified `ITestData` instance. 

---

[← Previous](TestDataRows) | [Next →](DynamicDataSources)