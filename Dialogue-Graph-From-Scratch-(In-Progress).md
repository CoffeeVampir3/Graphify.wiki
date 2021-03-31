This tutorial is going to show you how to create a basic dialogue graph with branching options. The goal here is to demonstrate how to use Graphify, the code will be as concise as possible for the sake of illustration. Here's what we're going to be working toward in this tutorial:



## First steps

The first step you should take when creating a new graph is to define the Graph Blueprint:

```cs
[CreateAssetMenu]
public class DialogueBP : GraphBlueprint
{
}
```