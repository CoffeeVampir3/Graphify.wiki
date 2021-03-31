```cs
[DynamicRange(min, max)]
```

The dynamic range attribute is used for DynamicPorts and defines a minimum and maximum size. For example:

```cs
[In(Capacity.Multi), SerializeField]
[DynamicRange(3, 5)]
public DynamicValuePort<string> inString = new DynamicValuePort<string>();
```

This will set the minimum size of this dynamic port to 3 and the maximum size to 5.