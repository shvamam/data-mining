# 05. Unsupervised Learning - Segmentasi Pelanggan Mall (K-Means)

Pengelompokan (clustering) pelanggan mall tanpa label menggunakan algoritma K-Means pada dataset dataset/Mall_Customers_Enhanced.csv berdasarkan pendapatan tahunan dan skor pengeluaran.

## Topik Utama

1. Persiapan Data:
   - Memuat dataset pelanggan mall dan memilih fitur Annual Income (k$) serta Spending Score (1-100).

2. Penentuan Jumlah Kluster Optimal:
   - Evaluasi Elbow Method (Inertia) dan Silhouette Score untuk k = 2 hingga k = 8.

3. Pemodelan dan Visualisasi Kluster:
   - Pelatihan K-Means dengan 5 kluster optimal.
   - Ringkasan profil rata-rata tiap kluster dan scatter plot segmentasi pelanggan beserta centroid.

## Berkas dan Implementasi

- mall_customer_clustering.ipynb: Notebook eksperimen segmentasi pelanggan menggunakan K-Means dan evaluasi Silhouette Score.
- dataset/Mall_Customers_Enhanced.csv: Dataset pelanggan mall.
