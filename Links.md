`class Link`

For api see [Link Api](https://github.com/CoffeeVampir3/Graphify/wiki/%5BApi%5D-Links)

# Links

Links are how the graph defines a connection between ports. Lets take a look at a reference example:
![leftRightExample](https://github.com/CoffeeVampir3/Graphify/blob/2569f480d3aefcea715f06eed3faabd39d5366c7/leftRightLinkExample.png)

Here we see that Left Node and Right Node are connected together. The graph creates two links for this, one from Left Node to Right Node and one in the opposite direction. This is important to realize, that the link class defines a _one way connection between ports_. Equally important, the Link class is how you retreive the value of these ports! If you look back to our example, Right Node has an input port named "String Input", you can imagine this link as pointing back towards Left Node's "String Output" port.

![leftRightExample2](https://github.com/CoffeeVampir3/Graphify/blob/8565e17dc4e258164d2da2204a7c510a47b17f6a/leftRightLinkExample2.png)

Now, we see that Left Node's "String Output" port has a value of "My Output Port Is 5!" --how do we get this value from the port? Well, check out the 


