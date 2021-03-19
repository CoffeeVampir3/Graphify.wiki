In and Out are what tells your `Value Port` how to exist. They accomplish exactly the same goal, except for what direction the port goes in.

```cs
    public In(bool showBackingValue = false, Port.Capacity portCapacity = Port.Capacity.Single);
    public Out(bool showBackingValue = false, Port.Capacity portCapacity = Port.Capacity.Single);
```

Here you see your options, `showBackingValue` instructs the layout whether or not to display the backing value, which looks like this:

