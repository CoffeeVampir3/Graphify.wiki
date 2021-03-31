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