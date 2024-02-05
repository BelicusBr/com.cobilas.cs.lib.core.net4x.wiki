# [Interrupter](Interrupter) Constructor
## Definition
Namespace: [Cobilas](Home#namespaces)<br><br>
Only one switch specifying the index will be used, the others will remain at false value.

## Overloads
| | |
|---|---|
| [Interrupter(int, bool)](#interrupterint-bool) | Only one switch specifying the index will be used, the others will remain at false value. |
| [Interrupter(int)](#interrupterint) | Only one switch specifying the index will be used, the others will remain at false value. |

## Interrupter(int, bool)
Only one switch specifying the index will be used, the others will remain at false value.

### Parameters
[int](https://learn.microsoft.com/en-us/dotnet/api/system.int32?view=netframework-4.7.2) Capacity<br>
How many switches.<br><br>
[bool](https://learn.microsoft.com/en-us/dotnet/api/system.boolean?view=netframework-4.7.2) UseASwitch<br>
Allows you to use one switch at a time.<br>
### Example
```c#
using Cobilas;

static void example() {
    Interrupter interrupter = new Interrupter(5, false);
    interrupter[0] = true;
    interrupter[3] = true;
    Console.WriteLine($"interrupter1\r\n{interrupter}");

    interrupter = new Interrupter(5, true);
    interrupter[0] = true;
    interrupter[3] = true;
    Console.WriteLine($"interrupter2\r\n{interrupter}");
}
/*
interrupter1
Switches {
    switch(0)[status:true]
    switch(1)[status:false]
    switch(2)[status:false]
    switch(3)[status:true]
    switch(4)[status:false]
}

interrupter2
Switches {
    switch(0)[status:false]
    switch(1)[status:false]
    switch(2)[status:false]
    switch(3)[status:true]
    switch(4)[status:false]
}
*/
```

## Interrupter(int)
Only one switch specifying the index will be used, the others will remain at false value.<br>
By default the `UseASwitch` property is `true`.

### Parameters
[int](https://learn.microsoft.com/en-us/dotnet/api/system.int32?view=netframework-4.7.2) Capacity<br>
How many switches.

### Example
```c#
using Cobilas;

static void example() {
    Interrupter interrupter = new Interrupter(5);
    interrupter[0] = true;
    interrupter[3] = true;
    Console.WriteLine($"interrupter1\r\n{interrupter}");
}
/*
interrupter1
Switches {
    switch(0)[status:false]
    switch(1)[status:false]
    switch(2)[status:false]
    switch(3)[status:true]
    switch(4)[status:false]
}
*/
```