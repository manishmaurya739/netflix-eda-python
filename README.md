# Netflix Movies & TV Shows — Exploratory Data Analysis (EDA)

An end-to-end Exploratory Data Analysis (EDA) on the Netflix dataset using **Python, Pandas, NumPy, Matplotlib, and Seaborn** to uncover content trends, country-wise distribution, release patterns, and audience targeting.

## Project Workflow
- **Data Cleaning:** Handled missing values, dropped duplicates, parsed `date_added` to datetime, and standardized content ratings into **Adults**, **Teens**, and **Kids**.
- **Feature Engineering:** Extracted `day`, `month`, `year`, `month_name`, and weekday trends from release dates.
- **Unnesting / Splitting:** Expanded multi-value columns (`cast`, `genre`, `director`, `country`) for accurate counting and visualization.
- **Data Visualization:** Built comparative pie charts, count plots, histograms, and boxplots for Movies vs TV Shows.

## Key Insights & Findings
- **Content Mix:** Movies dominate Netflix's catalog compared to TV Shows.
- **Top Content-Producing Countries:** United States (3,596), India (1,038), and United Kingdom (772) lead the platform.
- **Growth Trend:** Movie additions peaked in **2019** (1,412 movies) before dipping slightly in 2020–2021.
- **Release Strategy:** Most Movies are added on **Fridays** (1,537 movies) to capture weekend viewership.
- **Target Audience:** Content is heavily skewed toward **Adults** and **Teens**, with a smaller share for **Kids**.

## Tools & Libraries Used
- **Python**
- **Pandas & NumPy** (Data Cleaning & Manipulation)
- **Matplotlib & Seaborn** (Data Visualization)
- **Google Colab**

## Files in this Repository
- `netflix_prjct (1).ipynb` — Complete Jupyter/Colab notebook with code, visualizations, and insights.
