## Very Technical Details for Power Users

Links are virtualized at runtime, when you create a new Virtual Graph using the Graph Controller `CreateVirtualGraph` the Graph Controller automatically creates a virtualized set of links and values. This is why the graph controller returns a "Virtual Graph" and not a graph controller, because you're actually only getting an ID allocated into a lookup table. This allows for very little allocations and there's essentially no cost to each new Virtual Graph as a result. These links are indexed using the same index provided to the Virtual Graph when it was created, which you can find using `VirtualGraph.virtualId`. When you call something `Link.TryGetValue<T>` there's some magic going on related to the VirtualGraph id:

```cs
    return valuePort.virtualizedMutablePortValues.TryGetValue(ValuePort.CurrentGraphIndex, out value);
```

This is the code that actually returns the value of a link, you can see it's using a dictionary lookup into what is the current Virtual Graph ID index. That index is set when a node starts being evaluated:
```cs
    public RuntimeNode Evaluate(int graphIndex)
    {
        //Make sure we're looking up the right graph index when we lookup our port values.
        ValuePort.CurrentGraphIndex = graphIndex;
        return OnEvaluate();
    }
```

This all happens magically, under the hood, but it's important to know for particular features, for example, what if I want to reset the value of a link? Well, it's easy, you call `Reset` on the link.

```cs
   Reset(int graphId);
```

And, we see that there's no magic call for this. This is to prevent users having something unexpected happen when Reset is called, if you're calling from the context of a node being evaluated, it's safe to call

```cs
   Reset(ValuePort.CurrentGraphIndex);
```

To reset the value of the link, outside the context of a node you absolutely must provide the VirtualGraph's virtualId into reset or you will doom the universe.

The lifespan of a Virtual Graph is tied to the object, hence why the object has the ID. Once a Virtual Graph is collected that ID goes back into the pool, and a new Virtual Graph can then be allocated with that ID.