# Data Mining & Machine Learning Portfolio

Repositori ini berisi kumpulan implementasi modul Data Mining, Machine Learning, dan Deep Learning secara bertahap mulai dari pembersihan data, eksplorasi data, rekayasa fitur, supervised learning (regresi dan klasifikasi), unsupervised learning (clustering), hingga klasifikasi citra menggunakan Convolutional Neural Network (CNN).

## Struktur Modul

| Modul | Topik | Metode dan Algoritma | Dataset dan Studi Kasus |
| :--- | :--- | :--- | :--- |
| 01 | [Data Preprocessing](./1-data-preprocessing/) | Deduplikasi, standardisasi teks, validasi usia, IQR outlier capping, SimpleImputer, KNNImputer | [Loan Dataset](./1-data-preprocessing/data_preprocessing_loan.ipynb) |
| 02 | [Exploratory Data Analysis](./2-exploratory-data-analysis/) | Statistik deskriptif, distribusi fitur, visualisasi, matriks korelasi | [Loan EDA](./2-exploratory-data-analysis/eda_loan.ipynb) |
| 03 | [Feature Engineering](./3-feature-engineering/) | Feature creation, log transformation (log1p), RobustScaler, One-Hot Encoding, ColumnTransformer | [Housing Dataset](./3-feature-engineering/feature_engineering_housing.ipynb) |
| 04a | [Supervised Learning - Regresi](./4-supervised-learning/regresi/) | Linear Regression, One-Hot Encoding, evaluasi R2, MAE, dan RMSE | [Prediksi Harga Rumah](./4-supervised-learning/regresi/regresi_harga_rumah.ipynb) |
| 04b | [Supervised Learning - Klasifikasi](./4-supervised-learning/klasifikasi/) | StandardScaler, Support Vector Classifier (SVC), Classification Report, ROC AUC, Confusion Matrix | [Klasifikasi Cuaca (Rainfall)](./4-supervised-learning/klasifikasi/klasifikasi_cuaca_rainfall.ipynb) |
| 05 | [Unsupervised Learning](./5-unsupervised-learning/) | K-Means Clustering, Elbow Method, Silhouette Score, profil kluster | [Segmentasi Pelanggan Mall](./5-unsupervised-learning/mall_customer_clustering.ipynb) |
| 06 | [Deep Learning](./6-deep-learning/) | CNN Transfer Learning (MobileNetV2), augmentasi citra, evaluasi klasifikasi citra | [Klasifikasi Bidak Catur](./6-deep-learning/klasifikasi_catur_deep_learning.ipynb) |

## Ringkasan Tiap Modul

1. [1-data-preprocessing](./1-data-preprocessing/)
   Membersihkan dataset pinjaman (loan.csv) melalui penghapusan duplikasi, standardisasi teks, validasi rentang usia logis, penanganan outlier dengan metode IQR, serta imputasi nilai kosong menggunakan SimpleImputer dan KNNImputer.

2. [2-exploratory-data-analysis](./2-exploratory-data-analysis/)
   Melakukan eksplorasi awal pada dataset pinjaman (loan.csv) untuk memahami statistik deskriptif, distribusi kategori, perbandingan status pinjaman, dan korelasi antar variabel numerik.

3. [3-feature-engineering](./3-feature-engineering/)
   Menerapkan rekayasa fitur pada dataset harga rumah (Housing.csv) berupa pembuatan fitur turunan, transformasi logaritma untuk meredam skewness, penskalaan dengan RobustScaler, dan One-Hot Encoding dalam ColumnTransformer.

4. [4-supervised-learning](./4-supervised-learning/)
   - [regresi](./4-supervised-learning/regresi/): Memprediksi harga rumah (hargarumah.csv) menggunakan Linear Regression dan mengevaluasi hasil dengan R2 Score, MAE, serta RMSE.
   - [klasifikasi](./4-supervised-learning/klasifikasi/): Mengklasifikasikan kondisi cuaca harian (rainfall.csv) menjadi Rainy atau Sunny menggunakan pipeline StandardScaler dan Support Vector Classifier (SVC).

5. [5-unsupervised-learning](./5-unsupervised-learning/)
   Melakukan segmentasi pelanggan mall (Mall_Customers_Enhanced.csv) menggunakan K-Means Clustering dengan penentuan jumlah kluster optimal melalui Elbow Method dan Silhouette Score.

6. [6-deep-learning](./6-deep-learning/)
   Mengklasifikasikan citra 6 jenis bidak catur (Bishop, King, Knight, Pawn, Queen, Rook) dari folder dataset lokal menggunakan transfer learning MobileNetV2 (TensorFlow/Keras).

## Panduan Menjalankan Proyek

1. Buat dan aktifkan virtual environment (disarankan Python 3.10 sampai 3.12 agar kompatibel dengan TensorFlow):

```bash
python -m venv venv
venv\Scripts\activate
```

2. Instal seluruh dependensi dari requirements.txt:

```bash
pip install -r requirements.txt
```

3. Jalankan Jupyter Notebook atau buka file .ipynb langsung melalui VS Code:

```bash
jupyter notebook
```
