# Eye State Detection System
## Driver Drowsiness Detection using Deep Learning

A production-ready eye state detection system that classifies eye images as **Open** or **Closed** using Convolutional Neural Networks (CNN). This project is designed for academic submission and features a professional PyQt5 GUI interface.

---

## 🎯 Features

- **Deep Learning Model**: CNN architecture with Conv2D, BatchNormalization, and Dropout layers
- **Data Augmentation**: Automatic augmentation on training data (rotation, zoom, flip)
- **Professional GUI**: Modern dark-themed PyQt5 desktop application
- **Real-Time Webcam Detection**: Live drowsiness detection with visual alerts
- **Comprehensive Evaluation**: Confusion matrix, classification report, and accuracy metrics
- **Modular Code**: Clean, readable, and well-documented Python code
- **Production Ready**: Error handling, validation, and user-friendly interface

---

## 📁 Project Structure

```
eye_state_detection/
├── dataset/              # Dataset directory (user provides)
│   ├── train/
│   │   ├── open/         # Training images of open eyes
│   │   └── closed/       # Training images of closed eyes
│   ├── val/
│   │   ├── open/         # Validation images of open eyes
│   │   └── closed/       # Validation images of closed eyes
│   └── test/
│       ├── open/         # Test images of open eyes
│       └── closed/       # Test images of closed eyes
├── model/                # Trained model storage
│   └── eye_state_model.h5
├── main.py               # Application entry point
├── model.py              # CNN architecture and training
├── gui.py                # PyQt5 GUI implementation
├── realtime.py           # Real-time webcam detection
├── utils.py              # Preprocessing and prediction helpers
├── requirements.txt      # Python dependencies
└── README.md             # This file
```

---

## 🚀 Installation

### 1. Clone or Download the Project

```bash
cd eye_state_detection
```

### 2. Create Virtual Environment (Recommended)

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/Mac
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 📊 Dataset Preparation

1. **Download Dataset**: Use a Kaggle eye state dataset (e.g., "MRL Eye Dataset" or similar)

2. **Organize Dataset**: Ensure your dataset follows this exact structure:

```
dataset/
├── train/
│   ├── open/       # Open eye images
│   └── closed/     # Closed eye images
├── val/
│   ├── open/
│   └── closed/
└── test/
    ├── open/
    └── closed/
```

3. **Dataset Location**: Place the `dataset` folder in the project root directory

---

## 🎓 Usage

The application has four modes: **train**, **evaluate**, **gui**, and **webcam**.

### Mode 1: Train the Model

Train the CNN model on your dataset:

```bash
python main.py train
```

**Options:**
```bash
# Train with custom dataset path
python main.py train --dataset path/to/dataset

# Train with custom epochs
python main.py train --epochs 100
```

**What happens:**
- Validates dataset structure
- Creates data generators with augmentation
- Trains CNN model with EarlyStopping and ModelCheckpoint
- Saves best model to `model/eye_state_model.h5`
- Generates training history plots

**Expected Output:**
- Model saved as `model/eye_state_model.h5`
- Training plots saved as `model/training_history.png`

---

### Mode 2: Evaluate the Model

Evaluate model performance on test dataset:

```bash
python main.py evaluate
```

**What happens:**
- Loads trained model
- Evaluates on test dataset
- Displays test accuracy
- Shows confusion matrix
- Prints classification report (Precision, Recall, F1-score)

**Expected Output:**
- Test accuracy percentage
- Confusion matrix visualization saved as `model/confusion_matrix.png`
- Classification report in console

---

### Mode 3: Launch GUI

Run the desktop application:

```bash
python main.py gui
```

**GUI Features:**
- 📁 Upload eye images
- 🖼️ Image preview panel
- 🎯 Real-time prediction (Open/Closed)
- 📊 Confidence percentage
- 🎨 Color-coded status:
  - **Green** → Eye Open
  - **Red** → Eye Closed
- ⚠️ Error handling for invalid images

---

### Mode 4: Real-Time Webcam Detection

Run real-time drowsiness detection from webcam:

```bash
python main.py webcam
```

**What happens:**
- Captures live video from webcam
- Detects faces using Haar Cascade
- Detects eyes within face regions
- **Applies Non-Maximum Suppression (NMS)** to remove overlapping detections
- Runs CNN prediction on each eye
- **Uses Hysteresis Thresholding** for stable state transitions
- Tracks consecutive closed eye frames
- Triggers drowsiness alert after threshold

