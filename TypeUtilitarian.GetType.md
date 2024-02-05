# [TypeUtilitarian](TypeUtilitarian).GetType(string) Method
## Definition
Namespace: [Cobilas](Home#namespaces)<br><br>
Get all assemblies for the current domain.

### Returns
[Type](https://learn.microsoft.com/en-us/dotnet/api/system.type?view=netframework-4.7.2)<br>
If the type is found it will be returned otherwise a null will be returned.
```c#
using Cobilas;

static void example() {
    Type res = TypeUtilitarian.GetType("System.Boolean");
    Console.WriteLine(res);
}
```