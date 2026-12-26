# Analisis-Sentimen-Shopee-Tokopedia
Penelitian Analisis Sentimen Ulasan Pengguna Aplikasi Shopee dan Tokopedia
# ANALISIS SENTIMEN ULASAN PENGGUNA APLIKASI SHOPEE DAN TOKOPEDIA

## Deskripsi Penelitian

Repository ini merupakan dokumentasi kode program dan hasil penelitian dengan judul:

**Analisis Sentimen Ulasan Pengguna Aplikasi Tokopedia dan Shopee: Perbandingan Random Forest dan Decision Tree dengan Optimasi Hyperparameter.**

Penelitian ini menganalisis sentimen ulasan pengguna aplikasi Shopee dan Tokopedia yang diperoleh dari Google Play Store. Penelitian menggunakan algoritma Random Forest dan Decision Tree untuk membandingkan kinerja klasifikasi sentimen sebelum dan sesudah optimasi hyperparameter.

Selain itu, penelitian menggunakan IndoBERT untuk pelabelan sentimen, Cohen's Kappa untuk mengukur kesepakatan antar-anotator, serta ekstraksi aturan keputusan IF–THEN dari Decision Tree.

## Sumber Data

Data penelitian berasal dari ulasan pengguna aplikasi Shopee dan Tokopedia pada Google Play Store.

Periode pengumpulan data: **1 Januari 2026 – 31 Oktober 2026.**

Analisis dilakukan secara terpisah untuk masing-masing aplikasi.

## Metode Penelitian

Tahapan dan metode yang digunakan dalam penelitian ini meliputi:

1. Pengumpulan data melalui web scraping Google Play Store.
2. Pra-pemrosesan teks ulasan.
3. Statistika deskriptif.
4. Pelabelan sentimen menggunakan IndoBERT.
5. Validasi label menggunakan Cohen's Kappa.
6. Ekstraksi fitur menggunakan TF-IDF (Unigram dan Bigram).
7. Klasifikasi menggunakan Random Forest dan Decision Tree.
8. Optimasi hyperparameter menggunakan RandomizedSearchCV.
9. Evaluasi model menggunakan Accuracy, Precision, Recall, F1-Score, F1-Macro, dan Confusion Matrix.
10. Uji McNemar.
11. Ekstraksi IF–THEN Rules dari Decision Tree.

## Struktur Repository

Repository ini memuat dua kelompok hasil penelitian, yaitu:

### 1. Shopee

Berisi file notebook analisis sentimen:

- `Analisis_Sentimen_Shopee_RF_DT.ipynb` — notebook pengolahan data dan pemodelan Random Forest serta Decision Tree.
- `IF_THEN_Rules` — kumpulan hasil ekstraksi aturan keputusan Decision Tree.
- `Validasi_Kappa` — file pendukung anotasi dan validasi sentimen menggunakan Cohen's Kappa.
- `requirements.txt` — daftar library Python yang dibutuhkan untuk menjalankan program.

### 2. Tokopedia

Berisi data, kode program, dan hasil pengolahan analisis sentimen Tokopedia yang disimpan secara terpisah dari Shopee.

*Catatan: Nama dan isi file Tokopedia mengikuti file yang tersedia dalam repository.*

## Teknologi dan Library

Penelitian ini menggunakan:

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Transformers
- PyTorch
- Matplotlib
- Seaborn
- NLTK
- WordCloud

## Cara Menjalankan Program

1. Buka file notebook `.ipynb` menggunakan Google Colab.
2. Siapkan dataset sesuai dengan kebutuhan notebook.
3. Hubungkan Google Drive apabila notebook menggunakan penyimpanan Google Drive.
4. Instal library yang diperlukan menggunakan `requirements.txt`.
5. Jalankan setiap cell notebook secara berurutan.
6. Periksa hasil pra-pemrosesan, statistika deskriptif, pelabelan, pemodelan, dan evaluasi.

## Hasil Penelitian

Repository ini menyediakan dokumentasi proses pengolahan data, pelabelan sentimen, validasi anotasi, pemodelan, evaluasi kinerja algoritma, dan ekstraksi aturan keputusan IF–THEN untuk analisis sentimen Shopee dan Tokopedia.

## Catatan

Data yang digunakan merupakan ulasan pengguna aplikasi dari Google Play Store, bukan ulasan produk atau transaksi marketplace.

Repository ini dibuat sebagai dokumentasi pendukung penelitian akademik.
