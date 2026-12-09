# Machine Learning – Daily Task Update
## Day 37: Deep Learning Architectures and Regularization

Different neural architectures encode different assumptions about the structure of input data. Choosing an architecture should follow the data type and task, not fashion.

### 1. MLPs and CNNs

A **multilayer perceptron (MLP)** connects dense layers and is a general model for fixed-size feature vectors.

A **Convolutional Neural Network (CNN)** applies small learned filters across local regions. A convolution produces feature maps; pooling or strided layers can reduce spatial size. CNNs are useful for images because local patterns such as edges can appear in different locations and be combined into higher-level features.

### 2. Sequence Models: RNN, LSTM and GRU

A **Recurrent Neural Network (RNN)** processes a sequence while carrying a hidden state from earlier steps. Standard RNNs can struggle to preserve long-range information. **LSTM** and **GRU** add gates that help control what information is retained or updated. These models have been used for text and time series, though Transformer models are also common for sequence tasks.

### 3. Regularization and Transfer Learning

**Dropout** randomly disables some activations during training to reduce reliance on a narrow set of pathways. **Early stopping** halts training when validation performance stops improving. **Batch normalization** normalizes intermediate activations and can help optimization, though it changes behavior between training and inference.

**Transfer learning** starts from a model pretrained on a related large dataset. A common image workflow freezes most pretrained layers, replaces the output head, then optionally fine-tunes some layers with a smaller learning rate. Check the license and intended domain of pretrained weights.

### 4. Practical Experiment

For image classification, keep validation examples separate, apply augmentations only to training images, and compare a small CNN with a pretrained model. Inspect class-wise errors and images that are misclassified. A model may learn backgrounds or watermarks rather than the intended object, so test on data from the expected deployment setting.

For sequential tasks, preserve time order when splitting and compare the neural model with a simple statistical or classical baseline.

### Practice task

Build or inspect a small CNN for an image dataset. Add dropout or early stopping, record training and validation loss, then run inference with a pretrained image model if available. Explain what a convolution filter learns, how CNN and RNN inputs differ, and one limitation of transfer learning.

**Practical objective:** Match network architecture to data structure and use regularization or pretrained features responsibly.

**Further reading**
- [Keras convolutional layers](https://keras.io/api/layers/convolution_layers/)
- [Transfer learning and fine-tuning](https://www.tensorflow.org/tutorials/images/transfer_learning)
