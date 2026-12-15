# Tugas UAS: Implementasi K-Means Clustering, PCA, & Q-Learning from Scratch

Repositori ini berisi pengerjaan Tugas Ujian Akhir Semester (UAS) mata kuliah **Machine Learning** menggunakan pendekatan implementasi algoritma secara mandiri (*from scratch*) dengan pustaka `numpy`, `pandas`, dan `matplotlib` (tanpa menggunakan modul algoritma siap pakai dari `scikit-learn` pada bagian inti).

## Identitas Mahasiswa
* **Nama Lengkap** : Muhammad Raafi
* **NIM** : 241011401647
* **Kelas** : Reg C (05TPLE005)
* **Random State** : `47` (2 digit terakhir NIM)

---

## Struktur Proyek & Dataset

Pastikan seluruh file dataset berada di dalam direktori kerja yang sama dengan file Jupyter Notebook agar seluruh sel kode dapat dijalankan secara berurutan (*Run All*) tanpa kendala path:

```text
├── Tugas_UAS_ML_241011401647.ipynb   # Notebook utama pengerjaan seluruh bagian soal
├── Kopi_Data_2.csv                   # Dataset Bagian A: Segmentasi pelanggan kedai kopi
├── Smartphone_Data_2.csv             # Dataset Bagian B: Spesifikasi smartphone untuk PCA + K-Means
├── Maze_Map_2.csv                    # Dataset Bagian C: Peta lingkungan labirin untuk Q-Learning
└── README.md                         # Dokumentasi proyek dan panduan eksekusi
```

---

## Ringkasan Pengerjaan per Bagian

1. **Bagian A – K-Means Clustering (`Kopi_Data_2.csv`)**
   * Eksplorasi data awal, pengecekan distribusi fitur, serta standardisasi data (*Z-score scaling*).
   * Implementasi kelas `KMeansScratch` menggunakan jarak Euclidean, pengujian sensitivitas inisialisasi centroid, *Elbow Method* (WCSS/Inertia), serta perhitungan *Silhouette Score* secara manual.
   * *Cluster profiling* untuk interpretasi segmen pelanggan kedai kopi dan simulasi prediksi pada data pelanggan baru.

2. **Bagian B – Principal Component Analysis (PCA) + K-Means (`Smartphone_Data_2.csv`)**
   * Implementasi `PCAScratch` melalui standardisasi fitur, perhitungan matriks kovarians, serta dekomposisi nilai eigen (*eigenvalues*) dan vektor eigen (*eigenvectors*).
   * Analisis *Explained Variance Ratio* untuk menentukan jumlah komponen utama optimal, dilanjutkan dengan pengelompokan (*clustering*) pada ruang fitur tereduksi serta visualisasi proyeksi 2D/3D.

3. **Bagian C – Reinforcement Learning: Q-Learning (`Maze_Map_2.csv`)**
   * Pemodelan lingkungan labirin (*Grid World*) beserta definisi *state*, *action* (Atas, Bawah, Kiri, Kanan), dan fungsi *reward*.
   * Implementasi agen `QLearningAgent` menggunakan kebijakan eksplorasi-eksploitasi ($\epsilon$-greedy) serta pembaruan persamaan Bellman.
   * Evaluasi kurva konvergensi *reward* per episode dan visualisasi jalur optimal (*optimal policy*) dari titik awal menuju tujuan.

4. **Bagian D – Analisis Konsep & Komparasi (Soal Bonus)**
   * Pembahasan teoretis mengenai asumsi dan keterbatasan algoritma K-Means, PCA, serta Q-Learning.
   * Komparasi hasil implementasi mandiri (*from scratch*) terhadap pustaka standar `scikit-learn`.

---

## Panduan Menjalankan di VS Code

1. Buka folder proyek di **Visual Studio Code**.
2. Pastikan ekstensi **Python** dan **Jupyter** dari Microsoft sudah terpasang.
3. Pilih kernel Python yang memiliki pustaka `numpy`, `pandas`, `matplotlib`, dan `scikit-learn` (untuk bagian evaluasi/komparasi).
4. Buka file `Tugas_UAS_ML_241011401647.ipynb` dan klik **Run All** pada toolbar bagian atas.