# Machine Learning – Daily Task Update
## Day 36: Neural Networks and Deep Learning

Neural networks stack simple transformations so they can learn useful patterns from data. A small network is enough to explore training behavior; compare it with a classical baseline before adding complexity.

### 1. Neurons, Weights and Layers

A basic artificial neuron calculates a weighted sum of inputs plus a bias, then applies an **activation function**. Layers combine many neurons:

- **Input layer:** receives the feature representation.
- **Hidden layers:** learn intermediate transformations.
- **Output layer:** produces a regression value or class scores.

Without nonlinear activations, stacking layers would still be equivalent to one linear transformation. ReLU is common in hidden layers; sigmoid or softmax may be used for classification outputs depending on the loss and framework.

### 2. Forward Pass, Loss and Backpropagation

A **forward pass** computes predictions. A **loss function** measures how far predictions are from the targets. **Backpropagation** applies the chain rule to calculate how each weight contributed to the loss; an optimizer such as SGD or Adam updates the weights to reduce it.

An **epoch** is one pass through the training set. A **batch** is the subset used for one update. Batch size and learning rate affect training speed and stability.

### 3. Training and Validation

Track training and validation loss across epochs. If training loss keeps decreasing while validation loss rises, the model may be overfitting. Try early stopping, fewer parameters, dropout or more suitable data augmentation. Compare with a classical ML baseline; deep learning is not automatically better for small tabular datasets.

~~~python
# Keras example for a binary classification task
import tensorflow as tf
from tensorflow import keras
from tensorflow.keras import layers

model = keras.Sequential([
    layers.Input(shape=(X_train.shape[1],)),
    layers.Dense(64, activation="relu"),
    layers.Dense(32, activation="relu"),
    layers.Dense(1, activation="sigmoid"),
])

model.compile(
    optimizer="adam",
    loss="binary_crossentropy",
    metrics=["accuracy"],
)
history = model.fit(
    X_train, y_train,
    validation_data=(X_valid, y_valid),
    epochs=30,
    batch_size=32,
)
~~~

The example assumes numerical inputs and labels encoded as 0/1. For multiclass prediction, the output layer and loss must match the target format.

### Practice task

Train a small neural network on a classification dataset. Vary one setting such as learning rate or hidden-layer size, plot training and validation loss, and compare results with a classical baseline on the same split. Explain what an epoch and a batch mean.

**Practical objective:** Connect network components to the training loop and detect overfitting from validation behavior.

**Further reading**
- [Deep learning tutorial](https://www.geeksforgeeks.org/deep-learning/deep-learning-tutorial/)
- [3Blue1Brown: neural networks](https://www.3blue1brown.com/lessons/neural-networks/)