**Advanced Features:**
- **Hysteresis Thresholding**: Uses two thresholds (0.7 high, 0.3 low) to prevent rapid state flickering
  - Requires strong evidence (prediction < 0.3) to switch from OPEN to CLOSED
  - Requires strong evidence (prediction > 0.7) to switch from CLOSED to OPEN
- **Non-Maximum Suppression**: Removes overlapping eye detections using IoU threshold of 0.3

**Visual Features:**
- 🟢 Green boxes → Eyes Open
- 🔴 Red boxes → Eyes Closed
- ⚠️ **DROWSINESS ALERT** when eyes closed for 15+ frames
- Real-time confidence display
- Frame counter display
- Current state indicator (OPEN/CLOSED with hysteresis)

**Controls:**
- Press **'q'** to quit

**Camera Selection:**
```bash
# Use default camera (0)
python main.py webcam

# Use external camera (1)
python main.py webcam --camera 1
```

**Requirements:**
- Working webcam
- Trained model (run `python main.py train` first)

---

## 🧠 Model Architecture

```
Input: Grayscale Image (96x96x1)
    ↓
Conv2D(32) + BatchNorm + MaxPool
    ↓
Conv2D(64) + BatchNorm + MaxPool
    ↓
Conv2D(128) + BatchNorm + MaxPool
    ↓
Conv2D(256) + BatchNorm + MaxPool
    ↓
Flatten
    ↓
Dense(512) + Dropout(0.5)
    ↓
Dense(256) + Dropout(0.3)
    ↓
Dense(1, sigmoid) → Output: [0, 1]
```

**Training Configuration:**
- **Loss**: Binary Crossentropy
- **Optimizer**: Adam
- **Metrics**: Accuracy
- **Callbacks**: EarlyStopping (patience=10), ModelCheckpoint

---

## 📈 Data Augmentation

Applied **only** to training data:

- Horizontal flip
- Rotation: ±15 degrees
- Width/Height shift: 10%
- Zoom range: 10%

Validation and test data are **only normalized** (no augmentation).

---

## 🛠️ Troubleshooting

### Issue: Model not found

**Error**: `Model file not found: model/eye_state_model.h5`

**Solution**: Train the model first:
```bash
python main.py train
```

---

### Issue: Dataset structure incorrect

**Error**: `Missing required directories`

**Solution**: Ensure your dataset follows the exact structure:
```
dataset/
├── train/open/
├── train/closed/
├── val/open/
├── val/closed/
├── test/open/
└── test/closed/
```

---

### Issue: Import errors

**Error**: `ModuleNotFoundError: No module named 'tensorflow'`

**Solution**: Install dependencies:
```bash
pip install -r requirements.txt
```

---

## 📝 Code Quality

- ✅ Modular and reusable code
- ✅ Clear variable and function names
- ✅ Comprehensive docstrings
- ✅ Exception handling throughout
- ✅ No hard-coded paths
- ✅ Ready for academic submission

---

## 🎨 GUI Screenshots

The GUI features a modern dark theme with:
- Clean header and title
- Upload button with file dialog
- Image preview panel
- Color-coded prediction results
- Professional styling

---

## 📦 Dependencies

- `tensorflow>=2.10.0` - Deep learning framework
- `numpy>=1.23.0` - Numerical operations
- `opencv-python>=4.6.0` - Image processing
- `matplotlib>=3.5.0` - Plotting
- `seaborn>=0.11.0` - Visualization
- `scikit-learn>=1.1.0` - Metrics
- `PyQt5>=5.15.0` - GUI framework
- `Pillow>=9.0.0` - Image handling

---

## 🎯 Academic Use

This project is designed for academic submission with:
- Complete documentation
- Clean code structure
- Comprehensive evaluation
- Professional presentation
- Ready-to-run implementation

---

## 📧 Support

For issues or questions, please ensure:
1. Dataset is properly structured
2. Dependencies are installed
3. Model is trained before evaluation/GUI

---

## 🏆 Results

After training, you should achieve:
- **Training Accuracy**: ~95-99%
- **Validation Accuracy**: ~90-95%
- **Test Accuracy**: ~90-95%

Results may vary based on dataset quality and size.

---

**Made with ❤️ for Computer Vision and Deep Learning**
