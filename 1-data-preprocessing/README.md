# 01. Data Preprocessing

Bagian ini membahas tahapan fundamental dalam Data Mining: Pembersihan dan Penyiapan Data Mentah menggunakan dataset pinjaman (dataset/loan.csv).

## Topik Utama

1. Handling Missing Values (Penanganan Nilai Kosong):
   - Pemeriksaan nilai kosong pada fitur numerik dan kategorikal.
   - Imputasi kategorikal menggunakan modus (SimpleImputer).
   - Imputasi numerik berbasis algoritma (KNNImputer).

2. Outlier Detection and Treatment (Deteksi Pencilan):
   - Identifikasi outlier pada fitur income menggunakan metode Interquartile Range (IQR).
   - Penanganan outlier dengan metode Capping (Winsorization).

3. Data Cleaning and Deduplication:
   - Penghapusan duplikasi baris.
   - Standardisasi format teks/kategori dan validasi rentang usia logis (18 - 85 tahun).

## Berkas dan Implementasi

- data_preprocessing_pipeline.ipynb: Notebook eksperimen interaktif langkah demi langkah untuk preprocessing data loan.csv.
- dataset/loan.csv: Dataset mentah informasi pemohon pinjaman.
