# 🖋️ Handwritten Digits Classification (PCA) ✨
This project demonstrates handwritten digits classification using the Digits dataset from `scikit-learn`. It explores how Principal Component Analysis (PCA) can help in data visualization and dimensionality reduction while keeping classification accuracy high using a Random Forest Classifier.

---

## 📁 Folder Structure
Handwritten-Digits-Classification-(PCA)/
- Handwritten Digits Classification.ipynb   # Main Jupyter Notebook
- requirements.txt                          # Required Python packages
- README.md                                 # Project description

---

## 📝 Dataset
We use the `load_digits` dataset from `scikit-learn`:
* Samples: 1797 handwritten digits
* Features: 64 pixel intensities (8x8 images)
* Classes: 0–9 digits

---

## 🚀 Steps in the Project
1. Data Scaling: Standardize features using `StandardScaler`
2. PCA Visualization: Reduce features to 2 principal components and visualize digit clusters in 2D 📊
3. Random Forest Classification:
   * Without PCA: Train and evaluate on the full 64-dimensional dataset 🌟
   * With PCA: Reduce dimensions while retaining 95% of variance, then train and evaluate 📉
4. Performance Comparison: Compare accuracy with and without PCA 🎯

---

## 📊 Key Observations
* Accuracy without PCA: `0.972`
* Accuracy with PCA (95% variance): `0.967`

PCA significantly reduces feature dimensionality with almost no drop in accuracy.

---

## 🛠️ Requirements
- scikit-learn
- numpy
- matplotlib

---

## ⚡ How to Run
1. Clone the repository:
git clone https://github.com/abdullahq-mlworks/Handwritten-Digits-Classification--PCA-.git
2. Install dependencies:
pip install -r requirements.txt
3. Open `Handwritten Digits Classification.ipynb` in Jupyter Notebook and run all cells

---

## 🎨 Visualization
The 2D PCA plot shows **clear clustering** of different digit classes, helping to understand how digits are separated in feature space.

---