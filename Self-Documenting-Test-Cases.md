[← Project Ecosystem](Project-Ecosystem) | [Architecture](Architecture) | [Types →](Types)

---
This project is designed to **automatically generate human-readable descriptive test name** for each test case by combining  
  **1. decriptive test scenarios** (`ITestData.Definition` property value),  
  **2. selected test-data-type** (`TestData<>`/`TestDataReturns<>`/`TestDataThrows<>`) specific result mode (e.g., *"returns"*, *"throws"*), and  
  **3. primary test parameter** (`ITestData<TResult>.Expected` property's string representation).  

- **First-Class Concern**: Not just a utility feature, but a core design goal to make tests:  
  - Self-validating (names match intent)  
  - Equality comparable (names are unique and consistent across runs)  
  - Traceable (names survive test execution)  

- **Works across test frameworks**, ensuring consistent naming conventions:  
  - The overriden `TestData.ToString()` method provides an intrinsic native naming feature  
  - Several other sophisticated naming features operate through framework-specific extension points  
  - No reflection hacks or fragile string parsing  
  - 100% compatible with:  
    - Parallel test execution  
    - Test filters  
    - Source-controlled data-driven tests  

- **Supports generating test display names** by option for combining testmethod name with test case name.  

- **Pre-adapted to support framework-specific display name customization** through each test framework's native injection points (MSTest's `DynamicDataAttribute`, NUnit's `TestCaseData`, xUnit.v3's `ITheoryDataRow`)  

![DisplayName_Architect](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/Support/DisplayName_Architect.png)   

---

[← Previous](Four-Layer-Test-Data-Architecture) | [Next →](Interface-Structure-Overview)