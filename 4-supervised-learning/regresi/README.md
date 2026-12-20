# 04. Supervised Learning - Regresi Harga Rumah

Bagian ini membahas pemodelan regresi linear untuk memprediksi harga rumah menggunakan dataset dataset/hargarumah.csv.

## Topik Utama

1. Persiapan Data:
   - Memuat dataset harga rumah dengan fitur Luas_Bangunan, Jumlah_Kamar, Lokasi, Usia_Bangunan, dan target Harga.
   - Encoding fitur kategorikal Lokasi menggunakan One-Hot Encoding.
   - Pembagian data latih (80%) dan data uji (20%).

2. Pemodelan dan Evaluasi:
   - Pelatihan model Linear Regression menggunakan scikit-learn.
   - Evaluasi performa model menggunakan metrik R2 Score, MAE, dan RMSE.
   - Visualisasi perbandingan nilai harga aktual terhadap hasil prediksi.

## Berkas dan Implementasi

- regresi_harga_rumah.ipynb: Notebook eksperimen prediksi harga rumah menggunakan Linear Regression.
- dataset/hargarumah.csv: Dataset harga rumah.
