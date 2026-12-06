# Perbandingan K-Means dan DBSCAN untuk Mengidentifikasi Pola Persebaran dan Konsentrasi Catatan Kemunculan Rangkong (Bucerotidae) di Indonesia

Repositori ini berisi dataset dan notebook penelitian yang membandingkan kinerja algoritma K-Means dan Density-Based Spatial Clustering of Applications with Noise (DBSCAN) dalam mengidentifikasi pola persebaran dan konsentrasi catatan kemunculan burung rangkong (Bucerotidae) di Indonesia. Penelitian juga menerapkan pendekatan Hybrid DBSCAN–K-Means untuk mengetahui apakah pengeluaran titik noise sebelum penerapan K-Means dapat menghasilkan cluster yang lebih kompak.

Penelitian menggunakan data sekunder dari Global Biodiversity Information Facility (GBIF) periode 2015–2025. Pengujian dilakukan melalui tiga skenario utama, yaitu K-Means sebagai baseline, DBSCAN sebagai eksperimen pertama, dan Hybrid DBSCAN–K-Means sebagai eksperimen kedua.

## Dataset

Dataset yang digunakan adalah data catatan kemunculan burung rangkong (Bucerotidae) yang diperoleh dari Global Biodiversity Information Facility (GBIF).

- Sumber dataset: [Global Biodiversity Information Facility (GBIF)](https://www.gbif.org/)
- DOI dataset: https://doi.org/10.15468/dl.754rue
- Objek penelitian: Burung rangkong (Bucerotidae)
- Wilayah penelitian: Indonesia
- Periode data: 2015–2025
- Jumlah data awal: 14.541 catatan
- Jumlah atribut awal: 50 kolom

Berdasarkan sumber catatannya, sebagian besar data berasal dari eBird sebanyak 13.113 catatan (90,2%), iNaturalist sebanyak 932 catatan (6,4%), dan sumber lainnya sebanyak 496 catatan (3,4%).

Penelitian menggunakan enam atribut yang dipilih berdasarkan kebutuhan analisis:

| Atribut | Keterangan |
|---|---|
| occurrenceID | Identitas unik catatan kemunculan |
| species | Nama spesies rangkong |
| year | Tahun kemunculan |
| decimalLatitude | Koordinat garis lintang |
| decimalLongitude | Koordinat garis bujur |
| issue | Informasi penanda kualitas data |

Dari keenam atribut tersebut, decimalLatitude dan decimalLongitude digunakan sebagai fitur utama dalam proses clustering. Atribut lainnya digunakan untuk mendukung pemeriksaan dan interpretasi hasil pengelompokan.

### Prapemrosesan Data

Prapemrosesan dilakukan melalui beberapa tahapan:

1. Pemeriksaan struktur dataset dan tipe data.
2. Pemeriksaan kelengkapan koordinat lintang dan bujur.
3. Validasi koordinat berdasarkan batas wilayah Indonesia.
4. Pemeriksaan kesesuaian tahun kemunculan dengan periode 2015–2025.
5. Pemeriksaan duplikasi berdasarkan occurrenceID.
6. Pemeriksaan koordinat yang berulang.
7. Pemeriksaan catatan dengan penanda CONTINENT_COORDINATE_MISMATCH.

Hasil pemeriksaan menunjukkan bahwa seluruh 14.541 catatan memiliki koordinat lengkap, berada dalam wilayah Indonesia, dan sesuai dengan periode penelitian. Tidak ditemukan duplikasi occurrenceID sehingga tidak ada baris yang dihapus.

Sebanyak tujuh catatan tanpa occurrenceID dan 142 catatan dengan penanda CONTINENT_COORDINATE_MISMATCH tetap dipertahankan karena koordinatnya valid. Selain itu, ditemukan 4.836 koordinat unik dari keseluruhan catatan. Koordinat yang berulang tetap dipertahankan karena dapat merepresentasikan beberapa catatan pengamatan pada lokasi yang sama.

## Konfigurasi Eksperimen

Penelitian menerapkan tiga skenario pengelompokan dengan menggunakan data hasil prapemrosesan yang sama.

**1. K-Means (Baseline)**

K-Means digunakan sebagai metode baseline untuk mengelompokkan catatan kemunculan rangkong berdasarkan koordinat geografis.

Pengujian dilakukan dengan variasi jumlah cluster (K) dari 2 hingga 15. Penentuan jumlah cluster mempertimbangkan:

- Metode Elbow menggunakan Sum of Squared Errors (SSE).
- Silhouette Coefficient untuk mengukur kualitas pengelompokan.

Perhitungan jarak pada K-Means menggunakan Euclidean Distance dengan koordinat dalam derajat.

Konfigurasi baseline yang digunakan dalam perbandingan utama adalah:

- Jumlah cluster: 15
- Silhouette Coefficient: 0,754
- Davies-Bouldin Index: 0,476

Selain baseline, dilakukan pengujian K-Means pembanding dengan K = 68 untuk menyetarakan jumlah cluster dengan hasil DBSCAN.

**2. Density-Based Spatial Clustering of Applications with Noise (DBSCAN)**

DBSCAN digunakan untuk mengelompokkan titik berdasarkan kepadatan geografis dan mengidentifikasi titik yang tidak memenuhi kriteria kepadatan sebagai noise.

Pengujian parameter dilakukan menggunakan kombinasi:

- Epsilon (ε): 10, 25, 50, 75, dan 100 km.
- Minimum Samples (MinPts): 5, 10, 15, dan 20.
- Jumlah kombinasi pengujian: 20 kombinasi.
- Metrik jarak: Haversine.

Rentang nilai epsilon ditentukan berdasarkan grafik K-distance. Pemilihan parameter mempertimbangkan jumlah cluster, persentase noise, dan nilai Silhouette Coefficient.

Konfigurasi terbaik yang diperoleh:

- Epsilon (ε): 10 km
- Minimum Samples (MinPts): 20
- Jumlah cluster: 68
- Jumlah titik noise: 1.883
- Persentase noise: 12,95%
- Silhouette Coefficient: 0,871
- Davies-Bouldin Index: 0,162

**3. Hybrid DBSCAN–K-Means**

Pendekatan hybrid merupakan kombinasi DBSCAN dan K-Means. Pada skenario ini, titik noise berdasarkan hasil DBSCAN dikeluarkan terlebih dahulu, kemudian K-Means diterapkan pada titik yang tersisa.

Tahapan pengujian meliputi:

1. Menggunakan hasil DBSCAN dengan parameter terbaik.
2. Memisahkan 1.883 titik yang dikategorikan sebagai noise.
3. Menggunakan 12.658 titik yang bukan noise.
4. Menerapkan K-Means dengan variasi K = 2 hingga K = 15.
5. Menentukan konfigurasi berdasarkan Silhouette Coefficient.

Konfigurasi yang digunakan:

- Jumlah data setelah pemisahan noise: 12.658
- Jumlah cluster: 15
- Silhouette Coefficient: 0,807
- Davies-Bouldin Index: 0,446

## Evaluasi

Evaluasi hasil clustering menggunakan dua metrik utama:

- **Silhouette Coefficient:** Mengukur kekompakan data dalam cluster dan pemisahan antarcluster. Nilai yang semakin mendekati 1 menunjukkan hasil yang semakin baik.
- **Davies-Bouldin Index (DBI):** Mengukur kemiripan antarcluster berdasarkan kekompakan dan pemisahannya. Nilai yang semakin kecil menunjukkan hasil yang semakin baik.

Selain kedua metrik tersebut, penelitian juga mencatat jumlah cluster dan persentase noise.

Perhitungan Silhouette Coefficient menggunakan sampel acak sebanyak 5.000 titik dengan random_state = 42. Perhitungan metrik menggunakan jarak Euclidean berdasarkan koordinat dalam derajat. Titik noise tidak disertakan dalam perhitungan kedua metrik.

## Cara Menjalankan

1. Unduh atau clone repository:

   `git clone https://github.com/tzaabitha-blip/UAS-Data-Mining-Rangkong.git`

2. Masuk ke direktori repository:

   `cd UAS-Data-Mining-Rangkong`

3. Pastikan Python dan Jupyter Notebook telah terinstal.

4. Instal pustaka yang digunakan:

   `pip install numpy pandas matplotlib scikit-learn jupyter`

5. Pastikan file `dataset_gbif_rangkong.csv` berada pada direktori yang sama dengan notebook.

6. Jalankan Jupyter Notebook:

   `jupyter notebook`

7. Buka file `konsentrasiragkong.ipynb` dan jalankan seluruh sel secara berurutan dari atas ke bawah.

Notebook berisi tahapan pengolahan dataset, prapemrosesan, transformasi koordinat, pengujian K-Means, DBSCAN, Hybrid DBSCAN–K-Means, evaluasi, dan visualisasi hasil pengelompokan.

## Ringkasan Hasil

Hasil perbandingan pengujian utama dan pengujian tambahan disajikan pada tabel berikut:

| Skenario | Cluster | Noise (%) | Silhouette | DBI |
|---|---:|---:|---:|---:|
| K-Means (K=15) | 15 | 0 | 0,754 | 0,476 |
| K-Means (K=15, bukan noise) | 15 | 0 | 0,804 | 0,424 |
| K-Means pembanding (K=68) | 49* | 0 | 0,884 | 0,136 |
| DBSCAN | 68 | 12,95 | 0,871 | 0,162 |
| Hybrid DBSCAN–K-Means (K=15) | 15 | 12,95 | 0,807 | 0,446 |

*Keterangan: Pengujian K-Means pembanding membentuk 68 cluster, tetapi hanya 49 cluster yang memiliki anggota pada himpunan titik bukan noise. Sebanyak 19 cluster lainnya hanya berisi titik yang dikategorikan sebagai noise oleh DBSCAN.*

Berdasarkan hasil pengujian, DBSCAN menghasilkan Silhouette Coefficient sebesar 0,871 dan DBI sebesar 0,162 pada himpunan titik bukan noise. Hasil tersebut lebih baik dibandingkan baseline K-Means pada himpunan data yang sama, yaitu Silhouette Coefficient sebesar 0,804 dan DBI sebesar 0,424.

Namun, ketika jumlah cluster K-Means ditingkatkan menjadi 68, hasilnya memperoleh Silhouette Coefficient sebesar 0,884 dan DBI sebesar 0,136, sedikit lebih baik dibandingkan DBSCAN.

Sementara itu, pendekatan hybrid menghasilkan Silhouette Coefficient sebesar 0,807 dan DBI sebesar 0,446. Hasil tersebut menunjukkan bahwa pengeluaran titik noise sebelum penerapan K-Means belum mampu meningkatkan kualitas cluster secara konsisten.

Secara keseluruhan, DBSCAN memiliki keunggulan dalam mengidentifikasi kelompok berdasarkan kepadatan data serta memisahkan titik noise tanpa menentukan jumlah cluster terlebih dahulu. Sementara itu, K-Means pembanding menghasilkan nilai evaluasi internal yang sedikit lebih baik ketika jumlah cluster disetarakan.

Hasil clustering dalam penelitian ini merepresentasikan konsentrasi catatan pengamatan, bukan kepadatan populasi rangkong yang sebenarnya.

## Keterbatasan Penelitian

Beberapa keterbatasan dalam penelitian ini meliputi:

1. Data GBIF memiliki potensi bias spasial akibat perbedaan intensitas pengamatan dan aksesibilitas wilayah.
2. Adanya koordinat yang berulang, terutama pada catatan eBird, dapat memengaruhi pembentukan cluster.
3. Terdapat perbedaan perhitungan jarak dalam pemodelan, yaitu Euclidean Distance pada koordinat derajat untuk K-Means dan Haversine untuk DBSCAN.
4. Perhitungan Silhouette Coefficient menggunakan sampel sebanyak 5.000 titik, sehingga hasilnya merupakan estimasi berdasarkan sampel.
5. Penelitian berfokus pada catatan kemunculan rangkong dan belum menggambarkan kepadatan populasi sebenarnya.

Penelitian selanjutnya dapat mempertimbangkan metode pengendalian bias spasial, penggunaan pendekatan jarak geografis yang lebih konsisten, serta analisis tambahan untuk memperdalam interpretasi pola persebaran catatan kemunculan rangkong.


Ujian Akhir Semester Data Mining
