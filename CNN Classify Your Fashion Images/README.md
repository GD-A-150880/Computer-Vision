# Train an Image Classifier and Serve It with TensorFlow Serving

Trains a model to classify Fashion-MNIST clothing images, then **deploys it as a REST API** with TensorFlow Serving, so other apps can send an image and get a prediction back.

## How it works
1. Loads Fashion-MNIST and trains a CNN with `tf.keras`.
2. Saves the model in TensorFlow's SavedModel format.
3. Installs and starts **TensorFlow Serving** in Colab.
4. Sends test images to the model's REST endpoint as JSON and compares the predictions with the real labels.

## Result
**86.5% test accuracy**, served through a working REST API.

## What this shows
Taking a model beyond the notebook: saving, serving and calling it like a real production service.

## Tools
Python · TensorFlow · Keras · TensorFlow Serving · REST API · Google Colab

## Run it
Open `Train_and_serve_a_TensorFlow_model_with_TensorFlow_Serving.ipynb` in Google Colab and run the cells in order.
