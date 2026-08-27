# Model Documentation — Marketing Campaign & Customer Analytics

Dokumen ini mendokumentasikan seluruh model machine learning yang dipakai di project: tujuan, fitur, metodologi, hasil evaluasi, dan limitasinya.

---

# 1. Classification Model — Response Prediction

## Tujuan

Memprediksi probabilitas seorang customer akan merespons campaign berikutnya, berdasarkan profil demografis dan perilaku transaksi.

## Detail Model

| Item | Detail |
|---|---|
| Target Variable | `Response` (binary: 0 = tidak merespons, 1 = merespons) |
| Algoritma | Logistic Regression (`sklearn.linear_model.LogisticRegression`) |
| Parameter Khusus | `class_weight="balanced"` — mengatasi imbalance kelas target |
| Preprocessing | `StandardScaler` (fitur numerik), `LabelEncoder` (fitur kategorikal) |
| Train/Test Split | 80% / 20%, stratified by target |
| Random State | 42 (untuk reproducibility) |

## Fitur yang Digunakan (Versi Final)

```text
Age, Income, Kidhome, Teenhome, Recency,
Total_Spending, Purchase_Frequency, Deal_Ratio,
NumWebVisitsMonth, Complain, R_Score,
Education (encoded), Marital_Status (encoded)
```

**Catatan Feature Selection:**
- `AcceptedCmp1-5` **tidak** dimasukkan sebagai fitur untuk menghindari kebocoran informasi dari histori campaign lain terhadap target `Response`.
- `M_Score` dan `F_Score` **tidak** dimasukkan di versi final karena redundan (multicollinearity) dengan `Total_Spending` dan `Purchase_Frequency` — versi awal yang menyertakan keduanya menghasilkan AUC-ROC lebih rendah (0.830) dibanding versi final tanpa keduanya (0.843).

## Distribusi Target

```text
Non-Responder (0): 85.0%
Responder (1):     15.0%
```

Target bersifat **imbalanced**, sehingga evaluasi tidak boleh mengandalkan Accuracy saja.

## Hasil Evaluasi (Data Test, 443 baris)

| Metric | Skor |
|---|---|
| AUC-ROC | **0.843** |
| Accuracy | 0.76 |
| Precision (kelas Responder) | 0.35 |
| Recall (kelas Responder) | 0.69 |
| F1-Score (kelas Responder) | 0.46 |

**Interpretasi:**
- AUC-ROC 0.843 menunjukkan model memiliki kemampuan diskriminasi yang baik (0.5 = random, 1.0 = sempurna).
- Recall 0.69 berarti model menangkap 69% dari seluruh customer yang benar-benar akan merespons — prioritas metrik untuk use case marketing targeting.
- Precision 0.35 adalah trade-off dari penyeimbangan kelas (`class_weight="balanced"`) demi menaikkan Recall.

## Feature Importance (Koefisien Logistic Regression)

| Arah Asosiasi | Faktor Teratas |
|---|---|
| Positif kuat | Total_Spending, NumWebVisitsMonth, Deal_Ratio |
| Positif sedang | Income, Education, R_Score |
| Negatif kuat | Teenhome, Recency |
| Negatif sedang | Kidhome |
| Minim pengaruh | Complain, Age, Marital_Status |

## Limitasi

- Model bersifat **prediktif secara statistik untuk populasi**, bukan garansi perilaku individu customer tertentu.
- Sample size relatif kecil (2212 baris, 15% positive class ≈ 332 responder) — model bisa sensitif terhadap perubahan data baru.
- Koefisien menunjukkan **asosiasi**, bukan hubungan sebab-akibat.
- Tidak dilakukan hyperparameter tuning ekstensif — model ini adalah baseline yang well-documented, bukan model yang dioptimalkan penuh.

---

# 2. Clustering Model — Data-Driven Customer Segmentation

## Tujuan

Mengidentifikasi tipe-tipe customer utama secara data-driven, sebagai pelengkap RFM Segmentation yang berbasis rule manual.

## Detail Model

| Item | Detail |
|---|---|
| Algoritma | K-Means (`sklearn.cluster.KMeans`) |
| Jumlah Cluster (k) | 4 |
| Preprocessing | `StandardScaler` (wajib karena skala fitur berbeda jauh) |
| Inisialisasi | `n_init=10`, `random_state=42` |

## Fitur yang Digunakan

```text
Income, Total_Spending, Recency, Purchase_Frequency, Deal_Ratio
```

## Penentuan Jumlah Cluster

