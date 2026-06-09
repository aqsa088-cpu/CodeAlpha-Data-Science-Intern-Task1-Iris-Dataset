# Iris Dataset – Exploratory Data Analysis
**CodeAlpha Internship | Task 1**

## 📌 Project Overview

This project performs an **Exploratory Data Analysis (EDA)** on the classic Iris dataset. The goal is to understand the structure, distribution, and relationships between the features of three Iris flower species using Python-based data visualization libraries.

---

## 📂 Dataset

- **Source:** `iris_dataset.zip` (contains `Iris.csv`)
- **Records:** 150 samples
- **Features:**
  | Column | Description |
  |---|---|
  | `Id` | Row identifier |
  | `SepalLengthCm` | Sepal length in centimeters |
  | `SepalWidthCm` | Sepal width in centimeters |
  | `PetalLengthCm` | Petal length in centimeters |
  | `PetalWidthCm` | Petal width in centimeters |
  | `Species` | Flower species (target label) |

- **Species:** `Iris-setosa`, `Iris-versicolor`, `Iris-virginica`

---

## 🛠️ Tech Stack

- **Python 3**
- **pandas** – Data loading and manipulation
- **matplotlib** – Plotting and visualization
- **seaborn** – Statistical data visualization

---

## 📊 Analysis Performed

### 1. Data Loading
- Unzipped the dataset and loaded it into a pandas DataFrame
- Inspected shape, column names, and first few rows

### 2. Pair Plot
- Visualized pairwise relationships between all numerical features
- Colored by `Species` to observe class separation

### 3. Histograms
- Plotted frequency distributions for each numerical feature
- Helped identify skewness and spread of data

### 4. Box Plots
- Created box plots for each feature grouped by `Species`
- Highlighted median, quartiles, and outliers per class

---

## 🚀 How to Run

1. **Clone or download** this repository
2. Place `iris_dataset.zip` in `/content/` (if using Google Colab) or update the path accordingly
3. Open `iris_dataset.ipynb` in Jupyter Notebook or Google Colab
4. Run all cells in order (`Runtime > Run all`)

### Dependencies

```bash
pip install pandas matplotlib seaborn
```

---

## 📁 Project Structure

```
├── iris_dataset.ipynb    # Main analysis notebook
├── iris_dataset.zip      # Raw dataset (zipped CSV)
└── README.md             # Project documentation
```

---

## 🔍 Key Insights

- **Iris-setosa** is clearly separable from the other two species based on petal dimensions
- **Petal length and petal width** are the most discriminative features
- **Iris-versicolor** and **Iris-virginica** show some overlap, especially in sepal measurements

---

## 👤 Author

**Aqsa Irfan**
CodeAlpha Internship | Task 1 – Exploratory Data Analysis on Iris Dataset
