Stack nodes are supported in Graphify, and they're easy to make. Just like Custom View's, you'll need to create an assembly definition including `GraphifyEditor` to use editor features.

Registering a stack node is simple:
```cs
    [RegisterStackTo(typeof(DialogueGraphController), "Wow/Stack")]
    public class TestStack : CustomStackNode
    {
        protected override void Registration()
        {
            //By default everything is allowed, but as soon as you use Accepts<T> this acts as a whitelist.
            Accepts<DialogueNode>();
        }
    }
```

This registers a stack which will only allow `DialogueNodes` to be stacked upon its glory.