# Face Recognition with OpenCV

Detects faces in images and turns each face into an embedding, the first stages of a face recognition system.

## How it works
1. **Detect faces** with OpenCV's deep learning face detector (a pre-trained SSD model, `res10_300x300_ssd`).
2. **Create face embeddings:** each detected face is turned into a list of numbers that describes it.
3. These embeddings are what a recogniser compares to tell people apart. Training that final classifier is the next step to add.

## Files
- `OpenCV_Face_Recognition.ipynb` — the notebook
- `opencv-face-recognition.zip` — face detector and embedding model files
- `Dataset.zip` — sample face images for training

## Tools
Python · OpenCV (DNN module) · NumPy · imutils

## Run it
Open the notebook in Google Colab, upload the two zip files, and run the cells in order. The notebook unzips them for you.
