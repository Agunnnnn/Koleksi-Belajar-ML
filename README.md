# Koleksi Belajar ML

Repo ini berisi kumpulan **studi kasus machine learning** yang dikerjakan
bertahap — mulai dari klasifikasi dasar, evaluasi dan optimasi model, sampai
nantinya deep learning.

Setiap studi kasus punya foldernya sendiri: dataset, notebook, dan `README.md`
yang menjelaskan kasusnya. Catatan teori pribadi tidak disertakan di repo ini.

## Daftar studi kasus

| # | Studi kasus | Yang dipelajari | Status |
|---|---|---|---|
| 1 | [Customer churn](StudiKasus(1)/README.md) | Decision Tree, confusion matrix, metrik, threshold, `max_depth` | ✅ selesai |
| 2 | [Customer churn — evaluasi & optimasi](StudiKasus(2)/README.md) | Cross-validation, tuning, Random Forest, threshold | ✅ selesai |
| 3 | [Keterlambatan pengiriman](StudiKasus(3)/README.md) | EDA, split dulu, `Pipeline` + `ColumnTransformer` dari awal | 🚧 baru mulai |

## ⚠️ Kesalahan yang sengaja disimpan

Belajar paling cepat dari membandingkan yang salah dengan yang benar. Karena
itu sebagian folder sengaja **tidak** diperbaiki walaupun berisi kesalahan —
disimpan sebagai pembanding untuk studi kasus berikutnya.

| Studi kasus | Kesalahan | Di mana |
|---|---|---|
| 2 | Imputasi dilakukan **sebelum** train-test split (data leakage) | `StudiKasus(2)/Notebooks/PreProcessing.ipynb` |

Detail tiap kesalahan ada di README studi kasusnya. Versi yang benar ditulis
di studi kasus berikutnya, bukan ditambal di folder yang sama.

`StudiKasus(3)` adalah versi benar dari pelajaran itu: dataset baru (logistik),
mulai dari nol, semua preprocessing di dalam `Pipeline`.

**Jangan pakai `StudiKasus(2)/Data/churn_clean.csv` untuk modeling** — file itu
hasil preprocessing yang leaky. Untuk modeling di studi kasus 2, pakai
`StudiKasus(2)/Notebooks/Modeling.ipynb`.

## Aturan kerja

1. Split data **sebelum** transformasi apa pun yang "belajar" dari data.
2. Transformasi di-fit hanya pada data training, lalu diterapkan ke test.
3. Untuk cross-validation dan tuning, bungkus preprocessing + model dalam
   `Pipeline` supaya transformasi di-fit ulang tiap fold.
4. `X_test`/`y_test` hanya untuk evaluasi akhir, bukan untuk memilih model.
5. Jangan menilai model hanya dari accuracy.

## Menjalankan

Butuh `pandas`, `scikit-learn`, `matplotlib`, `seaborn` (venv tidak disertakan).
