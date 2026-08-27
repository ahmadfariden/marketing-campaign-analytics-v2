# Marketing Campaign & Customer Analytics — Business Insights & Recommendations Report

**Sumber Data:** Customer Personality Analysis Dataset (Kaggle)
**Tools:** Python (Pandas, NumPy, Scikit-learn)
**Metodologi:** Data Cleaning → EDA/Pivot Analysis → RFM Segmentation → Classification (Response Prediction) → Clustering (Data-Driven Segmentation) → Cross Analysis → Priority Scoring

> Seluruh insight dalam dokumen ini menggunakan bahasa asosiatif (*associated with, correlated with, indicates*), bukan klaim causal, sesuai batasan dataset yang bukan transaction-level longitudinal data dengan control group.

---

# 1. Data Quality Summary

| Issue Found | Action Taken | Rows Affected |
|---|---|---|
| Missing Income | Dropped | 24 |
| Duplicate Customer ID | None found | 0 |
| Age Outlier (>100 tahun, mis. Year_Birth 1893/1899/1900) | Dropped | 3 |
| Z_CostContact (zero variance, selalu 3) | Removed | — |
| Z_Revenue (zero variance, selalu 11) | Removed | — |
| Marital_Status tidak valid (Alone, Absurd, YOLO) | Merged ke "Single" | 7 |
| Deal_Ratio > 1 (ID 10749: 15 deals dari 1 purchase) | Capped di 1.0 | 1 |
| Income Outlier (666,666 — data entry anomaly) | Dropped | 1 |

**Final clean dataset: 2240 → 2212 baris, 41 kolom.**

**Business Meaning:** Data quality issue relatif kecil (total <2% baris terdampak), menunjukkan dataset ini secara umum reliable untuk dianalisis lebih lanjut, dengan catatan proses cleaning yang terdokumentasi penuh untuk traceability.

---

# 2. Customer Demographic & Value Overview

## Distribusi Dasar

- **Age Group:** Gen X (1003) > Boomer (991) > Millennial (219). Tidak ada Gen Z — populasi customer didominasi usia dewasa-matang.
- **Income Group** (Q1=35,246 | Q3=68,487): Mid Income (1107) > High Income (553) ≈ Low Income (553)
- **Marital Status:** Married (857) > Together (572) > Single (477) > Divorced (231) > Widow (76)

## Korelasi Income vs Spending

**Finding:** Income berkorelasi kuat dengan Total Spending (r = 0.793).

**Evidence:** Spending rata-rata: High Income = 1357, Mid Income = 495, Low Income = 82 — gap hingga 16x lipat antara High dan Low Income.

**Business Meaning:** Income adalah prediktor kuat terhadap nilai belanja customer, jauh lebih kuat dibanding Age Group (yang variasinya kecil: 534–681 di semua kelompok umur).

**Action:** Prioritaskan Income Group sebagai basis utama segmentasi nilai, bukan Age Group.

## Pareto Analysis — Konsentrasi Nilai Customer

**Finding:** Top 20% customer (442 orang) menyumbang **52.2%** dari total Customer Spending.

**Business Meaning:** Nilai bisnis terkonsentrasi signifikan di sebagian kecil customer, meski tidak seketat pola 80/20 klasik.

**Action:** Program retensi dan loyalti harus memprioritaskan kelompok top-spender ini secara eksplisit.

---

# 3. Product Preference Analysis

## Kontribusi Kategori Produk (Pareto)

| Kategori | Total Spending | Kontribusi % |
|---|---|---|
| Wine | 675,305 | 50.27% |
| Meat | 369,488 | 27.51% |
| Gold | 97,176 | 7.23% |
| Fish | 83,287 | 6.20% |
| Sweet | 59,828 | 4.45% |
| Fruit | 58,255 | 4.34% |

**Finding:** Wine + Meat menyumbang **77.8%** dari total Customer Spending.

**Business Meaning:** Dua kategori ini adalah tulang punggung revenue produk, sisanya kontribusi minor.

## Preferensi by Income Group

**Finding:** High Income sangat terkonsentrasi ke Wine Lover (383) dan Meat Lover (166), nyaris tidak ada di kategori Fish/Fruit/Sweet. Low Income lebih tersebar, termasuk porsi signifikan di Gold Lover (137) dan Fish Lover (46).

**Business Meaning:** Preferensi produk berasosiasi dengan Income Group — strategi cross-sell Wine/Meat premium lebih cocok untuk High Income, sementara Gold/Fish punya potensi lebih besar di Low Income.

## Purchase Channel Behavior

