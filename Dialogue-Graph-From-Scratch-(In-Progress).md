This tutorial is going to show you how to create a basic dialogue graph with branching options. The goal here is to demonstrate how to use Graphify, the code will be as concise as possible for the sake of illustration. Here's what we're going to be working toward in this tutorial:

![example](https://github.com/CoffeeVampir3/Graphify/blob/51e674847135ccbec34305d3c63f1b9da723dd8d/completeDialogueGraphExample.png)

## First steps

The first step you should take when creating a new graph is to define the Graph Blueprint:

```cs
[CreateAssetMenu]
public class DialogueBP : GraphBlueprint
{
}
```

Very simple. Not much to talk about is their? Next, we'll define a nice simple root node and ensure it's registered.

```cs
    [RegisterTo(typeof(DialogueBP))]
    public class DialogueRoot : RuntimeNode, RootNode
    {
        [Out] 
        public ValuePort<Any> rootOut = new ValuePort<Any>();

        protected override RuntimeNode OnEvaluate(int graphId)
        {
            return rootOut.FirstNode();
        }
    }
```

Let us tear this apart together. `[RegisterTo]` has instructed the graph to use this node type. Inheriting from `RuntimeNode` defines this as a graph node, and adding the `RootNode` interface tells the graph that this is... a root node. Cool. We've created an output port that can connect to any type, and we always return the first link's node whenever this gets evaluated. You could add more logic here if you wanted, but it's not something we need in our case.

Okay, lets create one more node;

```cs
//Note that we've added a path, without this the node will not be searchable!
[RegisterTo(typeof(DialogueBP), "Dialogue Node")]
public class DialogueNode : RuntimeNode
{
    [In(Capacity.Multi), SerializeField] 
    public ValuePort<string> stringIn = new ValuePort<string>();
    [Out(Capacity.Single), SerializeField] 
    public DynamicValuePort<string> stringOut = new DynamicValuePort<string>();
    [SerializeField]
    public string testDialogue = "";

    protected override RuntimeNode OnEvaluate(int graphId)
    {
        return null
    }
}
```

![dynamicExample](https://github.com/CoffeeVampir3/Graphify/blob/images/dataExample.png)