# UAS Machine Learning

## Identitas Mahasiswa
- **Nama:** Hesti Novyanti
- **NIM:** 241011400285
- **Kelas:** 05 TPLM 005 (REG B)

## Ringkasan Hasil Pengerjaan

### Bagian A – K-Means (Data Kopi)
- Jumlah cluster terpilih (K): 4
- Silhouette Score: 0.6325
- Metode yang digunakan: Elbow Method dan Silhouette Score.

### Bagian B – PCA + K-Means (Data Smartphone)
- Jumlah cluster terpilih (K): 4
- Silhouette Score PCA: 0.7091
- Explained Variance 2 komponen utama: 78.95%
- Jumlah komponen untuk mencapai lebih dari 80% variansi: 3 komponen.
- Profiling dilakukan berdasarkan 7 fitur smartphone.

### Bagian C – Q-Learning (Maze)
- Algoritma: Q-Learning
- Learning rate (alpha): 0.1
- Discount factor (gamma): 0.9
- Epsilon awal: 1.0
- Epsilon decay: 0.99
- Jumlah episode: 500
- Jalur hasil pembelajaran: 0 → 9 → 18 → 19 → 20 → 29 → 38 → 37 → 36 → 45 → 54
- Jumlah langkah: 10
- Total reward: 11

### Bagian D – Pemahaman Konsep
- Soal D1 sampai D5 telah dikerjakan.

### Bonus – Perbandingan dengan Scikit-Learn
- Perbandingan hasil clustering manual dengan Scikit-Learn telah dilakukan.
- Hasil clustering PCA manual dan clustering 7 fitur manual memiliki kesamaan 118 dari 120 smartphone (98,33%).

## File Repository
- `tugas_UAS.ipynb` – Notebook pengerjaan UAS.
- `Kopi_Data.csv` – Dataset kopi.
- `Smartphone_Data.csv` – Dataset smartphone.
- `Maze_Map.csv` – Dataset maze.
