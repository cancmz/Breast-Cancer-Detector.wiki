## Data Source

The dataset used in this project is the **Breast Cancer Wisconsin (Diagnostic) Dataset**, available from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic)).

It contains **569 samples** of breast tissue, each described by **30 numeric features** extracted from digitized images of fine needle aspirate (FNA) of a breast mass. The target label is either:

- **M = Malignant**
- **B = Benign**

---

## Feature Structure

Each of the following 10 morphological features is computed for each sample in **three forms**:
- `_mean`: Mean value over all cells
- `_se`: Standard error (variation)
- `_worst`: Largest mean values (mean of the three largest measurements)

This results in **30 total features**:

---

### 1. Radius  
Distance from center to points on the perimeter  
→ `radius_mean`, `radius_se`, `radius_worst`

### 2. Texture  
Standard deviation of gray-scale values in the image  
→ `texture_mean`, `texture_se`, `texture_worst`

### 3. Perimeter  
Length of the boundary around the nucleus  
→ `perimeter_mean`, `perimeter_se`, `perimeter_worst`

### 4. Area  
Total area inside the nucleus boundary  
→ `area_mean`, `area_se`, `area_worst`

### 5. Smoothness  
Local variation in radius lengths  
→ `smoothness_mean`, `smoothness_se`, `smoothness_worst`

### 6. Compactness  
Measure of perimeter² / area minus 1.0  
→ `compactness_mean`, `compactness_se`, `compactness_worst`

### 7. Concavity  
Severity of concave portions of the contour  
→ `concavity_mean`, `concavity_se`, `concavity_worst`

### 8. Concave Points  
Number of concave portions of the contour  
→ `concave points_mean`, `concave points_se`, `concave points_worst`

### 9. Symmetry  
How symmetrical the nucleus is  
→ `symmetry_mean`, `symmetry_se`, `symmetry_worst`

### 10. Fractal Dimension  
Roughness of the boundary  
→ `fractal_dimension_mean`, `fractal_dimension_se`, `fractal_dimension_worst`

---

## Preprocessing Steps

Before model training and inference, the following preprocessing operations were applied:

- **Label Encoding**: Diagnosis (`M` / `B`) → (`1` / `0`)
- **Feature Scaling**: StandardScaler was used to normalize all 30 features
- **Train/Test Split**: Dataset split into training and test sets (typically 80/20)

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

scaler = StandardScaler()
X_train = scaler.fit_transform(X_train)
X_test = scaler.transform(X_test)
```
## Input Format for GUI
During inference, the model receives input from .txt files containing a single sample's 30 feature values as a comma-separated line. Each .txt file represents one patient and includes the features in the following order:

radius_mean, texture_mean, perimeter_mean, area_mean, smoothness_mean,
compactness_mean, concavity_mean, concave points_mean, symmetry_mean, fractal_dimension_mean,
radius_se, texture_se, ..., fractal_dimension_se,
radius_worst, ..., fractal_dimension_worst

Next: [Model →](./Model)