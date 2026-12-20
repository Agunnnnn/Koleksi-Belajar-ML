# Belajar ML — Studi Kasus

Koleksi studi kasus machine learning, dikerjakan bertahap.
Catatan teori tidak disertakan di repo ini; isinya hanya studi kasus.

## ⚠️ Catatan penting: kesalahan yang disengaja

Folder **`StudiKasus(2)`** sengaja **tidak** diperbaiki walaupun berisi kesalahan.
Tujuannya sebagai pembanding untuk studi kasus berikutnya.

| Kesalahan | Di mana | Versi benar |
|---|---|---|
| Imputasi & `churn_clean.csv` dibuat **sebelum** train-test split (data leakage) | `StudiKasus(2)/Notebooks/PreProcessing.ipynb`, `Data/churn_clean.csv` | `StudiKasus(3)` (pakai `Pipeline`) — belum dibuat |

**Jangan pakai `StudiKasus(2)/Data/churn_clean.csv` untuk modeling.** Skor yang
dihasilkan akan terlalu bagus tanpa terlihat salah. Modeling yang benar ada di
`StudiKasus(2)/Notebooks/Modeling.ipynb` (split dulu, lalu imputasi/encoding).

## Studi kasus

| Folder | Isi | Status |
|---|---|---|
| `StudiKasus(1)/` | Customer churn — Decision Tree, evaluasi dasar | ✅ selesai |
| `StudiKasus(2)/` | Customer churn — evaluasi & optimasi (CV, tuning, Random Forest) | 🚧 dikerjakan (Misi 1) |

## Aturan kerja

1. Split data **sebelum** transformasi apa pun yang "belajar" dari data.
2. Transformasi di-fit hanya pada data training, lalu diterapkan ke test.
3. Untuk cross-validation dan tuning, bungkus preprocessing + model dalam
   `Pipeline` supaya transformasi di-fit ulang tiap fold.
4. `X_test`/`y_test` hanya untuk evaluasi akhir, bukan untuk memilih model.
5. Jangan menilai model hanya dari accuracy.

## Menjalankan

Butuh `pandas`, `scikit-learn`, `matplotlib`, `seaborn` (venv tidak disertakan).
