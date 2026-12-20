# 04. Supervised Learning - Klasifikasi Kondisi Cuaca (Rainfall)

Bagian ini membahas pemodelan klasifikasi biner menggunakan Support Vector Classifier (SVC) untuk memprediksi kondisi cuaca (Rainy atau Sunny) berdasarkan dataset dataset/rainfall.csv.

## Topik Utama

1. Persiapan dan Pembersihan Data:
   - Memuat dataset curah hujan dengan fitur rainfall, temperature, humidity, wind_speed, dan target weather_condition.
   - Menghapus baris dengan nilai kosong sebelum pemodelan.
   - Encoding target menjadi biner (Rainy = 1, Sunny = 0) serta pembagian data latih (80%) dan data uji (20%) secara stratified.

2. Pemodelan dan Evaluasi:
   - Standardisasi fitur numerik dengan StandardScaler dan pelatihan model SVC (kernel RBF) dalam satu pipeline scikit-learn.
   - Evaluasi model menggunakan Classification Report (Precision, Recall, F1-Score), ROC AUC Score, Confusion Matrix, dan ROC Curve.

## Berkas dan Implementasi

- klasifikasi_cuaca_rainfall.ipynb: Notebook eksperimen klasifikasi kondisi cuaca menggunakan Support Vector Classifier (SVC).
- dataset/rainfall.csv: Dataset pengamatan cuaca harian.
