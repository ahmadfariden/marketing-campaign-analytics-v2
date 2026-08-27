# Marketing Campaign Analytics — Kumpulan Perintah Python (Berurutan)

Dokumen ini berisi seluruh perintah Python yang berhasil dijalankan sepanjang proses analisis, disusun berurutan dari data loading sampai Priority Score final. Setiap blok kode diberi keterangan tujuan sebelum perintahnya.

> Dijalankan di Python interactive shell (CMD). Library yang dipakai: Pandas, NumPy, Scikit-learn.

---

# 0. Import Awal

**Tujuan:** Load library dasar yang dipakai di sepanjang proses.

```python
import pandas as pd
import numpy as np
```

---

# 1. Load Data

**Tujuan:** Membaca file CSV. Dataset ini menggunakan separator tab (`\t`), bukan koma.

```python
df = pd.read_csv(r"C:\Users\ahmad farid\Downloads\02_Customer_Personality_Analysis\marketing_campaign.csv", sep="\t")
print(df.shape)
print(df.head())
```

---

# 2. Data Cleaning

## 2.1 Cek Missing Value

**Tujuan:** Mengidentifikasi kolom mana saja yang punya data kosong.

```python
print(df.isna().sum())
```

## 2.2 Handling Missing Value (Income)

**Tujuan:** Menghapus baris dengan Income kosong (24 baris, ~1% dari total data) karena Income adalah variabel penting untuk segmentasi.

```python
df = df.dropna(subset=["Income"])
print(df.shape)
```

## 2.3 Cek Duplicate Customer ID

**Tujuan:** Memastikan satu customer hanya punya satu record.

```python
print(df.duplicated(subset="ID").sum())
```

## 2.4 Cek Tipe Data

**Tujuan:** Memvalidasi tipe data tiap kolom, terutama memastikan `Dt_Customer` sudah bertipe Date.

```python
print(df.dtypes)
```

## 2.5 Konversi Dt_Customer ke Datetime

**Tujuan:** Mengubah `Dt_Customer` dari teks menjadi tipe Date yang valid untuk analisis.

```python
df["Dt_Customer"] = pd.to_datetime(df["Dt_Customer"], format="%d-%m-%Y")
print(df["Dt_Customer"].head())
print(df["Dt_Customer"].dtype)
```

## 2.6 Cek Rentang Tanggal (Tidak Ada Tanggal Masa Depan)

**Tujuan:** Memvalidasi bahwa tidak ada `Dt_Customer` yang tidak masuk akal (misal tanggal masa depan).

```python
print(df["Dt_Customer"].max())
print(df["Dt_Customer"].min())
```

## 2.7 Cek Range Year_Birth untuk Deteksi Age Outlier

**Tujuan:** Mencari potensi customer dengan usia tidak valid.

```python
print(df["Year_Birth"].min())
print(df["Year_Birth"].max())
```

## 2.8 Hitung Age & Identifikasi Outlier

**Tujuan:** Menghitung Age dengan Reference Year tetap (2025), lalu mengecek baris yang melanggar business rule (Age ≤ 100, Age ≥ 18).

```python
df["Age"] = 2025 - df["Year_Birth"]
print(df[df["Age"] > 100][["ID", "Year_Birth", "Age"]])
print(df[df["Age"] < 18][["ID", "Year_Birth", "Age"]])
```

## 2.9 Drop Age Outlier

**Tujuan:** Menghapus 3 baris dengan Age tidak valid (>100 tahun, kemungkinan data entry error).

```python
df = df[df["Age"] <= 100]
print(df.shape)
```

## 2.10 Validasi Business Rule Lainnya

**Tujuan:** Memastikan Income > 0, Recency ≥ 0, dan semua kolom Spending ≥ 0.

```python
print((df["Income"] <= 0).sum())
print((df["Recency"] < 0).sum())

mnt_cols = ["MntWines", "MntFruits", "MntMeatProducts", "MntFishProducts", "MntSweetProducts", "MntGoldProds"]
print((df[mnt_cols] < 0).sum())
```

## 2.11 Validasi Binary Fields

**Tujuan:** Memastikan kolom `Complain`, `AcceptedCmp1-5`, dan `Response` hanya berisi nilai 0/1.

