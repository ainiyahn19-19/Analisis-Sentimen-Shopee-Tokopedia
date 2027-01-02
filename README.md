# Analisis Sentimen Ulasan Tokopedia dan Shopee dengan Random Forest dan Decision Tree

Kode dan data pendukung penelitian klasifikasi sentimen ulasan aplikasi Tokopedia dan Shopee di Google Play Store (1 Januari–31 Oktober 2026).

## Struktur repositori

| Folder / berkas | Isi |
|---|---|
| `notebooks/analisis_sentimen_Tokopedia.ipynb` | Alur penelitian Tokopedia |
| `notebooks/analisis_sentimen_Shopee.ipynb` | Alur penelitian Shopee |
| `notebooks/cell_pohon_pangkas.py` | Decision Tree pangkas dan ekstraksi aturan IF-THEN |
| `data/train_*.csv.gz` | Data latih setelah praproses dan deduplikasi (label IndoBERT) |
| `data/test_*_600.csv` | Data uji independen berlabel manusia |
| `data/validasi_label_*.csv` | Label dua anotator (a1, a2) dan label akhir |
| `hasil/kamus_normalisasi.csv` | Kamus normalisasi kata |
| `hasil/cv_results_*.xlsx` | Skor validasi silang seluruh kandidat hyperparameter |
| `hasil/aturan_dt_pangkas_*.csv` | Aturan IF-THEN lengkap |

Kolom label: `y` / `label_final` (0 = negatif, 1 = positif).

## Alur penelitian
1. Pengumpulan dan pembersihan ulasan (rating 3 dikeluarkan).
2. Pelabelan dengan IndoBERT (`mdhugol/indonesia-bert-sentiment-classification`), kelas netral dibuang.
3. Validasi 600 ulasan per aplikasi oleh dua anotator (Cohen's Kappa) dan adjudikasi anotator ketiga.
4. Deduplikasi data latih, lalu ekstraksi fitur TF-IDF (unigram dan bigram, 15.000 fitur).
5. Decision Tree dan Random Forest: parameter bawaan dan RandomizedSearchCV.
6. Evaluasi, bootstrap CI, dan uji McNemar (koreksi Holm).
7. Aturan IF-THEN dari Decision Tree pangkas dan feature importance Random Forest.

## Ruang pencarian (30 iterasi, 3-fold, F1-Macro)
- **Decision Tree:** max_depth {None, 10, 20, 30, 50, 70}; min_samples_split {2, 5, 10, 20}; min_samples_leaf {1, 2, 5, 10}; max_features {None, sqrt, log2}; class_weight {None, balanced}
- **Random Forest:** n_estimators {100, 200, 300, 400}; max_depth {None, 20, 40, 60}; min_samples_split {2, 5, 10}; min_samples_leaf {1, 2, 4}; max_features {sqrt, log2}; class_weight {None, balanced}
- **random_state** (validasi silang, Random Forest, Decision Tree): Tokopedia 84, 201, 202; Shopee 42, 101, 102

## Hasil utama (F1-Macro data uji)

| Model | Tokopedia | Shopee |
|---|---|---|
| Decision Tree bawaan | 0,9153 | 0,9320 |
| Decision Tree optimasi | 0,9173 | 0,9227 |
| Random Forest bawaan | 0,9352 | 0,9473 |
| Random Forest optimasi | 0,9318 | 0,9508 |
| Decision Tree pangkas (interpretasi) | 0,8283 | 0,8862 |

## Cara menjalankan
Notebook dibuat untuk Google Colab (GPU untuk pelabelan IndoBERT).

```bash
pip install -r requirements.txt
```

Notebook memakai struktur folder di Google Drive (variabel `PATHS`). Sesuaikan lokasinya, dan salin berkas data dengan nama yang diminta kode. Pada `cell_pohon_pangkas.py`, isi `PLATFORM` dengan `Tokopedia` atau `Shopee`; berkas yang dibaca ialah `train_<platform>_dedup.csv` dan `test_independen_<platform>_600.csv` (sama dengan `train_<platform>.csv.gz` dan `test_<platform>_600.csv` di folder `data`).

## Catatan data
Data berasal dari ulasan publik Google Play. Kolom identitas ulasan (`reviewId`) tidak disertakan. Data hanya untuk keperluan penelitian.
