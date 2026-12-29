# 📊 Retail Pulse | Interactive Sales KPI Dashboard

**Retail Pulse** is an interactive sales analytics and KPI dashboard built with **Python and Streamlit**. It helps users explore regional sales performance, track important business metrics, simulate revenue under different conditions, and review predictive model performance through a simple web interface.

> **Note:** This project uses synthetic sales data for demonstration and learning. Its results do not represent actual business performance.

## ✨ Features

### 📈 KPI Overview
- Explore sales totals by **quarter** and **region**.
- Track revenue, orders, and other sales indicators.
- Review **Average Order Value (AOV)**, calculated as `Revenue / Orders`.
- Compare revenue with advertising spend. This ratio includes all sales and **does not** measure incremental marketing impact.

### 🎛️ Interactive Sales Simulator
- Estimate daily regional revenue using advertising spend, discount percentage, region, and weekend status.
- Experiment with inputs to explore how the model's estimate changes.
- Compare weekday and weekend scenarios using the same budget.

### 🤖 Model Evaluation
- Inspect predictive model performance using a **chronological train/test split**.
- Training data: **1,220 rows**; test data: **240 rows**.
- Review **Mean Absolute Error (MAE)**, the average absolute prediction error in dollars.
- Review **R²**, a measure of predictive fit relative to a baseline predicting the test-set mean.

## 🛠️ Tech Stack

- **Python 3.11 or 3.12**
- **Streamlit** for the interactive web dashboard
- Additional dependencies are listed in `requirements.txt`.

## 📁 Important Files

| File | Purpose |
| --- | --- |
| `app.py` | Streamlit dashboard entry point |
| `sales.csv` | Included synthetic sales dataset |
| `generate.py` | Regenerates the synthetic dataset |
| `check.py` | Tests dashboard controls |
| `requirements.txt` | Python dependencies |

## 🚀 Getting Started

### 1. Download the project
Clone this repository or download it as a ZIP file, then open a terminal in the project folder.

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the environment

**Windows PowerShell:**
```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Launch the dashboard

```bash
python -m streamlit run app.py
```

Open the local URL displayed in your terminal to view Retail Pulse.

## 🧪 Testing and Data Generation

To test the dashboard controls:

```bash
python check.py
```

To recreate the sample dataset with a reproducible random seed:

```bash
python generate.py
```

The included `sales.csv` contains **365 days × 4 regions = 1,460 rows**. Each row records regional advertising spend (USD), discount percentage, orders, and revenue after discounts (USD). The generator uses **seed 42**.

## 📖 How to Use

1. **Overview:** Select a quarter and region to examine filtered sales KPIs.
2. **Sales Simulator:** Adjust ad spend, discount, region, and weekend status to compare estimated daily revenue.
3. **Model Evaluation:** Examine MAE and R² on the chronological test split.

**Important:** Changing overview filters does not retrain the model or change its evaluation results.

## 🎯 Project Objectives

- Make sales KPIs easier to explore through an interactive dashboard.
- Demonstrate filtering and interpretation of business metrics.
- Explore scenario-based revenue estimates.
- Present predictive model evaluation in an accessible format.

## ⚠️ Limitations

- The dataset is **synthetic**, not real-world business data.
- Simulator estimates are model outputs, not guaranteed future revenue.
- Revenue divided by ad spend is not a causal return-on-ad-spend estimate.
- Evaluation metrics describe performance on the included synthetic test data only.

## 👨‍💻 Author

**R.Satyajeet Devara**

---

⭐ If you find this project useful, consider starring the repository!
