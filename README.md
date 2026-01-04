# 🎮 Video Game Sales Forecasting & Market Insights

Predicting video game success by analyzing platform trends, user & critic reviews, genres, and historical global sales.  
This project explores **real-world commercial analytics**, using data science techniques to identify the key factors that drive strong game performance and forecast promising opportunities for 2017.

---

## ⭐ Project Summary

You work as an analyst for **Ice**, a global online video game retailer.  
Using historical sales data, platform lifecycles, review scores, ESRB ratings, and genre performance, the goal is to:

- Detect **patterns of successful games**
- Identify **high-potential gaming platforms**
- Understand **regional market behavior**
- Evaluate **the role of critic and user reviews**
- Validate insights using **statistical hypothesis testing**

Imagine it is **December 2016**, and your task is to plan 2017 advertising strategy based on available data.

---

## 📂 Dataset

File: `games.csv`

| Column | Description |
|--------|-------------|
| Name | Game title |
| Platform | Console or system |
| Year_of_Release | Release year |
| Genre | Game genre |
| NA_sales | North America sales (USD millions) |
| EU_sales | Europe sales (USD millions) |
| JP_sales | Japan sales (USD millions) |
| Other_sales | Other regions (USD millions) |
| Critic_Score | Professional critic rating (0–100) |
| User_Score | User rating (0–10) |
| Rating | ESRB age rating |

⚠️ Note: 2016 data may be incomplete  
⚠️ Some fields contain TBD or missing entries

---

## 🧹 Data Preparation & Cleaning

Performed the following:

✔ Standardized column names to lowercase  
✔ Converted data types appropriately  
✔ Addressed missing values with reasoned strategies  
✔ Handled ESRB `TBD` cases  
✔ Created new column:  
`total_sales = NA + EU + JP + Other`

Additionally documented:

- Why certain values were filled or left blank
- Possible causes of missing data
- How TBD values were processed

---

## 📊 Exploratory Data Analysis

Key analysis included:

### 📆 Release Trend Analysis
- Volume of games released yearly
- Identifying meaningful historical time windows
- Determining relevant time range to forecast 2017

### 🎮 Platform Performance
- Total and yearly sales trends by platform
- Identifying:
  - Leading platforms
  - Discontinued / declining platforms
  - New or rising platforms
- Estimating platform lifecycle duration

### 📦 Global Sales & Distributions
- Boxplots of global sales by platform
- Comparison of median and mean performance
- Analysis of outlier blockbuster titles

### ⭐ Impact of Reviews
- Correlation between:
  - Critic scores & sales
  - User scores & sales
- Scatter plots & correlation coefficients
- Comparison of platforms

### 🎭 Genre Performance
- Distribution of games by genre
- Identifying most profitable genres
- Exploring low-performing categories

---

## 🌍 Regional Market Profiles

Separate behavioral profiles were built for:

### 🇺🇸 North America  
### 🇪🇺 Europe  
### 🇯🇵 Japan  

For each region:

✔ Top 5 platforms  
✔ Top 5 genres  
✔ ESRB rating influence  
✔ Market differences & cultural tendencies

---

## 🧪 Hypothesis Testing

Two business questions were tested statistically:

1️⃣ **Platform Performance Hypothesis**
- H₀: Average user ratings of Xbox One and PC are equal  
- H₁: Average user ratings of Xbox One and PC differ

2️⃣ **Genre Performance Hypothesis**
- H₀: Average user ratings of Action and Sports games are equal  
- H₁: Average user ratings of Action and Sports games differ

📌 Included:
- Null vs Alternative hypothesis formulation
- Choice of statistical test
- Alpha threshold selection
- Justification of method
- Interpretation of results

---

## 🏁 Final Insights & Conclusions

The final report answers:

✔ Which platforms are most profitable going forward  
✔ Which platforms are shrinking or obsolete  
✔ Which regions buy what types of games  
✔ Whether critic & user reviews influence performance  
✔ Which game genres dominate sales  
✔ Confidence-backed statistical validation

📌 Together, these insights support **strategic 2017 marketing decisions**.

---

## 🗂 Project Structure

