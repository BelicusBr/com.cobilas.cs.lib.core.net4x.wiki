# [TypeUtilitarian](TypeUtilitarian).GetTypes() Method
## Definition
Namespace: [Cobilas](Home#namespaces)<br><br>
Get all types of assembly.

### Returns
[Type](https://learn.microsoft.com/en-us/dotnet/api/system.type?view=netframework-4.7.2)[]<br>
Returns all types from all assemblies.
```c#
using System;
using Cobilas;

static void example() {
    Type[] types = TypeUtilitarian.GetTypes();
}
```