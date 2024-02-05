# [Interrupter](Home) struct
## Definition
Namespace: [Cobilas](Home#namespaces)<br><br>
Represents a list of switches.
```c#
[Serializable]
public struct Interrupter : IDisposable
```
## Constructors
| | |
|---|---|
| [Interrupter(int, bool)](Interrupter.constructor#interrupterint-bool) | Only one switch specifying the index will be used, the others will remain at false value. |
| [Interrupter(int)](Interrupter.constructor#interrupterint) | Only one switch specifying the index will be used, the others will remain at false value. |
## Properties
| | |
|---|---|
| CurrentIndex | Returns the current switch index. |
| UseASwitch | This property allows the exchange of a single switch for multiple switches and vice versa. |
| this[int] | Gets or sets a switch when specifying an index. |
## Methods
| | |
|---|---|
| ToString() | Returns a text representation of the object. |
| Dispose() | Resource disposal. |