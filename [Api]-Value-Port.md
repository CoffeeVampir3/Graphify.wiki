```cs 
public abstract class ValuePort<T> : BasePort
```

Value Port's inherit from Base Port [Base Port API](https://github.com/CoffeeVampir3/Graphify/wiki/%5BApi%5D-Base-Ports)

This is the Api, for usage see [Value Port Usage](https://github.com/CoffeeVampir3/Graphify/wiki/Value-Ports)

## Value Ports

```cs
public List<Link> Links => links;
```

Returns a list of all Links this ValuePort is linked to. (That's alot of links!)

```cs
public bool TryGetValue(Link link, out T value);
```

Tries to get the value of the given link, this will automatically infer the connected type is the same as this ValuePort<T> type.

```cs
public bool TryGetValueAs<SomeType>(Link link, out SomeType value);
```

Tries to get the value of the given link as \<SomeType\>.

```cs
public bool IsLinked()
{
    return links.Count > 0;
}
```
Does your port have any links?

```cs
public bool HasMultipleLinks()
{
    return links.Count > 1;
}
```
Does your port have more than one link?

```cs
public T FirstValue();
public bool TryGetFirstValue(out T value);
public RuntimeNode FirstNode();
public Link FirstLink();
```

These are shorthand functions for `links[0].Node` etc. Best practices would say if a port has `Capacity.Single` you should use these methods, if it's a multi-port I would advise against using these. Note that FirstValue will return `default` if there's no valid value to get, so using TryGetFirstValue is recommended.

```cs
public T LocalValue
{
    set => //...
    get => //...
}
```
The value of THIS port. This is the value that other ports query for. In the editor playmode debugger, you will not see the value of ports changed using LocalValue. This is to avoid confusing users, but don't be confused yourself. If you'd like to display the changing values in your graph, you can use a Custom View and query `forNode.myPort.LocalValue`


```cs
public abstract void Reset(int graphId);
```
Resets this link to the Graph Blueprint initial value for the given Virtual Graph id.