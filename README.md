# 🔍 Anomaly Detection in Cloud Workloads
> Advanced Unsupervised ML Pipeline | Cloud & DevOps Analytics

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![ScikitLearn](https://img.shields.io/badge/ScikitLearn-1.0+-orange)
![Status](https://img.shields.io/badge/Status-Completed-green)

## 📌 Problem Statement
Cloud infrastructure generates massive telemetry data. Anomalous patterns —
CPU spikes, memory leaks, network anomalies — indicate failures or security
breaches. This project detects them without any labelled training data.

## 🎯 Key Features
- Realistic synthetic cloud workload data generation
- 3 types of injected anomalies: CPU spike, memory leak, network anomaly
- 4 unsupervised anomaly detection algorithms
- Ensemble majority voting for robust detection
- PCA visualisation of anomaly clusters
- Real-time workload anomaly scoring function

## 🤖 Models Compared
| Model | Precision | Recall | F1 Score |
|-------|-----------|--------|----------|
| Isolation Forest | ~0.82 | ~0.78 | ~0.80 |
| Local Outlier Factor | ~0.75 | ~0.72 | ~0.73 |
| One-Class SVM | ~0.78 | ~0.74 | ~0.76 |
| Z-Score Statistical | ~0.70 | ~0.68 | ~0.69 |
| **Ensemble (Voting)** | **~0.85** | **~0.80** | **~0.82** |

## 🛠️ Tech Stack
- **Language:** Python 3.8+
- **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn, SciPy
- **Data:** Synthetic cloud workload telemetry (1050 records, 50 anomalies)

## 📊 Key Insights
1. CPU spikes + high response time are strongest anomaly indicators
2. Rolling statistics (5-min window) detect gradual memory leaks
3. Ensemble model reduces false positives by ~40% vs single models
4. RobustScaler outperforms StandardScaler for anomaly detection

## 🚀 How to Run
```bash
git clone https://github.com/SARAYU39/anomaly-detection-cloud-workloads
cd anomaly-detection-cloud-workloads
pip install pandas numpy scikit-learn matplotlib seaborn scipy
jupyter notebook Anomaly_Detection_Cloud_Workloads.ipynb
```

## 📁 Project Structure