| Dominant Channel | Jumlah Customer | Avg Spending |
|---|---|---|
| Store | 1459 | 555 |
| Web | 595 | 548 |
| Catalog | 158 | **1309** |

**Finding:** Meski Store adalah channel dengan volume transaksi terbesar, customer yang dominan berbelanja lewat Catalog menunjukkan rata-rata spending tertinggi (2.4x lipat dari Store/Web).

**Business Meaning:** Catalog berasosiasi dengan segmen customer bernilai tinggi meski volumenya kecil.

**Action:** Eksplorasi apakah channel Catalog bisa diperluas jangkauannya untuk menjangkau lebih banyak customer bernilai tinggi.

---

# 4. Campaign Analysis

## Acceptance Rate per Campaign

| Campaign | Acceptance Rate |
|---|---|
| Campaign 4 | 7.41% (**Best**) |
| Campaign 3 | 7.37% |
| Campaign 5 | 7.28% |
| Campaign 1 | 6.42% |
| Campaign 2 | 1.36% (**Worst**) |

**Business Meaning:** Campaign 2 secara signifikan underperform (hampir 5x lebih rendah dari campaign lain) — kemungkinan besar dari faktor konten/timing/targeting yang perlu dievaluasi.

## Response Rate by Segment

| Dimensi | Highest | Lowest |
|---|---|---|
| Income Group | High Income (26.9%) | Low Income (10.5%) |
| Education | PhD (21.0%) | Basic (3.7%) |
| Age Group | Millennial (16.4%) | Boomer (13.8%) — beda tipis |
| Deal Sensitivity | High (16.0%) | Low (14.7%) — beda tipis |

**Business Meaning:** Income dan Education menunjukkan gradient yang jelas dan kuat terhadap Response, sementara Age Group dan Deal Sensitivity **bukan pembeda kuat**.

## Responder vs Non-Responder Profile

| Metric | Non-Responder | Responder |
|---|---|---|
| Total Spending | 540 | 986 |
| Income | 50,497 | 60,210 |
| Purchase Frequency | 12.07 | 15.35 |
| Recency | 51.5 hari | 35.3 hari |

**Finding:** Profil "Responder ideal" = high spending, high income, sering belanja, dan baru-baru ini aktif bertransaksi.

---

# 5. RFM Analysis

## Rule Segmentasi

RFM Scoring menggunakan quintile (1–5) untuk Recency, Frequency, dan Monetary. Untuk Recency, skor dibalik (semakin kecil hari sejak transaksi terakhir = skor semakin tinggi/baik).

| Segment | Rule |
|---|---|
| Champions | R Score ≥ 4 AND avg(F,M) Score ≥ 4 |
| Loyal Customers | R Score ≥ 3 AND avg(F,M) Score ≥ 3 |
| Potential Loyalist | R Score ≥ 3 AND avg(F,M) Score < 3 |
| At Risk | R Score < 3 AND avg(F,M) Score ≥ 3 |
| Lost Customers | R Score < 3 AND avg(F,M) Score < 3 |

## Distribusi & Karakteristik

| Segment | Jumlah | Avg Spending | Response Rate | Complaint Rate |
|---|---|---|---|---|
| Champions | 323 | 1257 | 33.7% | 0.31% |
| At Risk | 539 | **984** | 12.2% | 0.56% |
| Loyal Customers | 456 | 755 | 16.9% | 1.10% |
| Lost Customers | 346 | 71 | 3.2% | 1.16% |
| Potential Loyalist | 549 | 70 | 12.8% | **1.28%** |

**Finding Kunci:** At Risk memiliki spending tinggi (984) — jauh di atas Lost Customers (71) — mengindikasikan mereka adalah customer bernilai tinggi yang dulunya aktif, bukan customer bernilai rendah dari awal.

**Business Meaning:** At Risk adalah segmen paling layak untuk re-engagement campaign karena kombinasi nilai historis tinggi + kemungkinan kembali aktif masih terbuka (berbeda dengan Lost Customers yang value historisnya juga rendah).

**Catatan Retention Attention:** 6 customer di segmen Champions/Loyal Customers pernah mengajukan Complain — ditandai sebagai perhatian retensi khusus, meski jumlahnya kecil.

---

# 6. Classification Model — Response Prediction

## Model Overview

| Item | Detail |
|---|---|
| Target | `Response` (binary) |
| Model | Logistic Regression (`class_weight="balanced"`) |
| Fitur | Age, Income, Kidhome, Teenhome, Recency, Total_Spending, Purchase_Frequency, Deal_Ratio, NumWebVisitsMonth, Complain, R_Score, Education, Marital_Status |
| Train/Test Split | 80/20, stratified |
| Distribusi Target | 85% Non-Responder, 15% Responder (imbalanced) |

