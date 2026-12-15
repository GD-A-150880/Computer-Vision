# Predict Age, Gender and Ethnicity from a Face Image

One CNN that looks at a cropped face photo and predicts three things at once: **age** (a number), **gender** and **ethnicity**.

## Dataset
[UTKFace](https://susanqq.github.io/UTKFace/) — over 20,000 aligned and cropped face images. Each file name contains the labels: `age_gender_race_date.jpg`.

## How it works
1. Reads the labels from each file name into a pandas DataFrame.
2. Explores the data (age distribution, counts by gender and ethnicity) with charts.
3. Keeps ages 10–64 and splits the data into training, validation and test sets.
4. Builds a **multi-output CNN**: shared convolutional layers, then three heads:
   - age → regression
   - gender → 2-class classification
   - ethnicity → 5-class classification
5. Trains with a data generator and plots accuracy and loss for each output.
6. Evaluates with classification reports (precision, recall, F1) and shows predictions on sample faces.

## What this shows
Multi-task learning: one network solving a regression problem and two classification problems at the same time.

## Tools
Python · Keras · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Google Colab

## Run it
Download UTKFace (link above) to your Google Drive, update the path in the notebook, and run `Age,_Gender,_ethinicity.ipynb` in Colab.
