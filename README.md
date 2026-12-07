# 🌸 Flower Classification Using Deep Learning (ResNet50)

## 📌 Project Overview

This project implements a deep learning-based Flower Classification system using **Transfer Learning with ResNet50**.

The model classifies flower images into five different categories. It uses a pre-trained ResNet50 model (trained on ImageNet) as a feature extractor and adds custom dense layers to perform flower classification.

The project also supports image prediction through uploaded images and webcam-based detection.

## 🎯 Objectives

- Classify flower images into five categories.
- Apply Transfer Learning using ResNet50.
- Improve model generalization through Image Augmentation.
- Train and evaluate the classification model.
- Predict flower categories from uploaded images.

## 🌺 Flower Categories

The model identifies the following five flower types:

1. Sunflower
2. Lilly
3. Orchid
4. Tulip
5. Lotus

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- OpenCV
- Matplotlib
- KaggleHub
- Google Colab

## 📂 Dataset

**Dataset Name:** 5 Flower Types Classification Dataset

**Source:** Kaggle

Dataset Link: https://www.kaggle.com/datasets/kausthubkannan/5-flower-types-classification-dataset

The dataset contains five flower categories, with 1,100 images per category.

| Dataset | Images |
|---|---:|
| Training | 4,500 |
| Validation | 1,000 |
| Total | 5,500 |

The dataset is divided into:
- 90% Training Data
- 10% Validation Data

## ⚙️ Project Workflow

1. **Dataset Collection:** Download the flower dataset using KaggleHub.
2. **Data Exploration:** Load and visualize sample flower images.
3. **Data Augmentation:** Apply rotation, width and height shifting, zooming, shearing, and horizontal flipping.
4. **Data Preprocessing:** Resize images to 224 × 224 pixels and normalize pixel values.
5. **Model Building:** Load the pre-trained ResNet50 model with ImageNet weights.
6. **Transfer Learning:** Freeze the ResNet50 base model and add custom classification layers.
7. **Model Training:** Train the model using the Adam optimizer and categorical cross-entropy loss.
8. **Evaluation:** Analyze training and validation accuracy and loss.
9. **Prediction:** Classify flower images using uploaded images.

## 🧠 Model Architecture

The project uses ResNet50 as the base model.

**Architecture:**

- ResNet50 (Pre-trained on ImageNet)
- Global Average Pooling 2D
- Dense Layer (128 neurons, ReLU activation)
- Output Dense Layer (5 neurons, Softmax activation)

**Model Configuration:**

| Parameter | Value |
|---|---|
| Base Model | ResNet50 |
| Input Image Size | 224 × 224 |
| Batch Size | 32 |
| Epochs | 3 |
| Optimizer | Adam |
| Loss Function | Categorical Crossentropy |
| Output Activation | Softmax |

## 📊 Training Results

The model was trained for 3 epochs.

| Metric | Result |
|---|---:|
| Training Accuracy | 31.42% |
| Validation Accuracy | 40.40% |
| Validation Loss | 1.4740 |

*Note: These are the results recorded in the notebook. The model is an initial implementation and can be improved through additional training and fine-tuning.*

## 🔍 Prediction

The trained model supports:

- Uploading a flower image for classification.
- Predicting the flower category.
- Displaying the predicted category and confidence score.
- Webcam-based flower detection (when a compatible webcam environment is available).

## 🚀 Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/kavya-halady/Flower-Classification-Using-Deep-Learning-ResNet50-
```

### 2. Navigate to the Project

```bash
cd Flower-Classification-Using-Deep-Learning-ResNet50-
```

### 3. Install Dependencies

```bash
pip install tensorflow numpy matplotlib opencv-python kagglehub
```

### 4. Run the Notebook

Open `FlowerClassification.ipynb` using Jupyter Notebook or Google Colab.

### 5. Dataset Setup

The notebook downloads the dataset using KaggleHub. Configure Kaggle credentials if required.

### 6. Train and Predict

Run the notebook cells sequentially to preprocess the dataset, train the model, evaluate performance, and predict flower categories.

## 📁 Project Structure

```text
Flower-Classification/
│
├── FlowerClassification.ipynb
├── README.md
└── flower_classification_model.h5
```

*The trained model file should be added to the repository if you want to share it. It is generated after running the notebook.*

## 🔮 Future Improvements

- Increase the number of training epochs.
- Apply fine-tuning to the ResNet50 model.
- Improve classification accuracy.
- Experiment with other pre-trained CNN architectures.
- Deploy the model using a web application.

## 👩‍💻 Author

**Kavya Halady**

GitHub: https://github.com/kavya-halady

---

⭐ If you find this project useful, consider giving it a star!
