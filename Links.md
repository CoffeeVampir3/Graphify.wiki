`class Link`

For api see [Link Api](https://github.com/CoffeeVampir3/Graphify/wiki/%5BApi%5D-Links)

# Links

Links are how the graph defines a connection between ports. Lets take a look at a reference example:
![leftRightExample](https://github.com/CoffeeVampir3/Graphify/blob/2569f480d3aefcea715f06eed3faabd39d5366c7/leftRightLinkExample.png)

Here we see that Left Node and Right Node are connected together. The graph creates two links for this, one from Left Node to Right Node and one in the opposite direction. This is important to realize, that the link class defines a _one way connection between ports_. Equally important, the Link class is how you retreive the value of these ports! If you look back to our example, Right Node has an input port named "String Input", you can imagine this link as pointing back towards Left Node's "String Output" port.

![leftRightExample2](https://github.com/CoffeeVampir3/Graphify/blob/8565e17dc4e258164d2da2204a7c510a47b17f6a/leftRightLinkExample2.png)

Now, we see that Left Node's "String Output" port has a value of "My Output Port Is 5!" --how do we get this value from the port? You can ask for the link value in one of two ways, either directly using `GetValueAs<T>` or by using a try get style `TryGetValue<T>`

```cs
    public bool TryGetValue<T>(out T value)
```
Attempts to get the value of this link as type T, returns true if it succeeded and out's a valid value, othewise returns false and T will be default(T).

```cs
    public T GetValueAs<T>()
```
Attempts to get the value of this link as type T, you are making an assumption here that the type is DEFINITELY <T>, if the type was not T an error will be logged (does not throw) and will return default(T). Provided the type is correct, this will of course return the value of the link.

Here's an example how Right Node would get it's input port value:
```cs
    if (stringInput.IsLinked())
    {
        var leftNodesValue = stringInput.FirstLink().GetValueAs<string>();
    }
```

That's actually quite verbose, there's in fact a shorthand to get the first links value, the code above and the following do the exact same thing:

```cs
    if (stringInput.IsLinked())
    {
        var leftNodesValue = stringInput.FirstValue();
    }
```

In fact, ValuePort's have the following shorthands to get value's out of the first link:
```cs
    public T FirstValue();
    public RuntimeNode FirstNode();
    public Link FirstLink();
```

These are all shorthands to get the value, node, or link from the first link. This is very handy for single connection ports, best practice is to avoid using these shorthands if your ports can connect to multiple ports.