```python
binary_cols = ["Complain", "AcceptedCmp1", "AcceptedCmp2", "AcceptedCmp3", "AcceptedCmp4", "AcceptedCmp5", "Response"]
for col in binary_cols:
    print(col, df[col].unique())
```

## 2.12 Audit Zero-Variance Column

**Tujuan:** Mengecek apakah `Z_CostContact` dan `Z_Revenue` memang konstan (zero variance) sebelum di-drop.

```python
print(df["Z_CostContact"].nunique(), df["Z_CostContact"].unique())
print(df["Z_Revenue"].nunique(), df["Z_Revenue"].unique())
```

## 2.13 Drop Zero-Variance Column

**Tujuan:** Menghapus `Z_CostContact` dan `Z_Revenue` dari analytical dataset karena tidak memberi informasi (nilainya selalu sama).

```python
df = df.drop(columns=["Z_CostContact", "Z_Revenue"])
print(df.shape)
print(df.columns.tolist())
```

## 2.14 Cek Distribusi Kategori Education & Marital Status

**Tujuan:** Melihat isi kategori sebelum standardisasi teks.

```python
print(df["Education"].value_counts())
print()
print(df["Marital_Status"].value_counts())
```

## 2.15 Standardisasi Marital_Status

**Tujuan:** Membersihkan kategori tidak valid (`Alone`, `Absurd`, `YOLO`) dengan menggabungkannya ke `Single`.

```python
df["Marital_Status"] = df["Marital_Status"].replace({
    "Alone": "Single",
    "Absurd": "Single",
    "YOLO": "Single"
})
print(df["Marital_Status"].value_counts())
```

---

# 3. Helper Table — Feature Engineering

## 3.1 Age Group

**Tujuan:** Mengelompokkan customer berdasarkan Age ke dalam segmen Gen Z, Millennial, Gen X, Boomer.

```python
conditions = [
    df["Age"] < 25,
    (df["Age"] >= 25) & (df["Age"] <= 40),
    (df["Age"] >= 41) & (df["Age"] <= 56),
    df["Age"] >= 57
]
choices = ["Gen Z", "Millennial", "Gen X", "Boomer"]

df["Age_Group"] = np.select(conditions, choices, default="Unknown")
print(df["Age_Group"].value_counts())
```

## 3.2 Income Group (Percentile-Based)

**Tujuan:** Membagi customer ke Low/Mid/High Income berdasarkan Q1 dan Q3 dari data yang sudah bersih.

```python
Q1 = np.percentile(df["Income"], 25)
Q3 = np.percentile(df["Income"], 75)
print("Q1:", Q1, "Q3:", Q3)

income_conditions = [
    df["Income"] < Q1,
    (df["Income"] >= Q1) & (df["Income"] <= Q3),
    df["Income"] > Q3
]
income_choices = ["Low Income", "Mid Income", "High Income"]

df["Income_Group"] = np.select(income_conditions, income_choices, default="Unknown")
print(df["Income_Group"].value_counts())
```

## 3.3 Total Spending (Customer Value)

**Tujuan:** Menjumlahkan seluruh kategori spending menjadi satu metrik Customer Value.

```python
df["Total_Spending"] = df[mnt_cols].sum(axis=1)
print(df["Total_Spending"].describe())
```

## 3.4 Purchase Frequency

**Tujuan:** Menjumlahkan transaksi dari 3 channel (Web, Catalog, Store) menjadi total frekuensi pembelian.

```python
purchase_cols = ["NumWebPurchases", "NumCatalogPurchases", "NumStorePurchases"]
df["Purchase_Frequency"] = df[purchase_cols].sum(axis=1)
print(df["Purchase_Frequency"].describe())
```

## 3.5 Deal Ratio

**Tujuan:** Menghitung proporsi pembelian yang menggunakan deal/diskon terhadap total frekuensi pembelian.

```python
df["Deal_Ratio"] = np.where(
    df["Purchase_Frequency"] == 0,
    0,
    df["NumDealsPurchases"] / df["Purchase_Frequency"]
)
print(df["Deal_Ratio"].describe())
```

## 3.6 Cek Outlier Deal Ratio

**Tujuan:** Mengecek baris dengan Deal_Ratio tidak masuk akal (>1, secara konsep mustahil).

