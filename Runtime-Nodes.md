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

