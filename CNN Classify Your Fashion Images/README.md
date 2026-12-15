# Classify Fashion Images with CNNs

Classifies clothing images (T-shirts, trousers, shoes, bags and more) into **10 categories**, and compares how the number of convolutional layers affects accuracy.

## Dataset
[Fashion-MNIST](https://www.kaggle.com/zalando-research/fashionmnist) — 70,000 grayscale 28×28 images of clothing items in 10 classes.

## Experiments
| Notebook | Model | Test accuracy |
|---|---|---|
| `mnist_fashion_cnn_1convolution_layer.ipynb` | CNN with 1 convolution layer | **92.3%** |
| `mnist_fashion_cnn_3convolution_layer.ipynb` | CNN with 3 convolution layers | 90.5% |
| `mnist_fashion_cnn_4convolution_layer.ipynb` | CNN with 4 convolution layers | 90.5% |

The simpler model did best here. On small 28×28 images, deeper networks don't automatically perform better without more tuning.

## How it works
1. Loads the data and splits it into training, validation and test sets.
2. Builds and trains the CNN with Keras.
3. Plots accuracy and loss curves.
4. Evaluates on the test set with a classification report (precision, recall, F1 for each class).

## Tools
Python · Keras · NumPy · pandas · Matplotlib · scikit-learn · Google Colab

## Run it
Open any notebook in Google Colab. To download the dataset from Kaggle, upload your **own** `kaggle.json` (Kaggle → Settings → Create New Token).
