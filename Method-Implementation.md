[← Documentation Index](Home) | [Quick Start Guide](Quick-Start-Guide) | [Project Ecosystem →](Project-Ecosystem)

---
Create `IEnumerable<object?[]>` returning type methods in your data source classes to provide test data. Within these methods, 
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

[← Back](2.-Create-A-Dynamic-Data-Source-Class)  