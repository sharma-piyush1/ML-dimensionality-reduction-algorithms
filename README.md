# Dimensionality Reduction in Machine Learning

This repository contains implementations of key dimensionality reduction techniques commonly used in data preprocessing and pattern recognition. These techniques help reduce the number of input features while preserving important information, improving both model performance and visualization.

---

## Techniques Covered

### 1. Principal Component Analysis (PCA)
- Extracts orthogonal components that maximize variance.
- Useful for visualization and noise reduction.

Files:
- `principal_component_analysis.ipynb`
- `principal_component_analysis.py`
- `Wine.csv`

---

### 2. Linear Discriminant Analysis (LDA)
- Supervised dimensionality reduction technique.
- Maximizes class separation for classification tasks.

Files:
- `linear_discriminant_analysis.ipynb`
- `linear_discriminant_analysis.py`
- `Wine.csv`

---

### 3. Kernel PCA
- Non-linear version of PCA using kernel trick.
- Useful for datasets where PCA fails due to linearity limitations.

Files:
- `kernel_pca.ipynb`
- `kernel_pca.py`
- `Wine.csv`

---

## Dataset

The `Wine.csv` dataset is used across all implementations.  
It contains chemical properties of wine samples and class labels.

---

## Requirements

Install dependencies:

```bash
pip install -r requirements.txt
```

Recommended libraries:

numpy

pandas

scikit-learn

matplotlib

seaborn

## How to Run
```bash
python principal_component_analysis.py
python linear_discriminant_analysis.py
python kernel_pca.py

```
Or open the .ipynb versions in Jupyter Notebook or VS Code.

## Folder Structure

```bash
📦 Dimensionality Reduction
 ┣ 📁 .vscode
 ┣ 📄 principal_component_analysis.ipynb
 ┣ 📄 principal_component_analysis.py
 ┣ 📄 linear_discriminant_analysis.ipynb
 ┣ 📄 linear_discriminant_analysis.py
 ┣ 📄 kernel_pca.ipynb
 ┣ 📄 kernel_pca.py
 ┗ 📄 Wine.csv

```

## License

MIT License

If you want, I can also create:

- `requirements.txt`
- badges (GitHub stars, Python version, notebook support)
- professional screenshots section

Would you like those added?
