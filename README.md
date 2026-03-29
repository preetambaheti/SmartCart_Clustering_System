# 🛒 SmartCart – Intelligent Customer Segmentation System

An advanced **AI-powered customer segmentation system** that leverages **unsupervised machine learning** to uncover hidden patterns in customer behavior and enable **data-driven, personalized marketing strategies**.

---

## 📌 Problem Statement

SmartCart is a rapidly growing e-commerce platform serving customers across multiple countries. Despite having rich customer data, the platform currently applies **generic marketing strategies** to all users.

This results in:

* ❌ Inefficient marketing campaigns
* ❌ Poor customer targeting
* ❌ Missed high-value customer retention opportunities
* ❌ Delayed identification of churn-prone users

---

## 🎯 Objective

To build an **Intelligent Customer Segmentation System** that:

* Groups customers into meaningful clusters
* Identifies high-value, low-value, and churn-risk users
* Enables personalized marketing strategies
* Supports data-driven business decision-making

---

## 🧠 Solution Overview

This project uses **K-Means Clustering** combined with strong **feature engineering** and **dimensionality reduction (PCA)** to segment customers effectively.

The system analyzes:

* 💰 Spending patterns
* 🛍️ Purchase behavior
* 🌐 Website engagement
* 📊 Customer activity

---

## ⚙️ Tech Stack

* 🐍 Python
* 📊 Pandas, NumPy
* 🤖 Scikit-learn
* 📉 Matplotlib, Seaborn
* 📓 Jupyter Notebook

---

## 🔧 Feature Engineering

To improve clustering performance, raw features were transformed into meaningful attributes:

* **Age** = Current Year − Year_Birth
* **Customer Tenure** = Days since enrollment
* **Total Spending** = Sum of all product categories
* **Total Children** = Kidhome + Teenhome
* **Education Grouping** = Simplified categories
* **Living Status** = Derived from marital status

> ⚠️ Note: Several raw features were replaced with engineered features to improve model performance and interpretability.

---

## 🔄 Data Preprocessing Pipeline

1. Data Cleaning
2. Feature Engineering
3. Categorical Encoding (One-Hot Encoding)
4. Feature Scaling (StandardScaler)

---

## 📉 Dimensionality Reduction

* **PCA (Principal Component Analysis)** applied
* Reduced features to **3 principal components**
* Helps in:

  * Reducing noise
  * Improving clustering performance
  * Enabling visualization

---

## 🤖 Clustering Approach

* **Algorithm Used:** K-Means Clustering

### 📌 Optimal Cluster Selection:

* Elbow Method (WCSS)
* Silhouette Score
* Knee Detection (KneeLocator)

---

## 📊 Dataset Description

* 📦 **2240 customers**
* 🧾 **22 original features**

### Includes:

* Demographics (Age, Income, Education)
* Spending across product categories
* Purchase frequency (web, store, catalog)
* Website visits
* Recency & complaint data

---

## 📈 Output & Results

The model segments customers into distinct clusters such as:

* 🟢 High-value loyal customers
* 🟡 Discount-driven buyers
* 🔵 Frequent visitors with low spending
* 🔴 Churn-risk customers

---

## 📊 Business Insights

* Identifies **high-value customers** for premium targeting
* Detects **low-engagement users** for reactivation campaigns
* Helps reduce churn through early identification
* Enables **personalized marketing strategies**

---

## 🚀 Installation & Setup

```bash
# Clone repository
git clone https://github.com/your-username/SmartCart-Clustering.git

# Navigate to project folder
cd SmartCart-Clustering

# Install dependencies
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook
```

---

## ⚠️ Dataset Note

The dataset is not included in this repository due to size and privacy constraints.

👉 Place your dataset inside the `/data` folder before running the project.

---

## 💡 Future Enhancements

* 🔥 Real-time customer segmentation
* 📊 Interactive dashboard (React + Charts)
* 🤖 Integration with recommendation systems
* ☁️ Deployment using cloud platforms

---

## 👨‍💻 Author

**Preetam Baheti**
AI/ML Engineer | Web Developer

---
