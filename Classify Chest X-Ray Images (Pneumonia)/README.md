# Pneumonia Detection from Chest X-Rays

A convolutional neural network that classifies chest X-ray images as **normal** or **pneumonia**.

## Dataset
[Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/paultimothymooney/chest-xray-pneumonia) on Kaggle — X-ray images split into train, validation and test folders, each with `NORMAL` and `PNEUMONIA` classes.

## How it works
1. Downloads the dataset from Kaggle straight into Colab.
2. Shows sample normal and pneumonia images.
3. Uses `ImageDataGenerator` to rescale images and add augmentation (zoom, shear, flips), which helps the model generalise.
4. Trains a Keras CNN (Conv2D → MaxPooling → Dense layers) on 64×64 images for 10 epochs.
5. Evaluates on the test set and plots accuracy and loss curves.

## Results
Training accuracy reaches about **93%**. Validation accuracy varies between 62% and 88%, because the original validation set is very small (16 images). See the plots in the notebook.

## Tools
Python · Keras · NumPy · Matplotlib · Google Colab

## Run it
Open `chestxray.ipynb` in Google Colab. To download the dataset, add your **own** Kaggle API key (Kaggle → Settings → Create New Token) when the notebook asks you to upload `kaggle.json`.
