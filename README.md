
💹 Revenue Target Feasibility Analyzer

A self-serve data analytics web app that helps **sales managers, business analysts, and small business owners** evaluate whether their revenue targets are realistic — using historical sales data and **Linear Regression forecasting**.

---

## 🎯 Problem Statement

Every quarter, businesses set revenue targets. However, most teams lack a quick and simple way to validate whether those targets are achievable based on their historical data — without relying on a data team or expensive BI tools.

This tool solves that problem by providing a **feasibility verdict in under 10 seconds**:

> 📂 Upload CSV → 📈 Get Forecast → ✅ Know if your target is realistic

---

## ✨ Features

* 📊 **Business KPIs**
  View Total Sales, Profit, Orders, Margin, and Average Order Value

* 🤖 **Revenue Forecasting**
  Predict future revenue using Linear Regression (up to 24 months)

* 🎯 **Feasibility Verdict**
  Get results as *Achievable*, *Challenging*, or *Unrealistic* with a score

* 📈 **Interactive Charts**
  Explore trends with hover-enabled visualizations (powered by Plotly)

* 🔎 **EDA Dashboard**
  Analyze:

  * Monthly Trends
  * Category & Region Performance
  * Top Products
  * Correlation Heatmap

* 📥 **PDF Report Export**
  Download a complete analysis report in one click

* 🔒 **100% Local Processing**
  Your data never leaves your machine

---

## 🛠️ Tech Stack

| Layer            | Technology                       |
| ---------------- | -------------------------------- |
| UI Framework     | Streamlit                        |
| Data Processing  | Pandas, NumPy                    |
| ML Model         | Scikit-learn (Linear Regression) |
| Visualization    | Matplotlib, Seaborn, Plotly      |
| PDF Generation   | fpdf2                            |
| Programming Lang | Python 3                         |

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/revenue-target-feasibility-analyzer.git
cd revenue-target-feasibility-analyzer
```

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 3️⃣ Run the Application

```bash
streamlit run app.py
```

### 4️⃣ Open in Browser

```
http://localhost:8501
```

---

## 📂 Expected Dataset Format

Upload a CSV file with the following columns:

| Column     | Description             |
| ---------- | ----------------------- |
| Order Date | Date of the order       |
| Sales      | Revenue from the order  |
| Profit     | Profit from the order   |
| Order ID   | Unique order identifier |
| Category   | Product category        |
| Region     | Sales region            |

📌 **Recommended Dataset:**
Superstore Sales Dataset (available on Kaggle)

---

## 📌 Use Case

This tool is ideal for:

* 📈 Sales planning
* 🎯 Target validation
* 📊 Business performance analysis
* 💡 Data-driven decision making


