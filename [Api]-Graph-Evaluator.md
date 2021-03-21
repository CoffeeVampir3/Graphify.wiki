`public partial class GraphEvaluator`

For usage documentation see [Graph Evaluator Usage](https://github.com/CoffeeVampir3/Graphify/wiki/Graph-Evaluator)

Graph Evaluator provides a convenient way to walk through your graph at runtime. It provides the editor-linking capabilites allowing you to visualize your graph as it runs.

```cs
    public GraphController graphController;
```
The graph controller that this evaluator will be evaluating. This is designed to be easily used by dragging and dropping a Graph Controller onto this, but hey do what makes you happy.

```cs
    public void Initialize()
    {
        virtualizedGraph = graphController.CreateVirtualGraph();
        Reset();
    }
```

Initializes this Evaluator, as you can see, this creates a virtual graph which the evaluator will use from this point forward. You can not evaluate anything without first using Initialize.

```cs
    public virtual RuntimeNode Step()
    {
    //...
        nextNode = currentNode.Evaluate(virtualizedGraph.virtualId);
        return nextNode;
    //...
    }
```

Steps the graph forward one step and returns the node it's going to evaluate next. If there's no next node, it will return null.

```cs
    public RuntimeNode Current => currentNode;
    public RuntimeNode Next => nextNode;
    public RuntimeNode Prev => previousNode;
```

At any point if you'd like to query which nodes are relevant to the Evaluator, these are the nodes which are being tracked by it.

```cs
    public void Reset()
    {
        currentNode = graphController.rootNode;
        nextNode = null;
        previousNode = null;
        #if UNITY_EDITOR
        if(virtualizedGraph != null)
            EditorLinkedResetGraph(virtualizedGraph.virtualId);
        #endif
    }
```

Resets this graph so it will begin execution from the root again. If this is called in the editor and a graph is linked, it will also reset the state of the linked graph back to it's initial values.

