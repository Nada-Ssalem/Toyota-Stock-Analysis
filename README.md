# 📈 Toyota Stock Market Analysis

A data analysis and machine learning project that explores Toyota's hypothetical stock market data spanning over 45 years (1980–2026), with the goal of understanding price behavior and predicting future movements.

---

## 🗂️ Project Structure

```
Toyota in a hypothetical stock market/
│
├── Data/
│   └── Data.csv              # Historical stock data (11,552 trading days)
│
├── notebook.ipynb            # Main analysis notebook
├── requirements.txt          # Python dependencies
└── README.md                 # Project documentation
```

---

## 📊 Dataset Overview

| Column | Description |
|---|---|
| `Date` | Trading day date |
| `Open` | Opening price |
| `High` | Highest price of the day |
| `Low` | Lowest price of the day |
| `Close` | Closing price |
| `Volume` | Number of shares traded |
| `Return` | Daily return percentage |
| `Volatility_10` | 10-day rolling volatility |
| `Volatility_30` | 30-day rolling volatility |
| `RSI` | Relative Strength Index (0–100) |
| `MACD` | MACD indicator |
| `MACD_Signal` | MACD signal line |

- **Rows:** 11,552 trading days
- **Date range:** May 1980 – March 2026
- **Missing values:** None

---

## 🔍 Project Steps

### 1. Exploratory Data Analysis (EDA)
- Overview of data shape, types, and statistics
- Closing price trend over time
- Distribution of key features (Close, Volume, Return, RSI)
- Correlation matrix between all features
- Volatility analysis (10-day vs 30-day)
- Daily returns analysis

### 2. Technical Indicators Analysis
- **RSI** — identifying overbought (>70) and oversold (<30) zones
- **MACD** — spotting buy/sell signals through line crossovers

### 3. Machine Learning — Classification
Predicting whether tomorrow's price will go **up or down**.

- **Target:** `1` if next day's Close > today's Close, else `0`
- **Model:** Random Forest Classifier
- **Split:** 80% train / 20% test
- **Evaluation:** Accuracy, Precision, Recall, F1-Score

---

## ⚙️ Installation

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd "Toyota in a hypothetical stock market"

# 2. Create a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter Notebook
jupyter notebook notebook.ipynb
```

---

## 📦 Requirements

```
pandas==3.0.1
numpy==2.4.3
matplotlib==3.10.8
seaborn==0.13.2
scikit-learn==1.8.0
```

---

## 📌 Key Findings

- Toyota's stock price grew from ~$2 to ~$248 over 45 years
- Average daily return is approximately 0% with moderate volatility
- RSI and MACD are strong visual indicators for price trend reversals
- Random Forest Classifier shows promising accuracy in predicting price direction

---

## 🛠️ Tools & Libraries

| Tool | Purpose |
|---|---|
| `pandas` | Data loading and manipulation |
| `numpy` | Numerical computations |
| `matplotlib` | Data visualization |
| `seaborn` | Statistical plots |
| `scikit-learn` | Machine learning models |

---

## 👩‍💻 Author

Nada — Data Analytics Project