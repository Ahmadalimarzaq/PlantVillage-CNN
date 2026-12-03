# PlantVillage CNN - Plant Disease Classification

## Deskripsi Proyek
Proyek ini merupakan implementasi arsitektur Convolutional Neural Network (CNN) untuk mengklasifikasikan penyakit daun tanaman menggunakan dataset PlantVillage.

Model CNN dibangun dan dilatih dari awal (*training from scratch*) menggunakan PyTorch dan Google Colab.

## Dataset
- Nama: PlantVillage
- Jumlah gambar: 54.305
- Jumlah kelas: 38
- Format gambar: JPG

### Pembagian Dataset

| Data        | Jumlah |
| Training    | 34.755 |
| Validation  | 10.861 |
| Testing     | 8.689  |
| Total       | 54.305 |

Dataset tidak disertakan dalam repository karena ukuran file yang besar.

## Arsitektur Model
Model menggunakan empat convolution block dengan konfigurasi:
- Input gambar: 224 × 224 × 3
- Conv2D: 32 filter
- Conv2D: 64 filter
- Conv2D: 128 filter
- Conv2D: 256 filter
- Aktivasi: ReLU
- Pooling: MaxPooling2D
- Dropout: 0.5
- Output: 38 kelas

Jumlah parameter: 26.098.534.

## Konfigurasi Training

| Parameter | Nilai |
|---|---|
| Framework | PyTorch |
| Optimizer | Adam |
| Loss Function | CrossEntropyLoss |
| Learning Rate | 0.001 |
| Epoch | 10 |
| Batch Size | 32 |
| GPU | NVIDIA Tesla T4 |

## Hasil Evaluasi

Model CNN yang telah dilatih tersedia untuk diunduh melalui Google Drive.

- **Nama file: best_model.pth
- **Arsitektur: Custom CNN
- **Jumlah kelas: 38
- **Download model: [Klik di sini untuk mengunduh model](https://drive.google.com/drive/folders/14-POt-RodjNMhV81ZYfjQuxFWW3OCAe6?usp=sharing)

Pastikan file model diunduh sebelum menjalankan proses inferensi.
| Metrik | Hasil |
|---|---:|
| Test Accuracy | 96.48% |
| Macro Precision | 95.45% |
| Macro Recall | 94.77% |
| Macro F1-Score | 95.06% |

Model CNN yang telah dilatih tersedia untuk diunduh melalui Google Drive.

- **Nama file:** `best_model.pth`
- **Arsitektur:** Custom CNN
- **Jumlah kelas:** 38
- **Download model:** [Klik di sini untuk mengunduh model](MASUKKAN_LINK_GOOGLE_DRIVE_KAMU)

### Grafik Training

![Training Graph](results/training_graph.png)

### Confusion Matrix

![Confusion Matrix](results/confusion_matrix.png)

## Struktur Repository
## Struktur Repository

```text
PlantVillage-CNN/
├── PlantVillage_CNN_Classification.ipynb
├── results/
│   ├── classification_report.csv
│   ├── confusion_matrix.png
│   ├── training_graph.png
│   └── training_history.csv
└── README.md
```


## Teknologi
- Python
- PyTorch
- Torchvision
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Cara Menjalankan
1. Buka notebook `PlantVillage_CNN_Classification.ipynb` menggunakan Google Colab.
2. Siapkan dataset PlantVillage dengan struktur folder `train` dan `val`.
3. Jalankan setiap cell secara berurutan.
4. Lakukan training dan evaluasi model.

## Catatan
Proyek ini dibuat untuk memenuhi tugas individu mata kuliah Deep Learning. Hasil klasifikasi merupakan prediksi model berdasarkan dataset yang digunakan.
