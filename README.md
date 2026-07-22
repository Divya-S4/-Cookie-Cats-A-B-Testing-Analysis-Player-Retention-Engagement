# 🎮 Cookie Cats A/B Testing Analysis: Player Retention & Engagement

## 📌 Project Overview

This project analyzes the **Cookie Cats A/B Testing** dataset to evaluate whether moving the first game gate from **Level 30 (gate_30)** to **Level 40 (gate_40)** has an impact on player engagement and retention.

The project applies **Exploratory Data Analysis (EDA)** and **statistical hypothesis testing** to compare the two game versions and provide data-driven business recommendations.

---

## 🎯 Problem Statement

Cookie Cats is a popular mobile puzzle game where players progress through multiple levels. To improve player engagement, the game developers conducted an **A/B test** by changing the placement of the first gate.

Two versions of the game were tested:

- **gate_30 (Control Group):** First gate appears at Level 30.
- **gate_40 (Treatment Group):** First gate appears at Level 40.

The objective of this experiment is to determine whether moving the gate to a later level improves player retention and engagement.

---

## 💡 Proposed Solution

To evaluate the effectiveness of the experiment, the following analytical approach was followed:

- Performed data cleaning and preprocessing.
- Conducted Exploratory Data Analysis (EDA) to understand player behavior.
- Compared player engagement using total game rounds played.
- Analyzed 1-day and 7-day retention rates.
- Visualized player behavior using charts and statistical plots.
- Performed a Chi-Square Test of Independence to determine whether the observed differences between the two versions were statistically significant.
- Provided business insights and recommendations based on the statistical findings.

---

## 📂 Dataset Information

The dataset contains player-level information collected during the A/B experiment, including:

- User ID
- Game Version (`gate_30` / `gate_40`)
- Total Game Rounds Played
- 1-Day Retention
- 7-Day Retention

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

---

## 📊 Project Workflow

1. Data Loading
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Player Distribution Analysis
6. Game Rounds Analysis
7. 1-Day Retention Analysis
8. 7-Day Retention Analysis
9. Correlation Analysis
10. A/B Testing
11. Chi-Square Statistical Test
12. Business Insights
13. Business Recommendations
14. Conclusion

---

## 📈 Key Analysis Performed

### ✔ Data Cleaning
- Checked missing values
- Verified data types
- Removed inconsistencies (if any)

### ✔ Exploratory Data Analysis
- Player Distribution by Version
- Distribution of Game Rounds
- Average Game Rounds Comparison
- Box Plot Analysis
- 1-Day Retention Analysis
- 7-Day Retention Analysis
- Correlation Heatmap

### ✔ Statistical Analysis
- Formulated Null and Alternative Hypotheses
- Performed Chi-Square Test of Independence
- Compared p-value with the significance level (α = 0.05)
- Interpreted the statistical results

---

## 📌 Key Findings

- Player distribution between the two experimental groups was balanced.
- Player engagement patterns were similar across both versions.
- The analysis compared both short-term (1-day) and long-term (7-day) retention rates.
- Statistical testing indicated that the observed differences were **not statistically significant**.
- The experiment did not provide sufficient evidence to conclude that moving the first gate improved player retention.

---

## 💼 Business Recommendations

- Continue using the existing game version until stronger evidence supports a change.
- Perform additional A/B tests on other gameplay elements such as rewards, tutorials, or difficulty progression.
- Analyze additional player behavior metrics such as session duration, level completion, and churn rate.
- Use data-driven experimentation to validate future game design decisions.

---

## 🎯 Conclusion

This project demonstrates how **Exploratory Data Analysis (EDA)** and **statistical hypothesis testing** can be applied to evaluate product experiments.

The Chi-Square Test indicated that there is **no statistically significant difference** in player retention between the two game versions. Therefore, moving the first gate from Level 30 to Level 40 does not significantly improve player engagement based on the available data.

The project highlights the importance of using statistical evidence to support product decisions rather than relying solely on visual observations.

---

## 📁 Project Structure

```
Cookie_Cats_AB_Testing/
│
├── data/
│   └── cookie_cats.csv
│
├── notebook/
│   └── Cookie_Cats_AB_Testing_Analysis.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- A/B Testing
- Statistical Hypothesis Testing
- Chi-Square Test
- Business Intelligence
- Data Storytelling
- Python for Data Analysis

---

## 👩‍💻 Author

**Divya S**
