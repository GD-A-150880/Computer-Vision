# Image Recognition with a Pre-trained VGG16 Model

Uses **VGG16**, a CNN pre-trained on ImageNet's 1,000 categories, to recognise what's in any image, without training a model from scratch.

## How it works
1. Loads VGG16 with ImageNet weights and shows its architecture.
2. Downloads a test image and resizes it to 224×224.
3. Pre-processes the image the way VGG16 expects.
4. Predicts the most likely classes and prints the top label with its probability.

## What this shows
Transfer learning: reusing a large pre-trained model for a new task in a few lines of code.

## Tools
Python · Keras · VGG16 (ImageNet) · NumPy · Google Colab

## Run it
Open `VGG16_Pre_trained_model.ipynb` in Google Colab and run the cells. Change the image URL to try your own picture.