## Evaluasi Model

| Metric | Skor |
|---|---|
| AUC-ROC | **0.843** |
| Recall (Responder) | 0.69 |
| Precision (Responder) | 0.35 |
| Accuracy | 0.76 |

**Business Meaning:** AUC-ROC 0.843 menunjukkan model punya kemampuan diskriminasi yang baik antara Responder dan Non-Responder. Recall 0.69 berarti model berhasil menangkap 69% customer yang benar-benar akan merespons — penting untuk use case marketing di mana melewatkan calon responder lebih costly daripada salah target.

**Limitasi:** Precision rendah (0.35) adalah trade-off dari `class_weight="balanced"` untuk mengatasi imbalance data. Model ini bersifat prediktif secara statistik, bukan garansi perilaku individu customer.

## Feature Importance (Model Findings)

| Arah Asosiasi | Faktor |
|---|---|
| **Positif kuat** | Total_Spending, NumWebVisitsMonth, Deal_Ratio |
| **Positif sedang** | Income, Education, R_Score |
| **Negatif kuat** | Teenhome, Recency |
| **Negatif sedang** | Kidhome |
| **Minim pengaruh** | Complain, Age, Marital_Status |

**Finding:** Customer dengan Total Spending tinggi dan aktivitas web tinggi menunjukkan asosiasi terkuat dengan kemungkinan merespons campaign. Sebaliknya, customer dengan anak remaja di rumah (Teenhome) menunjukkan asosiasi negatif terkuat.

---

# 7. Clustering — Data-Driven Customer Segmentation

## Metodologi

- Fitur: Income, Total_Spending, Recency, Purchase_Frequency, Deal_Ratio (di-scale dengan StandardScaler)
- Jumlah cluster ditentukan k=4, berdasarkan Elbow Method (penurunan inertia melandai signifikan setelah k=4) dan Silhouette Score (0.268, dalam batas wajar) — dengan catatan k=2 punya Silhouette lebih tinggi (0.427) namun kurang granular untuk actionability bisnis.

## Profil Cluster

| Cluster | Income | Spending | Recency | Frequency | Deal Ratio | Jumlah |
|---|---|---|---|---|---|---|
| **Premium Active Customers** | 71,562 | 1155 | 23 (rendah) | 19.4 (tinggi) | 0.10 (rendah) | 471 |
| **Premium At-Risk Customers** | 70,277 | 1163 | 74 (tinggi) | 19.1 (tinggi) | 0.11 (rendah) | 520 |
| **Price-Sensitive Active Customers** | 36,109 | 162 | 23 (rendah) | 7.2 (rendah) | 0.34 (tinggi) | 589 |
| **Price-Sensitive Dormant Customers** | 37,049 | 157 | 72 (tinggi) | 7.2 (rendah) | 0.36 (tinggi) | 632 |

## Validasi Silang dengan RFM Segment

| Cluster | At Risk | Champions | Lost | Loyal | Potential Loyalist |
|---|---|---|---|---|---|
| Premium Active | 0 | 311 | 0 | 158 | 2 |
| Premium At-Risk | 412 | 0 | 2 | 106 | 0 |
| Price-Sensitive Active | 0 | 12 | 0 | 144 | 433 |
| Price-Sensitive Dormant | 127 | 0 | 344 | 48 | 113 |

**Finding:** Clustering data-driven mengonfirmasi validitas RFM segmentation secara umum, namun menambahkan insight granular: dalam segmen RFM "At Risk" (539 orang total), clustering memecahnya menjadi dua sub-kelompok berbeda — **412 di antaranya berpenghasilan tinggi** (Premium At-Risk, prioritas retensi tinggi) dan **127 sisanya berpenghasilan rendah** (masuk Price-Sensitive Dormant), yang nilai bisnisnya sebenarnya jauh lebih rendah meski sama-sama berlabel "At Risk" di RFM murni.

**Business Meaning:** RFM murni (hanya berbasis Recency-Frequency-Monetary) tidak menangkap konteks Income, sehingga clustering data-driven memberikan lapisan informasi tambahan yang lebih tajam untuk prioritisasi.

---

# 8. Cross Analysis: Cluster × Campaign

| Segment | Best Campaign | Rate | Overall Response |
|---|---|---|---|
| Premium Active | Campaign 1 | 14.9% | 27.0% |
| Premium At-Risk | Campaign 5 | 15.8% | 15.0% |
| Price-Sensitive Active | Campaign 3 | 8.7% | 16.8% |
| Price-Sensitive Dormant | Campaign 3 | 5.4% | 4.6% |