```python
print(df[df["Deal_Ratio"] > 1][["ID", "NumDealsPurchases", "Purchase_Frequency", "Deal_Ratio"]])
print(df.loc[df["ID"] == 10749, ["ID", "NumWebPurchases", "NumCatalogPurchases", "NumStorePurchases", "NumDealsPurchases"]])
```

## 3.7 Cap Deal Ratio Outlier

**Tujuan:** Membatasi Deal_Ratio maksimal di 1.0 tanpa menghapus customer-nya (hanya 1 baris anomali).

```python
df["Deal_Ratio"] = df["Deal_Ratio"].clip(upper=1)
print(df["Deal_Ratio"].describe())
```

## 3.8 Deal Sensitivity Segmentation

**Tujuan:** Membagi customer jadi High/Low Deal Sensitivity berdasarkan percentile (top 25% = High).

```python
deal_q3 = np.percentile(df["Deal_Ratio"], 75)
print("Deal Ratio Q3:", deal_q3)

df["Deal_Sensitivity"] = np.where(df["Deal_Ratio"] > deal_q3, "High Deal Sensitivity", "Low Deal Sensitivity")
print(df["Deal_Sensitivity"].value_counts())
```

## 3.9 Product Preference

**Tujuan:** Menentukan kategori produk dengan spending tertinggi per customer.

```python
product_cols = ["MntWines", "MntFruits", "MntMeatProducts", "MntFishProducts", "MntSweetProducts", "MntGoldProds"]
df["Product_Preference"] = df[product_cols].idxmax(axis=1)
print(df["Product_Preference"].value_counts())
```

## 3.10 Cek Edge Case Zero-Spending

**Tujuan:** Memastikan tidak ada customer dengan spending 0 di semua kategori (yang bisa membuat `idxmax` salah pilih default).

```python
zero_spending = df[df[product_cols].sum(axis=1) == 0]
print(len(zero_spending))
```

## 3.11 Relabel Product Preference

**Tujuan:** Mengubah nama kolom teknis (`MntWines`) menjadi label bisnis (`Wine Lover`).

```python
label_map = {
    "MntWines": "Wine Lover",
    "MntFruits": "Fruit Lover",
    "MntMeatProducts": "Meat Lover",
    "MntFishProducts": "Fish Lover",
    "MntSweetProducts": "Sweet Lover",
    "MntGoldProds": "Gold Lover"
}
df["Product_Preference"] = df["Product_Preference"].map(label_map)
print(df["Product_Preference"].value_counts())
```

## 3.12 RFM Scoring

**Tujuan:** Menghitung skor 1–5 (quintile) untuk Recency, Frequency, dan Monetary. Recency dibalik karena semakin kecil semakin baik.

```python
df["M_Score"] = pd.qcut(df["Total_Spending"], 5, labels=[1,2,3,4,5]).astype(int)
df["F_Score"] = pd.qcut(df["Purchase_Frequency"].rank(method="first"), 5, labels=[1,2,3,4,5]).astype(int)
df["R_Score"] = pd.qcut(df["Recency"].rank(method="first"), 5, labels=[5,4,3,2,1]).astype(int)

print(df[["R_Score", "F_Score", "M_Score"]].describe())
```

## 3.13 RFM Segmentation

**Tujuan:** Memetakan kombinasi R/F/M Score ke label segmen bisnis (Champions, Loyal, dst) berdasarkan rule eksplisit.

```python
def rfm_segment(row):
    r = row["R_Score"]
    fm = (row["F_Score"] + row["M_Score"]) / 2

    if r >= 4 and fm >= 4:
        return "Champions"
    elif r >= 3 and fm >= 3:
        return "Loyal Customers"
    elif r >= 3 and fm < 3:
        return "Potential Loyalist"
    elif r < 3 and fm >= 3:
        return "At Risk"
    else:
        return "Lost Customers"

df["RFM_Segment"] = df.apply(rfm_segment, axis=1)
print(df["RFM_Segment"].value_counts())
```

## 3.14 Retention Attention Flag

**Tujuan:** Menandai customer bernilai tinggi (Champions/Loyal) yang pernah komplain sebagai perhatian khusus retensi.

```python
df["Retention_Attention"] = np.where(
    (df["Complain"] == 1) & (df["RFM_Segment"].isin(["Champions", "Loyal Customers"])),
    "Retention Attention",
    "Normal"
)
print(df["Retention_Attention"].value_counts())
```

