# Marketing Campaign & Customer Analytics

**End-to-End Customer & Campaign Analytics — Python (Pandas, NumPy, Scikit-learn) + Power BI**

Simulasi workflow Marketing Analyst / CRM Analyst dari data mentah sampai rekomendasi bisnis: data cleaning, feature engineering, customer segmentation (RFM + K-Means clustering), campaign response prediction, customer prioritization framework, hingga interactive dashboard.

![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?logo=pandas&logoColor=white)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-Modeling-F7931E?logo=scikitlearn&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📋 Daftar Isi

- [Ringkasan](#-ringkasan)
- [Sumber Data](#-sumber-data)
- [Struktur Project](#-struktur-project)
- [Alur Pengerjaan](#-alur-pengerjaan)
- [Dashboard](#-dashboard)
- [Model Summary](#-model-summary)
- [Cara Menjalankan](#-cara-menjalankan)
- [Batasan Metodologi](#-batasan-metodologi)
- [Author](#-author)

---

## 🔍 Ringkasan

Dataset **Customer Personality Analysis** (2.240 baris) diolah lewat pipeline Python (cleaning → feature engineering → RFM scoring → K-Means clustering → Logistic Regression) hingga menjadi `Customer_Analytics.csv` yang bersih dan siap analisis. Dataset ini kemudian dibangun jadi 5 dashboard interaktif di Power BI, lengkap dengan insight bisnis di setiap halaman.

| Metrik | Nilai |
|---|---|
| Baris data awal → bersih | 2.240 → 2.212 |
| Overall campaign response rate | 15.05% |
| Model AUC-ROC (Response Prediction) | 0.843 |
| Jumlah cluster customer (data-driven) | 4 |
| Kontribusi spending dari Top 20% customer | 52.2% |
| Customer prioritas retensi (Critical Tier) | 573 |

---

## 📦 Sumber Data

**Dataset:** [Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis) (Kaggle)

---

## 🗂 Struktur Project

```text
.
├── README.md
├── docs/
│   ├── 01_workflow_pipeline_pengerjaan_proyek.md   # alur kerja end-to-end project
│   ├── 02_petunjuk_adaptasi_python.md              # penyesuaian ke Pandas/NumPy/Scikit-learn
│   ├── 03_data_dictionary.md                       # definisi seluruh kolom
│   ├── 04_kumpulan_perintah_python.md              # seluruh kode, berurutan, per tahap
│   ├── 05_model_documentation.md                   # detail model klasifikasi & clustering
│   ├── 06_business_insights_report.md              # laporan insight lengkap (Finding → Evidence → Action)
│   ├── 07_business_recommendations.md              # rekomendasi bisnis final & prioritization matrix
│   └── requirements.txt
├── file/
│   └── Customer_Analytics.csv            # dataset final, siap pakai di Power BI
└── screenshots/
    ├── 01_Executive_Overview.png
    ├── 02_Customer_Segmentation.png
    ├── 03_Campaign_Performance.png
    ├── 04_Customer_Behavior_and_Product.png
    └── 05_Business_Summary.png
```

---

## 🔄 Alur Pengerjaan

```text
Data Loading & Cleaning (Pandas, NumPy)
        ↓
Feature Engineering (Age/Income Group, Total Spending,
Deal Ratio, Product Preference, RFM Scoring & Segmentation)
        ↓
Classification Model (Logistic Regression — Response Prediction)
        ↓
Clustering (K-Means — Data-Driven Customer Segmentation)
        ↓
Value × Risk Framework & Priority Score
        ↓
Export Customer_Analytics.csv
        ↓
Power BI: Data Model → DAX Measures → Dashboard
        ↓
Business Insights & Recommendations
```

Detail kode lengkap: [`docs/04_kumpulan_perintah_python.md`](docs/04_kumpulan_perintah_python.md)

---

## 📊 Dashboard

Lima dashboard interaktif dibangun di Power BI, seluruhnya bersumber dari satu tabel flat `Customer_Analytics` (tanpa star schema — model disesuaikan dengan grain data 1 baris = 1 customer).

### 1. Executive Overview

KPI utama, spending by income group, campaign performance, dan distribusi RFM segment dalam satu pandangan.

![Executive Overview](screenshots/01_Executive_Overview.png)

### 2. Customer Segmentation — RFM & Cluster Analysis

Cross-analysis RFM Segment × Cluster mengungkap bahwa segmen "At Risk" sebenarnya terdiri dari dua sub-kelompok Income yang berbeda.

![Customer Segmentation](screenshots/02_Customer_Segmentation.png)

### 3. Campaign Performance

Perbandingan efektivitas Campaign 1–5, response rate by segment, dan profil Responder vs Non-Responder.

![Campaign Performance](screenshots/03_Campaign_Performance.png)

### 4. Customer Behavior & Product

Preferensi produk, sensitivitas terhadap deal, dan pola hubungan antara purchase frequency dan spending.

![Customer Behavior & Product](screenshots/04_Customer_Behavior_and_Product.png)

### 5. Business Summary

Ringkasan eksekutif, prioritas retensi, dan tiga rekomendasi utama berbasis seluruh temuan dashboard sebelumnya.

![Business Summary](screenshots/05_Business_Summary.png)

Rekomendasi bisnis lengkap: [`docs/07_business_recommendations.md`](docs/07_business_recommendations.md)

---

## 🤖 Model Summary

| Model | Tujuan | Metric Utama |
|---|---|---|
| Logistic Regression | Prediksi `Campaign_Response` | AUC-ROC **0.843**, Recall 0.69 |
| K-Means (k=4) | Segmentasi customer data-driven | Silhouette Score 0.268 |
| Priority Score | Ranking prioritas targeting campaign | Kombinasi Response Probability × Value × Risk |

Detail metodologi, fitur, dan limitasi tiap model: [`docs/05_model_documentation.md`](docs/05_model_documentation.md)

---

## ▶️ Cara Menjalankan

```bash
pip install -r docs/requirements.txt
python
```

```python
import pandas as pd
df = pd.read_csv("file/Customer_Analytics.csv")
```

Reproduksi seluruh pipeline analisis mengikuti urutan kode di [`docs/04_kumpulan_perintah_python.md`](docs/04_kumpulan_perintah_python.md), lalu import `Customer_Analytics.csv` ke Power BI untuk membangun ulang dashboard.

---

## ⚠️ Batasan Metodologi

- Seluruh insight bersifat **asosiatif**, bukan causal — dataset bukan data eksperimen dengan control group.
- Dataset tidak menyediakan metadata periode waktu campaign — `AcceptedCmp1`–`AcceptedCmp5` diperlakukan sebagai campaign independen, bukan urutan kronologis.
- Tidak ada perhitungan Campaign ROI, Customer Lifetime Value, atau Predictive Churn Modeling murni — dataset tidak menyediakan Campaign Cost, Incremental Revenue, Profit, atau label churn aktual.
- "Risk" pada framework segmentasi adalah proxy berbasis Recency (RFM-based), bukan prediksi churn yang tervalidasi.
- Priority Score adalah scoring framework berbasis asumsi bisnis (bobot setara antar komponen), bukan model prediktif objektif.

Detail lengkap: [`docs/06_business_insights_report.md`](docs/06_business_insights_report.md), bagian "Batasan & Catatan Metodologi".

---

## 👤 Author

**Ahmad Farid**

- 💻 GitHub: [github.com/ahmadfariden](https://github.com/ahmadfariden)
- 💼 LinkedIn: [linkedin.com/in/ahmadfariden](https://linkedin.com/in/ahmadfariden)

---

⭐ Kalau project ini bermanfaat, jangan lupa kasih star di repo ini.