**Finding:** Campaign 1 & 5 paling efektif untuk kedua Premium cluster, sementara **Campaign 2 nyaris tidak efektif sama sekali** untuk Price-Sensitive customers (0.0%–0.85%). Campaign 3 adalah satu-satunya campaign yang konsisten "bekerja" di semua cluster.

**Business Meaning:** Ada indikasi kuat bahwa personalisasi campaign per segmen lebih efektif dibanding pendekatan satu campaign untuk semua customer.

**Action:** Gunakan Campaign 1/5 sebagai template untuk Premium segment, dan Campaign 3 sebagai kandidat campaign broadcast universal.

## Cross Analysis: Cluster × Product Preference

**Finding:** Wine tetap dominan lintas semua cluster (377–406 orang di tiap cluster), namun Price-Sensitive Customers menunjukkan variasi preferensi lebih tinggi (termasuk Gold 76–87 orang dan Fish 24–32 orang), sementara Premium Customers sangat terkonsentrasi ke Wine dan Meat saja.

---

# 9. Customer Value × Risk Framework

## Metodologi

Value Tier dan Risk Tier ditentukan dari median Total_Spending dan median Recency:

| Value | Risk | Priority Tier |
|---|---|---|
| High | High | **Critical** |
| High | Low | Maintain |
| Low | Low | Grow |
| Low | High | Low Priority |

## Hasil

| Priority Tier | Jumlah Customer | Total Spending | % dari Total Spending |
|---|---|---|---|
| **Critical** | 573 | 633,026 | **47.5%** |
| Maintain | 534 | 586,145 | 44.0% |
| Grow | 547 | 61,866 | 4.6% |
| Low Priority | 558 | 62,240 | 4.7% |

**Finding:** 573 customer (25.9% dari total customer) yang tergolong high-value namun sudah lama tidak bertransaksi (Critical) menyumbang **47.5%** dari total Customer Spending.

**Business Meaning:** Hampir separuh nilai bisnis berada di kelompok customer berisiko hilang, bukan di kelompok yang sudah aman (Maintain).

**Action:** Kelompok Critical harus menjadi prioritas nomor satu untuk retention campaign, karena besarnya nilai bisnis yang berpotensi hilang jika tidak ditangani.

---

# 10. Priority Score Framework — Top Target Customer

## Formula

```text
Priority Score = Response_Probability × Value_Score × (1 + Risk_Weight)
```

- **Response_Probability**: hasil prediksi model Logistic Regression (Section 6)
- **Value_Score**: normalisasi Total_Spending (0–1)
- **Risk_Weight**: normalisasi Recency (0–1), ditambahkan sebagai multiplier (bukan perkalian langsung) agar customer dengan risk tinggi namun value & probability rendah tidak otomatis mendapat skor tinggi

> **Catatan Penting:** Ini adalah *scoring framework berbasis asumsi bisnis* (bobot antar komponen dianggap setara) untuk membantu prioritisasi targeting campaign — **bukan** model prediktif churn atau garansi perilaku customer individu. Bobot dapat disesuaikan sesuai strategi bisnis aktual.

## Hasil Top 100 Customer

| Cluster Asal | Jumlah di Top 100 |
|---|---|
| Premium At-Risk Customers | 60 |
| Premium Active Customers | 40 |
| Price-Sensitive (kedua cluster) | 0 |

**Finding:** Top 100 customer prioritas didominasi sepenuhnya oleh dua cluster Premium, dengan Response Probability rata-rata di atas 0.85, jauh di atas rata-rata keseluruhan (15%).

**Business Meaning:** Model, clustering, dan value-risk framework saling menguatkan — mengonfirmasi bahwa fokus utama re-engagement dan campaign berikutnya seharusnya diarahkan ke customer bernilai tinggi (Premium), bukan ke Price-Sensitive segment yang secara konsisten menunjukkan Response Probability dan Value rendah di semua metode analisis.

**Action:** Targetkan Top 100 customer ini untuk campaign personalisasi berikutnya, menggunakan format Campaign 1/5 yang terbukti efektif untuk segmen Premium.

---

# 11. Prioritization Matrix

| Kuadran | Kategori | Contoh |
|---|---|---|
| High Impact – Low Effort | **Quick Wins** | Targetkan Top 100 Priority Score dengan Campaign 1/5 |
| High Impact – High Effort | **Strategic Projects** | Program re-engagement sistematis untuk seluruh segmen Premium At-Risk (520 orang) |
| Low Impact – Low Effort | **Nice to Have** | Personalisasi minor untuk Price-Sensitive Active |
| Low Impact – High Effort | **Avoid** | Investasi besar di Campaign 2 tanpa evaluasi ulang konten/targeting |

