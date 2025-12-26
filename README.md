# 🛡️ FraudGuard: Anomaly Detection in Financial Transactions

[![Algorithm](https://img.shields.io/badge/Algorithm-Isolation%20Forest-red.svg)]()
[![Type](https://img.shields.io/badge/Type-Unsupervised%20Learning-blue.svg)]()
[![Domain](https://img.shields.io/badge/Domain-FinTech%20Security-green.svg)]()

## 📋 Executive Summary
This project explores **Outlier Detection Techniques** to identify fraudulent credit card transactions. Unlike traditional classification (which requires labeled "Fraud" data), we utilize **Unsupervised Learning** to detect anomalies based on deviation from normal patterns.

## 🔬 Techniques Explored
We conducted a comparative study of two major approaches:
1.  **Statistical Method (IQR):** Utilizing Interquartile Ranges to detect outliers in low-dimensional distributions.
2.  **Machine Learning (Isolation Forest):** A tree-based algorithm that explicitly isolates anomalies rather than profiling normal data points.

## 🧠 Mathematical Foundation
The project includes handwritten proofs and numerical examples of how outlier boundaries are calculated.
> 📄 **[View Mathematical Proofs (PDF)](docs/Mathematical_Proofs.pdf)**

## 📊 Key Findings
* **High-Dimensional Efficacy:** Isolation Forest outperformed IQR when dealing with complex, multi-feature transaction data.
* **Speed:** The logarithmic time complexity of Isolation Forest makes it suitable for real-time banking systems.

## 💻 Fraud Detection App
A Streamlit dashboard was developed to allow auditors to upload transaction batches and visualize anomalies in real-time.

```bash
# Run the detection system
streamlit run app.py
