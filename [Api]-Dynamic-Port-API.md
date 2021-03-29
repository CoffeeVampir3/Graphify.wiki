```cs
public abstract class DynamicValuePort : BasePort
```

Dynamic Ports inherit base port [Base Port API](https://github.com/CoffeeVampir3/Graphify/wiki/%5BApi%5D-Base-Ports)

This is the api page, for usage see: [Dynamic Port Usage](https://github.com/CoffeeVampir3/Graphify/wiki/Dynamic-Value-Ports)

```cs
public bool TryGetValue(Link link, out T value)
```

Tries to get the value of the given link as the type of this DynamicValuePort.

```cs
public bool TryGetValueAs<SomeType>(Link link, out SomeType value)
```

Tries to get the value of the given link as \<SomeType\>