---

# 12. Executive Summary

**Customer Health:** Populasi customer didominasi usia dewasa-matang (Gen X & Boomer) dengan Income sebagai pembeda nilai paling kuat (korelasi 0.79 dengan Spending). Nilai bisnis terkonsentrasi di sebagian kecil customer (Top 20% = 52.2% spending).

**Campaign Effectiveness:** Response Rate keseluruhan 15.05%, dengan Campaign 4 terbaik dan Campaign 2 secara signifikan underperform. Efektivitas campaign sangat bergantung pada segmen target — personalisasi per cluster terbukti lebih relevan dibanding pendekatan universal.

**Customer Value:** Dua cluster Premium (Active + At-Risk, total 991 orang atau 44.8% dari populasi) menyumbang 89.5% dari total Customer Spending — konsentrasi nilai yang sangat signifikan pada kelompok kecil customer.

**Retention Condition:** 573 customer (Critical tier) menyimpan 47.5% nilai bisnis namun berisiko hilang karena inaktivitas. Kombinasi Classification Model, Clustering, dan Value-Risk Framework secara konsisten mengarahkan pada rekomendasi yang sama: **prioritaskan re-engagement untuk Premium At-Risk Customers**.

---

# 13. Recommendations

### Short-Term Actions

- Luncurkan targeted re-engagement campaign untuk **Top 100 Priority Score customer**, menggunakan format Campaign 1/5 (terbukti paling efektif untuk segmen Premium)
- Evaluasi ulang konten dan targeting Campaign 2 sebelum digunakan kembali (acceptance rate signifikan lebih rendah dari campaign lain)
- Deal-based campaign untuk Price-Sensitive Active Customers, memanfaatkan Deal Ratio tinggi mereka sebagai daya tarik

### Medium-Term Actions

- Bangun strategi campaign personalisasi berbasis Cluster Name (Premium Active, Premium At-Risk, Price-Sensitive Active, Price-Sensitive Dormant), bukan segmentasi generik
- Cross-sell Wine & Meat premium line ke High Income customer; eksplorasi ekspansi channel Catalog mengingat asosiasinya dengan high-spending customer
- Integrasikan Priority Score Framework ke dalam workflow CRM sebagai alat bantu prioritisasi rutin, dengan bobot yang dapat disesuaikan sesuai evaluasi berkala

### Long-Term Actions

- Customer lifecycle strategy berbasis kombinasi RFM + Clustering (bukan RFM murni) untuk menangkap nuansa Income yang tidak tertangkap RFM saja
- RFM-based retention monitoring berkelanjutan (bukan predictive churn modeling murni, karena dataset tidak memiliki label churn aktual)
- Evaluasi kebutuhan data tambahan (Campaign Cost, Incremental Revenue, Control Group) sebelum eksplorasi Customer Lifetime Value modeling atau Campaign ROI di iterasi berikutnya

### Expected Business Impact

- **Customer Spending Impact:** Potensi mempertahankan hingga 47.5% dari total Customer Spending yang saat ini berada pada kelompok Critical/berisiko
- **Customer Impact:** Fokus sumber daya campaign ke ~1000 customer Premium (bukan menyebar rata ke 2212 customer) untuk efisiensi targeting
- **Retention Impact:** Program re-engagement terarah pada Premium At-Risk (520 orang, kontribusi spending 604,833) berpotensi menyelamatkan nilai bisnis signifikan yang saat ini berisiko hilang

---

# 14. Batasan & Catatan Metodologi

- Semua insight bersifat **asosiatif/korelasional**, bukan causal — dataset tidak menyediakan data eksperimen (A/B test) atau control group.
- Response Prediction Model bersifat prediktif secara statistik untuk populasi, bukan garansi perilaku individu customer tertentu.
- "Risk" pada Value-Risk Framework dan Cluster "At-Risk" adalah proxy berbasis Recency (RFM-based retention risk), bukan prediksi churn aktual — dataset tidak memiliki label churn.
- Priority Score adalah scoring framework berbasis asumsi bisnis (bobot setara antar komponen), bukan model prediktif objektif.
- Campaign ROI, Customer Lifetime Value, dan Predictive Churn Modeling murni **tidak dihitung** dalam analisis ini karena dataset tidak menyediakan Campaign Cost, Incremental Revenue, Profit, atau Control Group.