# 📊✨ **Household Statistical Analysis**

A complete statistical exploration of a synthetic household dataset using **Python**, including central tendency, dispersion, distribution study, and categorical comparisons.

---

# 🧩 **Part A — Theory & Definitions**

## 1️⃣ **Key Definitions (with dataset examples)**

### 🔢 **Types of Data**

* **Numerical Data:** Values that can be measured or calculated
  *Examples:*

  * `Household_Income` (₹)
  * `Age_of_Household_Head`
  * `Family_Size`
* **Categorical Data:** Labels or categories
  *Examples:*

  * `Education_Level` (Primary/Secondary/Graduate/Post-Grad)
  * `Urban_Rural` (Urban/Rural)
  * `Owns_House` (Yes/No)

---

### 📈 **Types of Statistics**

* **Descriptive Statistics:**
  Summarizes data using mean, median, mode, variance, etc.
  *Example:* Average household income.

* **Inferential Statistics:**
  Uses sample data to make predictions about a population.
  *Example:* Using 200 households to estimate city-wide income.

---

### 📝 **What is Descriptive Statistics?**

A method that helps understand the **basic features** of data using:

* Measures of central tendency
* Measures of variability
* Graphs (histograms, boxplots, distribution curves)

Descriptive statistics answers:
👉 *“What does my data look like?”*

---

## 2️⃣ **Differences**

### 📊 **Mean vs Median vs Mode**

* **Mean:** Average value
* **Median:** Middle value
* **Mode:** Most frequent value

### 📉 **Range vs Variance vs Standard Deviation**

* **Range:** Max − Min
* **Variance:** Spread of data around mean
* **Standard Deviation:** Root of variance (spread in original units)

---

## 3️⃣ **Important Statistical Concepts**

### 🔔 Gaussian (Normal) Distribution

Bell-shaped curve where mean = median = mode.

### 📈 Log-Normal Distribution

Right-skewed distribution commonly seen in income.

### 🎯 3-Sigma Rule (Empirical Rule)

* 68% data in ±1 SD
* 95% in ±2 SD
* 99.7% in ±3 SD

### 🔟 Percentiles

Shows value below which X% of the data falls.

### 🔷 Quartiles

Q1 = 25%, Q2 = 50%, Q3 = 75%.

### 🧰 Five Number Summary

Min, Q1, Median, Q3, Max.

### ↗️ Skewness

Measure of asymmetry (right-skewed for income).

### 🔥 Kurtosis

Measure of tail heaviness (high kurtosis = many outliers).

---

# 🧪 **Part B — Practical Analysis**

## 3️⃣ **Types of Data**

Categorical Columns:

* Household_ID
* Education_Level
* Owns_House
* Urban_Rural

Numerical Columns:

* Age_of_Household_Head
* Household_Income
* Family_Size

---

## 4️⃣ **Central Tendency**

**Calculated:**

* Mean Income
* Median Income
* Mode Income
* Mean Age
* Median Age
* Mode Age

### 📝 Interpretation

Income is **right-skewed**, with the mean higher than the median.
Age is nearly **symmetrical**, as mean ≈ median.

---

## 5️⃣ **Measures of Dispersion**

**Calculated:**

* Range
* Variance
* Standard Deviation
* Q1, Q3
* IQR

### 📝 Interpretation

Income has **very high spread** (large SD & range).
IQR is wide → income inequality exists in dataset.

---

## 6️⃣ **Distribution Analysis**

Included:

* Histogram of Household Income
* KDE curve
* Fitted Gaussian curve
* Skewness
* Kurtosis

### 📝 Interpretation

Income shows:

* **Right-skewness**
* **Heavy tails** (positive kurtosis)
* Does **not** follow a perfect normal distribution.

---

# 🎨 **Part C — Visualizations**

Below are the charts added to this project.

---

## 🟦 **1. Income Distribution with Normal Curve (Histogram + Gaussian)**
<img width="582" height="455" alt="image" src="https://github.com/user-attachments/assets/77ad6415-3899-4686-8559-42a0c94d5051" />


**Interpretation:**
Right-skewed distribution, with a Gaussian curve that doesn’t fully match, showing income is not normally distributed.

---

## 🎓 **2. Income by Education Level (Boxplot)**
<img width="598" height="455" alt="image" src="https://github.com/user-attachments/assets/612a2470-92f1-4764-a395-719eb6eb44dd" />


**Interpretation:**
Higher education levels show a tendency toward higher income and greater spread.

---

## 🏙️🌾 **3. Income: Urban vs Rural (Boxplot)**
<img width="598" height="455" alt="image" src="https://github.com/user-attachments/assets/74c1dc9c-ec20-4285-8e4c-e1cfa919519e" />


**Interpretation:**
Urban incomes are higher with wider variation; rural incomes are lower and more compact.

---

## 🟪 **4. Income Distribution: Urban vs Rural (Histogram + KDE)**
<img width="591" height="455" alt="image" src="https://github.com/user-attachments/assets/2555f06e-2743-4ba7-a728-423b6b3de042" />


**Interpretation:**
Urban histogram shifts right, confirming higher earning households.

---

## 👨‍👩‍👧‍👦 **5. Family Size by Education Level (Boxplot)**
<img width="554" height="455" alt="image" src="https://github.com/user-attachments/assets/9ccc4497-1d25-480f-9904-aa600e717f23" />


**Interpretation:**
Family size remains almost consistent across education levels — median ≈ 4 everywhere.

---

## 🔵 **6. Age vs Income (Scatter Plot)**
<img width="598" height="455" alt="image" src="https://github.com/user-attachments/assets/2d6c4c43-74ca-4c3e-879d-198b40d6aa01" />


**Interpretation:**
No strict linear pattern, but incomes cluster in middle-aged households (35–55).

---

# 🎉 **End of Project**

