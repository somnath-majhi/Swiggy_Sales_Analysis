# Swiggy Sales Analysis

A comprehensive **Exploratory Data Analysis (EDA)** project on Swiggy order data using Python.  
This project uncovers sales trends, customer behaviour, city/state-wise performance, and food category insights.

---

## Project Overview

| Field | Details |
|-------|---------|
| **Domain** | Food Delivery / E-Commerce |
| **Tech Stack** | Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly |
| **Data Source** | Swiggy Order Dataset (`swiggy_data.xlsx`) |
| **Type** | Exploratory Data Analysis (EDA) |

---

##  Key Performance Indicators (KPIs)

-  **Total Sales** — Overall revenue generated from all orders
-  **Average Rating** — Mean customer satisfaction score
-  **Average Order Value (AOV)** — Mean spend per order
-  **Total Orders** — Count of all orders placed
-  **Total Rating Count** — Cumulative number of reviews

---

##  Analysis Performed

### 1. Monthly Sales Trend
- Tracks revenue fluctuation across months
- Helps identify peak and off-season periods

### 2. Daily Sales Trend (Mon–Sun)
- Bar chart showing revenue by day of the week
- Reveals which days drive the highest orders

### 3. Veg vs Non-Veg Revenue Split
- Keyword-based categorization of dish names
- Donut pie chart showing revenue contribution by food type

### 4. State-wise Revenue Distribution
- Horizontal bar chart ranking states by total sales
- Identifies top-performing geographic regions

### 5. Quarterly Performance Summary
- Aggregates Total Sales, Average Rating, and Order Count by quarter
- Useful for business review meetings

### 6. Top 5 Cities by Sales
- Highlights the five cities generating maximum revenue
- Interactive Plotly bar chart

### 7. Weekly Revenue Trend
- Line chart showing week-by-week sales movement
- Identifies consistency or sudden spikes in demand

---

##  Project Structure

```
swiggy-sales-analysis/
│
├──  SWIGGY.ipynb          # Main analysis notebook
├──  swiggy_data.xlsx      # Raw dataset
├──  README.md             # Project documentation 
├──  requirements.txt      # Python dependencies
│
└──  outputs/              # Exported charts 
    ├── monthly_trend.png
    ├── daily_trend.png
    ├── veg_nonveg_pie.png
    ├── state_revenue.png
    ├── top5_cities.png
    └── weekly_trend.png
```

---

##  How to Run

### Step 1 — Clone or Download the Repository
```bash
git clone https://github.com/somnath-majhi/Swiggy_Sales_Analysis.git
cd Swiggy-Sales-Analysis
```

### Step 2 — Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 3 — Place the Dataset
Make sure `swiggy_data.xlsx` is in the **same folder** as the notebook.  
Then update this line in the notebook:
```python
# Change this line:
df = pd.read_excel("F:\\Data Folder\\S\\swiggy_data.xlsx")

# To this:
df = pd.read_excel("swiggy_data.xlsx")
```

### Step 4 — Launch the Notebook
```bash
jupyter notebook SWIGGY.ipynb
```

---

##  Requirements

See [`requirements.txt`](requirements.txt) for the full list of dependencies.

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading, cleaning, and aggregation |
| `numpy` | Numerical operations and array handling |
| `matplotlib` | Static charts and trend plots |
| `seaborn` | Statistical visualizations |
| `plotly` | Interactive charts (pie, bar, line) |
| `openpyxl` | Reading `.xlsx` Excel files |

---

##  Key Insights (Sample)

> *(Update these with your actual findings after running the notebook)*

- 📅 **[Month]** recorded the highest monthly revenue
- 🏙️ **[City]** leads as the top revenue-generating city
- 🍗 **Non-Veg** dishes contribute approximately **X%** of total revenue
- 📈 **Q[X]** was the strongest performing quarter overall
- 📆 **[Weekday]** sees the highest average daily orders

---


