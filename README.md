# 📱 Mobile Price Range Classification

A machine learning project that predicts the price range of mobile phones based on their technical specifications. Built as a university final project exploring statistical analysis, logistic regression, and random forest classification.

---

## 📂 Project Structure

```
├── data/
│   ├── train.csv          # Training dataset (2,000 samples)
│   ├── train.xls          # Training dataset (Excel format)
│   ├── test.csv           # Test dataset (1,000 samples)
│   └── test.xls           # Test dataset (Excel format)
├── final_project_statisticanalisys.ipynb   # EDA & statistical analysis
├── multi_logistic_Regression.ipynb         # Multinomial logistic regression model
├── Random_Forest_Classifier.ipynb          # Random forest classifier model
└── README.md
```

---

## 🎯 Problem Statement

Classify mobile phones into one of four price ranges (0–3, from low-cost to very high-end) based on hardware and connectivity features such as RAM, battery power, clock speed, and more.

| Label | Price Range |
|-------|-------------|
| 0     | Low cost    |
| 1     | Medium cost |
| 2     | High cost   |
| 3     | Very high cost |

---

## 📊 Dataset

**Source:** [Mobile Price Classification – Kaggle](https://www.kaggle.com/datasets/iabhishekofficial/mobile-price-classification)

- **Train set:** 2,000 samples, 20 features + 1 target (`price_range`)
- **Test set:** 1,000 samples, 20 features (no target label)

### Features

| Feature | Description |
|---|---|
| `battery_power` | Battery capacity (mAh) |
| `blue` | Bluetooth support (0/1) |
| `clock_speed` | Processor speed (GHz) |
| `dual_sim` | Dual SIM support (0/1) |
| `fc` | Front camera (MP) |
| `four_g` | 4G support (0/1) |
| `int_memory` | Internal memory (GB) |
| `m_dep` | Mobile depth (cm) |
| `mobile_wt` | Weight (g) |
| `n_cores` | Number of processor cores |
| `pc` | Primary camera (MP) |
| `px_height` / `px_width` | Screen resolution |
| `ram` | RAM (MB) |
| `sc_h` / `sc_w` | Screen height/width (cm) |
| `talk_time` | Battery talk time (hours) |
| `three_g` | 3G support (0/1) |
| `touch_screen` | Touchscreen (0/1) |
| `wifi` | Wi-Fi support (0/1) |

---

## 🔍 Notebooks

### 1. `final_project_statisticanalisys.ipynb` — Exploratory Data Analysis
- Dataset overview and summary statistics
- Boxplots of key features vs. price range (RAM, battery power, clock speed, etc.)
- Visual exploration of categorical features (4G, touchscreen, number of cores)

### 2. `multi_logistic_Regression.ipynb` — Multinomial Logistic Regression
- Feature selection: `battery_power`, `blue`, `clock_speed`, `dual_sim`, `fc`, `four_g`, `int_memory`, `m_dep`, `mobile_wt`, `ram`
- Feature scaling with `StandardScaler`
- Multinomial logistic regression (solver: `lbfgs`)
- Evaluation: accuracy, confusion matrix, classification report
- Coefficient analysis to identify most influential features

### 3. `Random_Forest_Classifier.ipynb` — Random Forest
- Full feature set minus dropped columns: `n_cores`, `pc`, `px_height`, `px_width`, `sc_h`, `sc_w`, `talk_time`, `three_g`, `touch_screen`, `wifi`
- 100-estimator Random Forest (`random_state=42`)
- Evaluation: accuracy, confusion matrix, classification report
- Feature importance ranking and visualization

---

## ⚙️ Setup & Usage

### Prerequisites

```bash
pip install pandas scikit-learn matplotlib seaborn kagglehub
```

### Running the notebooks

1. Clone the repo and place the dataset files in the `data/` folder (or download via `kagglehub` as shown in the notebook).
2. Open and run each notebook in order:
   - Start with `final_project_statisticanalisys.ipynb` for data exploration
   - Then run `multi_logistic_Regression.ipynb` or `Random_Forest_Classifier.ipynb` for modeling

> **Note:** The notebooks currently reference data files by relative path. Make sure `train.csv` / `train.xls` are in the same directory as the notebooks, or update the paths accordingly.

---

## 📈 Results

| Model | Features Used | Validation Accuracy |
|---|---|---|
| Multinomial Logistic Regression | 10 selected features | ~95% |
| Random Forest Classifier | 10 selected features | ~88% |

> Exact numbers depend on the train/validation split. RAM was identified as the single most predictive feature across both models.

---

## 🛠 Tech Stack

- **Python 3.11**
- **pandas** – data loading and manipulation
- **scikit-learn** – model training and evaluation
- **matplotlib / seaborn** – visualization
- **kagglehub** – dataset download

---

## 📄 License

This project is for educational purposes. The dataset is provided by [iabhishekofficial on Kaggle](https://www.kaggle.com/datasets/iabhishekofficial/mobile-price-classification).