## 3.15 Campaign Accepted (Total)

**Tujuan:** Menjumlahkan total campaign yang diterima customer dari AcceptedCmp1–5.

```python
cmp_cols = ["AcceptedCmp1", "AcceptedCmp2", "AcceptedCmp3", "AcceptedCmp4", "AcceptedCmp5"]
df["Campaign_Accepted"] = df[cmp_cols].sum(axis=1)
print(df["Campaign_Accepted"].value_counts().sort_index())
```

## 3.16 Final Check & Export Fact_Customer_Clean

**Tujuan:** Memastikan seluruh kolom sudah lengkap, lalu menyimpan hasil sebagai output final tahap cleaning.

```python
print(df.columns.tolist())
print(df.shape)

df.to_csv(r"C:\Users\ahmad farid\Downloads\02_Customer_Personality_Analysis\fact_customer_clean.csv", index=False)
print("Saved.")
```

---

# 4. EDA / Pivot Analysis

## 4.1 Spending by Income Group & Age Group, Overall Response Rate

**Tujuan:** Melihat gambaran umum spending per segmen dan tingkat respons campaign keseluruhan.

```python
print(df.groupby("Income_Group")["Total_Spending"].mean())
print()
print(df.groupby("Age_Group")["Total_Spending"].mean())
print()
print(df["Response"].mean())
```

## 4.2 Campaign Acceptance Rate per Campaign

**Tujuan:** Membandingkan efektivitas Campaign 1–5.

```python
print(df[cmp_cols].mean())
```

## 4.3 Response Rate by Segment

**Tujuan:** Melihat apakah Age Group, Income Group, dan Education berasosiasi dengan Response.

```python
print(df.groupby("Age_Group")["Response"].mean())
print()
print(df.groupby("Income_Group")["Response"].mean())
print()
print(df.groupby("Education")["Response"].mean())
```

## 4.4 Response by Deal Sensitivity

**Tujuan:** Mengecek apakah Deal Sensitivity berasosiasi dengan Response.

```python
print(df.groupby("Deal_Sensitivity")["Response"].mean())
```

## 4.5 Spending by Product Category (Pareto Basis)

**Tujuan:** Melihat kontribusi tiap kategori produk terhadap total spending.

```python
category_spending = df[mnt_cols].sum().sort_values(ascending=False)
print(category_spending)
print()
print((category_spending / category_spending.sum() * 100).round(2))
```

## 4.6 RFM Pivot — Spending, Response, Complaint by Segment

**Tujuan:** Melihat karakteristik lengkap tiap RFM Segment.

```python
print(df.groupby("RFM_Segment")["Total_Spending"].mean().sort_values(ascending=False))
print()
print(df.groupby("RFM_Segment")["Response"].mean().sort_values(ascending=False))
print()
print(df.groupby("RFM_Segment")["Complain"].mean().sort_values(ascending=False))
```

## 4.7 Korelasi Income vs Spending

**Tujuan:** Mengukur kekuatan hubungan linear antara Income dan Total Spending secara statistik.

```python
print(df[["Income", "Total_Spending"]].corr())
```

## 4.8 Purchase Behavior by Channel

**Tujuan:** Melihat channel mana yang paling banyak dipakai dan channel mana yang berasosiasi dengan spending tertinggi.

```python
channel_cols = ["NumWebPurchases", "NumCatalogPurchases", "NumStorePurchases"]
print(df[channel_cols].sum())
print()
print(df[channel_cols].mean())
print()
df["Dominant_Channel"] = df[channel_cols].idxmax(axis=1)
print(df.groupby("Dominant_Channel")["Total_Spending"].mean())
print()
print(df["Dominant_Channel"].value_counts())
```

## 4.9 Pareto — Top 20% Customer Contribution

**Tujuan:** Mengukur seberapa besar kontribusi spending dari 20% customer teratas.

```python
df_sorted = df.sort_values("Total_Spending", ascending=False)
top_20_pct = int(len(df_sorted) * 0.2)
top_20_spending = df_sorted.head(top_20_pct)["Total_Spending"].sum()
total_spending = df["Total_Spending"].sum()

print(f"Top 20% customers ({top_20_pct} orang) menyumbang: {top_20_spending / total_spending * 100:.2f}% dari total spending")
```

