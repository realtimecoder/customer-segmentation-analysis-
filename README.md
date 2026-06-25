# Task 11: Customer Segmentation Analysis

## Overview
This project performs **Customer Segmentation** on Retail Customer Data using **RFM Analysis** and **K-Means Clustering**. The goal is to group customers into meaningful segments to enable targeted marketing strategies.

---

## Tools & Libraries
| Tool | Purpose |
|------|---------|
| Python 3.x | Core programming language |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Scikit-learn | K-Means clustering & preprocessing |
| Matplotlib | Plotting and visualization |
| Seaborn | Statistical graphics |

---

## Project Structure
```
Task11_CustomerSegmentation/
│
├── customer_segmentation.py   ← Main Python script (run this)
├── retail_customers.csv       ← Raw dataset (auto-generated)
├── elbow_plot.png             ← Optimal K selection chart
├── cluster_plot.png           ← Customer cluster visualization
├── segment_report.csv         ← Final labeled customer report
└── README.md                  ← Project documentation (this file)
```

---

## How to Run

### Step 1 – Install Dependencies
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Step 2 – Run the Script
```bash
python customer_segmentation.py
```

### Step 3 – Check Output Files
All output files will be saved in the same folder automatically.

---

## Methodology

### What is RFM Analysis?
RFM stands for:
- **R – Recency**: How recently did the customer make a purchase? (Lower = Better)
- **F – Frequency**: How often do they purchase? (Higher = Better)
- **M – Monetary**: How much money do they spend? (Higher = Better)

Each customer is scored from 1–4 on each dimension, giving a total RFM score.

### What is K-Means Clustering?
K-Means is an unsupervised machine learning algorithm that groups customers into **K clusters** based on similarity in their RFM values. We use the **Elbow Method** and **Silhouette Score** to find the best value of K.

> Best K selected: **K = 4**

---

## Customer Segments

| Segment | Description | Marketing Action |
|---------|-------------|-----------------|
| Champions | High spend, frequent, recent buyers | Reward with VIP loyalty programs & early access |
| Loyal Customers | Very frequent buyers, moderate spend | Upsell and cross-sell premium products |
| New / Potential | High spend but infrequent | Nurture with welcome offers & onboarding emails |
| At Risk | Low spend, infrequent, inactive | Win back with re-engagement campaigns & discounts |

---

## Output Files

| File | Description |
|------|-------------|
| `retail_customers.csv` | Raw dataset with 300 customers and RFM columns |
| `elbow_plot.png` | Chart showing Inertia and Silhouette Score vs K |
| `cluster_plot.png` | Scatter plots showing customer segments visually |
| `segment_report.csv` | Full dataset with Cluster ID and Segment Name assigned |

---

## Results Summary

- **Total Customers Analyzed**: 300
- **Number of Segments**: 4
- **Silhouette Score**: 0.307 *(higher = better-defined clusters)*

| Segment | Customers | Avg Days Since Purchase | Avg Purchases | Avg Spend |
|---------|-----------|------------------------|---------------|-----------|
| Champions | 81 | 100 days | 38.3 | $11,503 |
| Loyal Customers | 85 | 275 days | 44.4 | $4,945 |
| New / Potential | 63 | 252 days | 16.4 | $11,071 |
| At Risk | 71 | 128 days | 21.4 | $3,337 |

---

## Final Outcome
The intern is able to perform **targeted marketing analytics** by identifying which customers to reward, upsell, nurture, or re-engage — directly supporting business revenue and customer retention goals.

---

## Author
Intern Project – Task 11 | Customer Segmentation Analysis
