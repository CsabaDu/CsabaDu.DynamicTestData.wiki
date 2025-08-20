[← Documentation Index](Home) | [Quick Start Guide](Quick-Start-Guide) | [Project Ecosystem →](Project-Ecosystem)

---
Each row must follow this sequence:
1. **`string definition`** - description of the test case scenario 
2. **`TExpected expected`** - *non-nullable* expected result: 
   - `string` for general cases ( `Add`, `TestDataToParams`) 
   - `ValueType` for return-based tests (`AddReturns`, `TestDataReturnsToParams`) 
   - `Exception` for throw-based tests (`AddThrows`, `TestDataThrowsToParams`)  
3. **Test parameters** - any type  
   - Must include **1 to 9 parameters** per row,
   - in **consistent order**  
 
---

[← Back](2.-Create-A-Dynamic-Data-Source-Class)  