| k | Inertia | Silhouette Score |
|---|---|---|
| 2 | 5551.6 | 0.4271 |
| 3 | 4606.7 | 0.3262 |
| 4 | 3895.6 | 0.2678 |
| 5 | 3462.0 | 0.2653 |
| 6 | 3088.4 | 0.2631 |

**Keputusan:** k=4 dipilih berdasarkan Elbow Method (penurunan inertia melandai signifikan setelah k=4) meskipun Silhouette Score tertinggi ada di k=2 (0.4271). k=2 dianggap kurang granular untuk actionability strategi marketing (hanya membagi customer jadi 2 kelompok besar). Silhouette Score k=4 (0.268) masih dalam batas wajar (>0.25 dianggap struktur cluster masuk akal).

## Profil Cluster Final

| Cluster | Nama Bisnis | Income | Spending | Recency | Frequency | Deal Ratio | Jumlah |
|---|---|---|---|---|---|---|---|
| 0 | Premium Active Customers | 71,562 | 1155 | 23 | 19.4 | 0.10 | 471 |
| 2 | Premium At-Risk Customers | 70,277 | 1163 | 74 | 19.1 | 0.11 | 520 |
| 3 | Price-Sensitive Active Customers | 36,109 | 162 | 23 | 7.2 | 0.34 | 589 |
| 1 | Price-Sensitive Dormant Customers | 37,049 | 157 | 72 | 7.2 | 0.36 | 632 |

## Validasi Silang dengan RFM Segment

Cluster mengonfirmasi validitas RFM Segment secara umum, dengan tambahan nuansa: dalam RFM Segment "At Risk" (539 orang), clustering memisahkan menjadi sub-kelompok Income tinggi (412 orang, masuk Premium At-Risk) dan Income rendah (127 orang, masuk Price-Sensitive Dormant) — nuansa yang tidak tertangkap RFM murni karena RFM hanya berbasis Recency-Frequency-Monetary tanpa konteks Income.

## Limitasi

- K-Means mengasumsikan cluster berbentuk spherical dan berukuran relatif seimbang — bisa kurang akurat kalau struktur data sebenarnya lebih kompleks.
- Hasil clustering sensitif terhadap outlier (Income ekstrem 666,666 sempat menyebabkan hasil awal bias sebelum di-drop).
- Cluster bersifat deskriptif (menjelaskan pengelompokan yang ada), bukan prediktif.

---

# 3. Priority Score Framework

## Tujuan

Menggabungkan hasil Classification Model, Value, dan Risk menjadi satu skor untuk memprioritaskan customer yang layak ditargetkan campaign berikutnya.

## Formula

```text
Priority Score = Response_Probability × Value_Score × (1 + Risk_Weight)
```

| Komponen | Sumber | Range |
|---|---|---|
| Response_Probability | Output `predict_proba()` dari Logistic Regression (Section 1) | 0–1 |
| Value_Score | Normalisasi min-max dari Total_Spending | 0–1 |
| Risk_Weight | Normalisasi min-max dari Recency | 0–1 |

**Catatan Desain:** Risk_Weight ditambahkan sebagai multiplier `(1 + Risk_Weight)`, bukan dikalikan langsung, agar customer dengan risk tinggi namun Value dan Response_Probability rendah tidak otomatis mendapat skor tinggi hanya karena faktor risiko.

## Status Metodologi

> **Penting:** Priority Score adalah **scoring framework berbasis asumsi bisnis** (bobot dianggap setara antar komponen), **bukan** model prediktif objektif atau hasil optimasi statistik. Bobot dapat dan sebaiknya disesuaikan berdasarkan strategi bisnis aktual (misalnya, memberi bobot lebih besar pada Value jika prioritas utama adalah revenue protection).

## Hasil

Top 100 customer dengan Priority Score tertinggi didominasi sepenuhnya oleh dua cluster Premium (60 dari Premium At-Risk, 40 dari Premium Active), dengan Response Probability rata-rata di atas 0.85 — jauh di atas rata-rata populasi (15%).

---

# 4. Yang Tidak Dibuat (Scope Limitation)

Sesuai batasan scope project, model-model berikut **tidak dibuat** karena dataset tidak mendukung:

| Model | Alasan Tidak Dibuat |
|---|---|
| Customer Lifetime Value (CLV) Modeling | Dataset tidak menyediakan data cost/margin/profit |
| Predictive Churn Modeling (murni) | Dataset tidak memiliki label churn aktual (hanya proxy RFM/Recency) |
| Campaign ROI Model | Dataset tidak menyediakan Campaign Cost, Incremental Revenue, atau Control Group |
| Neural Network / Deep Learning | Dataset terlalu kecil (~2200 baris) dan tabular sederhana — tidak akan memberi performa lebih baik dari model klasik yang sudah dipakai |
