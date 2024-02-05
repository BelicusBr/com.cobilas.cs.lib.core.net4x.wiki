# [TypeUtilitarian](TypeUtilitarian).GetAssemblies() Method
## Definition
Namespace: [Cobilas](Home#namespaces)<br><br>
Get all assemblies for the current domain.

### Returns
[Assembly](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.assembly?view=netframework-4.7.2)[]<br>
Will return all assemblies present in the domain.
```c#
using Cobilas;
using System.Reflection;

static void example() {
    Assembly[] res = TypeUtilitarian.GetAssemblies();
}
```