# Analisis Sentimen Ulasan Shopee & Tokopedia (Revisi 4 Langkah)

Repositori ini memuat notebook reproduksi analisis sentimen ulasan aplikasi berbahasa Indonesia (**Shopee** dan **Tokopedia**) secara terpisah menggunakan label IndoBERT tervalidasi manusia serta model berbasis pohon (**Decision Tree** dan **Random Forest**) tanpa *baseline* linier, tanpa pelatihan ulang berbasis rating, dan tanpa *surrogate tree*.

## Struktur Folder Output
- `01_Data_Raw` s.d. `04_Pelabelan_IndoBERT`: audit data mentah, pra-pemrosesan, statistika deskriptif, dan pelabelan IndoBERT (dengan *checkpoint* aman).
- `05_Validasi_Kappa`: anotasi 600 sampel non-netral (2 anotator + 1 adjudikator), Cohen's kappa + 95% CI.
- `06_Data_Pemodelan`: data latih/uji bebas kebocoran `reviewId` & teks, subsampel Shopee (opsional), dan estimasi non-Indonesia berbasis leksikon.
- `07_Model_Training` & `08_Hyperparameter_Tuning`: model *baseline* dan hasil `RandomizedSearchCV` (`n_iter=30`, *seed* terpisah per aplikasi & model).
- `09_Evaluasi_Model` & `10_Uji_McNemar`: metrik + 95% bootstrap CI dan 4 uji McNemar terkoreksi Holm.
- `11_IF_THEN_Rules`: aturan *IF-THEN* asli DT (`aturan_dt_asli_*.csv`, `meta_dt_asli_*.json`) dan *feature importance* RF (`full_feature_importance_rf_*.csv`, `top30_feature_importance_rf_*.csv`).
- `12_Finalisasi_Naskah`: draf ruang lingkup, *response to reviewers*, *checklist*, dan `README_GITHUB.md`.
