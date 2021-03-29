```cs
public class Link
```

This is the Api, for general information see [Link Usage](https://github.com/CoffeeVampir3/Graphify/wiki/Links)

## Links

Assumes the type T is correct and fetches the value of the distant end of this link as T. This is provided only for graphs who intend to use only one type. This can throw at runtime, so do not use this if your graph deals with multiple types.

```cs
public RuntimeNode Node => linkedTo;
```

Returns the distant node this link is linked to.
```cs
public int PortIndex => localPortIndex;
```
Used for dynamic ports, indicates which port this dynamic port this links is connected to, the index corresponds to the port #ing on the node:

![](https://github.com/CoffeeVampir3/Graphify/blob/fb5447d2610d3534fcbd3302b21c54e872716868/dynamicPortIndexExample.png)

```cs
public void Reset(int graphId)
```

Resets the value of this link for the given Virtual Graph id.