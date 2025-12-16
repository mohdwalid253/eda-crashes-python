# 🚗 Car Crashes Dataset — Exploratory Data Analysis

## 📑 Table of Contents
- [🎯 Objective](#-objective)
- [📘 Project Description](#-project-description)
- [📊 Dashboard](#-dashboard)
- [💡 Observations and Key Insights](#-observations-and-key-insights)
  - [1. States with Highest and Lowest Crash Rates](#1-states-with-highest-and-lowest-crash-rates)
  - [2. Relationship Between Speeding and Total Crashes](#2-relationship-between-speeding-and-total-crashes)
  - [3. Insurance Coverage and Crash Rates](#3-insurance-coverage-and-crash-rates)
  - [4. Alcohol-Related Crashes and Total Crashes](#4-alcohol-related-crashes-and-total-crashes)
  - [5. Correlation Analysis and Outliers](#5-correlation-analysis-and-outliers)
- [✅ Key Insights Summary](#-key-insights-summary)
- [🚀 How to Use](#-how-to-use)
- [👨‍💻 Authors and Contact](#-authors-and-contact)

---

## 🎯 Objective
To analyze **U.S. state-level car crash statistics** and understand how factors such as **speeding, alcohol involvement, and insurance costs** relate to overall accident rates.

---

## 📘 Project Description
The **Car Crashes dataset** contains crash-related statistics for U.S. states.  
All crash-related values are measured **per billion miles driven**, making them comparable across states.

Key variables include:
- Total crash rate
- Speeding-related crashes
- Alcohol-related crashes
- Insurance premiums and losses

This EDA aims to identify risk factors, correlations, and outliers that explain variations in crash rates across states.

---

## 📊 Dashboard

| Plot | Description |
|------|--------------|
| ![carcrashes_top_bottom](images/carcrashes_top_bottom_states.png) | Top and bottom 5 states by crash rate |
| ![carcrashes_speeding_total](images/carcrashes_speeding_total.png) | Speeding vs total crashes |
| ![carcrashes_insurance_bubble](images/carcrashes_insurance_scatter.png) | Insurance premium vs crashes (bubble = alcohol) |
| ![carcrashes_corr_heatmap](images/carcrashes_corr_heatmap.png) | Correlation heatmap |

---

## 💡 Observations and Key Insights

### 1. States with Highest and Lowest Crash Rates
- **North Dakota, South Carolina, West Virginia, Arkansas, and Montana** show the **highest crash rates per billion miles**.
- **District of Columbia, Massachusetts, Minnesota, Washington, and Connecticut** record the **lowest crash rates**.
- High-crash states tend to be **rural**, with longer driving distances and higher speed exposure.

📊 **Insight:**  
Crash rates are influenced by driving environment and exposure rather than population size.

---

### 2. Relationship Between Speeding and Total Crashes
- A **moderate positive relationship** exists between speeding-related crashes and total crashes.
- States with higher speeding involvement tend to have higher overall crash rates.

📊 **Insight:**  
Speeding is a significant contributor to traffic accidents.

---

### 3. Insurance Coverage and Crash Rates
- States with **higher insurance premiums** often show **higher crash rates**.
- Insurance costs reflect underlying risk rather than directly preventing crashes.

📊 **Insight:**  
Insurance premiums act as a **risk indicator**, not a deterrent.

---

### 4. Alcohol-Related Crashes and Total Crashes
- Alcohol-related crash rates show a **strong positive correlation** with total crash rates.
- States with high alcohol involvement consistently appear among high-risk states.

📊 **Insight:**  
Alcohol impairment is one of the **strongest predictors** of traffic crashes.

---

### 5. Correlation Analysis and Outliers
- Strong correlations observed:
  - Total crashes ↔ Alcohol
  - Total crashes ↔ Speeding
- Some states stand out as **outliers**, combining high alcohol and speeding involvement.
- These outliers likely reflect **policy enforcement gaps, rural road exposure, or cultural driving behaviors**.

📊 **Insight:**  
Crash patterns are shaped by behavioral and policy-driven factors.

---

## ✅ Key Insights Summary

| Aspect | Insight |
|------|---------|
| **High-Risk States** | ND, SC, WV, AR, MT |
| **Low-Risk States** | DC, MA, MN, WA, CT |
| **Speeding** | Positively correlated with total crashes |
| **Alcohol** | Strongest contributor to crash rates |
| **Insurance Premiums** | Reflect crash risk rather than prevent it |
| **Outliers** | States with high alcohol & speeding involvement |

---
```
eda-crashes-python/
├── README.md
├── notebook/
│   └── EDA-car-crashes.ipynb
├── images/
│   ├── carcrashes_top_bottom_states.png
│   ├── carcrashes_speeding_total.png
│   ├── carcrashes_insurance_scatter.png
│   └── carcrashes_corr_heatmap.png
└── requirements.txt
```
---

## 🚀 How to Use
1. Clone this repository.  
2. Navigate to the `notebook/` folder.  
3. Open the `.ipynb` files using **Jupyter Notebook**.  
4. Explore the jupyter file for deeper analysis.  

---

## 👨‍💻 Author & Contact
**Author:** Mohd Walid Ansari  
**Email:** [walidmohd2532001@gmail.com](mailto:walidmohd2532001@gmail.com)  
**GitHub:** [mohdwalid253](https://github.com/mohdwalid253)   
**LinkedIn:** [Mohd Walid Ansari](https://www.linkedin.com/in/mohdwalidansari/)