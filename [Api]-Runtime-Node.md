```cs
public abstract class RuntimeNode : ScriptableObject
```

This is the API, for usage see [Runtime Node Usage](https://github.com/CoffeeVampir3/Graphify/wiki/Runtime-Nodes)

"Runtime Node Usage":https://github.com/CoffeeVampir3/Graphify/wiki/Runtime-Nodes

## Runtime Nodes

```cs
protected virtual RuntimeNode OnEvaluate(int contextId)
{
    return null;
}
```

This is the function the Graph Evaluator will execute when it arrives at this node. The contextId is the id of the virtual graph that is currently being evaluated. The return value tells the Graph Evaluator which node to run next. Returning null will instruct the Graph Evaluator to stop evaluating.