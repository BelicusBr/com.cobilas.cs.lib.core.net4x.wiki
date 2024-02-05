# [TypeUtilitarian](TypeUtilitarian).TypeExist(string) Method
## Definition
Namespace: [Cobilas](Home#namespaces)<br><br>
Checks if the type exists.

### Parameters
[string](https://learn.microsoft.com/en-us/dotnet/api/system.string?view=netframework-4.7.2) fullName<br>
The full name of the type to search for.
### Returns
[bool](https://learn.microsoft.com/en-us/dotnet/api/system.boolean?view=netframework-4.7.2)<br>
`true` indicates that the type exists, `false` indicates that the type does not exist.
```c#
using Cobilas;

static void example() {
    bool res = TypeUtilitarian.TypeExist("System.Boolean");
    Console.WriteLine(res);
}
```