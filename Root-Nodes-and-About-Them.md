`public interface RootNode`

Root Node is an interface, it defines a RuntimeNode as a root node. You should probably only have one root node per graph. No, really.

Ensure that you actually *register* your root node to your graph controller, like so
```cs
    [RegisterTo(typeof(DialogueGraphController))]
    public class DialogueRoot : RuntimeNode, RootNode
    {
        [Out, SerializeField]
        public ValuePort<Any> rootPort = new ValuePort<Any>();

        protected override RuntimeNode OnEvaluate()
        {
            if (!rootPort.IsLinked()) return this;
            return rootPort.FirstNode();
        }
    }
```

Just about the most generic root node imaginable. Technically, you can give your root node a searchable path and create multiple instances. That's not a good idea. Just let the root node be the root node, yeah?

