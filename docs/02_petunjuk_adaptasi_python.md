# Marketing Campaign Analytics — Addendum: Adaptasi ke Pandas, NumPy, Scikit-learn

Dokumen ini adalah **tambahan**, bukan pengganti, dari `petunjuk_pembuatan.md` (versi Excel + Power Query).
Semua prinsip di dokumen utama (Rename Map, larangan overclaim, larangan ROI langsung, Batasan Scope) **tetap berlaku penuh** di versi Python ini. Yang berubah hanya *tools eksekusi*, bukan filosofi analisis.

Tujuan dokumen ini: menunjukkan **apa saja yang perlu diubah/ditambah** dari struktur yang sudah ada supaya project bisa dibangun ulang (atau didampingi) pakai Pandas, NumPy, dan Scikit-learn — sambil tetap masuk akal untuk dataset ini (~2200 baris, tabular).

---

# 0. Yang Tidak Berubah

- Rename Map (Revenue → Customer Spending, dst) — tetap berlaku di kode, nama variabel, judul chart, dan narasi insight.
- Batasan Scope — CLV modeling, Predictive Churn Modeling murni, Campaign ROI langsung tetap **tidak dibuat**, kecuali diberi label eksplisit *Simulation/Assumption*.
- Definisi bisnis: Total Spending, Purchase Frequency, Deal Ratio, RFM, Age/Income Group — formula dan aturan bisnisnya **sama persis**, cuma dieksekusi pakai kode, bukan Power Query steps.
- Prinsip Accurate, Consistent, Refreshable, Traceable, Actionable, Responsible tetap jadi acuan.
- PyTorch tetap **tidak dipakai** — dataset terlalu kecil dan sederhana untuk deep learning, malah jadi red flag kalau dipaksakan.

---

# 1. Perubahan Arsitektur

## 1.1 Tools Layer (sebelumnya Excel-only)

| Layer | Excel Version | Python Version |
|---|---|---|
| Data Layer | Power Query | Pandas + NumPy |
| Aggregation Layer | Pivot Table | Pandas `groupby`, `pivot_table` |
| Modeling Layer *(baru)* | — | Scikit-learn |
| Presentation Layer | Dashboard Excel | Matplotlib/Seaborn (chart), atau tetap ekspor ke Excel untuk dashboard final |

## 1.2 Struktur Folder/Notebook Baru

Ganti struktur "Struktur Query Final" jadi struktur notebook/script:

```text
project/
├── data/
│   └── marketing_campaign.csv
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_eda_customer_campaign_product.ipynb
│   ├── 04_rfm_segmentation.ipynb
│   ├── 05_classification_response.ipynb      # scikit-learn
│   ├── 06_clustering_segmentation.ipynb       # scikit-learn
│   └── 07_insights_and_recommendations.ipynb
├── src/
│   ├── cleaning.py
│   ├── features.py
│   ├── rfm.py
│   └── modeling.py
├── outputs/
│   ├── fact_customer_clean.csv
│   ├── figures/
│   └── model_metrics.json
└── README.md
```

> Kalau tetap mau ada dashboard Excel di akhir, `fact_customer_clean.csv` hasil Python bisa jadi input Power Query/Pivot — jadi dua versi (Excel & Python) bisa saling melengkapi, bukan saling menggantikan.

---

# 2. Perubahan di 02_Data_Cleaning → Pandas

Semua checklist di `02_Data_Cleaning` tetap dipakai, cuma implementasinya pindah tools:

| Proses (tetap sama) | Power Query | Pandas |
|---|---|---|
| Missing Value Check | Transform > Missing Value | `df.isna().sum()` |
| Duplicate Check | Remove Duplicates | `df.duplicated(subset='ID').sum()` |
| Data Type Validation | Change Type | `df.astype(...)`, `pd.to_datetime()` |
| Business Rule Validation | Custom Column + Filter | Boolean masking, mis. `df[df['Income'] > 0]` |
| Zero-Variance Audit | Manual check kolom Z_CostContact/Z_Revenue | `df['Z_CostContact'].nunique() == 1` → drop |
| Outlier Validation | Conditional Column | IQR method pakai NumPy: `Q1, Q3 = np.percentile(df['Income'], [25,75])` |
| Cleaning Log | Manual sheet | `pd.DataFrame` log yang dicatat programatik tiap step (jangan skip — ini tetap wajib) |