## 4.10 Responder vs Non-Responder Comparison

**Tujuan:** Membandingkan profil customer yang merespons vs tidak merespons campaign.

```python
print(df.groupby("Response")[["Total_Spending", "Income", "Purchase_Frequency", "Recency"]].mean())
```

## 4.11 Product Preference by Income Group

**Tujuan:** Melihat apakah preferensi produk berbeda antar kelompok Income.

```python
print(pd.crosstab(df["Income_Group"], df["Product_Preference"]))
```

---

# 5. Classification Model — Prediksi Response

## 5.1 Feature Selection & Encoding (Versi Awal)

**Tujuan:** Menyiapkan fitur dan target untuk model, meng-encode kolom kategorikal.

```python
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import LabelEncoder

features = [
    "Age", "Income", "Kidhome", "Teenhome", "Recency",
    "Total_Spending", "Purchase_Frequency", "Deal_Ratio",
    "NumWebVisitsMonth", "Complain",
    "R_Score", "F_Score", "M_Score"
]
categorical = ["Education", "Marital_Status"]

X = df[features + categorical].copy()
y = df["Response"]

for col in categorical:
    le = LabelEncoder()
    X[col] = le.fit_transform(X[col])

print(X.shape, y.shape)
print(y.value_counts(normalize=True))
```

## 5.2 Train/Test Split (Stratified)

**Tujuan:** Membagi data latih dan uji dengan menjaga proporsi target (85/15) tetap konsisten.

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
print(X_train.shape, X_test.shape)
print(y_train.value_counts(normalize=True))
print(y_test.value_counts(normalize=True))
```

## 5.3 Training Logistic Regression (Versi Awal)

**Tujuan:** Melatih model klasifikasi baseline dengan penyeimbangan kelas karena data imbalance.

```python
from sklearn.linear_model import LogisticRegression
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

log_reg = LogisticRegression(class_weight="balanced", random_state=42)
log_reg.fit(X_train_scaled, y_train)

y_pred = log_reg.predict(X_test_scaled)
```

## 5.4 Evaluasi Model (Versi Awal)

**Tujuan:** Mengukur performa model dengan metric yang sesuai untuk data imbalance (bukan hanya Accuracy).

```python
from sklearn.metrics import classification_report, roc_auc_score

print(classification_report(y_test, y_pred))
print("AUC-ROC:", roc_auc_score(y_test, log_reg.predict_proba(X_test_scaled)[:,1]))
```

## 5.5 Feature Importance (Versi Awal)

**Tujuan:** Melihat faktor apa saja yang paling berasosiasi dengan Response.

```python
coef_df = pd.DataFrame({
    "Feature": X.columns,
    "Coefficient": log_reg.coef_[0]
}).sort_values("Coefficient", ascending=False)

print(coef_df)
```

## 5.6 Feature Selection Versi Bersih (Tanpa Multicollinearity)

**Tujuan:** Mengulang model tanpa `M_Score`/`F_Score` karena redundan dengan `Total_Spending`/`Purchase_Frequency`, supaya feature importance lebih stabil diinterpretasi.

```python
features_clean = [
    "Age", "Income", "Kidhome", "Teenhome", "Recency",
    "Total_Spending", "Purchase_Frequency", "Deal_Ratio",
    "NumWebVisitsMonth", "Complain", "R_Score"
]
X2 = df[features_clean + categorical].copy()
for col in categorical:
    le = LabelEncoder()
    X2[col] = le.fit_transform(X2[col])

X2_train, X2_test, y_train2, y_test2 = train_test_split(X2, y, test_size=0.2, random_state=42, stratify=y)
X2_train_scaled = scaler.fit_transform(X2_train)
X2_test_scaled = scaler.transform(X2_test)

log_reg2 = LogisticRegression(class_weight="balanced", random_state=42)
log_reg2.fit(X2_train_scaled, y_train2)

coef_df2 = pd.DataFrame({"Feature": X2.columns, "Coefficient": log_reg2.coef_[0]}).sort_values("Coefficient", ascending=False)
print(coef_df2)
print()
print("AUC-ROC:", roc_auc_score(y_test2, log_reg2.predict_proba(X2_test_scaled)[:,1]))
```

> **Catatan:** `log_reg2`, `X2`, `scaler`, dan `features_clean` dari sini yang dipakai untuk perhitungan Priority Score di Section 8.

---

# 6. Clustering — Data-Driven Customer Segmentation

## 6.1 Pilih Fitur & Scaling (Percobaan Awal)

**Tujuan:** Menyiapkan fitur numerik untuk clustering, di-scale supaya skala antar fitur setara.

```python
from sklearn.preprocessing import StandardScaler

