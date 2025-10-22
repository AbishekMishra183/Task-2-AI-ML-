
# 🧭 Titanic Dataset – Exploratory Data Analysis (EDA)

## 📘 Overview
This project performs **Exploratory Data Analysis (EDA)** on the famous **Titanic Dataset** to uncover hidden insights, relationships, and patterns among passengers’ demographics, socio-economic status, and survival outcomes.  
EDA helps understand the data’s structure, detect anomalies, visualize trends, and prepare the foundation for further modeling and predictive analysis.

---

## 🎯 Objectives
1. Understand the structure and quality of the Titanic dataset.  
2. Generate descriptive statistics for numerical and categorical variables.  
3. Visualize data distributions and detect outliers.  
4. Explore relationships between features and the survival variable.  
5. Derive insights to guide future feature engineering or predictive modeling.

---

## 📂 Dataset Information

**Dataset Name:** Titanic Dataset  
**Source:** [Kaggle – Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data)  
**File Used:** `train.csv`

### 🧾 Key Columns:
| Column | Description |
|--------|--------------|
| PassengerId | Unique ID for each passenger |
| Survived | Survival (0 = No, 1 = Yes) |
| Pclass | Passenger class (1 = Upper, 2 = Middle, 3 = Lower) |
| Name | Passenger name |
| Sex | Gender |
| Age | Passenger age |
| SibSp | Number of siblings/spouses aboard |
| Parch | Number of parents/children aboard |
| Ticket | Ticket number |
| Fare | Passenger fare |
| Cabin | Cabin number |
| Embarked | Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton) |

---

## 🧪 Steps Performed in the Analysis

### **1️⃣ Data Loading and Initial Exploration**
- Loaded the dataset using **pandas**.
- Displayed the first few rows using `head()`.
- Checked dataset dimensions and information using `info()` and `shape`.
- Identified missing values with `isnull().sum()`.

### **2️⃣ Summary Statistics**
- Calculated basic descriptive statistics (`mean`, `median`, `mode`, `std`, `min`, `max`).
- Reviewed summary using `describe()` to understand data spread and central tendency.
- Checked categorical distributions with `value_counts()`.

### **3️⃣ Data Cleaning**
- Handled missing values in **Age**, **Cabin**, and **Embarked** columns.
- Verified data types for each column.
- Checked for duplicate records (none found).

### **4️⃣ Univariate Analysis**
Explored individual features using:
- **Histograms** to visualize the distribution of numeric columns (Age, Fare, SibSp, Parch).  
- **Boxplots** to detect outliers in numerical variables.  
- Observed skewness (e.g., *Fare* is right-skewed).

### **5️⃣ Bivariate Analysis**
Explored relationships between survival and other features:
- **Countplots** of `Survived` vs `Sex` and `Pclass` → showed higher survival among females and upper-class passengers.  
- **Boxplots** of `Age` vs `Survived` to analyze the age effect.  
- **Bar plots** of `Embarked` vs `Survived` for embarkation trends.

### **6️⃣ Multivariate Analysis**
- Created a **pairplot** to visualize relationships among multiple numerical features.  
- Generated a **correlation heatmap** to identify linear relationships between numerical variables:
  - Found a strong negative correlation between `Pclass` and `Fare`.
  - Survival had moderate correlation with `Fare` and `Pclass`.

### **7️⃣ Outlier Detection**
- Boxplots helped identify outliers in **Fare** and **Age**.
- Observed a few extremely high fares, indicating first-class passengers.

### **8️⃣ Insights & Observations**
- Majority of passengers were from **3rd class**.  
- **Females** had a higher survival rate compared to males.  
- **Younger** and **upper-class** passengers were more likely to survive.  
- **Fare** showed a positive relationship with survival probability.  
- Missing values in **Cabin** could indicate non-first-class passengers.

---

## 📊 Visualizations Used
| Visualization Type | Purpose |
|--------------------|----------|
| Histogram | Understand distribution of numerical features |
| Boxplot | Identify outliers and compare groups |
| Countplot | Compare categorical distributions |
| Pairplot | Observe feature relationships |
| Heatmap | Show correlation between numerical features |

---

## 🧠 Key Learnings
- EDA helps reveal **patterns**, **anomalies**, and **relationships** that guide feature engineering.  
- Visualization plays a crucial role in interpreting the dataset intuitively.  
- Handling missing values and detecting outliers are essential preprocessing steps.  
- Correlation analysis helps in identifying **multicollinearity** issues before model training.

---

## 💬 Common EDA Interview Questions (Reference)
1. **What is the purpose of EDA?**  
   To understand data distribution, detect anomalies, and extract patterns before model building.  

2. **How do boxplots help in understanding data?**  
   They visualize spread, median, and outliers effectively.  

3. **What is correlation and why is it useful?**  
   It measures the strength of relationships between variables—helps in selecting features for modeling.  

4. **How do you detect skewness?**  
   Using histograms, skewness values, or boxplots.  

5. **What is multicollinearity?**  
   When independent variables are highly correlated, affecting model performance.  

6. **Tools used for EDA:**  
   Python, Pandas, NumPy, Matplotlib, Seaborn.  

7. **How can EDA uncover issues?**  
   For example, finding missing or misclassified data or unexpected trends.  

8. **Role of visualization in ML:**  
   Helps understand feature importance, distribution, and relationships that shape model accuracy.

---

## 🛠️ Tools & Libraries Used
- **Python 3**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**

---


---

## 📈 Conclusion
This Exploratory Data Analysis provided a comprehensive understanding of the **Titanic dataset**, revealing key insights about survival factors such as **gender**, **class**, and **fare**.  
These findings can be used for **feature engineering** and **predictive modeling** in future machine learning tasks.

---

## ✨ Future Work
- Apply machine learning models (e.g., Logistic Regression, Random Forest) for survival prediction.  
- Perform feature engineering (e.g., creating `FamilySize`, encoding categorical features).  
- Use advanced visualization tools like Plotly for interactive EDA.

---

**Author:** Abishek Mishra  
**Project:** Titanic Dataset – Exploratory Data Analysis (EDA)  
**Language:** Python  



