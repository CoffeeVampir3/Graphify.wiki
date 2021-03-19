In and Out are what tells your `Value Port` how to exist. They accomplish exactly the same goal, except for what direction the port goes in.

```cs
    public In(bool showBackingValue = false, Port.Capacity portCapacity = Port.Capacity.Single);
    public Out(bool showBackingValue = false, Port.Capacity portCapacity = Port.Capacity.Single);
```

Here you see your options, `showBackingValue` instructs the layout whether or not to display the backing value. What is the backing value? It's this thing:

![Backing Value Example](https://github.com/CoffeeVampir3/Graphify/blob/3433cb02e246b45ac6bdfe23454d214672258b91/backValueExample.png)