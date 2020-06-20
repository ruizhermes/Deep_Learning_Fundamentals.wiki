# Keras

- Is a model-level library that provides high-level building blocks for developing deep learning models. 

- Since does not perform tensor manipulations, it relies on a well-optimized tensor library, serving as the **backend engine**. 

- The following backend implementations are used in Keras:

    1. Tensorflow
    2. Theano
    3. Microsoft Cognitive Toolkit (CNTK)



### Importing Existing Datasets

```python

from keras.datasets import mnist

```
- Gray scale images
- 60,000 Training images
- 10,000 Test Images
- 28x28  pixel size 

### Importing Keras models and Layer

```python

from keras import models
from keras import layers

```

The above will get us access to the models used to build the NN (eg. Sequential). 


## Example: Simple NN 

```python

from keras.datasets import mnist
from keras import models
from keras import layers

# importing the mnist data

(train_images, train_labels), (test_images, test_labels) = mnist.load_data()


# creating a 2 layer model

network = models.Sequential()
network.add(layers.Dense(512, activation='relu', input_shape=(28*28,)))
network.add(layers.Dense(10, activation='softmax'))

# Making model ready for training 
# Three items needed 
#       1. loss function
#       2. optimizer
#       3. Metrics 

network.compile(optimizer='rmsprop', loss='categorical_crossentropy', metrics=['accuracy'])



```

### Typical Keras workflow:

1. Define the training data: input and target tensors
2. Define the network
3. Configure the learning process by choosing the **loss function**, an **optimizer**, and matrics to monitor.
4. iterate in the training data by calling the `fit()` method. 

### Defining a Model

There are two ways to define a model:

1. Using the `Sequential` class

    ```python 
    from keras import models
    from keras import layers

    model = models.Sequential()
    model.add(layers.Dense(32, activation='relu', input_shape=(784,)))
    model.add(layers.Dense(10, activation='softmax'))
    ```

2. Using functional API

    ```python
    input_tensor = layers.Input(shape=(784,))
    x = layers.Dense(32, activation='relu')(input_tensor)
    output_tensor = layers.Dense(10, activation='softmax')(x)

    model = models.Model(inputs=input_tensor, outputs=output_tensor)
    ```

### Learning process 

1. The learning process is **configured** in the compilation step, where the optimizer and loss function(s) are specified, as well as the metrics.

    ```python
    from keras import optimizers

    model.compile(optimizer=optimizers.RMSprop(lr=0.001),
                loss='mse',
                metrics=['accuracy'])
    ```

2. The learning process consist of passing the input and target data in the form of Numpy arrays to the model via the `fit()` method. 

    ```python
    model.fit(input_tensor, target_tensor, batch_size=128, epochs=10)
    ```