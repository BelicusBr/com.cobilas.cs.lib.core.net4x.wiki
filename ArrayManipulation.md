# ArrayManipulation
Static class that allows the manipulation of one-dimensional arrays.
## Insert
Insert a list of items at a given index into a target array.
```c#
public static T[] Insert<T>(T item, long index, T[] list);
public static T[] Insert<T>(T[] itens, long index, T[] list);
public static T[] Insert<T>(IEnumerable<T> collection, long index, T[] list);
public static void Insert<T>(T item, long index, ref T[] list);
public static void Insert<T>(T[] itens, long index, ref T[] list);
public static void Insert<T>(IEnumerable<T> collection, long index, ref T[] list);
```
```c#
static void example() {
    string[] list = new string[] { "exp1", "exp2", "exp3" };
    
    //public static T[] Insert<T>(T item, long index, T[] list);
    list = Insert<string>("exp4", 1L, list);
    
    //public static T[] Insert<T>(T[] item, long index, T[] list);
    list = Insert<string>(new string[] { "exp5", "exp6", "exp7" }, 1L, list);

    //public static T[] Insert<T>(IEnumerable<T> collection, long index, T[] list);
    list = Insert<string>(new List<string>(new string[] { "exp8", "exp9", "exp10" }), 1L, list);

    //public static T[] Insert<T>(T item, long index, ref T[] list);
    Insert<string>("exp4", 1L, ref list);

    //public static T[] Insert<T>(T[] item, long index, ref T[] list);
    Insert<string>(new string[] { "exp5", "exp6", "exp7" }, 1L, list);

    //public static T[] Insert<T>(IEnumerable<T> collection, long index, ref T[] list);
    Insert<string>(new List<string>(new string[] { "exp8", "exp9", "exp10" }), 1L, list);
}
```

## AddNon_Existing
Adds a list of items to the target list.<br>
The method does not add items that already exist in the target list.
```c#
public static T[] AddNon_Existing<T>(T item, T[] list);
public static void AddNon_Existing<T>(T item, ref T[] list);
```
```c#
static void example() {
    string[] list = new string[] { "exp1", "exp2", "exp3" };

    //public static T[] AddNon_Existing<T>(T item, T[] list);
    list = AddNon_Existing<string>("exp4", list);

    //public static void AddNon_Existing<T>(T item, ref T[] list);
    AddNon_Existing<string>("exp5", ref list);

    //This way, when adding the same object, the operation will not be performed 
    //and the list will be returned without being modified.
    AddNon_Existing<string>("exp5", ref list);
}
```