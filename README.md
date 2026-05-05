# 🗑️ Garbage Image Classification

Proyek deep learning untuk klasifikasi gambar sampah menggunakan transfer learning dengan MobileNetV2.

## 📊 Dataset
- **Jumlah Gambar:** 15,515 gambar
- **Jumlah Kelas:** 12 kategori sampah
- **Target Akurasi:** ≥ 95% (training & testing)

## 🎯 Fitur Utama
- **Model:** MobileNetV2 dengan Transfer Learning
- **Data Augmentation:** ImageDataGenerator untuk mencegah overfitting
- **Callbacks:** EarlyStopping, ReduceLROnPlateau, ModelCheckpoint
- **Optimisasi:** Batch Normalization, Dropout, Learning Rate Scheduling

## 📦 Format Model
- `best_model.keras` - Model Keras (full)
- `garbage_model.tflite` - TensorFlow Lite (mobile deployment)
- `garbage_tfjs/` - TensorFlow.js (web deployment)
- `save_model/` - SavedModel format (production)

## 🛠️ Requirements
```bash
pip install -r requirements.txt
```

Dependensi utama:
- TensorFlow 2.15.0
- NumPy
- Matplotlib
- Pillow
- split-folders

## 🚀 Cara Menggunakan

1. **Setup Environment:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Training:**
   - Jalankan notebook `notebook_improved_(1).ipynb`
   - Siapkan dataset dalam struktur folder terpisah untuk train/test/val

3. **Prediksi:**
   - Load model dari `best_model.keras`
   - Preprocessing gambar (resize, normalisasi)
   - Input ke model untuk prediksi

## 📁 Struktur Project
```
.
├── notebook_improved_(1).ipynb      # Notebook training utama
├── best_model.keras                  # Model terbaik
├── garbage_model.tflite             # Model mobile
├── save_model/                       # SavedModel format
├── garbage_tfjs/                     # Model web (TFJS)
├── requirements.txt                  # Dependencies
└── README.md
```

## 💡 Teknologi
- **Framework:** TensorFlow/Keras
- **Preprocessing:** ImageDataGenerator
- **Deployment:** Mobile (TFLite), Web (TFJS), Production (SavedModel)

---
*Dibuat dengan TensorFlow dan ❤️*
