# Analisis COVID-19 dan Mobilitas Masyarakat Indonesia

Proyek kelompok tiga mahasiswa untuk mata kuliah Data Analysis, semester 3, Universitas Multimedia Nusantara, 2025.

Proyek ini menggabungkan catatan harian COVID-19 dan data mobilitas masyarakat Indonesia pada 2020–2021. Analisisnya mengeksplorasi hubungan antara enam kategori mobilitas dan jumlah kasus baru harian, lalu membandingkan empat model regresi.

## Data

| Sumber | Cakupan yang digunakan | Nama file |
| --- | --- | --- |
| [COVID-19 Indonesia Dataset — Hendratno, Kaggle](https://www.kaggle.com/datasets/hendratno/covid19-indonesia) | Catatan harian kasus, kematian, dan kesembuhan pada tingkat nasional | `covid_19_indonesia_time_series_all.csv` |
| [Google COVID-19 Community Mobility Reports](https://www.google.com/covid19/mobility/index.html) | Perubahan mobilitas harian Indonesia terhadap nilai acuan untuk ritel dan rekreasi, toko kebutuhan pokok dan apotek, taman, stasiun transit, tempat kerja, serta kawasan hunian | `2020_ID_Region_Mobility_Report.csv`, `2021_ID_Region_Mobility_Report.csv` |

Kaggle mencantumkan lisensi data kasus sebagai [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Data mobilitas tunduk pada [Persyaratan Layanan Google](https://policies.google.com/terms).

## Metodologi

1. Seragamkan format tanggal, pilih observasi tingkat nasional, isi nilai mobilitas yang kosong dengan nol, dan gabungkan kedua sumber hanya untuk tanggal yang muncul di keduanya. Output notebook mencatat 670 observasi harian.
2. Visualisasikan tren kasus baru, kematian, dan kesembuhan. Periksa pola bulanan, distribusi kasus baru, dan korelasi Pearson antara mobilitas dan kasus baru pada hari yang sama.
3. Buat fitur jeda 1, 3, 7, dan 14 hari serta rata-rata bergerak 7 hari dari data kasus baru dan mobilitas. Tambahkan bulan, tahun, indikator PPKM sesuai rentang tanggal dalam notebook, dan mobilitas pada hari yang sama.
4. Bagi data berdasarkan urutan baris tanpa pengacakan, dengan 536 observasi untuk pelatihan dan 134 untuk pengujian. Evaluasi empat model regresi dengan RMSE, MAE, dan R².

## Temuan eksploratif

- Juli memiliki rata-rata kasus baru tertinggi dalam grafik yang mengelompokkan observasi menurut bulan kalender.
- Korelasi mobilitas dengan kasus baru pada hari yang sama berkisar antara −0,24 dan +0,15. Mobilitas di stasiun transit memiliki korelasi terbesar secara absolut, sekitar −0,24.

## Hasil eksperimen awal

| Model | RMSE | MAE | R² |
| --- | ---: | ---: | ---: |
| **Random Forest** | **1.975,46** | **859,93** | **0,77** |
| XGBoost | 2.069,73 | 1.067,56 | 0,75 |
| Gradient Boosting | 2.288,01 | 1.042,44 | 0,69 |
| Decision Tree | 2.333,16 | 960,16 | 0,68 |

Random Forest mencatat RMSE dan MAE terendah serta R² tertinggi pada output notebook. RMSE dan MAE dinyatakan dalam jumlah kasus baru harian.

### Keterbatasan evaluasi

Fitur `New Cases_rolling_mean_7` menghitung rata-rata yang mencakup kasus baru pada hari target. Ini menyebabkan kebocoran data karena sebagian informasi target ikut masuk ke fitur pengujian. Skor di atas mendokumentasikan eksperimen awal. Kemampuan model untuk memprediksi hari berikutnya masih perlu diuji dengan fitur yang tersedia saat prediksi dibuat.

Untuk evaluasi berikutnya, urutkan data berdasarkan tanggal, geser seri kasus satu hari sebelum menghitung rata-rata bergerak, dan gunakan data mobilitas yang sudah tersedia pada saat prediksi. Bandingkan model dengan baseline kasus hari sebelumnya serta model yang hanya memakai riwayat kasus untuk mengukur tambahan manfaat data mobilitas.

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, dan XGBoost. Notebook disiapkan di Google Colab dan dapat dibuka di Jupyter.

## Menjalankan notebook

1. Unduh CSV kasus dari Kaggle dan ambil kedua CSV Indonesia dari arsip **Region CSVs** Google. Simpan ketiganya di direktori `data/` pada direktori kerja notebook, dengan nama file sesuai tabel. Data mentah diunduh terpisah dari proyek.
2. Buka `covid19_mobility_analysis.ipynb` di Google Colab atau Jupyter. Untuk menyiapkan lingkungan Jupyter lokal, jalankan perintah berikut.

   ```bash
   python -m pip install notebook pandas numpy matplotlib seaborn scikit-learn xgboost
   ```

3. Jalankan sel dari atas ke bawah. Folder `images/` berisi enam grafik dari notebook, termasuk tren harian, heatmap korelasi, dan rata-rata bulanan.
