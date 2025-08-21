The project maintains strict isolation by:  
- **Self-Contained Core**: All types (`TestData`, `DynamicDataSource`, etc.) require only .NET base class libraries  
- **No Third-Party Packages**: Avoids NuGet dependencies that could cause version conflicts  
- **Minimal BCL Surface**: Uses only fundamental System.* namespaces (`Collections.Generic`, `Threading`, `Diagnostics`)  

The only "dependency" is the .NET runtime itself - by design. This design choice ensures the library remains:  
- **Portable**: No dependency conflicts with test frameworks (xUnit/NUnit/MSTest), guaranteed to work in .NET 9+ environment   
- **Stable**: Not subject to breaking changes in external packages, enables safe embedding in larger projects
- **Transparent**: All behavior is traceable to the source code

---

[Back](Architectural-Principles-Realized) | [Next →](Framework-Portability-By-Design)