Welcome to the utilities wiki! This is a work in progress. Feel free to contribute.

### Simple extensions

The `List<T>` implements `ForEach()`, which is a lot of fun. But we need other places to use it. Here you go:

```csharp
public static void ForEach<T>(this IEnumerable<T> collection, Action<T> action)
{
  foreach (T obj in collection)
    action(obj);
}
```

So if you change some of your code to use interfaces instead of `List<T>`, you don't have to refactor your loops.
