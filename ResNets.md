# ResNets ( Residual Networks)

In theory very deep Networks can represent very complex functions, but in practice, they are very hard to train. ResNets allow you to train very deep networks. 

A huge problem of training very deep networks is the problem of **vanishing gradients**, which means that often when training deep networks often they have a **gradient** signal that goes to **zero**, thus making **gradient descent** painfully slow.  


### Identity Block

Is the standard block used in ResNets. Corresponds to the case where the input activation (a<sup>[l]</sup>) has the same dimension as the output activation (a<sup>[l+2]</sup>)

### Convolutional Block

This block is used when the **input** and **output** dimensions **do not match** up. This means that there is a CONV2D layer in the shortcut path. 