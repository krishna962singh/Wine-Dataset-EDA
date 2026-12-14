
# 🍷 Wine Quality - Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## 📌 Project Overview

This project focuses on performing **Exploratory Data Analysis (EDA)** on a Red Wine Quality dataset to uncover meaningful patterns, relationships, trends, and factors associated with wine quality.

Using Python and its data analytics libraries, I performed data cleaning, statistical analysis, univariate analysis, bivariate analysis, multivariate analysis, data visualization, and feature engineering to transform raw data into meaningful insights.

## 🎯 Project Objectives

- Understand the structure and characteristics of the dataset.
- Identify and handle missing values and duplicate records.
- Analyze the distribution of wine quality ratings.
- Explore relationships between physicochemical properties and wine quality.
- Identify features having the strongest correlation with wine quality.
- Categorize wines based on their quality ratings.
- Extract meaningful insights through statistical analysis and visualization.

## 📊 Dataset Overview

| Attribute | Description |
|---|---|
| Dataset | Red Wine Quality |
| Original Records | 1,599 |
| Original Columns | 12 |
| Missing Values | 0 |
| Duplicate Records Removed | 240 |
| Records After Cleaning | 1,359 |
| Quality Rating Range | 3–8 |
| File Format | CSV |

### Dataset Features

- Fixed Acidity
- Volatile Acidity
- Citric Acid
- Residual Sugar
- Chlorides
- Free Sulfur Dioxide
- Total Sulfur Dioxide
- Density
- pH
- Sulphates
- Alcohol
- Quality

## 🛠️ Tools & Technologies Used

| Tool / Library | Purpose |
|---|---|
| Python | Programming and data analysis |
| Pandas | Data cleaning, manipulation and exploration |
| NumPy | Numerical computing library |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Interactive development and analysis |

## 🔍 Project Workflow

### 1. Data Understanding

- Imported the CSV dataset using Pandas.
- Examined the dataset structure, dimensions and column names.
- Identified data types and unique values.
- Generated descriptive statistical summaries.

### 2. Data Cleaning

- Checked for missing and null values.
- Identified duplicate records.
- Removed 240 duplicate records.
- Prepared the cleaned dataset for further analysis.

### 3. Exploratory Data Analysis

Performed different types of analysis to discover patterns and relationships within the dataset.

#### Univariate Analysis

- Distribution of wine quality ratings.
- Frequency of alcohol content.
- Identification of the most and least common wine quality ratings.
- Percentage contribution of each quality rating.

#### Bivariate Analysis

- Relationship between alcohol content and wine quality.
- Relationship between alcohol content and pH.
- Comparison of alcohol distribution across quality ratings.
- Comparison of average alcohol content across quality categories.

#### Multivariate Analysis

- Correlation analysis of numerical features.
- Pairwise relationships between different variables.
- Analysis of alcohol content and pH across different quality ratings.

### 4. Feature Engineering

Created a new column named `quality_category` by categorizing wines based on their existing quality ratings.

| Category | Quality Rating |
|---|---|
| Low Quality | 3–4 |
| Medium Quality | 5–6 |
| High Quality | 7–8 |

This feature helped simplify the analysis and enabled effective category-based comparisons.

### 5. Data Visualization

Used Matplotlib and Seaborn to create multiple visualizations for identifying patterns, distributions and relationships.

- Correlation Heatmap
- Bar Plot
- Count Plot
- Pie Chart
- Pair Plot
- Box Plot
- Scatter Plot
- Categorical Plot

## 📈 Key Insights & Findings

- **81.8%** of wines belong to the medium-quality category.
- **13.5%** of wines belong to the high-quality category.
- **4.6%** of wines belong to the low-quality category.
- Quality rating **5** is the most common rating, representing approximately **42.5%** of the cleaned dataset.
- Quality rating **6** is the second most common rating, representing approximately **39.4%** of the dataset.
- Alcohol content has the strongest positive correlation with wine quality among the analyzed features, with a correlation coefficient of approximately **+0.48**.
- Volatile acidity has a negative correlation with wine quality of approximately **-0.40**.
- Sulphates and citric acid show positive correlations with wine quality.
- High-quality wines tend to have higher average alcohol content than medium- and low-quality wines.
- A total of **719 wines** have an above-average quality rating.
- The most frequently occurring alcohol content is **9.5%**.
- The distribution of quality ratings is imbalanced, with most wines concentrated around ratings 5 and 6.

## 📷 Visualization Preview

### Correlation Heatmap

<img width="1158" height="782" alt="96751f67-1aef-47f0-9791-2f762ed9cd2b" src="https://github.com/user-attachments/assets/a24d5252-b994-41e1-a0b8-37c39e00c49c" />

### Wine Quality Distribution

<img width="572" height="429" alt="6924298b-0fd5-423f-8410-16eae16269e5" src="https://github.com/user-attachments/assets/28385e23-2eb2-4dc1-aeaf-f4daef8bffbd" />

### Alcohol Content vs Wine Quality

<img width="507" height="490" alt="33038ea2-6a26-4459-9e79-1f206adabd72" src="https://github.com/user-attachments/assets/669cffb2-d197-4b4e-bf46-c01dc492070d" />


### Quality Category Distribution

<img width="581" height="433" alt="00651b23-d5de-44b4-9f61-7b90d9ae4757" src="https://github.com/user-attachments/assets/5bb80bd1-a243-4251-9ff9-c8db007ff577" />


### Average Alcohol Content by Quality Category

<img width="389" height="389" alt="6564e9b4-eb43-4876-a1c6-28b3f3fcfbda" src="https://github.com/user-attachments/assets/3cbf5495-ce8c-44a1-a7e3-c681fbe96193" />

## 🧠 Skills Demonstrated

- Data Cleaning and Preprocessing
- Data Manipulation
- Descriptive Statistical Analysis
- Exploratory Data Analysis (EDA)
- Univariate, Bivariate and Multivariate Analysis
- Correlation Analysis
- Feature Engineering
- Data Visualization
- Analytical Thinking
- Insight Generation
- Python Programming

## 📂 Repository Structure

    Wine-Quality-Exploratory-Data-Analysis/
    │
    ├── Wine_quality_EDA.ipynb
    ├── winequality-red.csv
    └── README.md

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

       pip install pandas numpy matplotlib seaborn jupyter

3. Open the Jupyter Notebook.
4. Make sure the CSV dataset is in the same directory as the notebook.
5. Run all the cells to reproduce the analysis and visualizations.

## 📝 Conclusion

This project demonstrates how Python and its data analytics libraries can be used to transform raw data into meaningful insights.

The analysis reveals that alcohol content, volatile acidity, sulphates and citric acid are associated with wine quality. These relationships provide valuable insights into the characteristics of higher-quality wines, although correlation does not establish causation.

Through this project, I strengthened my practical understanding of data cleaning, statistical analysis, exploratory data analysis, feature engineering and data visualization.

## 👨‍💻 Author

**Krishna Singh**

Aspiring Data Analyst | Python | SQL | Power BI | MS Excel

- GitHub: [Your GitHub Profile](https://github.com/krishna962singh)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/krishna-singh-437064284/)

---

⭐ If you find this project interesting, feel free to star this repository!
