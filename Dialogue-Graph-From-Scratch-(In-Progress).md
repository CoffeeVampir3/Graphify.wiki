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

Here you can see we've created a node with a dynamic value output port, meaning we can have as many outputs as we want. This will be very handy. Additionally, we've defined some data we can use with `testDialogue`, the graph will automatically layout this node and we can use this as the graph's output dialogue!

Believe it or not, this simple skeleton is all we need on the graph side of things for now, we'll extend the features of DialogueNode to actually do something in a moment, but first we're going to construct a very quick and dirty dialogue system.

Let's create a class to define choices:
```cs
    public class Choicer : MonoBehaviour
    {
        public Button choiceButton;
        public Transform layoutParent;
        public CanvasGroup CanvasGroup;
        private readonly List<Button> choiceButtons = new List<Button>();

        public void ClearChoices()
        {
            for (int i = choiceButtons.Count-1; i >= 0; i--)
            {
                Destroy(choiceButtons[i].gameObject);
            }
            choiceButtons.Clear();
        }

        public void Show()
        {
            CanvasGroup.alpha = 1;
        }
        
        public void Hide()
        {
            CanvasGroup.alpha = 0;
        }
        
        public void CreateChoice(string choiceText, int choiceIndex, Action onChooose)
        {
            var item = Instantiate(choiceButton, layoutParent);
            var text = item.GetComponentInChildren<TMP_Text>();
            text.text = choiceText;
            choiceButtons.Add(item);
            item.name = choiceIndex.ToString();
            item.onClick.AddListener(new UnityAction(onChooose));
            item.gameObject.SetActive(true);
        }
    }
```

Here, we've defined a button prefab which we'll use as a prototype to create our choice-buttons from. Additionally, we have a parent transform which is what object we're going to parent the buttons onto. There's also a canvas group, whatever you set as the transform parent should also be given a canvas group for this to work. Here's a screenshot of how I've setup my choicer:

![choicer](https://github.com/CoffeeVampir3/Graphify/blob/e62e05fb637b4095f582167d95c40f24167eb707/choicedSetup.png)
![choicer hierarchy](https://github.com/CoffeeVampir3/Graphify/blob/e037c0fbe41c40f0d59a5059dd65a2f7e37369b8/choicerHierarchy.png)