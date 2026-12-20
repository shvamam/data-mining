# 06. Deep Learning - Klasifikasi Bidak Catur (CNN)

Bagian ini membahas klasifikasi citra bidak catur menggunakan Convolutional Neural Network (CNN) dengan pendekatan transfer learning MobileNetV2.

## Topik Utama

1. Persiapan Dataset Citra Lokal:
   - Memuat 6 kelas citra bidak catur dari folder dataset/ (Bishop, King, Knight, Pawn, Queen, Rook).
   - Augmentasi data latih (rotasi dan flip horizontal), normalisasi piksel (rescale 1/255), serta pembagian 80% data latih dan 20% data validasi.

2. Arsitektur dan Pelatihan Model:
   - Menggunakan pre-trained MobileNetV2 (ImageNet) dengan layer dasar yang dibekukan (frozen) dan lapisan klasifikasi baru (GlobalAveragePooling2D, Dense ReLU, dan Softmax 6 kelas).
   - Pelatihan model dengan optimizer Adam dan loss categorical_crossentropy.

3. Evaluasi dan Uji Prediksi:
   - Visualisasi kurva Training dan Validation Accuracy serta Loss.
   - Evaluasi Classification Report dan Confusion Matrix pada data validasi.
   - Antarmuka uji prediksi lokal opsional menggunakan Gradio.

## Berkas dan Implementasi

- Klasifikasi_catur.ipynb: Notebook klasifikasi citra bidak catur menggunakan TensorFlow/Keras (MobileNetV2).
- dataset/: Folder dataset citra bidak catur yang terdiri dari 6 subfolder kelas (Bishop, King, Knight, Pawn, Queen, Rook).
