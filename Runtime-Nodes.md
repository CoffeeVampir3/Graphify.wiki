`public abstract class RuntimeNode`

Runtime Node's are a blueprint for a particular node type, for example  if we create a simple Runtime Node like so:

```cs
    [RegisterTo(typeof(DialogueGraphController), "Dialogue Node")]
    public class DialogueNode : RuntimeNode
    {
        [In(false, Port.Capacity.Multi), SerializeField]
        public ValuePort<string> stringInput = new ValuePort<string>();
        [Out(true, Port.Capacity.Multi), SerializeField]
        public ValuePort<string> stringOutput = new ValuePort<string>();
    }
```

Always helpful to have a visualization of what this will look like in a graph:

![Runtime Node Example](https://github.com/CoffeeVampir3/Graphify/blob/97aecc3c5cc434d281d63a3d4307b2a591150ba6/dialogueNodeExample.png)

Each attribute has it's own documentation, but we'll briefly cover what each does. `RegisterTo(Controller Type, "Search Path/Search Name")` lets us register our node to a parent controller (This totally works with inheritence for the curious.) Additionally, we need to give our node a search path for the node search window. You can have any number of directories defined, for example "Cool Nodes/Sweet Nodes/Dialogue Node" would also be totally fine as a path here. An example of what a path of "Dialogue Node" looks like in the search window:

![Search Example](https://github.com/CoffeeVampir3/Graphify/blob/7b078838cb2e5b48ca1fac97d573639d6741a0a1/dialogueNodeSearchExample.png)

