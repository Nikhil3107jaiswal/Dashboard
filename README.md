# 📊 Student Lifestyle & Lockdown Impact Analysis Dashboard

## 📌 Project Overview

This project analyzes the impact of lockdown on students’ academic habits, lifestyle patterns, health, and social behavior using **Power BI**.

The dashboard provides insights into time utilization, online learning experience, health changes, social media usage, and emotional well-being during lockdown.

---

## 🎯 Business Objective

The objective of this project is to:

* Understand how students distributed their time during lockdown
* Analyze academic and lifestyle changes
* Identify health and weight trends
* Explore social media behavior
* Measure emotional connection with family
* Provide region-wise and age-wise insights

---

## 🗂 Dataset Description

The dataset contains survey responses with the following key fields:

* Age of Subject
* Region of Residence
* Time spent on Online Classes
* Time spent on Self Study
* Time spent on Fitness
* Time spent on Sleep
* Time spent on Social Media
* Time spent on TV
* Rating of Online Class Experience
* Change in Weight
* Health Issues During Lockdown
* Stress Busters
* Family Connection Indicator
* Most Missed Activities

---

## 🛠 Tools & Technologies Used

* **Power BI Desktop**
* DAX (Data Analysis Expressions)
* Data Modeling
* Interactive Dashboard Design

---

# 📈 Dashboard Sections

---

## 1️⃣ Dashboard Overview

**Visuals Used:**

* KPI Cards
* Bar Chart

**Metrics:**

* Average time spent on online classes
* Average self-study time
* Average fitness time
* Average rating of online class experience
* Most preferred social media platform

---

## 2️⃣ Age-wise Analysis

**Visuals Used:**

* Column Chart
* Clustered Column Chart
* Stacked Column Chart

**Insights Covered:**

* Age distribution
* Study time comparison by age group
* Health issues segmented by age

---

## 3️⃣ Geographical Insights

**Visuals Used:**

* Filled Map
* Bar Chart

**Metrics:**

* Region-wise average fitness time
* Region-wise average social media time
* Region-wise sleep patterns
* Region-wise rating of online class experience

---

## 4️⃣ Correlation Exploration

**Visuals Used:**

* Scatter Plots

**Analysis Performed:**

* Fitness vs Weight Change
* Sleep vs Health Issues

Purpose: To identify behavioral correlations affecting health.

---

## 5️⃣ Family Connection Analysis

**Visuals Used:**

* KPI Card
* Clustered Column Charts

**Metrics:**

* Percentage feeling more connected with family
* Region-wise comparison
* Age-wise comparison

---

## 6️⃣ Stress Busters Analysis

**Visuals Used:**

* Bar Chart
* Stacked Column Chart

**Insights:**

* Most common stress busters
* Popularity across different age groups

---

## 7️⃣ Time Utilization Overview

**Visual Used:**

* Stacked Column Chart

Shows the average distribution of time among:

* Online Classes
* Self Study
* Fitness
* Social Media
* TV

Helps understand lifestyle balance patterns.

---

## 8️⃣ Social Media Preferences

**Visuals Used:**

* Pie Chart / Bar Chart

Insights:

* Most preferred social media platform
* Average time spent per platform

---

## 9️⃣ Health & Lifestyle Changes

**Visuals Used:**

* Clustered Column Chart
* KPI Card

Insights:

* Meals per day vs weight change
* Proportion experiencing health issues

---

## 🔟 Most Missed Activities

**Visuals Used:**

* Bar Chart / Word Cloud

Analysis:

* Activities missed the most during lockdown
* Segmented by age group and region

---

# 📊 Key DAX Measures Used

Examples:

```DAX
Avg Online Class = AVERAGE('Table'[Time spent on Online Class])
Avg Self Study = AVERAGE('Table'[Time spent on self study])
Avg Fitness = AVERAGE('Table'[Time spent on fitness])
Avg Social Media = AVERAGE('Table'[Time spent on social media])
Avg TV = AVERAGE('Table'[Time spent on TV])
```

```DAX
% Connected =
DIVIDE(
    SUM('Table'[Connected Numeric]),
    COUNT('Table'[ID])
)
```

```DAX
% Health Issues =
DIVIDE(
    SUM('Table'[Health Issue Numeric]),
    COUNT('Table'[ID])
)
```

---

# 🎨 Dashboard Design Principles

* Clean and minimal layout
* Consistent color theme:

  * Blue → Academic
  * Green → Fitness
  * Purple → Social Media
  * Orange → Health
* Proper spacing and alignment
* Interactive slicers for:

  * Age Group
  * Region
  * Weight Change

---

# 📌 Key Insights (Sample)

* Social media usage was significantly higher than fitness time.
* Majority rated online learning experience as “Very Poor”.
* Many respondents reported weight changes during lockdown.
* Instagram emerged as the most preferred platform.
* A high percentage felt more connected with family.

---

# 🚀 How to Use

1. Download the `.pbix` file from this repository.
2. Open in Power BI Desktop.
3. Use slicers to filter by Age Group and Region.
4. Interact with charts for deeper insights.

---