**Tambahan wajib:** setiap step cleaning di Pandas harus tetap menghasilkan entry di **Cleaning Log** (Issue Found, Action Taken, Rows Affected) — jangan sampai versi Python jadi kurang terdokumentasi dibanding versi Excel.

---

# 3. Perubahan di 03_Helper_Table → Pandas/NumPy

Semua rule tetap sama, cuma cara hitungnya:

- **Age & Age Group** → `df['Age'] = 2025 - df['Year_Birth']`, lalu `pd.cut()` dengan bin sesuai rule (Gen Z/Millennial/Gen X/Boomer)
- **Income Group** → `np.percentile(df['Income'], [25,75])` untuk Q1/Q3, lalu `pd.cut()` atau `np.select()`
- **Total Spending** → `df[mnt_cols].sum(axis=1)`
- **Purchase Frequency** → `df[purchase_cols].sum(axis=1)`
- **Deal Ratio** → `np.where(df['Purchase Frequency']==0, 0, df['NumDealsPurchases']/df['Purchase Frequency'])`
- **Customer Tenure** *(opsional)* → `(reference_date - df['Dt_Customer']).dt.days`
- **Product Preference** → `df[product_cols].idxmax(axis=1)` (perhatikan tie-breaking dan zero-spending case, sama seperti catatan di dokumen utama)
- **RFM Scoring** → `pd.qcut()` untuk bikin quintile score 1–5 per dimensi (ingat: untuk Recency, urutan dibalik karena "semakin kecil semakin baik")
- **RFM Segment** → mapping kombinasi R/F/M score ke label segmen pakai `np.select()` atau dictionary mapping, rule-nya didokumentasikan sama seperti di RFM Documentation

**Catatan penting:** semua ini masih **rule-based / descriptive**, sama seperti versi Excel. Bagian ini BUKAN tempat scikit-learn masuk.

---

# 4. Bagian Baru: Statistical Validation (opsional tapi direkomendasikan)

Ini pakai NumPy/SciPy, bukan scikit-learn, tapi relevan buat menaikkan kedalaman analisis campaign & segmentasi:

- **Chi-square test** — apakah perbedaan Response Rate antar Age Group / Income Group / Education signifikan secara statistik, atau cuma variasi sampel
- **Correlation check** (`np.corrcoef` atau `scipy.stats.pearsonr`) — mis. Income vs Total Spending, Recency vs Response

Kalau bagian ini ditambahkan, insight yang dihasilkan harus tetap ditulis dengan bahasa *"perbedaan ini signifikan secara statistik (p < 0.05)"*, bukan otomatis jadi klaim causal.

---

# 5. Bagian Baru: Scikit-learn (2 Use Case Saja)

## 5.1 Classification — Prediksi `Response`

**Tujuan:** memprediksi kemungkinan seorang customer merespons campaign berikutnya, berdasarkan profil (Age, Income Group, Total Spending, RFM Score, Deal Ratio, dll).

Langkah:
1. Feature selection dari `Fact_Customer_Clean` (jangan masukkan `AcceptedCmp1-5` sebagai fitur kalau target-nya `Response` overall, supaya tidak data leakage — tentukan definisinya eksplisit)
2. Train/test split (`train_test_split`, stratify by `Response` karena kemungkinan imbalance)
3. Model: `LogisticRegression` (baseline, interpretable) dan/atau `RandomForestClassifier` (nonlinear)
4. Evaluasi: **Precision, Recall, F1, AUC-ROC** — bukan cuma Accuracy (karena `Response` biasanya imbalance)
5. Feature importance / koefisien → dijadikan insight bisnis ("faktor apa yang paling asosiatif dengan Response")

**Yang harus didokumentasikan (baru, ganti KPI Documentation jadi Model Documentation untuk bagian ini):**
- Model Name, Target Variable, Features Used
- Train/Test Split Ratio
- Evaluation Metrics
- Limitasi: sample size, potensi imbalance, dan **model ini prediktif secara statistik, bukan garansi perilaku individu customer**

## 5.2 Clustering — Customer Segmentation

**Tujuan:** membandingkan/memperkaya Age Group & Income Group rule-based dengan segmentasi berbasis data (data-driven).

