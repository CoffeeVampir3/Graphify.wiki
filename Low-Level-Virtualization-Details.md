# What is Virtualization about?

Lets take a look at a very basic graph:
![Basic Graph Example](https://github.com/CoffeeVampir3/Graphify/blob/28836c33ac7e4e5a3012b01b55b1dd3d030d33d5/virtualizationBasicGraphExample.png)

At runtime, the Graph Executor creates a virtual set of *links* and creates a Virtual Graph, which is essentially only a blueprint of the real Graph Controller's semantic connections. Every virtual graph actually shares the same set of concrete objects, it does not instantiate new ones. This means each copy of a graph is nearly free, the vitualization process also means that creating a copy is also virtually free. You can imagine that each Virtual Graph is just an index into an actual graph (because it is.)
![virtualized graph](https://github.com/CoffeeVampir3/Graphify/blob/28836c33ac7e4e5a3012b01b55b1dd3d030d33d5/virtualizationAlpha'd.png)
This is a good way to imagine how the virtualization proces works, you're creating a new "slice" where the only unique thing about each slice is the link values. The nodes themselves do not change from one to another.

## More on Links

Okay, so we know links are virtualized at runtime, when you create a new Virtual Graph using the Graph Controller `CreateVirtualGraph` the Graph Controller automatically creates a virtualized set of links and values. This is why the graph controller returns a "Virtual Graph" and not a graph controller, because you're actually only getting an ID allocated into a lookup table. This allows for very little allocations and there's essentially no cost to each new Virtual Graph as a result. These links are indexed using the same index provided to the Virtual Graph when it was created, which you can find using `VirtualGraph.virtualId`. When you call something like `Link.TryGetValue<T>` there's some magic going on related to the VirtualGraph id:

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