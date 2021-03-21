```cs
public class Link
```

This is the Api, for general information see [Link Usage](https://github.com/CoffeeVampir3/Graphify/wiki/Links)

## Links

```cs
public bool TryGetValue<T>(out T value)
```

Tries to get the distant end value of this link as T, returns true if `value` is not null. This is the recommended way of getting a link value.

```cs
public T GetValueAs<T>()
```

Assumes the type T is correct and fetches the value of the distant end of this link as T. This is provided only for graphs who intend to use only one type. This can throw at runtime, so do not use this if your graph deals with multiple types.

```cs
public RuntimeNode Node => linkedTo;
```

Returns the distant node this link is linked to.

```cs
public void Reset(int graphId)
```

Resets the value of this link for the given Virtual Graph id.