Langkah:
1. Pilih fitur numerik yang relevan (Income, Total Spending, Recency, Purchase Frequency, Deal Ratio)
2. **Scaling wajib** (`StandardScaler`) sebelum K-Means — jangan skip, karena skala Income vs Frequency beda jauh
3. Tentukan jumlah cluster pakai Elbow Method atau Silhouette Score — jangan hard-code angka cluster
4. `KMeans` fit, lalu profiling tiap cluster (rata-rata Income, Spending, dll per cluster)
5. Bandingkan hasil cluster dengan RFM Segment yang sudah ada — apakah saling menguatkan atau memberi insight baru

**Catatan:** cluster ini melengkapi RFM Segment, bukan menggantikan. Kalau hasilnya cuma menduplikasi RFM Segment tanpa insight tambahan, cukup laporkan itu sebagai temuan ("clustering data-driven mengonfirmasi validitas RFM segmentation yang sudah dibuat") — jangan dipaksa dicari perbedaan yang tidak ada.

---

# 6. Yang TIDAK Boleh Ditambahkan (sama seperti dokumen utama, ditegaskan lagi untuk konteks Python)

- CLV modeling / regression buat prediksi customer lifetime value — tidak ada data cost/margin, hasil akan jadi angka tanpa dasar
- Predictive Churn Modeling murni — dataset tidak punya label churn aktual, `Response`/RFM cuma proxy
- Neural network / PyTorch — dataset terlalu kecil dan tabular sederhana, hasil tidak akan lebih baik dari Logistic Regression/Random Forest
- Time-series campaign modeling — `AcceptedCmp1-5` bukan urutan waktu berurutan
- Hyperparameter tuning ekstensif (GridSearch besar-besaran) — untuk project portfolio, model baseline yang well-documented lebih valuable daripada model rumit tanpa penjelasan bisnis

---

# 7. Perubahan di 10_Insights

Struktur Finding → Evidence → Business Meaning → Action **tetap dipakai**, tambahkan dua sub-bagian baru:

## Statistical Findings *(baru)*
- Hasil chi-square / correlation test yang signifikan, dengan p-value dicantumkan

## Model Findings *(baru)*
- Faktor paling asosiatif dengan Response (dari feature importance)
- Insight dari clustering (mis. "Cluster 2 = high income + low frequency → potensi cross-sell")

Bahasa tetap harus associative, bukan causal, meskipun sekarang didukung model statistik — model klasifikasi/clustering menunjukkan **pola dan asosiasi**, bukan **penyebab**.

---

# 8. Perubahan di Final Deliverables

Tambahkan ke daftar Final Deliverables:

9. Python Notebook/Script (cleaning → EDA → RFM → modeling → insight)
10. Model Documentation (target, features, metrics, limitasi)
11. Requirements file (`requirements.txt`: pandas, numpy, scikit-learn, matplotlib/seaborn, scipy)

---

# 9. Perubahan di Final Quality Check

Tambahkan section baru:

## Python/Modeling
- [ ] Tidak ada data leakage di feature classification
- [ ] Train/test split dilakukan sebelum evaluasi (bukan evaluasi di data training)
- [ ] Metrics yang dilaporkan sesuai karakteristik data (bukan cuma Accuracy kalau imbalance)
- [ ] Jumlah cluster ditentukan dengan metode terukur (Elbow/Silhouette), bukan asal pilih
- [ ] Semua insight dari model tetap memakai bahasa asosiatif, bukan causal
- [ ] Tidak ada CLV, predictive churn murni, atau PyTorch yang ditambahkan di luar scope ini

---

# Final Positioning (versi Python)

Dengan tambahan ini, project bisa diposisikan sebagai:

**Marketing Campaign & Customer Analytics — End-to-End Project (Excel/Power Query + Python: Pandas, NumPy, Scikit-learn)**

dengan cakupan tambahan dibanding versi Excel:

```text
Data Cleaning (Pandas)
      ↓
Feature Engineering (Pandas/NumPy)
      ↓
Statistical Validation (NumPy/SciPy) — opsional
      ↓
RFM Segmentation
      ↓
Classification: Response Prediction (Scikit-learn)
      ↓
Clustering: Data-Driven Segmentation (Scikit-learn)
      ↓
Business Insight & Recommendation
```

**Intinya:** tambahan ini menaikkan level dari "descriptive analytics" ke "descriptive + basic predictive analytics" secara jujur dan proporsional dengan ukuran serta batasan dataset — tanpa overclaim dan tanpa tools yang berlebihan (PyTorch) untuk kasus ini.
