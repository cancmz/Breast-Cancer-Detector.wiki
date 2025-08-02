# GUI Application

## Overview

The project includes a user-friendly GUI developed using **Tkinter**, which allows users to load a `.txt` file containing patient information and 30 clinical features. The application performs real-time inference using a PyTorch model and displays the prediction along with confidence and metadata (e.g., name, ID).

---

## Structure

- GUI developed with **Tkinter** (and optionally `tkinterDnD2` for drag-and-drop functionality)
- Loads `.txt` files containing:
  - Optional: patient name and ID (first 1-2 values)
  - Required: last 30 values as float-formatted features
- Model is loaded from a `.pth` file
- Feature scaling is handled using a `StandardScaler` saved as `scaler.pkl`

---

## Why `scaler.pkl` is Used

The neural network was trained on standardized inputs (zero mean, unit variance) to ensure numerical stability and faster convergence. To maintain consistency between training and inference, the same `StandardScaler` object must be used at runtime to transform incoming data. This scaler instance is saved as `scaler.pkl` using `joblib` and loaded by the GUI before passing data to the model.

Without this, the raw input features could significantly deviate from the distribution the model was trained on, leading to unreliable predictions.

---

## Key Features

- File upload with drag-and-drop support
- Multilingual interface (English and Turkish)
- Obfuscation of TC ID for privacy
- Visual display of diagnosis (color-coded)
- Error handling for malformed or incomplete input files

---

## Input File Format

Each file must contain **at least 30 comma-separated float values**. Optionally, the first 1-2 values can contain patient name and ID:

```
John Doe, 12345678901, 14.12, 23.02, ..., 0.08
```

If metadata is missing, the app defaults to "Not Found" for display.

---

## Components Used

- **model.pth**: Trained model weights (must match CancerNet architecture)
- **scaler.pkl**: Scikit-learn StandardScaler instance used for input normalization
- **icon.ico**: App icon (optional aesthetic element)

---

## Language Switching

- Button toggles between English and Turkish
- All strings are managed via a `translations` dictionary
- Prediction output, labels, and messages update accordingly

---

## GUI Behavior

- If model file is missing, shows warning and exits
- Upon file drop or selection, it:
  - Extracts 30 features
  - Loads scaler and transforms input
  - Runs model inference
  - Applies softmax to get confidence
  - Maps prediction to "Benign" / "Malignant" string
  - Displays name, masked TC ID, and result with color

---

## Dependencies

- `tkinter`
- `torch`
- `numpy`
- `sklearn`
- `joblib`
- `tkinterDnD2` (optional, for drag & drop)

---

Next: [Future Work →](./Future-Work)

