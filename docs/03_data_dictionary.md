# Data Dictionary — Marketing Campaign & Customer Analytics

Dokumen ini mendefinisikan setiap kolom yang ada di `fact_customer_clean.csv`, baik kolom asli dari raw data maupun kolom hasil feature engineering.

---

## 1. Kolom Asli (Raw Data)

### Customer Information

| Kolom | Tipe | Deskripsi |
|---|---|---|
| `ID` | Integer | Identifier unik tiap customer |
| `Year_Birth` | Integer | Tahun lahir customer |
| `Education` | Text | Tingkat pendidikan (Basic, 2n Cycle, Graduation, Master, PhD) |
| `Marital_Status` | Text | Status pernikahan (sudah distandardisasi — lihat Cleaning Log) |
| `Income` | Decimal | Pendapatan tahunan customer |
| `Kidhome` | Integer | Jumlah anak kecil di rumah |
| `Teenhome` | Integer | Jumlah anak remaja di rumah |
| `Dt_Customer` | Date | Tanggal customer terdaftar (**bukan** tanggal transaksi terakhir) |

### Purchase Information

| Kolom | Tipe | Deskripsi |
|---|---|---|
| `MntWines` | Integer | Total spending kategori Wine (2 tahun terakhir) |
| `MntFruits` | Integer | Total spending kategori Fruit |
| `MntMeatProducts` | Integer | Total spending kategori Meat |
| `MntFishProducts` | Integer | Total spending kategori Fish |
| `MntSweetProducts` | Integer | Total spending kategori Sweet |
| `MntGoldProds` | Integer | Total spending kategori Gold |

### Campaign Information

| Kolom | Tipe | Deskripsi |
|---|---|---|
| `AcceptedCmp1` – `AcceptedCmp5` | Binary (0/1) | Apakah customer menerima campaign spesifik 1–5 |
| `Response` | Binary (0/1) | Apakah customer merespons campaign terakhir (overall) — field terpisah dari AcceptedCmp1-5 |
| `Complain` | Binary (0/1) | Apakah customer pernah mengajukan komplain |

### Purchase Channel & Deal

| Kolom | Tipe | Deskripsi |
|---|---|---|
| `NumWebPurchases` | Integer | Jumlah transaksi via web |
| `NumCatalogPurchases` | Integer | Jumlah transaksi via katalog |
| `NumStorePurchases` | Integer | Jumlah transaksi via toko fisik |
| `NumWebVisitsMonth` | Integer | Jumlah kunjungan web per bulan (traffic, bukan transaksi) |
| `NumDealsPurchases` | Integer | Jumlah pembelian yang menggunakan deal/diskon |

### Customer Activity

| Kolom | Tipe | Deskripsi |
|---|---|---|
| `Recency` | Integer | Jumlah hari sejak pembelian terakhir |

### Kolom yang Di-drop (Zero Variance)

| Kolom | Alasan |
|---|---|
| `Z_CostContact` | Konstan (selalu 3), tidak memberi informasi analitis |
| `Z_Revenue` | Konstan (selalu 11), tidak memberi informasi analitis |

---

## 2. Kolom Hasil Feature Engineering

| Kolom | Tipe | Formula / Definisi | Business Meaning |
|---|---|---|---|
| `Age` | Integer | `2025 - Year_Birth` (Reference Year tetap = 2025) | Usia customer, dihitung reproducible |
| `Age_Group` | Text | Gen Z (<25), Millennial (25-40), Gen X (41-56), Boomer (57+) | Segmentasi usia |
| `Income_Group` | Text | Low (<Q1), Mid (Q1-Q3), High (>Q3) — Q1=35,246, Q3=68,487 | Segmentasi pendapatan berbasis percentile |
| `Total_Spending` | Integer | Jumlah seluruh kolom `Mnt*` | Nilai belanja total customer (**bukan** revenue perusahaan) |
| `Purchase_Frequency` | Integer | `NumWebPurchases + NumCatalogPurchases + NumStorePurchases` | Total frekuensi transaksi lintas channel |
| `Deal_Ratio` | Decimal (0-1) | `NumDealsPurchases / Purchase_Frequency` (di-cap maksimal 1.0) | Proporsi pembelian menggunakan deal — asosiasi, bukan bukti motivasi |
| `Deal_Sensitivity` | Text | High (>Q3 Deal_Ratio) / Low | Segmentasi sensitivitas terhadap diskon |
| `Product_Preference` | Text | Kategori Mnt* dengan nilai tertinggi per customer | Preferensi produk dominan customer |
| `R_Score` | Integer (1-5) | Quintile dari Recency (dibalik — makin kecil Recency makin tinggi skor) | Skor kebaruan transaksi |
| `F_Score` | Integer (1-5) | Quintile dari Purchase_Frequency | Skor frekuensi transaksi |
| `M_Score` | Integer (1-5) | Quintile dari Total_Spending | Skor nilai moneter |
| `RFM_Segment` | Text | Kombinasi rule R/F/M Score (lihat Model Documentation) | Segmentasi loyalitas & retention risk |
| `Retention_Attention` | Text | "Retention Attention" jika `Complain=1` DAN RFM Segment ∈ {Champions, Loyal} | Flag risiko retensi tambahan pada customer bernilai tinggi |
| `Campaign_Accepted` | Integer | Jumlah total `AcceptedCmp1-5` yang bernilai 1 | Total campaign yang diterima customer |
| `Cluster` | Integer (0-3) | Hasil K-Means clustering (fitur: Income, Total_Spending, Recency, Purchase_Frequency, Deal_Ratio) | Segmentasi data-driven |
| `Cluster_Name` | Text | Label bisnis dari `Cluster` (Premium Active, Premium At-Risk, Price-Sensitive Active, Price-Sensitive Dormant) | Nama segmen untuk pelaporan |
| `Value_Tier` | Text | High/Low, berdasarkan median Total_Spending | Komponen Value-Risk Framework |
| `Risk_Tier` | Text | High/Low, berdasarkan median Recency | Komponen Value-Risk Framework |
| `Priority_Tier` | Text | Kombinasi Value_Tier × Risk_Tier (Critical, Maintain, Grow, Low Priority) | Prioritisasi retensi customer |
| `Response_Probability` | Decimal (0-1) | Hasil prediksi model Logistic Regression | Probabilitas customer merespons campaign |
| `Value_Score` | Decimal (0-1) | Normalisasi Total_Spending | Komponen Priority Score |
| `Risk_Weight` | Decimal (0-1) | Normalisasi Recency | Komponen Priority Score |
| `Priority_Score` | Decimal | `Response_Probability × Value_Score × (1 + Risk_Weight)` | Skor prioritas targeting campaign (assumption-based) |

---

## 3. Catatan Penting

- **Jangan** menyebut `Total_Spending` sebagai revenue, profit, atau margin — dataset tidak menyediakan cost/profit perusahaan.
- **Jangan** menghitung ulang `Recency` dari `Dt_Customer` — keduanya konsep berbeda.
- **Jangan** memasukkan `NumWebVisitsMonth` ke dalam `Purchase_Frequency` — itu traffic, bukan transaksi.
- `RFM_Segment` dan `Cluster` adalah dua metode segmentasi independen yang saling melengkapi, bukan duplikat — lihat validasi silang di `business_insights_report.md` Section 7.
