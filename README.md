# 🧠 Brain Tumor Classification using CNN

A deep learning project that classifies brain MRI scans into 4 categories using a Custom Convolutional Neural Network (CNN) built with TensorFlow and Keras.

---

## 📌 Project Overview

This project uses a CNN model trained on MRI brain scan images to detect and classify brain tumors. The model achieved **96.13% training accuracy** and **86.09% validation accuracy** after 10 epochs.

---

## 🗂️ Tumor Classes

| Class | Description |
|-------|-------------|
| `glioma_tumor` | A tumor that occurs in the brain and spinal cord |
| `meningioma_tumor` | A tumor that forms on membranes covering the brain |
| `no_tumor` | No tumor detected |
| `pituitary_tumor` | A tumor that forms in the pituitary gland |

---

## 📁 Folder Structure

```
Brain tumor/
├── Training/
│   ├── glioma_tumor/
│   ├── meningioma_tumor/
│   ├── no_tumor/
│   └── pituitary_tumor/
├── Testing/
├── Test image/         ← Put your test MRI images here
├── models/
│   └── brain_tumor_model.keras
└── V10.ipynb
```

---

## 🧰 Libraries Used

| Library | Purpose |
|---------|---------|
| `numpy` | Numerical computations |
| `pandas` | Data handling |
| `opencv (cv2)` | Image reading and resizing |
| `matplotlib` | Plotting accuracy/loss graphs |
| `scikit-learn` | Train/test split and shuffling |
| `tensorflow` | Deep learning framework |
| `keras` | Building the CNN model |

---

## 🧠 Model Architecture

```
Input Image (150 x 150 x 3)
        ↓
Conv2D (32 filters, ReLU)
Conv2D (64 filters, ReLU)
MaxPooling2D + Dropout (0.3)
        ↓
Conv2D (64 filters, ReLU)
Conv2D (64 filters, ReLU)
MaxPooling2D + Dropout (0.3)
        ↓
Conv2D (128 filters, ReLU)
Conv2D (128 filters, ReLU)
Conv2D (128 filters, ReLU)
MaxPooling2D + Dropout (0.3)
        ↓
Flatten
Dense (512 neurons, ReLU)
Dropout (0.3)
        ↓
Dense (4 neurons, Softmax) ← Output
```

---

## ⚙️ Setup & Installation

### 1. Clone or Download the project

### 2. Install required libraries
```bash
pip install numpy pandas opencv-python matplotlib scikit-learn tensorflow keras
```

### 3. Download the Dataset
- Dataset: [Brain Tumor Classification (MRI) on Kaggle](https://www.kaggle.com/datasets/sartajbhuvaji/brain-tumor-classification-mri)
- Extract and place inside your project folder as shown in the folder structure above

### 4. Update the dataset path in the notebook
```python
dataset_path = r"C:\Users\Shashi\Downloads\Brain tumor"
```

### 5. Run the notebook
Open `V10.ipynb` in VS Code and click **Run All**

---

## 📊 Training Results

| Epoch | Train Accuracy | Validation Accuracy |
|-------|---------------|-------------------|
| 1 | 47.19% | 63.48% |
| 3 | 74.35% | 77.39% |
| 5 | 86.54% | 84.35% |
| 7 | 92.84% | 90.43% |
| 10 | **96.13%** | **86.09%** |

> Total Training Time: ~6 minutes 46 seconds

---

## 🔍 How Prediction Works

1. Place test MRI images in the `Test image/` folder
2. Run the prediction cell in the notebook
3. The model will output the predicted class and confidence %

**Example Output:**
```
✅ gg (1).jpg → Predicted: glioma_tumor (99.99%)
```

---

## 💡 Future Improvements

- Use pretrained models like **VGG16**, **ResNet50**, or **MobileNetV2** for higher accuracy
- Increase epochs to 20+ for better validation accuracy
- Add a web interface using **Flask** or **Streamlit**
- Reduce overfitting with more data augmentation

---

## 👨‍💻 Author

**Shashi**
- Project: Brain Tumor Classification
- Tool: VS Code + Jupyter Notebook
- Language: Python 3.11.4
- Framework: TensorFlow / Keras

---

## 📜 License

This project is for educational purposes only. Not intended for real medical diagnosis.