cluster_features = ["Income", "Total_Spending", "Recency", "Purchase_Frequency", "Deal_Ratio"]
X_cluster = df[cluster_features].copy()

scaler_cluster = StandardScaler()
X_cluster_scaled = scaler_cluster.fit_transform(X_cluster)

print(X_cluster.describe())
```

## 6.2 Elbow Method (Percobaan Awal)

**Tujuan:** Mencari jumlah cluster optimal berdasarkan penurunan inertia.

```python
from sklearn.cluster import KMeans

inertia = []
k_range = range(2, 9)

for k in k_range:
    km = KMeans(n_clusters=k, random_state=42, n_init=10)
    km.fit(X_cluster_scaled)
    inertia.append(km.inertia_)

for k, val in zip(k_range, inertia):
    print(k, round(val, 2))
```

## 6.3 Deteksi Income Outlier Ekstrem

**Tujuan:** Menemukan penyebab distribusi Income yang aneh (max jauh dari Q3) sebelum clustering final.

```python
print(df[df["Income"] > 200000][["ID", "Income"]])
```

## 6.4 Drop Income Outlier

**Tujuan:** Menghapus 1 baris dengan Income anomali (666,666) yang bisa merusak hasil clustering.

```python
df = df[df["Income"] <= 200000]
print(df.shape)
```

## 6.5 Ulangi Scaling & Elbow Method (Data Bersih)

**Tujuan:** Mengulang persiapan clustering setelah data bersih dari outlier ekstrem.

```python
X_cluster = df[cluster_features].copy()
X_cluster_scaled = scaler_cluster.fit_transform(X_cluster)

inertia = []
k_range = range(2, 9)
for k in k_range:
    km = KMeans(n_clusters=k, random_state=42, n_init=10)
    km.fit(X_cluster_scaled)
    inertia.append(km.inertia_)

for k, val in zip(k_range, inertia):
    print(k, round(val, 2))

print(df[cluster_features].describe())
```

## 6.6 Silhouette Score

**Tujuan:** Memvalidasi jumlah cluster optimal secara lebih objektif dibanding Elbow Method saja.

```python
from sklearn.metrics import silhouette_score

for k in range(2, 7):
    km = KMeans(n_clusters=k, random_state=42, n_init=10)
    labels = km.fit_predict(X_cluster_scaled)
    score = silhouette_score(X_cluster_scaled, labels)
    print(k, round(score, 4))
```

## 6.7 Fit Model Final (k=4)

**Tujuan:** Melatih model K-Means final dan melihat profil tiap cluster.

```python
kmeans_final = KMeans(n_clusters=4, random_state=42, n_init=10)
df["Cluster"] = kmeans_final.fit_predict(X_cluster_scaled)

