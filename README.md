# 🏥 Federated Learning for Diabetes Risk Prediction

## 📌 Project Overview
This project implements a **privacy-preserving federated learning pipeline** to predict diabetes risk using decentralized healthcare data.  
Instead of centralizing sensitive patient records, models are trained **locally across multiple simulated clients** and aggregated using federated learning techniques.

The project compares **centralized vs. federated Random Forest models** on prediction accuracy, training efficiency, and statistical significance — demonstrating how federated learning can achieve competitive performance **without sharing raw patient data**.

This work was completed as a **graduate-level group project** and is intended as a **portfolio demonstration of federated learning concepts applied to real-world healthcare data**.

---

## 🎯 Objectives
- Implement an end-to-end federated learning pipeline for diabetes risk prediction  
- Train local models on decentralized client data without sharing raw records  
- Compare federated learning performance with centralized training  
- Evaluate accuracy, training time, and statistical significance  
- Demonstrate privacy-preserving machine learning for healthcare applications  

---

## 🛠️ Dataset
- **Source:** CDC BRFSS 2015 Diabetes Health Indicators  
- **Target Variable:**  
  - No Diabetes (84%)  
  - Prediabetes (2%)  
  - Diabetes (14%)  
- **Features:**  
  - Demographics, BMI, mental & physical health indicators  
  - Lifestyle and comorbidity features  
- **Feature Engineering:**  
  - BMI categories  
  - Aggregated unhealthy days  
  - Healthy lifestyle indicator  

---

## 🧠 Methodology

### 1. Data Preprocessing
- Stratified 70/30 train-test split  
- Standardization of numerical features  
- One-hot encoding of categorical variables  
- Local **SMOTE oversampling** applied at each client to handle class imbalance  

---

### 2. Federated Learning Setup
- **Framework:** Flower (FL)  
- **Clients:** 5 simulated clients  
- **Data Split:** Dirichlet-based non-IID distribution  
- **Model:** Random Forest (100 trees)  
- **Aggregation Algorithm:** FedAvg  
- **Training:**  
  - Local training per client  
  - 3 communication rounds  
  - 1 local epoch per round  

---

### 3. Centralized vs Federated Comparison
- Centralized Random Forest trained on full dataset  
- Federated Random Forest trained via aggregated client updates  
- Performance compared using:
  - Accuracy  
  - Training time  
  - Welch’s t-test for statistical significance  

---

## 📊 Results
- Federated Random Forest slightly outperformed centralized training  
- **Accuracy:**  
  - Centralized: ~84.12%  
  - Federated: ~84.28%  
- **Training Time:**  
  - Centralized: ~80 seconds  
  - Average per-client federated training: ~6 seconds  
- **Statistical Testing:**  
  - Welch’s t-test p-value < 0.05  
  - Performance difference statistically significant  

These results demonstrate that federated learning can deliver **competitive or improved accuracy while significantly reducing local training time** and preserving data privacy.

---

## ⚠️ Challenges & Limitations
- Non-IID data distributions across clients impact convergence  
- Communication overhead not fully modeled in runtime evaluation  
- Limited number of simulated clients compared to real-world deployments  

---

## 🚀 Future Work
- Scale experiments to a larger number of clients  
- Explore alternative aggregation strategies (FedOpt, FedProx)  
- Integrate model update compression for communication efficiency  
- Extend experiments to deep learning models  

