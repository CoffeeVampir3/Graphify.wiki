Graphify is broken into three assemblies:

## GraphifyRuntime

The runtime is lightweight, in includes absolutely only the minimum set of things that the graph needs to operate.

## GraphifyBridge

The bridge is a special connection that knows about both the editor and runtime assemblies. As the name suggests, this gives classes living in the bridge the ability to... bridge between the two assemblies. Go figure.

## GraphifyEditor

This is where the bulk of the graph resides, all the code that is needed to configurate and build the graph lives here.