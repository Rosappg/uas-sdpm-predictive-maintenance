# Prediksi Kegagalan Mesin untuk Prioritas Inspeksi

UAS Sains Data dan Pembelajaran Mesin (21S4104), Jalur A: Manufaktur
**Rosa Paramitha Gurning**, NIM 21S23006, Kelas 14MR1

## Masalah
Mesin mana yang perlu diperiksa sebelum gagal? Klasifikasi biner dari suhu, kecepatan putar, torsi, keausan pahat, dan tipe produk.

## Data
[AI4I 2020 Predictive Maintenance](https://doi.org/10.24432/C5HS5C) (UCI, CC BY 4.0), diakses 21 Desember 2026. Data sintetis: 10.000 baris, 3,39% gagal. Dataset tidak disimpan di repository; notebook mengunduhnya dari UCI.

## Metode
Split stratified 60/20/20 (seed 42), StandardScaler di-fit pada data latih, tiga fitur turunan (`temp_diff`, `power_W`, `wear_torque`). Model: Logistic Regression dan Random Forest (baseline), MLP, Deep MLP, Autoencoder.

## Hasil (validasi, threshold 0,5)
| Model | Precision | Recall | F1 | PR-AUC |
|---|---|---|---|---|
| Logistic Regression | 0,177 | 0,809 | 0,290 | 0,424 |
| **Random Forest** | 0,982 | 0,794 | 0,878 | **0,866** |
| MLP | 0,857 | 0,353 | 0,500 | 0,586 |
| Deep MLP | 0,903 | 0,412 | 0,566 | 0,700 |
| Autoencoder (ambang sendiri) | 0,075 | 0,074 | 0,074 | 0,059 |

**Data uji (Random Forest, threshold 0,26):** precision 0,831; recall 0,868; F1 0,849; PR-AUC 0,908.

![Confusion matrix](results/gambar/confusion_matrix_uji_1.png)

## Eksperimen
Sebelas eksperimen (E1–E11) tercatat di [`results/experiment_log.csv`](results/experiment_log.csv). Temuan utama: scaling, fitur turunan, kapasitas, dan regularisasi berpengaruh besar; SGD (lr 0,001) dan batch 512 belum selesai belajar dalam 40 epoch.

Keluaran sel E1 dan E2 yang tersimpan di notebook memakai `TIPE='M'` dan `SCALER='minmax'`; hasilnya ada di [`results/variasi_tambahan.csv`](results/variasi_tambahan.csv).

## Keputusan bisnis
1. Skor ≥ 0,26: prioritaskan inspeksi, diverifikasi teknisi.
2. Tool wear > 200 menit: jadwalkan ganti pahat, apa pun skor model.
3. Daya di luar 3.500–9.000 W atau selisih suhu ≤ 8,6 K: cek setelan, pendinginan, sensor.

## Cara menjalankan
```bash
pip install -r requirements.txt jupyter
jupyter notebook notebooks/UAS_SDPM_Prediksi_Kegagalan_Mesin.ipynb
python src/analisis_tambahan.py
```
Atau buka di [Google Colab](https://colab.research.google.com/drive/1SbBNo_e1uVLYdrhtAqgRZNFAD5wphIoy). Perlu internet.

## Struktur
| Folder | Isi |
|---|---|
| `notebooks/` | Notebook utama beserta keluarannya |
| `src/` | Kode Python dan analisis tambahan |
| `models/` | Artefak model (gunakan scikit-learn 1.6.1) |
| `results/` | Log eksperimen dan grafik |
| `dashboard/` | Dashboard Excel |
| `reports/` | Laporan PDF dan DOCX |
| `slides/` | Slide presentasi |
| `docs/` | Dokumentasi teknis, data dictionary, referensi, draft LinkedIn |

## Keterbatasan
Data sintetis, tanpa urutan waktu atau identitas mesin. Kegagalan keausan pahat (TWF) tidak terdeteksi pada data uji (0 dari 7). Jaringan saraf dinilai dengan satu seed. Ini bukti konsep, bukan untuk menghentikan mesin otomatis.

## Penggunaan AI
Asisten AI (Claude, Anthropic) dipakai untuk menyusun kerangka kode notebook, membantu analisis tambahan, serta menata repository, dokumentasi, slide, dan draft LinkedIn. Tanggung jawab isi ada pada penulis.

## Tautan
- Video demonstrasi: https://youtu.be/Kq_eZC7o2uo
