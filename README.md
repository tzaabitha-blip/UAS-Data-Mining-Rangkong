# Perbandingan K-Means dan DBSCAN untuk Mengidentifikasi Pola Persebaran dan Konsentrasi Catatan Kemunculan Burung Rangkong di Indonesia

## Deskripsi Penelitian

Penelitian ini membahas perbandingan algoritma K-Means dan Density-Based Spatial Clustering of Applications with Noise (DBSCAN) untuk mengidentifikasi pola persebaran dan konsentrasi catatan kemunculan burung rangkong (Bucerotidae) di Indonesia.

Penelitian juga menerapkan pendekatan Hybrid DBSCAN-K-Means, yaitu menggabungkan DBSCAN untuk mengidentifikasi dan memisahkan titik noise, kemudian menerapkan K-Means pada titik yang tersisa.

Data penelitian diperoleh dari Global Biodiversity Information Facility (GBIF) dengan cakupan periode 2015–2025 sebanyak 14.541 catatan kemunculan.

## Tujuan Penelitian

1. Mengidentifikasi pola persebaran dan konsentrasi catatan kemunculan burung rangkong di Indonesia.
2. Membandingkan hasil pengelompokan menggunakan algoritma K-Means dan DBSCAN.
3. Menganalisis hasil pengelompokan menggunakan pendekatan Hybrid DBSCAN-K-Means.

## Sumber Dataset

Dataset diperoleh dari Global Biodiversity Information Facility (GBIF).

- Sumber: https://www.gbif.org/
- DOI: https://doi.org/10.15468/dl.754rue
- Objek penelitian: Burung rangkong (Bucerotidae)
- Wilayah penelitian: Indonesia
- Periode data: 2015–2025
- Jumlah data awal: 14.541 catatan
- Jumlah atribut awal: 50 atribut

### Atribut yang Digunakan

Penelitian menggunakan enam atribut:

| Atribut | Keterangan |
|---|---|
| decimalLatitude | Koordinat lintang |
| decimalLongitude | Koordinat bujur |
| year | Tahun kemunculan |
| species | Nama spesies |
| occurrenceID | Identitas catatan kemunculan |
| issue | Informasi permasalahan atau penanda kualitas data |

Koordinat lintang dan bujur digunakan sebagai fitur utama proses clustering. Atribut lainnya digunakan untuk mendukung identifikasi dan interpretasi hasil.

## Metode Penelitian

### 1. K-Means

K-Means digunakan sebagai metode baseline untuk mengelompokkan catatan kemunculan rangkong berdasarkan koordinat geografis.

Pengujian jumlah cluster dilakukan pada rentang K = 2 sampai K = 15. Penentuan jumlah cluster mempertimbangkan metode Elbow dan Silhouette Coefficient.

### 2. DBSCAN

DBSCAN digunakan untuk mengidentifikasi kelompok berdasarkan kepadatan titik geografis serta memisahkan titik yang dikategorikan sebagai noise.

Parameter yang diuji:

- Epsilon (ε): 10, 25, 50, 75, dan 100 km.
- MinPts: 5, 10, 15, dan 20.
- Metrik jarak: Haversine.

Kombinasi parameter terbaik yang diperoleh adalah ε = 10 km dan MinPts = 20.

### 3. Hybrid DBSCAN-K-Means

Pendekatan hybrid dilakukan dengan mengeluarkan titik noise berdasarkan hasil DBSCAN, kemudian menerapkan K-Means pada data yang tersisa.

Pengujian jumlah cluster dilakukan pada rentang K = 2 sampai K = 15.

## Tahapan Penelitian

1. Identifikasi masalah dan studi literatur.
2. Pengumpulan dataset dari GBIF.
3. Prapemrosesan data.
4. Transformasi koordinat geografis.
5. Pemodelan menggunakan K-Means.
6. Pemodelan menggunakan DBSCAN.
7. Pemodelan menggunakan Hybrid DBSCAN-K-Means.
8. Evaluasi dan perbandingan hasil clustering.
9. Visualisasi dan analisis hasil penelitian.

## Evaluasi

Evaluasi hasil clustering menggunakan:

- Silhouette Coefficient: Mengukur kekompakan dan pemisahan cluster. Nilai yang semakin mendekati 1 menunjukkan hasil yang semakin baik.
- Davies-Bouldin Index (DBI): Mengukur kekompakan dan pemisahan antarkelompok. Nilai yang semakin kecil menunjukkan hasil yang semakin baik.
- Jumlah Cluster: Mengetahui jumlah kelompok yang terbentuk.
- Persentase Noise: Mengetahui proporsi data yang tidak termasuk dalam cluster.

## Hasil Penelitian

Hasil utama pengujian ketiga skenario adalah sebagai berikut:

| Skenario | Cluster | Noise | Silhouette | DBI |
|---|---:|---:|---:|---:|
| K-Means (K=15) | 15 | 0% | 0,754 | 0,476 |
| DBSCAN | 68 | 12,95% | 0,871 | 0,162 |
| Hybrid (K=15) | 15 | 12,95% | 0,807 | 0,446 |

DBSCAN menghasilkan 68 cluster dan mengidentifikasi 1.883 titik sebagai noise atau sebesar 12,95% dari keseluruhan data.

Hasil penelitian menunjukkan bahwa DBSCAN mampu mengidentifikasi titik noise berdasarkan kepadatan data. Sementara itu, pengeluaran titik noise sebelum penerapan K-Means pada skenario hybrid belum menunjukkan peningkatan kualitas clustering secara konsisten.

**Catatan:** Hasil clustering merepresentasikan konsentrasi catatan pengamatan, bukan kepadatan populasi rangkong yang sebenarnya.

## Tools dan Library

Penelitian menggunakan:

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Struktur Repository

- `konsentrasiragkong.ipynb`: Notebook utama yang berisi pengolahan data, pemodelan, evaluasi, dan visualisasi.
- `dataset_gbif_rangkong.csv`: Dataset penelitian.
- `requirements.txt`: Daftar library yang dibutuhkan.
- `hasil/`: Tempat penyimpanan tabel evaluasi dan visualisasi hasil penelitian.

## Cara Menjalankan Program

1. Clone atau download repository ini.
2. Pastikan Python dan Jupyter Notebook telah terinstal.
3. Instal library yang dibutuhkan menggunakan perintah:

   `pip install -r requirements.txt`

4. Pastikan dataset tersedia pada direktori yang sesuai dengan pemanggilan file di notebook.
5. Buka file `konsentrasiragkong.ipynb` menggunakan Jupyter Notebook.
6. Jalankan seluruh cell secara berurutan dari awal hingga akhir.

## Penulis

Ananda Tzabitha Jufri  
Universitas Negeri Makassar  
Fakultas Teknik  
Jurusan Teknik Informatika dan Komputer

Ujian Akhir Semester Data Mining
