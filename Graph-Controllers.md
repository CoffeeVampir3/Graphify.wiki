`GraphController : ScriptableObject`

[Graph Controller API](https://github.com/CoffeeVampir3/Graphify/wiki/%5BApi%5D-Graph-Controller)

## Graph Controller

You can think of the Graph Controller as a blueprint that can manufacture copies of the graph at runtime. It is also the base component of your graph that all other parts and pieces of the graph will register to. When making a new graph, your first step should be to create a new Graph Controller class. Lets see what that might look like:

```cs
    [CreateAssetMenu]
    public class DialogueGraphController : GraphController
    {  
    }
```

That's it! We simply inherit from `GraphController` and make sure to mark it `[CreateAssetMenu]` (Any method of creating this object is fine, it's just a regular scriptable object!) There's nothing more to this class, easy!