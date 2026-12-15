# Computer Vision Projects

Deep learning and computer vision projects I built during my BS in Computer Science (Air University, Islamabad, 2018–2019). Each folder is a self-contained Jupyter notebook, written to run on Google Colab.

| Project | What it does | Tools | Result |
|---|---|---|---|
| [Classify Chest X-Ray Images (Pneumonia)](./Classify%20Chest%20X-Ray%20Images%20(Pneumonia)) | Detects pneumonia from chest X-ray images | Keras CNN, image augmentation | Medical image classification (normal vs pneumonia) |
| [Predict Age, Gender, Ethnicity](./Predict%20Age,%20Gender,%20Ethnicity%20with%20Cropped%20Face%20Image) | One model that predicts age, gender and ethnicity from a face photo | Keras multi-output CNN, UTKFace dataset | Multi-task learning with three outputs |
| [Face Recognition](./Face%20Recognition) | Detects faces and creates face embeddings for recognition | OpenCV DNN face detector, face embeddings | Face detection + embedding pipeline |
| [CNN: Classify Fashion Images](./CNN%20Classify%20Your%20Fashion%20Images) | Classifies clothing images into 10 categories, comparing CNN depths | Keras CNN, Fashion-MNIST | Up to **92.3% test accuracy** |
| [Train and Serve with TensorFlow Serving](./Classify%20Fashion%20images%20and%20Deploy%20with%20Tensorflow%20serve) | Trains an image classifier and serves it as a REST API | TensorFlow, TensorFlow Serving | **86.5% test accuracy**, model deployed behind an API |
| [Object Detection with VGG16](./Object%20Detection) | Recognises objects in any image with a pre-trained model | Keras VGG16 (ImageNet) | Transfer learning / pre-trained inference |

## Skills shown

- Convolutional neural networks (CNNs) for image classification
- Multi-output models (one network, several predictions)
- Transfer learning with pre-trained models (VGG16)
- Face detection and face embeddings with OpenCV
- Data augmentation, train/validation/test splits and evaluation (accuracy, precision, recall, F1)
- Serving a trained model as an API with TensorFlow Serving

## How to run

1. Open any notebook in [Google Colab](https://colab.research.google.com/) (File → Open notebook → GitHub, paste this repo URL).
2. Each project's README explains where to get its dataset.
3. Run the cells from top to bottom. A GPU runtime is recommended (Runtime → Change runtime type → GPU).

> These are university-era notebooks (Keras 2 / TensorFlow 1–2, Python 3.6). Some imports may need small updates to run on the latest versions.

## About me

**Muhammad Hisham Akram** — AI and automation developer.
More recent work: [AI Knowledge Base Chatbot (RAG)](https://github.com/GD-A-150880/ai-knowledge-base-chatbot) · [LinkedIn](https://www.linkedin.com/in/muhammad-hisham-akram-a33071188/) · [YouTube](https://www.youtube.com/@MuhammadHishamAkram)
