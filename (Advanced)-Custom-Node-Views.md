`public abstract class CustomNodeView : VisualElement`

Custom views are a visual element, as the system is built on UI elements. In order to use any custom editor features you'll need to create an assembly defintion that includes `GraphifyEditor`. You will need to implement

```cs
    public abstract void CreateView(SerializedObject serializedRuntimeData, RuntimeNode forNode);
```

And you will also need to register the view to the thing you're making a custom node view for:

```cs
    [RegisterViewFor(typeof(DialogueNode))]
    public class DialogueNodeView : CustomNodeView {
        public override void CreateView(SerializedObject serializedRuntimeData, RuntimeNode forNode)
        {
            Label someLabel = new Label {text = "This node has a custom editor.!"};

            Add(someLabel);
        }
    }
```

Node Views are visual elements, this element simply gets added to the node view's extension container. The serialized object is a serialized object wrapped for our `RuntimeNode`. You can access any of the nodes serialized properties and bind them or, ya know, whatever floats your boat.