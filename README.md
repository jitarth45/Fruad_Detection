# 🕵️ Fraud Detection using MediaPipe Model Maker

A Machine Learning-based Image Classification project built using **TensorFlow** and **MediaPipe Model Maker**. This project trains a MobileNetV2 model to classify images into different fraud-related categories and exports the trained model in **TensorFlow Lite (.tflite)** and **MediaPipe Task (.task)** formats for deployment.

---

## 📌 Project Overview

This project performs image classification using MediaPipe Model Maker. The workflow includes:

- Loading image dataset from Google Drive
- Visualizing dataset samples
- Cleaning and validating images
- Splitting dataset into training, validation, and testing sets
- Training a MobileNetV2 image classification model
- Evaluating model performance
- Exporting the trained model
- Performing inference on new images

---

## 🚀 Features

- Image Classification using MediaPipe Model Maker
- Automatic dataset cleaning
- Invalid image detection and removal
- MobileNetV2 Transfer Learning
- TensorFlow Lite model export
- MediaPipe Task model generation
- Image prediction with confidence scores

---

## 🛠️ Technologies Used

- Python
- TensorFlow 2.x
- MediaPipe Model Maker
- MediaPipe Tasks
- OpenCV
- Pillow (PIL)
- Matplotlib
- Google Colab
- Google Drive

---

## 📂 Project Structure

```
Fraud-Detection/
│
├── Dataset/
│   ├── Class_1/
│   ├── Class_2/
│   └── ...
│
├── exported_model/
│   ├── model.tflite
│   └── model.task
│
├── Fraud_Detection.ipynb
├── README.md
└── requirements.txt
```

---

## 📦 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Fraud-Detection.git
```

Move into project directory

```bash
cd Fraud-Detection
```

Install required libraries

```bash
pip install tensorflow
pip install mediapipe
pip install mediapipe-model-maker
pip install opencv-python
pip install matplotlib
pip install pillow
```

---

## 📁 Dataset

Store your dataset in the following format:

```
Dataset/
│
├── Genuine/
│   ├── image1.jpg
│   ├── image2.jpg
│   └── ...
│
├── Fraud/
│   ├── image1.jpg
│   ├── image2.jpg
│   └── ...
```

Each folder name is treated as a class label.

---

## 🔍 Dataset Cleaning

The project automatically:

- Removes unsupported file formats
- Detects corrupted images
- Repairs images when possible
- Copies valid images into a clean dataset folder

---

## 🧠 Model Training

Model Used:

- MobileNetV2

Training Configuration:

- Transfer Learning
- 30 Epochs
- Automatic Validation
- TensorFlow Backend

Example:

```python
model = image_classifier.ImageClassifier.create(
    train_data=train_data,
    validation_data=validation_data,
    options=options
)
```

---

## 📊 Model Evaluation

After training, the model is evaluated using the test dataset.

Example:

```python
loss, accuracy = model.evaluate(test_data)

print("Loss:", loss)
print("Accuracy:", accuracy)
```

---

## 📤 Export Model

The trained model is exported into:

```
model.tflite
```

It is also converted into:

```
model.task
```

These files can be used in Android applications or MediaPipe solutions.

---

## 🖼️ Image Prediction

Example:

```python
result = classifier.classify(mp_image)

for category in result.classifications[0].categories:
    print(category.category_name, category.score)
```

Example Output

```
Label : Fraud
Confidence : 0.96

Label : Genuine
Confidence : 0.04
```

---

## 📈 Workflow

```
Dataset
     │
     ▼
Image Validation
     │
     ▼
Dataset Cleaning
     │
     ▼
Train / Validation / Test Split
     │
     ▼
MobileNetV2 Training
     │
     ▼
Model Evaluation
     │
     ▼
Export (.tflite)
     │
     ▼
Convert (.task)
     │
     ▼
Prediction
```

---

## 📸 Sample Prediction

Input Image

```
IMG_20241004_210833.jpg
```

Output

```
Label: Fraud
Confidence: 96%
```

---

## 📌 Future Improvements

- Increase dataset size
- Improve classification accuracy
- Build a web application
- Android integration
- Real-time camera detection
- Deploy using TensorFlow Lite

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push the branch
5. Create a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Jitarth Vaishnav**

GitHub: https://github.com/jitarth45/

LinkedIn: https://www.linkedin.com/in/jitarth-vaishnav-89613b281/

---

⭐ If you found this project helpful, please consider giving it a Star.
