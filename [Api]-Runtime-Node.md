```cs
public abstract class RuntimeNode : ScriptableObject
```

This is the API, for usage see [Runtime Node Usage](https://github.com/CoffeeVampir3/Graphify/wiki/Runtime-Nodes)

## Runtime Nodes

```cs
protected virtual RuntimeNode OnEvaluate(Context evContext)
```

This is the function the Graph Evaluator will execute when it arrives at this node. The context gives you a way to control the node tree, see the Context page for details.