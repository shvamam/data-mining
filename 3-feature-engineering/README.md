# 03. Feature Engineering

Bagian ini membahas teknik transformasi dan rekayasa fitur menggunakan dataset harga rumah (dataset/Housing.csv) agar model Machine Learning dapat mengekstrak pola secara optimal.

## Topik Utama

1. Categorical Encoding:
   - One-Hot Encoding dengan drop first pada fitur kategorikal (mainroad, guestroom, basement, hotwaterheating, airconditioning, prefarea, furnishingstatus).

2. Feature Scaling and Normalization:
   - RobustScaler pada fitur numerik agar tahan terhadap outlier menggunakan median dan IQR.

3. Feature Transformation and Creation:
   - Log Transformation (np.log1p) pada fitur price dan area untuk meredam skewness distribusi.
   - Interaction Features berupa price_per_sqft, total_rooms, dan area_per_room.

## Berkas dan Implementasi

- feature_engineering_pipeline.ipynb: Notebook eksperimen interaktif transformasi dan rekayasa fitur untuk dataset Housing.csv.
- dataset/Housing.csv: Dataset harga rumah.
