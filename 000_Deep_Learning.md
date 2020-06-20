# Deep Learning

- **Deep Learning** (DL) is a subfield of machine learning. **Machine learning** is essentially a form of applied statistics with increased emphasis on the use of computers to statistically stimate complicated functions and a decreased emphasis on proving confidence intervals around these functions.

- **Deep learning** takes on the task of learning representations from data that puts an emphasis on learning successive *layers* of increasingly meaningful representations.

- Learning representations from data are done by mapping our data inputs to targets (labeled data). Those representations are learned via **Neural Networks**. 

![NN Representations in layers](./images/000_Deep_Learning/001_NN_learning_representations.png)

- Deep learning can be seen as a multistage ay to learn data representations. 


# How Deep Learning Works 

### Weights

- What a layer does in a NN to its inputs is stored in the layer's weights. In other words, the transformation on the input data implemented by the layer is *parameterized* by its **weights**.

- **Learning** then, meand finding a set of values for the weights of all the layers in a network, such that the network will correctly map example inputs to their associated targets. **Minimizing the total loss error**

### Loss Function/Objective Function

- The **loss function** takes the predictions of the network and the ground truth of the target (correct value/ expected value) and computes a distance score (distance error). This error captures how well the network has done predicting on the specific example. 

