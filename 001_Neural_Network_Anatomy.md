# Neural Networks 

A basic  Neural Network structure has the following components:

- **Input Layer** (Normally the data used to train the network)
- **Hidden Layers**
- **Output Layer**

An example of a basic Neural Network is shown in the image below 

<figure>
<img align="center" src="./images/001_NN_Anatomy/001_neural_net.svg">
</figure>

## Training a Neural Network

The training of a Neural Network revolves around the following:

- **Layers**: Which combined form the Network.
    - A layer is a data-processing module that takes inputs in the form of one or more tensors and outputs one or more tensors.

    - Layers may contain **weights**

    - The data input to a layer could have different tensor formats and different types of data processing. For example, **vector data**, stored in 2D tensor of shape *(samples, features)*, **sequence data** which is store in 3D tensors of shape *(samples, timesteps, features)*, **image data** stored in 4D tensors.

- **Input Data** and **targets**
    - This input data is fed into the network as tensors. It contains the samples that are used to train the network. 

    - The target data is what is used to compare the performance of the network (*network predictions*). This is what it is expected. Using the network predictions and targets, a distance error is calculated. 

- **Loss Function/Objective Function**
    - The loss function represents a measure of the network performance for the task at hand. In other words, we use the loss function to measure the **DIFFERENCE** between the **network predictions** and the **targets** (labeled data)

    - Choosing the right **loss function** for the right problem is extremely important:

        | Problem | Loss Function | 
        |----|----|
        | two-class classification | binary crossentropy | 
        | many-class classification | categorical crossentropy | 
        | Regression | Mean Square Error (MSE) |
        | Sequential-learning | Connectionist Temporal Classification | 
    

- **Optimizer**
    - Determines how the network will be updated based on the loss function. 
    - Some available optimizers are:
    
        - Gradient Descent
        - Stochastic Gradient Descend with Momentum 
        - AdaGrad
        - RMSProp
        - Adam Optimizer
        

