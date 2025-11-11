# 📊 Traded Risk Model Monitoring  
**Self-Driven Practice Project**

This project simulates a traded risk environment to evaluate the accuracy and stability of risk factor models. It applies statistical techniques to detect anomalies, assess model performance, and generate actionable insights through Excel-based reporting and visual summaries.

---

## 🎯 Objectives

- Simulate synthetic risk factor data for a traded portfolio  
- Evaluate model accuracy using statistical metrics  
- Detect anomalies using variance analysis and threshold-based alerting  
- Generate Excel reports and visual dashboards for model performance tracking

---

## 🛠️ Tools & Technologies

| Category         | Tools Used                      |
|------------------|----------------------------------|
| Language         | Python 3.x                       |
| Data Handling    | Pandas, NumPy                    |
| Visualization    | Matplotlib, Seaborn              |
| Reporting        | openpyxl, xlsxwriter (Excel export) |
| Environment      | Jupyter Notebook / VS Code       |
| Version Control  | Git & GitHub                     |

---

## 📂 Project Structure

```
Traded_Risk_Model_Monitoring/
├── data/                    # Simulated input datasets
├── notebooks/               # Jupyter notebooks for analysis
├── reports/                 # Excel reports and visual summaries
├── scripts/                 # Python scripts for automation
├── README.md                # Project documentation
└── requirements.txt         # Python dependencies
```

---

## 🔍 Key Features

- 📈 Simulates daily risk factor values (e.g., interest rates, FX, credit spreads)  
- 📊 Compares predicted vs. actual values to assess model drift  
- ⚠️ Flags anomalies using variance thresholds and control limits  
- 📤 Exports results to Excel with conditional formatting and charts  
- 📉 Visualizes trends in model error, volatility, and alert frequency

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/Traded_Risk_Model_Monitoring.git
cd Traded_Risk_Model_Monitoring
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Analysis

Open the main notebook or script:

```bash
jupyter notebook notebooks/risk_model_monitoring.ipynb
```

---

## 📈 Sample Outputs

- Excel reports with:
  - Model error statistics
  - Variance thresholds
  - Alert flags
- Line plots showing predicted vs. actual values
- Heatmaps of anomaly frequency by risk factor

---

## 📌 Future Enhancements

- Integrate real-world market data (e.g., from Bloomberg or Quandl)  
- Add email alerting for flagged anomalies  
- Extend to Value-at-Risk (VaR) backtesting  
- Deploy as a Streamlit dashboard for interactive monitoring

---
