# Business Recommendations — Marketing Campaign & Customer Analytics

Dokumen ini adalah pengganti "Sheet 5" di Power BI — berisi rekomendasi bisnis final yang merangkum temuan dari 4 dashboard (Executive Overview, Customer Segmentation, Campaign Performance, Customer Behavior & Product), termasuk hasil Value × Risk Framework dan Priority Score.

---

# 1. Ringkasan Lintas Dashboard

| Dashboard | Temuan Kunci |
|---|---|
| Executive Overview | Income adalah pembeda nilai customer terkuat; Response Rate keseluruhan 15% |
| Customer Segmentation | RFM "At Risk" terbagi jadi 2 sub-kelompok Income berbeda saat divalidasi dengan Clustering |
| Campaign Performance | Campaign 4 terbaik (7.41%), Campaign 2 terlemah (1.36%); Income & Education adalah prediktor response terkuat |
| Customer Behavior & Product | Wine + Meat = 77.8% spending; pola bell-shaped antara Purchase Frequency dan Spending |

---

# 2. Customer Value × Risk Priority

Berdasarkan Value-Risk Framework (median Total_Spending dan Recency sebagai threshold):

| Priority Tier | Jumlah Customer | Karakteristik |
|---|---|---|
| **Critical** | 573 | High value, high risk (spending tinggi, sudah lama tidak transaksi) |
| Maintain | 534 | High value, low risk (spending tinggi, masih aktif) |
| Grow | 547 | Low value, low risk (spending rendah, masih aktif) |
| Low Priority | 558 | Low value, high risk (spending rendah, sudah lama tidak transaksi) |

**Finding:** Kelompok **Critical** (573 customer, 25.9% dari populasi) menyimpan nilai bisnis besar namun berisiko hilang — ini prioritas nomor satu untuk retention campaign.

## Priority Score — Top Targeting Candidates

Priority Score (`Response_Probability × Value_Score × (1 + Risk_Weight)`) mengidentifikasi customer yang paling layak ditargetkan campaign berikutnya, menggabungkan hasil model prediksi, nilai historis, dan urgensi risiko.

> **Catatan metodologi:** Priority Score adalah scoring framework berbasis asumsi bisnis (bobot setara antar komponen), bukan model prediktif objektif. Top 100 customer berdasarkan skor ini didominasi penuh oleh cluster **Premium Active** dan **Premium At-Risk** — mengonfirmasi bahwa fokus re-engagement seharusnya diarahkan ke customer bernilai tinggi.

---

# 3. Prioritization Matrix

| Kuadran | Kategori | Rekomendasi Konkret |
|---|---|---|
| High Impact – Low Effort | **Quick Wins** | Targetkan Top 100 Priority Score dengan format Campaign 1/5 |
| High Impact – High Effort | **Strategic Projects** | Program re-engagement sistematis untuk seluruh Premium At-Risk (520 customer) |
| Low Impact – Low Effort | **Nice to Have** | Personalisasi minor untuk Price-Sensitive Active |
| Low Impact – High Effort | **Avoid** | Investasi besar di Campaign 2 tanpa evaluasi ulang konten/targeting |

---

# 4. Recommendations

## Short-Term Actions

- Luncurkan targeted re-engagement campaign untuk **Top 100 Priority Score customer**, menggunakan format Campaign 1/5 (terbukti paling efektif untuk segmen Premium).
- Evaluasi ulang konten dan targeting **Campaign 2** sebelum digunakan kembali — acceptance rate-nya signifikan lebih rendah (1.36% vs rata-rata 7%+ campaign lain).
- Jalankan deal-based campaign untuk **Price-Sensitive Active Customers**, memanfaatkan Deal Ratio tinggi mereka sebagai daya tarik utama.

## Medium-Term Actions

- Bangun strategi campaign personalisasi berbasis **Cluster Name** (Premium Active, Premium At-Risk, Price-Sensitive Active, Price-Sensitive Dormant), bukan segmentasi generik satu-untuk-semua.
- Prioritaskan retensi untuk seluruh kelompok **Critical** (573 customer) di Value × Risk Framework — kombinasikan dengan RFM "At Risk" dan Cluster "Premium At-Risk" untuk daftar target yang presisi.
- Cross-sell Wine & Meat premium line ke High Income customer; eksplorasi cross-selling Gold/Fish ke Low Income customer yang sudah menunjukkan minat.
- Gunakan kombinasi **Income + Education + Recency** (bukan satu kriteria saja) saat menyusun target list campaign berikutnya, sesuai temuan feature importance model.

## Long-Term Actions

- Bangun customer lifecycle strategy berbasis kombinasi **RFM + Clustering**, bukan RFM murni — clustering terbukti memberi nuansa tambahan yang tidak tertangkap RFM saja (mis. sub-kelompok Income dalam segmen "At Risk").
- Lakukan RFM-based retention monitoring berkelanjutan (bukan predictive churn modeling murni, karena dataset tidak memiliki label churn aktual).
- Evaluasi kebutuhan data tambahan (Campaign Cost, Incremental Revenue, Control Group) sebelum eksplorasi Customer Lifetime Value modeling atau Campaign ROI di iterasi berikutnya.
- Investigasi lebih lanjut pola bell-shaped antara Purchase Frequency dan Spending — pahami apa yang membedakan customer di rentang frekuensi optimal (15-20).

## Expected Business Impact

- **Customer Spending Impact:** Potensi mempertahankan hingga 47.5% dari total Customer Spending yang saat ini berada pada kelompok Critical/berisiko.
- **Customer Impact:** Fokus sumber daya campaign ke ~1000 customer Premium (bukan menyebar rata ke seluruh 2212 customer) untuk efisiensi targeting.
- **Retention Impact:** Program re-engagement terarah pada Premium At-Risk (520 customer, kontribusi spending 604,833) berpotensi menyelamatkan nilai bisnis signifikan yang saat ini berisiko hilang.
- **Campaign Efficiency Impact:** Perbaikan atau penghentian Campaign 2, dikombinasikan dengan replikasi format Campaign 4, berpotensi menaikkan acceptance rate rata-rata secara keseluruhan.

---

# 5. Batasan & Catatan Metodologi

- Seluruh insight bersifat **asosiatif**, bukan causal — dataset bukan data eksperimen dengan control group.
- "Risk" pada Value-Risk Framework dan Cluster "At-Risk" adalah proxy berbasis Recency (RFM-based retention risk), bukan prediksi churn aktual.
- Priority Score adalah scoring framework berbasis asumsi bisnis, bukan model prediktif objektif — bobot dapat disesuaikan sesuai strategi bisnis aktual.
- Campaign ROI, Customer Lifetime Value, dan Predictive Churn Modeling murni **tidak dihitung** karena dataset tidak menyediakan Campaign Cost, Incremental Revenue, Profit, atau Control Group.

---

*Dokumen ini melengkapi 4 dashboard interaktif (Executive Overview, Customer Segmentation, Campaign Performance, Customer Behavior & Product) yang dibangun di Power BI menggunakan `Customer_Analytics.csv` sebagai sumber data tunggal.*