print(df.groupby("Cluster")[cluster_features].mean())
print()
print(df["Cluster"].value_counts())
```

## 6.8 Validasi Silang Cluster vs RFM Segment

**Tujuan:** Mengecek apakah hasil clustering data-driven konsisten atau melengkapi RFM Segment yang sudah dibuat manual.

```python
print(pd.crosstab(df["Cluster"], df["RFM_Segment"]))
```

## 6.9 Beri Nama Bisnis pada Cluster

**Tujuan:** Mengubah label angka cluster (0,1,2,3) jadi nama yang mudah dipahami untuk pelaporan bisnis.

```python
cluster_names = {
    0: "Premium Active Customers",
    2: "Premium At-Risk Customers",
    1: "Price-Sensitive Dormant Customers",
    3: "Price-Sensitive Active Customers"
}
df["Cluster_Name"] = df["Cluster"].map(cluster_names)
print(df["Cluster_Name"].value_counts())
```

---

# 7. Cross Analysis

## 7.1 Cluster vs Campaign Response

**Tujuan:** Melihat cluster mana yang paling responsif terhadap campaign secara keseluruhan.

```python
print(df.groupby("Cluster_Name")["Response"].mean().sort_values(ascending=False))
```

## 7.2 Cluster vs Product Preference

**Tujuan:** Melihat apakah preferensi produk berbeda antar tipe cluster.

```python
print(pd.crosstab(df["Cluster_Name"], df["Product_Preference"]))
```

## 7.3 Cluster vs Spending & RFM Segment (dengan Nama)

**Tujuan:** Merangkum ulang kontribusi spending dan komposisi RFM per cluster menggunakan nama bisnis.

```python
print(df.groupby("Cluster_Name")["Total_Spending"].agg(["mean", "sum"]))
print()
print(pd.crosstab(df["Cluster_Name"], df["RFM_Segment"]))
```

## 7.4 Campaign × Segment — Acceptance Rate per Campaign per Cluster

**Tujuan:** Menentukan campaign mana yang paling efektif untuk masing-masing cluster (dasar strategi personalisasi campaign).

```python
print(df.groupby("Cluster_Name")[cmp_cols + ["Response"]].mean().round(4))
```

---

# 8. Customer Value × Risk Framework & Priority Score

## 8.1 Value-Risk Tier Segmentation

**Tujuan:** Mengklasifikasikan customer ke kuadran Value × Risk (Critical, Maintain, Grow, Low Priority) berdasarkan median Spending dan Recency.

```python
value_threshold = df["Total_Spending"].median()
risk_threshold = df["Recency"].median()

df["Value_Tier"] = np.where(df["Total_Spending"] >= value_threshold, "High", "Low")
df["Risk_Tier"] = np.where(df["Recency"] >= risk_threshold, "High", "Low")

priority_map = {
    ("High", "High"): "Critical",
    ("High", "Low"): "Maintain",
    ("Low", "Low"): "Grow",
    ("Low", "High"): "Low Priority"
}

df["Priority_Tier"] = df.apply(lambda r: priority_map[(r["Value_Tier"], r["Risk_Tier"])], axis=1)
print(df["Priority_Tier"].value_counts())
print()
print(df.groupby("Priority_Tier")["Total_Spending"].sum())
```

## 8.2 Priority Score — Kombinasi Response Probability × Value × Risk

**Tujuan:** Menghitung skor prioritas targeting campaign dengan menggabungkan hasil model classification, nilai customer, dan tingkat risiko. Ini adalah scoring framework berbasis asumsi bisnis (bobot setara antar komponen), bukan model prediktif objektif.

```python
X_full = df[features_clean + categorical].copy()
for col in categorical:
    le = LabelEncoder()
    X_full[col] = le.fit_transform(X_full[col])
X_full_scaled = scaler.transform(X_full)

df["Response_Probability"] = log_reg2.predict_proba(X_full_scaled)[:, 1]

df["Value_Score"] = (df["Total_Spending"] - df["Total_Spending"].min()) / (df["Total_Spending"].max() - df["Total_Spending"].min())
df["Risk_Weight"] = (df["Recency"] - df["Recency"].min()) / (df["Recency"].max() - df["Recency"].min())

df["Priority_Score"] = df["Response_Probability"] * df["Value_Score"] * (1 + df["Risk_Weight"])

top_100 = df.sort_values("Priority_Score", ascending=False).head(100)
print(top_100[["ID", "Response_Probability", "Value_Score", "Risk_Weight", "Priority_Score", "Cluster_Name", "RFM_Segment"]].head(20))
print()
print(top_100["Cluster_Name"].value_counts())
```

---

# Ringkasan Alur Eksekusi

```text
Load CSV (sep="\t")
   ↓
Data Cleaning (missing, duplicate, dtype, age outlier, business rule, zero-variance, text standardization)
   ↓
Helper Table (Age Group, Income Group, Total Spending, Purchase Frequency, Deal Ratio, Product Preference, RFM Scoring & Segmentation, Retention Flag)
   ↓
Export fact_customer_clean.csv
   ↓
EDA / Pivot Analysis (groupby per segmen, korelasi, Pareto, channel behavior)
   ↓
Classification Model (Logistic Regression → Response Prediction)
   ↓
Clustering (K-Means → Data-Driven Segmentation, k=4)
   ↓
Cross Analysis (Cluster × Campaign, Cluster × Product, Cluster × RFM)
   ↓
Value × Risk Framework
   ↓
Priority Score (Top 100 Target Customer)
```
